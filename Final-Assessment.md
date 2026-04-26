<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SEC-350 Final Assessment — Full Infrastructure Documentation</h1>
<blockquote>
<p><strong>Domain:</strong> <code>derek.local</code> | <strong>Proxmox Node:</strong> pve3 | <strong>Student:</strong> Derek Aquino | <strong>Spring 2026</strong></p>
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
<h3>Named Local Power User</h3>
<pre><code class="language-bash">set system login user derek-admin level admin
set system login user derek-admin authentication plaintext-password YourPassword123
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
<pre><code class="language-bash">set nat destination rule 10 description "DNAT to nginx HTTP"
set nat destination rule 10 destination address 10.0.17.110
set nat destination rule 10 destination port 80
set nat destination rule 10 protocol tcp
set nat destination rule 10 translation address 172.16.50.3

set nat destination rule 11 description "DNAT to nginx HTTPS"
set nat destination rule 11 destination address 10.0.17.110
set nat destination rule 11 destination port 443
set nat destination rule 11 protocol tcp
set nat destination rule 11 translation address 172.16.50.3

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
<h3>Firewall Rulesets</h3>
<pre><code class="language-bash"># WAN to DMZ
set firewall ipv4 name WAN-to-DMZ description "WAN to DMZ"
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow Established/Related"
set firewall ipv4 name WAN-to-DMZ rule 10 state established
set firewall ipv4 name WAN-to-DMZ rule 10 state related

# DMZ to WAN
set firewall ipv4 name DMZ-to-WAN description "DMZ to WAN"
set firewall ipv4 name DMZ-to-WAN rule 10 action accept
set firewall ipv4 name DMZ-to-WAN rule 10 description "Allow Established/Related"
set firewall ipv4 name DMZ-to-WAN rule 10 state established
set firewall ipv4 name DMZ-to-WAN rule 10 state related

# DMZ to LAN
set firewall ipv4 name DMZ-to-LAN description "DMZ to LAN"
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
set firewall ipv4 name LAN-to-DMZ description "LAN to DMZ"
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow Established/Related"
set firewall ipv4 name LAN-to-DMZ rule 10 state established
set firewall ipv4 name LAN-to-DMZ rule 10 state related
set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 description "SSH from LAN to jump"
set firewall ipv4 name LAN-to-DMZ rule 20 destination address 172.16.50.4
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 30 action accept
set firewall ipv4 name LAN-to-DMZ rule 30 description "HTTP/HTTPS from LAN to nginx"
set firewall ipv4 name LAN-to-DMZ rule 30 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 30 destination port 80,443
set firewall ipv4 name LAN-to-DMZ rule 30 protocol tcp

# LAN to WAN
set firewall ipv4 name LAN-to-WAN description "LAN to WAN"
set firewall ipv4 name LAN-to-WAN rule 10 action accept
set firewall ipv4 name LAN-to-WAN rule 10 description "Allow Established/Related"
set firewall ipv4 name LAN-to-WAN rule 10 state established
set firewall ipv4 name LAN-to-WAN rule 10 state related

commit
save
</code></pre>
<h3>Apply Zone Policies</h3>
<pre><code class="language-bash">set firewall zone DMZ from WAN firewall name WAN-to-DMZ
set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall zone WAN from LAN firewall name LAN-to-WAN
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
<h3>Named Local Power User</h3>
<pre><code class="language-bash">set system login user derek-admin level admin
set system login user derek-admin authentication plaintext-password YourPassword123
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
<h3>Firewall Rulesets</h3>
<pre><code class="language-bash"># MGMT to LAN
set firewall ipv4 name MGMT-to-LAN description "MGMT to LAN"
set firewall ipv4 name MGMT-to-LAN rule 10 action accept
set firewall ipv4 name MGMT-to-LAN rule 10 description "Allow Established/Related"
set firewall ipv4 name MGMT-to-LAN rule 10 state established
set firewall ipv4 name MGMT-to-LAN rule 10 state related

# LAN to MGMT
set firewall ipv4 name LAN-to-MGMT description "LAN to MGMT"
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
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 description "DNS from LAN to mgmt02"
set firewall ipv4 name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 40 destination port 53
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp_udp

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
<h3>Install OpenSSH Server</h3>
<pre><code class="language-powershell">Set-Service -Name wuauserv -StartupType Manual
Start-Service wuauserv
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
</code></pre>
<h3>Generate SSH CA Keypair</h3>
<pre><code class="language-powershell">ssh-keygen -t rsa -b 4096 -f C:\Users\power-adm\ssh-ca
# Hit enter twice — no passphrase
</code></pre>
<h3>Find CA Config String (needed for cert signing)</h3>
<pre><code class="language-powershell">certutil -dump | findstr "Config"
# Returns: mgmt02-derek.derek.local\derek-CA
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
<h3><strong>CRITICAL — Kill NTP (prevents SSH cert validity failures)</strong></h3>
<pre><code class="language-bash">sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd
sudo systemctl mask systemd-timesyncd
</code></pre>
<h3>Configure SSH for CA Cert Auth</h3>
<pre><code class="language-bash"># Copy CA public key from mgmt02
sudo scp power-adm@172.16.200.11:C:/Users/power-adm/ssh-ca.pub /etc/ssh/trusted_user_ca_keys.pub
</code></pre>
<p>Add to <code>/etc/ssh/sshd_config</code>:</p>
<pre><code class="language-bash">sudo tee -a /etc/ssh/sshd_config &lt;&lt; EOF
TrustedUserCAKeys /etc/ssh/trusted_user_ca_keys.pub
PasswordAuthentication no
PubkeyAuthentication yes
PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com
CASignatureAlgorithms +ssh-rsa
UsePAM no
EOF

sudo ssh-keygen -A
sudo systemctl restart sshd
</code></pre>
<hr>
<h2>Passwordless SSH — traveler → derek-guest on jump</h2>
<h3>Step 1 — Generate keypair on traveler (PowerShell)</h3>
<pre><code class="language-powershell">ssh-keygen -t ed25519 -f C:\Users\champuser\.ssh\traveler_key
# Hit enter twice — no passphrase
</code></pre>
<h3>Step 2 — SCP public key to jump then mgmt02</h3>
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
<pre><code class="language-powershell"># Enable password auth on jump temporarily, then from traveler:
scp derek-guest@10.0.17.110:/tmp/traveler_key-cert.pub C:\Users\champuser\.ssh\traveler_key-cert.pub
</code></pre>
<h3>Step 5 — Fix Windows key permissions</h3>
<blockquote>
<p><strong>⚠️ CRITICAL: Windows SSH rejects keys accessible by SYSTEM or Administrators</strong></p>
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
<h2>Passwordless SSH — mgmt01 → derek-admin on jump</h2>
<h3>Step 1 — Generate keypair on mgmt01</h3>
<pre><code class="language-bash">ssh-keygen -t ed25519 -f ~/.ssh/mgmt01_key
# Hit enter twice — no passphrase
</code></pre>
<h3>Step 2 — SCP public key to mgmt02</h3>
<pre><code class="language-bash">scp ~/.ssh/mgmt01_key.pub power-adm@172.16.200.11:C:/Users/power-adm/mgmt01_key.pub
</code></pre>
<h3>Step 3 — Sign the key on mgmt02</h3>
<pre><code class="language-powershell">ssh-keygen -s C:\Users\power-adm\ssh-ca -I "mgmt01-admin" -n derek-admin -V 20200101000000:20300101000000 C:\Users\power-adm\mgmt01_key.pub
</code></pre>
<h3>Step 4 — Get signed cert back to mgmt01</h3>
<pre><code class="language-bash">scp power-adm@172.16.200.11:C:/Users/power-adm/mgmt01_key-cert.pub ~/.ssh/mgmt01_key-cert.pub
</code></pre>
<h3>Step 5 — Test</h3>
<pre><code class="language-bash">ssh -i /home/champuser/.ssh/mgmt01_key derek-admin@172.16.50.4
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
</code></pre>
<h3>Generate CA-Signed Cert for nginx</h3>
<p><strong>On mgmt02 — create INF, generate CSR, sign cert:</strong></p>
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
certreq -submit -config "mgmt02-derek.derek.local\derek-CA" -attrib "CertificateTemplate:WebServer" "C:\nginx.csr" "C:\nginx.crt"
certreq -accept "C:\nginx.crt"
</code></pre>
<p><strong>Export as PFX and export CA cert:</strong></p>
<pre><code class="language-powershell">$cert = Get-ChildItem Cert:\LocalMachine\My | Where-Object {$_.Subject -like "*nginx*"}
Export-PfxCertificate -Cert $cert -FilePath "C:\nginx.pfx" -Password (ConvertTo-SecureString "temp1234" -AsPlainText -Force)

Get-ChildItem Cert:\LocalMachine\Root | Where-Object {$_.Subject -like "*derek-CA*"} | Select-Object -First 1 | Export-Certificate -FilePath "C:\derek-CA.crt" -Type CERT
</code></pre>
<p><strong>Transfer files — mgmt02 → jump → nginx:</strong></p>
<pre><code class="language-bash"># On jump
scp power-adm@172.16.200.11:C:/nginx.pfx /tmp/nginx.pfx
scp power-adm@172.16.200.11:C:/derek-CA.crt /tmp/derek-CA.crt
scp /tmp/nginx.pfx champuser@172.16.50.3:/tmp/nginx.pfx
scp /tmp/derek-CA.crt champuser@172.16.50.3:/tmp/derek-CA.crt
</code></pre>
<p><strong>On nginx — extract key and cert from PFX:</strong></p>
<pre><code class="language-bash">sudo mkdir -p /etc/nginx/ssl
sudo openssl pkcs12 -in /tmp/nginx.pfx -nocerts -nodes -out /etc/nginx/ssl/nginx.key -passin pass:temp1234
sudo openssl pkcs12 -in /tmp/nginx.pfx -clcerts -nokeys -out /etc/nginx/ssl/nginx.crt -passin pass:temp1234
sudo cp /tmp/derek-CA.crt /etc/nginx/ssl/ca.crt
</code></pre>
<p><strong>Update nginx config:</strong></p>
<pre><code class="language-nginx">server {
    listen 443 ssl;
    server_name nginx.derek.local;

    ssl_certificate     /etc/nginx/ssl/nginx.crt;
    ssl_certificate_key /etc/nginx/ssl/nginx.key;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsecurity.conf;

    location / {
        root /var/www/html;
        index index.html;
    }
}
</code></pre>
<pre><code class="language-bash">sudo nginx -t &amp;&amp; sudo systemctl reload nginx
</code></pre>
<p><strong>Serve CA cert for wks01 to download:</strong></p>
<pre><code class="language-bash">sudo cp /tmp/derek-CA.crt /var/www/html/derek-CA.crt
sudo chmod 644 /var/www/html/derek-CA.crt
</code></pre>
<hr>
<h2>wks01 — Domain Workstation</h2>
<h3>Join Domain</h3>
<pre><code class="language-powershell">Add-Computer -DomainName "derek.local" -Credential (Get-Credential) -Restart
</code></pre>
<h3>Import CA Cert (download from nginx first)</h3>
<p>Browse to <code>http://172.16.50.3/derek-CA.crt</code> on wks01, download it, then:</p>
<pre><code class="language-powershell">Import-Certificate -FilePath "C:\Users\champuser\Downloads\derek-CA.crt" -CertStoreLocation Cert:\LocalMachine\Root
</code></pre>
<h3>Verify HTTPS</h3>
<p>Browse to <code>https://nginx.derek.local</code> — should load with CA-signed cert.</p>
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
<pre><code class="language-powershell">.\wazuh-agent-*.msi /q WAZUH_MANAGER="172.16.200.10"
net start WazuhSvc
</code></pre>
<hr>
<h2>MITRE ATT&amp;CK — T1078 Valid Accounts</h2>
<p>T1078 (Valid Accounts) was detected in Wazuh with 1970+ hits naturally from normal domain authentication activity. Visible in Wazuh dashboard under <strong>Threat Hunting → MITRE ATT&amp;CK</strong>.</p>
<hr>
<h2>Troubleshooting — Issues &amp; Exact Fixes</h2>
<h3>❌ Wazuh agents (nginx/jump) couldn't reach manager</h3>
<p><strong>Cause:</strong> DMZ-to-LAN firewall ruleset on edge01 existed but was never applied to the LAN zone's <code>from DMZ</code> direction.
<strong>Fix:</strong></p>
<pre><code class="language-bash">configure
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
commit
save
</code></pre>
<p>Also needed — static route on edge01 for MGMT subnet:</p>
<pre><code class="language-bash">set protocols static route 172.16.200.0/28 next-hop 172.16.150.3
commit
save
</code></pre>
<hr>
<h3>❌ SCP from jump → mgmt02 hanging</h3>
<p><strong>Cause 1:</strong> LAN-to-MGMT rule on fw-mgmt had no destination IP.
<strong>Fix:</strong></p>
<pre><code class="language-bash">set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.11
commit
save
</code></pre>
<p><strong>Cause 2:</strong> OpenSSH Server not installed on mgmt02.
<strong>Fix:</strong></p>
<pre><code class="language-powershell">Set-Service -Name wuauserv -StartupType Manual
Start-Service wuauserv
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
</code></pre>
<hr>
<h3>❌ SSH cert auth — <code>signature algorithm not supported</code></h3>
<p><strong>Cause:</strong> Ubuntu 24.04 OpenSSH doesn't accept RSA or ED25519 certs by default.
<strong>Fix:</strong></p>
<pre><code class="language-bash">echo "PubkeyAcceptedAlgorithms +ssh-rsa-cert-v01@openssh.com,ssh-ed25519-cert-v01@openssh.com" | sudo tee -a /etc/ssh/sshd_config
echo "CASignatureAlgorithms +ssh-rsa" | sudo tee -a /etc/ssh/sshd_config
sudo systemctl restart sshd
</code></pre>
<hr>
<h3>❌ SSH cert auth — <code>Certificate invalid: not yet valid</code></h3>
<p><strong>Cause:</strong> jump's clock was being reset by NTP (systemd-timesyncd) to a time before cert validity start.
<strong>Fix 1 — Kill NTP permanently:</strong></p>
<pre><code class="language-bash">sudo systemctl stop systemd-timesyncd
sudo systemctl disable systemd-timesyncd
sudo systemctl mask systemd-timesyncd
</code></pre>
<p><strong>Fix 2 — Sign certs with absolute wide date range:</strong></p>
<pre><code class="language-powershell"># ✅ DO THIS
ssh-keygen -s ssh-ca -I "traveler-guest" -n derek-guest -V 20200101000000:20300101000000 traveler_key.pub

# ❌ NOT THIS — breaks when clocks drift
ssh-keygen -s ssh-ca -I "traveler-guest" -n derek-guest -V -5m:+52w traveler_key.pub
</code></pre>
<hr>
<h3>❌ SSH cert auth — <code>private key contents do not match public key</code></h3>
<p><strong>Cause:</strong> Public key on mgmt02 was from an old keypair. New keypair generated on traveler but old pub key still on mgmt02.
<strong>Fix:</strong> Always re-SCP the current <code>traveler_key.pub</code> to mgmt02 before signing whenever keys are regenerated.</p>
<hr>
<h3>❌ SSH cert auth — Windows client ignoring cert</h3>
<p><strong>Cause:</strong> Windows OpenSSH rejects keys if SYSTEM or Administrators have access.
<strong>Fix:</strong></p>
<pre><code class="language-powershell">icacls C:\Users\champuser\.ssh\traveler_key /inheritance:r
icacls C:\Users\champuser\.ssh\traveler_key /grant:r "champuser:(F)"
icacls C:\Users\champuser\.ssh\traveler_key-cert.pub /inheritance:r
icacls C:\Users\champuser\.ssh\traveler_key-cert.pub /grant:r "champuser:(F)"
</code></pre>
<hr>
<h3>❌ <code>UsePAM yes</code> overriding PasswordAuthentication no</h3>
<p><strong>Cause:</strong> PAM bypasses the PasswordAuthentication setting.
<strong>Fix:</strong></p>
<pre><code class="language-bash">sudo sed -i 's/UsePAM yes/UsePAM no/' /etc/ssh/sshd_config
sudo systemctl restart sshd
</code></pre>
<hr>
<h3>❌ <code>sshd -T</code> returning "no hostkeys available"</h3>
<p><strong>Cause:</strong> Host keys missing after sshd_config changes.
<strong>Fix:</strong></p>
<pre><code class="language-bash">sudo ssh-keygen -A
sudo systemctl restart sshd
</code></pre>
<hr>
<h3>❌ mgmt01 → jump SSH hanging</h3>
<p><strong>Cause:</strong> Zone policy for DMZ had <code>from LAN</code> pointing to ruleset named <code>LAN-DMZ</code> instead of <code>LAN-to-DMZ</code> (name mismatch).
<strong>Fix:</strong></p>
<pre><code class="language-bash">configure
delete firewall zone DMZ from LAN firewall name LAN-DMZ
set firewall zone DMZ from LAN firewall name LAN-to-DMZ
commit
save
</code></pre>
<hr>
<h3>❌ wks01 can't reach nginx / DNS timing out</h3>
<p><strong>Cause 1:</strong> No HTTP/HTTPS rule in LAN-to-DMZ on edge01.
<strong>Fix:</strong></p>
<pre><code class="language-bash">configure
set firewall ipv4 name LAN-to-DMZ rule 30 action accept
set firewall ipv4 name LAN-to-DMZ rule 30 description "HTTP/HTTPS from LAN to nginx"
set firewall ipv4 name LAN-to-DMZ rule 30 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 30 destination port 80,443
set firewall ipv4 name LAN-to-DMZ rule 30 protocol tcp
commit
save
</code></pre>
<p><strong>Cause 2:</strong> No DNS rule in LAN-to-MGMT on fw-mgmt.
<strong>Fix:</strong></p>
<pre><code class="language-bash">configure
set firewall ipv4 name LAN-to-MGMT rule 40 action accept
set firewall ipv4 name LAN-to-MGMT rule 40 description "DNS from LAN to mgmt02"
set firewall ipv4 name LAN-to-MGMT rule 40 destination address 172.16.200.11
set firewall ipv4 name LAN-to-MGMT rule 40 destination port 53
set firewall ipv4 name LAN-to-MGMT rule 40 protocol tcp_udp
commit
save
</code></pre>
<hr>
<h3>❌ certreq submit failing — RPC server unavailable</h3>
<p><strong>Cause:</strong> Wrong CA config string used.
<strong>Fix — find correct config string:</strong></p>
<pre><code class="language-powershell">certutil -dump | findstr "Config"
# Returns: mgmt02-derek.derek.local\derek-CA
</code></pre>
<p>Then use it:</p>
<pre><code class="language-powershell">certreq -submit -config "mgmt02-derek.derek.local\derek-CA" -attrib "CertificateTemplate:WebServer" "C:\nginx.csr" "C:\nginx.crt"
</code></pre>
<hr>
<h2>Golden Rules — Learned the Hard Way</h2>
<blockquote>
<p><strong>⚠️ Always sign SSH certs with absolute date ranges in lab environments.</strong>
<code>20200101000000:20300101000000</code> — never trust VM clocks.</p>
</blockquote>
<blockquote>
<p><strong>⚠️ Always mask systemd-timesyncd on jump</strong> — NTP will reset the clock and break cert auth every time.</p>
</blockquote>
<blockquote>
<p><strong>⚠️ Always lock Windows SSH key permissions with icacls</strong> — Windows rejects keys accessible by SYSTEM/Administrators.</p>
</blockquote>
<blockquote>
<p><strong>⚠️ Always apply zone policies on VyOS</strong> — a firewall ruleset without a zone policy applied does absolutely nothing.</p>
</blockquote>
<blockquote>
<p><strong>⚠️ Check both firewalls (edge01 AND fw-mgmt)</strong> when traffic crosses multiple zones.</p>
</blockquote>
<blockquote>
<p><strong>⚠️ Zone policy ruleset names must match exactly</strong> — <code>LAN-DMZ</code> and <code>LAN-to-DMZ</code> are different names and will silently fail.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html>