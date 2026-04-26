<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SEC-350 Final Assessment — Full Infrastructure Documentation</h1>
<blockquote>
<p><strong>Domain:</strong> <code>derek.local</code> | <strong>Proxmox Node:</strong> pve3</p>
</blockquote>
<hr>
<h2>Network Schema</h2>

VM | Role | IP(s)
-- | -- | --
traveler | Client / Attacker | 10.0.17.50
edge01 | Perimeter Firewall | 10.0.17.110 / 172.16.50.2 / 172.16.150.2
nginx | Web Server + WAF | 172.16.50.3
jump | Jump Host | 172.16.50.4
wks01 | Domain Workstation | 172.16.150.50
fw-mgmt | Management Firewall | 172.16.150.3 / 172.16.200.2
mgmt01 | Linux Management Host | 172.16.150.10
mgmt02 | DC + CA + DNS | 172.16.200.11
wazuh | SIEM | 172.16.200.10


<hr>
<h2>edge01 — VyOS Perimeter Firewall</h2>
<h3>Hostname</h3>
<pre><code class="language-bash">configure
set system host-name edge01
commit
save
</code></pre>
<h3>Interfaces</h3>
<pre><code class="language-bash">set interfaces ethernet eth0 address 10.0.17.110/24
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth1 description DMZ
set interfaces ethernet eth2 address 172.16.150.2/24
set interfaces ethernet eth2 description LAN
commit
save
</code></pre>
<h3>Default Route + DNS</h3>
<pre><code class="language-bash">set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
</code></pre>
<h3>Static Route to MGMT</h3>
<pre><code class="language-bash">set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
commit
save
</code></pre>
<h3>NAT Masquerade</h3>
<pre><code class="language-bash">set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
set nat source rule 20 description "NAT FROM LAN to WAN"
set nat source rule 20 outbound-interface name eth0
set nat source rule 20 source address 172.16.150.0/24
set nat source rule 20 translation address masquerade
set nat source rule 30 description "NAT FROM MGMT to WAN"
set nat source rule 30 outbound-interface name eth0
set nat source rule 30 source address 172.16.200.0/28
set nat source rule 30 translation address masquerade
commit
save
</code></pre>
<h3>DNAT Rules (traveler hides true IP)</h3>
<pre><code class="language-bash"># DNAT to nginx
set nat destination rule 10 description "DNAT to nginx"
set nat destination rule 10 destination address 10.0.17.110
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3

set nat destination rule 11 description "DNAT to nginx HTTPS"
set nat destination rule 11 destination address 10.0.17.110
set nat destination rule 11 destination port 443
set nat destination rule 11 protocol tcp
set nat destination rule 11 translation address 172.16.50.3

# DNAT to jump
set nat destination rule 20 description "DNAT to jump SSH"
set nat destination rule 20 destination address 10.0.17.110
set nat destination rule 20 destination port 22
set nat destination rule 20 protocol tcp
set nat destination rule 20 translation address 172.16.50.4
commit
save
</code></pre>
<h3>Zones</h3>
<pre><code class="language-bash">set firewall zone WAN default-action drop
set firewall zone WAN description "WAN Zone"
set firewall zone WAN interface eth0

set firewall zone DMZ default-action drop
set firewall zone DMZ description "DMZ Zone"
set firewall zone DMZ interface eth1

set firewall zone LAN default-action drop
set firewall zone LAN description "LAN Zone"
set firewall zone LAN interface eth2
commit
save
</code></pre>
<h3>Firewall Rules</h3>
<pre><code class="language-bash"># WAN to DMZ
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow Established/Related"
set firewall ipv4 name WAN-to-DMZ rule 10 state established
set firewall ipv4 name WAN-to-DMZ rule 10 state related

# DMZ to WAN
set firewall ipv4 name DMZ-to-WAN rule 10 action accept
set firewall ipv4 name DMZ-to-WAN rule 10 description "Allow Established/Related"
set firewall ipv4 name DMZ-to-WAN rule 10 state established
set firewall ipv4 name DMZ-to-WAN rule 10 state related

# DMZ to LAN (Wazuh agents)
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Established/Related"
set firewall ipv4 name DMZ-to-LAN rule 10 state established
set firewall ipv4 name DMZ-to-LAN rule 10 state related
set firewall ipv4 name DMZ-to-LAN rule 20 action accept
set firewall ipv4 name DMZ-to-LAN rule 20 description "Wazuh agents to manager"
set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 20 destination port 1514,1515
set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp

# LAN to DMZ
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow Established/Related"
set firewall ipv4 name LAN-to-DMZ rule 10 state established
set firewall ipv4 name LAN-to-DMZ rule 10 state related

commit
save
</code></pre>
<h3>Apply Zone Policies</h3>
<pre><code class="language-bash">set firewall zone DMZ from WAN firewall name WAN-to-DMZ
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
</code></pre>
<hr>
<h2>fw-mgmt — VyOS Management Firewall</h2>
<h3>Hostname</h3>
<pre><code class="language-bash">configure
set system host-name fw-mgmt
commit
save
</code></pre>
<h3>Interfaces</h3>
<pre><code class="language-bash">set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth0 description LAN
set interfaces ethernet eth1 address 172.16.200.2/28
set interfaces ethernet eth1 description MGMT
commit
save
</code></pre>
<h3>Zones</h3>
<pre><code class="language-bash">set firewall zone LAN default-action drop
set firewall zone LAN description "LAN Zone"
set firewall zone LAN interface eth0

set firewall zone MGMT default-action drop
set firewall zone MGMT description "MGMT Zone"
set firewall zone MGMT interface eth1
commit
save
</code></pre>
<h3>Firewall Rules</h3>
<pre><code class="language-bash"># MGMT to LAN
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow Established/Related"
set firewall ipv4 name MGMT-to-LAN rule 10 state established
set firewall ipv4 name MGMT-to-LAN rule 10 state related
set firewall ipv4 name MGMT-to-LAN rule 20 action accept
set firewall ipv4 name MGMT-to-LAN rule 20 description "Wazuh agents to manager"
set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.200.10
set firewall ipv4 name MGMT-to-LAN rule 20 destination port 1514,1515
set firewall ipv4 name MGMT-to-LAN rule 20 protocol tcp

# LAN to MGMT
set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow Established/Related"
set firewall ipv4 name LAN-to-MGMT rule 10 state established
set firewall ipv4 name LAN-to-MGMT rule 10 state related
set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 description "Wazuh agents to manager"
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 1514,1515
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 description "SSH to mgmt02"
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp

commit
save
</code></pre>
<h3>Apply Zone Policies</h3>
<pre><code class="language-bash">set firewall zone LAN from MGMT firewall name MGMT-to-LAN
set firewall zone MGMT from LAN firewall name LAN-to-MGMT
commit
save
</code></pre>
<hr>
<h2>mgmt02 — Domain Controller + CA + DNS</h2>
<h3>Promote to DC</h3>
<pre><code class="language-powershell">Install-WindowsFeature -Name AD-Domain-Services, DNS -IncludeManagementTools

Install-ADDSForest `
  -DomainName "derek.local" `
  -DomainNetbiosName "DEREK" `
  -InstallDns:$true `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
  -Force:$true
</code></pre>
<h3>Create power-adm Account</h3>
<pre><code class="language-powershell">New-ADUser -Name "power-adm" `
  -SamAccountName "power-adm" `
  -UserPrincipalName "power-adm@derek.local" `
  -AccountPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
  -Enabled $true

Add-ADGroupMember -Identity "Domain Admins" -Members "power-adm"
</code></pre>
<h3>DNS Records (all hosts except traveler)</h3>
<pre><code class="language-powershell">$zone = "derek.local"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "edge01"  -IPv4Address "10.0.17.110"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "nginx"   -IPv4Address "172.16.50.3"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "jump"    -IPv4Address "172.16.50.4"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "wks01"   -IPv4Address "172.16.150.50"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "fw-mgmt" -IPv4Address "172.16.150.3"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "mgmt01"  -IPv4Address "172.16.150.10"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "mgmt02"  -IPv4Address "172.16.200.11"
Add-DnsServerResourceRecordA -ZoneName $zone -Name "wazuh"   -IPv4Address "172.16.200.10"
</code></pre>
<h3>Install CA Role (ADCS)</h3>
<pre><code class="language-powershell">Install-WindowsFeature -Name ADCS-Cert-Authority -IncludeManagementTools

Install-AdcsCertificationAuthority `
  -CAType EnterpriseRootCa `
  -CaCommonName "derek-CA" `
  -KeyLength 2048 `
  -HashAlgorithmName SHA256 `
  -Force
</code></pre>
<h3>Install OpenSSH Server (for SCP transfers)</h3>
<pre><code class="language-powershell">Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
</code></pre>
<h3>Generate SSH CA Keypair (for signing SSH certs)</h3>
<pre><code class="language-powershell">ssh-keygen -t rsa -b 4096 -f C:\Users\power-adm\ssh-ca
# Hit enter twice for no passphrase
</code></pre>
<hr>
<h2>jump — Jump Host</h2>
<h3>Create Named Accounts</h3>
<pre><code class="language-bash">sudo useradd -m -s /bin/bash derek-guest
sudo passwd derek-guest

sudo useradd -m -s /bin/bash derek-admin
sudo passwd derek-admin
sudo usermod -aG sudo derek-admin
</code></pre>
<h3>Lock Default Account</h3>
<pre><code class="language-bash">sudo passwd -l champuser
sudo usermod -s /usr/sbin/nologin champuser
</code></pre>
<h3>Configure SSH for CA Cert Auth</h3>
<pre><code class="language-bash"># Copy CA public key to jump
sudo scp power-adm@172.16.200.11:C:/Users/power-adm/ssh-ca.pub /etc/ssh/trusted_user_ca_keys.pub
</code></pre>
<p>Add to <code>/etc/ssh/sshd_config</code>:</p>
<pre><code>TrustedUserCAKeys /etc/ssh/trusted_user_ca_keys.pub
PasswordAuthentication no
PubkeyAuthentication yes
PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com
CASignatureAlgorithms +ssh-rsa
UsePAM no
</code></pre>
<pre><code class="language-bash">sudo systemctl restart sshd
</code></pre>
<h3><strong>CRITICAL — Kill NTP on jump (prevents cert validity failures)</strong></h3>
<pre><code class="language-bash">sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd
sudo systemctl mask systemd-timesyncd
</code></pre>
<hr>
<h2>Passwordless SSH — traveler → derek-guest on jump</h2>
<h3>Step 1 — Generate keypair on traveler (PowerShell)</h3>
<pre><code class="language-powershell">ssh-keygen -t ed25519 -f C:\Users\champuser\.ssh\traveler_key
# Hit enter twice for no passphrase
</code></pre>
<h3>Step 2 — Get public key to mgmt02</h3>
<pre><code class="language-powershell"># From traveler
scp C:\Users\champuser\.ssh\traveler_key.pub derek-guest@10.0.17.110:/tmp/traveler_key.pub
</code></pre>
<pre><code class="language-bash"># From jump
scp /tmp/traveler_key.pub power-adm@172.16.200.11:C:/Users/power-adm/traveler_key.pub
</code></pre>
<h3>Step 3 — Sign the key on mgmt02</h3>
<blockquote>
<p><strong>⚠️ CRITICAL: Always use absolute date range — never relative dates in lab environments</strong></p>
</blockquote>
<pre><code class="language-powershell">ssh-keygen -s C:\Users\power-adm\ssh-ca -I "traveler-guest" -n derek-guest -V 20200101000000:20300101000000 C:\Users\power-adm\traveler_key.pub
</code></pre>
<h3>Step 4 — Get signed cert back to traveler</h3>
<pre><code class="language-bash"># From jump
scp power-adm@172.16.200.11:C:/Users/power-adm/traveler_key-cert.pub /tmp/traveler_key-cert.pub
</code></pre>
<pre><code class="language-powershell"># From traveler (enable password auth on jump temporarily if needed)
scp derek-guest@10.0.17.110:/tmp/traveler_key-cert.pub C:\Users\champuser\.ssh\traveler_key-cert.pub
</code></pre>
<h3>Step 5 — Fix Windows key permissions</h3>
<blockquote>
<p><strong>⚠️ CRITICAL: Windows SSH rejects keys that aren't locked to the current user</strong></p>
</blockquote>
<pre><code class="language-powershell">icacls C:\Users\champuser\.ssh\traveler_key /inheritance:r
icacls C:\Users\champuser\.ssh\traveler_key /grant:r "champuser:(F)"
icacls C:\Users\champuser\.ssh\traveler_key-cert.pub /inheritance:r
icacls C:\Users\champuser\.ssh\traveler_key-cert.pub /grant:r "champuser:(F)"
</code></pre>
<h3>Step 6 — Test</h3>
<pre><code class="language-powershell">ssh -i C:\Users\champuser\.ssh\traveler_key derek-guest@10.0.17.110
</code></pre>
<hr>
<h2>nginx — Web Server + WAF + HTTPS</h2>
<h3>Install nginx + ModSecurity</h3>
<pre><code class="language-bash">sudo apt update
sudo apt install nginx libnginx-mod-http-modsecurity -y
</code></pre>
<h3>Enable ModSecurity</h3>
<pre><code class="language-bash">sudo sed -i 's/modsecurity off/modsecurity on/' /etc/nginx/modsec/main.conf
sudo cp /usr/share/modsecurity-crs/crs-setup.conf.example /etc/nginx/modsec/crs-setup.conf
</code></pre>
<h3>Basic Site</h3>
<pre><code class="language-bash">sudo nano /var/www/html/index.html
# Add your name, SEC-350, nginx identifier
</code></pre>
<h3>HTTPS with CA-signed cert</h3>
<p><strong>On mgmt02 — create request INF:</strong></p>
<pre><code class="language-powershell">Set-Content -Path "C:\nginx_req.inf" -Value @"
[Version]
Signature="`$Windows NT`$"
[NewRequest]
Subject = "CN=nginx.derek.local, O=derek.local"
KeySpec = 1
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
RequestType = PKCS10
KeyUsage = 0xa0
[EnhancedKeyUsageExtension]
OID = 1.3.6.1.5.5.7.3.1
"@

certreq -new "C:\nginx_req.inf" "C:\nginx.csr"
certreq -submit -config "mgmt02\derek-CA" "C:\nginx.csr" "C:\nginx.crt"
certutil -ca.cert "C:\derek-CA.crt"
</code></pre>
<p><strong>On nginx — configure HTTPS:</strong></p>
<pre><code class="language-bash">sudo mkdir -p /etc/nginx/ssl
# Paste nginx.crt and nginx.key content into files via nano

sudo nano /etc/nginx/sites-available/default
</code></pre>
<pre><code class="language-nginx">server {
    listen 443 ssl;
    server_name nginx.derek.local;
    ssl_certificate     /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;
}
</code></pre>
<pre><code class="language-bash">sudo nginx -t &amp;&amp; sudo systemctl reload nginx
</code></pre>
<h3>Block Internet Access</h3>
<p>On <strong>edge01</strong>, ensure no DMZ-to-WAN rule allows nginx outbound (remove or never add one for nginx's IP).</p>
<hr>
<h2>wks01 — Domain Workstation</h2>
<h3>Join Domain</h3>
<pre><code class="language-powershell">Add-Computer -DomainName "derek.local" `
  -Credential (Get-Credential) `
  -Restart
</code></pre>
<h3>Import CA Cert (for HTTPS trust)</h3>
<pre><code class="language-powershell">Import-Certificate -FilePath "C:\derek-CA.crt" -CertStoreLocation Cert:\LocalMachine\Root
</code></pre>
<h3>Verify HTTPS</h3>
<p>Browse to <code>https://nginx.derek.local</code> — should show green lock.</p>
<hr>
<h2>Wazuh — Agent Installation</h2>
<h3>Linux Hosts (nginx, jump, mgmt01)</h3>
<pre><code class="language-bash">curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo apt install wazuh-agent -y

sudo sed -i 's/MANAGER_IP/172.16.200.10/' /var/ossec/etc/ossec.conf
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
</code></pre>
<h3>Windows Hosts (wks01, mgmt02)</h3>
<p>Download the MSI from <code>https://packages.wazuh.com/4.x/windows/wazuh-agent-4.x.x-1.msi</code> and install:</p>
<pre><code class="language-powershell">.\wazuh-agent-*.msi /q WAZUH_MANAGER="172.16.200.10"
net start WazuhSvc
</code></pre>
<hr>
<h2>MITRE Attack Technique — T1059 (Command Execution)</h2>
<p>Run on any agent host to trigger detection in Wazuh:</p>
<pre><code class="language-bash"># T1059 - Command and Scripting Interpreter
bash -c "whoami &amp;&amp; id &amp;&amp; cat /etc/passwd"
</code></pre>
<p>Check Wazuh dashboard under <strong>Threat Hunting → MITRE ATT&amp;CK</strong> for T1059 detection.</p>
<hr>
<h2>Troubleshooting — Issues &amp; Fixes</h2>
<h3>❌ Wazuh agents (nginx/jump) couldn't reach manager</h3>
<p><strong>Cause:</strong> DMZ-to-LAN firewall ruleset existed on edge01 but was never applied to the LAN zone's <code>from DMZ</code> direction.<br>
<strong>Fix:</strong></p>
<pre><code class="language-bash">set firewall zone LAN from DMZ firewall name DMZ-to-LAN
commit
save
</code></pre>
<p>Also needed: static route on edge01 for MGMT subnet:</p>
<pre><code class="language-bash">set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
commit
save
</code></pre>
<hr>
<h3>❌ SCP from jump → mgmt02 hanging/timing out</h3>
<p><strong>Cause:</strong> LAN-to-MGMT rule on fw-mgmt had no destination IP, and OpenSSH Server wasn't installed on mgmt02.<br>
<strong>Fix 1</strong> — Add destination IP to rule:</p>
<pre><code class="language-bash">set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.11
commit
save
</code></pre>
<p><strong>Fix 2</strong> — Install OpenSSH on mgmt02:</p>
<pre><code class="language-powershell">Set-Service -Name wuauserv -StartupType Manual
Start-Service wuauserv
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
</code></pre>
<hr>
<h3>❌ SSH cert auth — <code>signature algorithm not supported</code></h3>
<p><strong>Cause:</strong> Ubuntu 24.04 OpenSSH doesn't accept RSA or ED25519 certs by default.<br>
<strong>Fix</strong> — Add to <code>/etc/ssh/sshd_config</code> on jump:</p>
<pre><code>PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com
CASignatureAlgorithms +ssh-rsa
</code></pre>
<hr>
<h3>❌ SSH cert auth — <code>Certificate invalid: not yet valid</code></h3>
<p><strong>Cause:</strong> jump's clock was being reset by NTP (systemd-timesyncd) to a time before the cert's validity start.<br>
<strong>Fix 1</strong> — Kill NTP permanently on jump:</p>
<pre><code class="language-bash">sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd
sudo systemctl mask systemd-timesyncd
</code></pre>
<p><strong>Fix 2</strong> — Sign certs with absolute wide date range instead of relative:</p>
<pre><code class="language-powershell"># ✅ DO THIS
ssh-keygen -s ssh-ca -I "traveler-guest" -n derek-guest -V 20200101000000:20300101000000 traveler_key.pub

# ❌ NOT THIS — breaks when clocks drift
ssh-keygen -s ssh-ca -I "traveler-guest" -n derek-guest -V -5m:+52w traveler_key.pub
</code></pre>
<hr>
<h3>❌ SSH cert auth — <code>private key contents do not match public key</code></h3>
<p><strong>Cause:</strong> The public key SCP'd to mgmt02 for signing was from an old keypair. A new keypair was generated on traveler but the old pub key was still on mgmt02.<br>
<strong>Fix</strong> — Always re-SCP the current <code>traveler_key.pub</code> to mgmt02 before signing whenever keys are regenerated.</p>
<hr>
<h3>❌ SSH cert auth — Windows client ignoring cert</h3>
<p><strong>Cause:</strong> Windows OpenSSH ignores cert files if private key permissions allow access by SYSTEM or Administrators.<br>
<strong>Fix</strong> — Lock down key permissions:</p>
<pre><code class="language-powershell">icacls C:\Users\champuser\.ssh\traveler_key /inheritance:r
icacls C:\Users\champuser\.ssh\traveler_key /grant:r "champuser:(F)"
icacls C:\Users\champuser\.ssh\traveler_key-cert.pub /inheritance:r
icacls C:\Users\champuser\.ssh\traveler_key-cert.pub /grant:r "champuser:(F)"
</code></pre>
<hr>
<h3>❌ <code>UsePAM yes</code> overriding PasswordAuthentication no</h3>
<p><strong>Cause:</strong> PAM can bypass the PasswordAuthentication setting.<br>
<strong>Fix</strong> — Add to sshd_config:</p>
<pre><code>UsePAM no
</code></pre>
<hr>
<h3>❌ <code>sshd -T</code> returning "no hostkeys available"</h3>
<p><strong>Cause:</strong> Host keys missing or sshd not loading config correctly.<br>
<strong>Fix:</strong></p>
<pre><code class="language-bash">sudo ssh-keygen -A
sudo systemctl restart sshd
</code></pre>
<hr>
<h2>Golden Rules (Learned the Hard Way)</h2>
<blockquote>
<p><strong>Always sign SSH certs with absolute date ranges in lab environments.</strong><br>
<code>20200101000000:20300101000000</code> — never trust VM clocks.</p>
</blockquote>
<blockquote>
<p><strong>Always mask systemd-timesyncd on jump</strong> or any Linux VM where you need stable time for cert auth.</p>
</blockquote>
<blockquote>
<p><strong>Always lock Windows SSH key permissions with icacls</strong> — Windows rejects keys accessible by SYSTEM/Administrators.</p>
</blockquote>
<blockquote>
<p><strong>Always apply zone policies on VyOS</strong> — having a firewall ruleset without applying it to a zone does nothing.</p>
</blockquote>
<blockquote>
<p><strong>Check both firewalls (edge01 AND fw-mgmt)</strong> when traffic crosses multiple zones.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>
________________________________________________________________________
## Passwordless SSH — mgmt01 → derek-admin on jump

### Step 1 — Generate keypair on mgmt01
```bash
ssh-keygen -t ed25519 -f ~/.ssh/mgmt01_key
# Hit enter twice for no passphrase
```

### Step 2 — Get public key to mgmt02
```bash
scp ~/.ssh/mgmt01_key.pub power-adm@172.16.200.11:C:/Users/power-adm/mgmt01_key.pub
```

### Step 3 — Sign the key on mgmt02
```powershell
ssh-keygen -s C:\Users\power-adm\ssh-ca -I "mgmt01-admin" -n derek-admin -V 20200101000000:20300101000000 C:\Users\power-adm\mgmt01_key.pub
```

### Step 4 — Get signed cert back to mgmt01
```bash
scp power-adm@172.16.200.11:C:/Users/power-adm/mgmt01_key-cert.pub ~/.ssh/mgmt01_key-cert.pub
```

### Step 5 — Test
```bash
ssh -i /home/champuser/.ssh/mgmt01_key derek-admin@172.16.50.4
```

---

## Troubleshooting — mgmt01 → jump connectivity

### ❌ SSH hanging — zone policy name mismatch on edge01
**Cause:** DMZ zone had `from LAN` pointing to ruleset named `LAN-DMZ` but the actual ruleset was named `LAN-to-DMZ`.
**Fix:**
```bash
configure
delete firewall zone DMZ from LAN firewall name LAN-DMZ
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
```

### ❌ LAN to DMZ traffic blocked — missing allow rule
**Fix — Add SSH rule on edge01:**
```bash
configure
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 description "SSH from LAN to jump"
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
commit
save
```