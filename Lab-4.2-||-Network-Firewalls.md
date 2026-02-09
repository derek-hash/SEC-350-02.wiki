# Week 4 Technical Journal - Network Firewalls

**Derek Aquino**  
**NET-330 / SEC-335**  
**February 8, 2026**

---

## Tasks Completed

### Firewall Zone Configuration on fw01
```bash
# Create zones
configure
set firewall zone WAN
set firewall zone DMZ
set firewall zone LAN
set firewall zone WAN member interface eth0
set firewall zone DMZ member interface eth1
set firewall zone LAN member interface eth2
commit
save
```

### WAN and DMZ Firewalls
```bash
configure
set firewall ipv4 name WAN-to-DMZ default-action drop
set firewall ipv4 name DMZ-to-WAN default-action drop
set firewall ipv4 name WAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-WAN default-log

set firewall zone WAN from DMZ firewall name DMZ-to-WAN
set firewall zone DMZ from WAN firewall name WAN-to-DMZ
commit
save
exit
```

### Monitoring Firewall Logs
```bash
# Watch firewall drops
tail -f /var/log/messages.1 | grep WAN

# From rw01 - test connection
ping -c 1 172.16.50.3
```

### Allow HTTP Inbound to web01
```bash
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
commit
save
```

### Allow Established Connections Back (DMZ-to-WAN)
```bash
configure
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related
commit
save
exit
```

### Test from rw01
```bash
wget http://172.16.50.3
```

### Prepare web01
```bash
sudo rm -f /etc/httpd/conf.d/welcome.conf
sudo systemctl restart httpd
echo "<h1>Web01-derek</h1>" | sudo tee /var/www/html/index.html
```

### DMZ and LAN Firewalls
```bash
configure
set firewall ipv4 name LAN-to-DMZ default-action drop
set firewall ipv4 name LAN-to-DMZ default-log
set firewall ipv4 name DMZ-to-LAN default-action drop
set firewall ipv4 name DMZ-to-LAN default-log

set firewall zone DMZ from LAN firewall name LAN-to-DMZ
set firewall zone LAN from DMZ firewall name DMZ-to-LAN
commit
save
exit
```

### Check Wazuh Traffic Logs
```bash
# On fw01
tail -f /var/log/messages | grep -E "1514|1515"

# On web01
sudo systemctl restart wazuh-agent
```

### Allow Wazuh Agent Communications (DMZ-to-LAN)
```bash
configure
set firewall ipv4 name DMZ-to-LAN rule 10 action accept
set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp
set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515
set firewall ipv4 name DMZ-to-LAN rule 10 description "Wazuh agent communications with Wazuh server"
commit
save
exit
```

### Allow Established Back (LAN-to-DMZ)
```bash
configure
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 state related
commit
save
exit
```

### Check for dropped LAN-to-DMZ traffic
```bash
cat /var/log/messages | grep "SPT=151" | head -n 1
```

### Allow Established Back Through (DMZ-to-LAN)
```bash
configure
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
set firewall ipv4 name DMZ-to-LAN rule 1 state related
commit
save
exit
```

### LAN to WAN Firewall
```bash
configure
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action accept

set firewall zone WAN from LAN firewall name LAN-to-WAN
commit
save
exit
```

### WAN to LAN Firewall
```bash
configure
set firewall ipv4 name WAN-to-LAN default-action drop
set firewall ipv4 name WAN-to-LAN default-log
set firewall ipv4 name WAN-to-LAN rule 1 action accept
set firewall ipv4 name WAN-to-LAN rule 1 state established
set firewall ipv4 name WAN-to-LAN rule 1 state related

set firewall zone LAN from WAN firewall name WAN-to-LAN
commit
save
exit
```

### Test from wks01
```bash
# Should work
curl http://champlain.edu
```

### LAN to DMZ Rules
```bash
configure
set firewall ipv4 name LAN-to-DMZ rule 10 action accept
set firewall ipv4 name LAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name LAN-to-DMZ rule 10 destination port 80
set firewall ipv4 name LAN-to-DMZ rule 10 description "Allow HTTP from LAN to web01"

set firewall ipv4 name LAN-to-DMZ rule 20 action accept
set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp
set firewall ipv4 name LAN-to-DMZ rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22
set firewall ipv4 name LAN-to-DMZ rule 20 description "Allow SSH from mgmt01 to DMZ"

commit
save
exit
```

### Test Wazuh Detection from mgmt01
```bash
ssh testwazuhafterfirewall@172.16.50.3
# Enter wrong password multiple times
# Check Wazuh dashboard for security event
```

---

## fw-mgmt Configuration

### Create Zones on fw-mgmt
```bash
configure
set firewall zone LAN
set firewall zone MGMT

set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1

commit
save
```

### LAN-to-MGMT Firewall
```bash
configure
set firewall ipv4 name LAN-to-MGMT default-action drop
set firewall ipv4 name LAN-to-MGMT default-log

set firewall ipv4 name LAN-to-MGMT rule 10 action accept
set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514-1515
set firewall ipv4 name LAN-to-MGMT rule 10 description "Wazuh agent traffic"

set firewall ipv4 name LAN-to-MGMT rule 20 action accept
set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 20 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443
set firewall ipv4 name LAN-to-MGMT rule 20 description "HTTPS from mgmt01 to Wazuh"

set firewall ipv4 name LAN-to-MGMT rule 30 action accept
set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp
set firewall ipv4 name LAN-to-MGMT rule 30 source address 172.16.150.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination address 172.16.200.10
set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22
set firewall ipv4 name LAN-to-MGMT rule 30 description "SSH from mgmt01 to Wazuh"

set firewall zone MGMT from LAN firewall name LAN-to-MGMT
commit
save
```

### MGMT-to-LAN Firewall
```bash
configure
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow MGMT to initiate connections to LAN and DMZ"

set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
set firewall ipv4 name LAN-to-MGMT rule 1 state related

set firewall zone LAN from MGMT firewall name MGMT-to-LAN
commit
save
exit
```

### Verify Configuration
```bash
show firewall zone
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN
```

### Test from mgmt02
```bash
# Test HTTP to web01
Invoke-WebRequest http://172.16.50.3

# Test ping to mgmt01
ping 172.16.150.10

# Test ping to champlain.edu (should succeed if no MGMT-to-WAN firewall)
ping champlain.edu

# Test curl
curl http://172.16.50.3
```

### Test Wazuh Detection from mgmt01 (fw-mgmt test)
```bash
ssh fw-mgmt-test@172.16.50.3
# Enter wrong password multiple times
# Check Wazuh dashboard for security event with username "fw-mgmt-test"
```

### Export Configurations
```bash
# On fw01
show configuration commands

# On fw-mgmt
show configuration commands
```

---

## Key Learnings

- Zone-based firewalls segment network traffic
- Default-drop policy with explicit allow rules
- Stateful firewalling requires established/related rules for return traffic
- Logs in /var/log/messages show dropped packets
- Both inbound and outbound rules needed for bidirectional traffic

---

## Appendix: Exported Configurations

### fw01 Configuration
```
[Paste: show configuration commands from fw01]
```

### fw-mgmt Configuration
```
[Paste: show configuration commands from fw-mgmt]
```