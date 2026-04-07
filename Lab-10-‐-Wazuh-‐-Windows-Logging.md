## Overview

This journal documents the steps taken to complete Lab 10, including setting up Active Directory on `mgmt02`, joining `wks1` to the domain, installing Wazuh agents on both Windows machines, and configuring the firewall to allow domain traffic.

---

## Firewall Changes (fw-mgmt)

To allow `wks1` (LAN - 172.16.150.x) to join the domain hosted on `mgmt02` (MGMT - 172.16.200.x), the following changes were made to the `LAN-to-MGMT` ruleset on `fw-mgmt`.

### Port Groups Created

**AD-TCP-PORTS:**
```
53, 88, 135, 139, 389, 445, 464, 636, 3268, 3269
```

**AD-UDP-PORTS:**
```
53, 88, 123, 137, 389
```

### VyOS Commands Used

```bash
# Create TCP port group
set firewall group port-group AD-TCP-PORTS port 53
set firewall group port-group AD-TCP-PORTS port 88
set firewall group port-group AD-TCP-PORTS port 135
set firewall group port-group AD-TCP-PORTS port 139
set firewall group port-group AD-TCP-PORTS port 389
set firewall group port-group AD-TCP-PORTS port 445
set firewall group port-group AD-TCP-PORTS port 464
set firewall group port-group AD-TCP-PORTS port 636
set firewall group port-group AD-TCP-PORTS port 3268
set firewall group port-group AD-TCP-PORTS port 3269

# Create UDP port group
set firewall group port-group AD-UDP-PORTS port 53
set firewall group port-group AD-UDP-PORTS port 88
set firewall group port-group AD-UDP-PORTS port 123
set firewall group port-group AD-UDP-PORTS port 137
set firewall group port-group AD-UDP-PORTS port 389

# Firewall rules
set firewall ipv4 name LAN-to-MGMT rule 13 action accept
set firewall ipv4 name LAN-to-MGMT rule 13 destination group port-group AD-TCP-PORTS
set firewall ipv4 name LAN-to-MGMT rule 13 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 14 action accept
set firewall ipv4 name LAN-to-MGMT rule 14 destination group port-group AD-UDP-PORTS
set firewall ipv4 name LAN-to-MGMT rule 14 protocol udp

# RPC dynamic range (required for AD)
set firewall ipv4 name LAN-to-MGMT rule 15 action accept
set firewall ipv4 name LAN-to-MGMT rule 15 destination port 49152-65535
set firewall ipv4 name LAN-to-MGMT rule 15 protocol tcp

commit
save
```

### Issue Encountered: port-group and port conflict

When applying the firewall rules, the following error occurred:

```
destination port-group and port cannot both be defined
```

**Cause:** Rule 10 (Wazuh agent traffic) had both a `destination address` and a `destination group port-group` set simultaneously, which VyOS does not allow.

**Fix:** Removed the port-group from rule 10 so it only matched on destination address, and kept the AD port-group on its own dedicated rule.

```bash
delete firewall ipv4 name LAN-to-MGMT rule 10 destination group
commit
save
```

---

## Active Directory Setup on mgmt02

Installed AD Domain Services and promoted `mgmt02` to a Domain Controller.

```powershell
# Install AD DS role
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promote to Domain Controller
Install-ADDSForest -DomainName "derek.local" -DomainNetbiosName "DEREK" -InstallDns:$true -Force:$true
```

> **Note:** The command must be run as a single line — backtick line continuation caused a `PositionalParameterNotFound` error when pasted into the PowerShell console.

Machine rebooted automatically after promotion. After reboot, `whoami` returned `derek\administrator` confirming the domain was live.

---

## Joining wks1 to the Domain

Before joining, DNS on `wks1` was pointed at `mgmt02` (172.16.200.11) so it could resolve `derek.local`.

```powershell
# Set DNS to point at the DC
$adapter = Get-NetAdapter | Where-Object { $_.Status -eq "Up" }
Set-DnsClientServerAddress -InterfaceIndex $adapter.InterfaceIndex -ServerAddresses "172.16.200.11"

# Join the domain
Add-Computer -DomainName "derek.local" -Credential (Get-Credential) -Restart -Force
```

After reboot, logged in as `DEREK\Administrator`.

> **Note:** After joining the domain, local accounts no longer appear on the login screen by default. Had to manually type `DEREK\Administrator` at the login prompt.

---

## Wazuh Agent Installation

### wks1 (has internet access via LAN)

```powershell
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.3-1.msi" -OutFile "C:\wazuh-agent.msi"

msiexec.exe /i C:\wazuh-agent.msi /q WAZUH_MANAGER="172.16.200.10" WAZUH_AGENT_NAME="WKS01"

NET START WazuhSvc
```

### mgmt02 (no direct internet access)

`mgmt02` is on the MGMT network and does not have internet access. The installer was downloaded directly on `mgmt02` by routing through the existing network path to the Wazuh server, which had outbound access.

```powershell
Invoke-WebRequest -Uri "https://packages.wazuh.com/4.x/windows/wazuh-agent-4.7.3-1.msi" -OutFile "C:\wazuh-agent.msi"

msiexec.exe /i C:\wazuh-agent.msi /q WAZUH_MANAGER="172.16.200.10" WAZUH_AGENT_NAME="MGMT02"

NET START WazuhSvc
```

> **Note:** `NET START WazuhSvc` will fail if run immediately after the `Invoke-WebRequest` without first running the `msiexec` install. The service doesn't exist until the MSI is installed.

Both agents appeared as **active** in the Wazuh dashboard at `https://172.16.200.10`.

---

## Domain User Created for Testing

```powershell
New-ADUser -Name "derek" `
  -SamAccountName "derek" `
  -UserPrincipalName "derek@derek.local" `
  -AccountPassword (ConvertTo-SecureString "Password123!" -AsPlainText -Force) `
  -Enabled $true
```