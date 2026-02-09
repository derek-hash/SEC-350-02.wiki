# Week 4 Technical Journal - Network Firewalls

**Derek Aquino**  
**NET-330 / SEC-335**  
**February 8, 2026**

---

## Task 1: Configuring fw01

### Step 1: Create and Link Firewall Zones
```bash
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

### Step 2: Create WAN and DMZ Default Drop Firewalls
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

### Step 3: Test Connection and Monitor Logs
```bash
# On fw01 - monitor firewall logs
tail -f /var/log/messages.1 | grep WAN

# On rw01 - attempt ping (should fail)
ping -c 1 172.16.50.3
```

**Result:** Logs showed `[ipv4-NAM-WAN-to-DMZ-default-D]` with source 10.0.17.10 and destination 172.16.50.3, protocol ICMP.

### Step 4: Allow HTTP Inbound to web01
```bash
configure
set firewall ipv4 name WAN-to-DMZ rule 10 action accept
set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp
set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80
commit
save
```

### Step 5: Test Connection (Still Fails - Need Return Traffic Rule)
```bash
# On rw01
wget http://172.16.50.3
```

**Result:** Connection failed because DMZ-to-WAN was blocking return traffic.

### Step 6: Allow Established Connections Back (DMZ-to-WAN)
```bash
configure
set firewall ipv4 name DMZ-to-WAN rule 1 action accept
set firewall ipv4 name DMZ-to-WAN rule 1 state established
set firewall ipv4 name DMZ-to-WAN rule 1 state related
commit
save
exit
```

### Step 7: Prepare web01 with Custom Index Page
```bash
# On web01
sudo rm -f /etc/httpd/conf.d/welcome.conf
sudo systemctl restart httpd
echo "<h1>Web01-derek</h1>" | sudo tee /var/www/html/index.html
```

### Step 8: Test Connection (Now Works)
```bash
# On rw01
wget http://172.16.50.3
curl http://172.16.50.3
```

**Result:** Success! Shows "Web01-derek"

### Step 9: Create DMZ and LAN Firewalls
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

### Step 10: Check for Wazuh Traffic Being Blocked
```bash
# On fw01
cat /var/log/messages | grep 1514 | head -1
cat /var/log/messages | grep 1515 | head -1

# On web01 (trigger Wazuh traffic)
sudo systemctl restart wazuh-agent
```

**Result:** Logs showed `[ipv4-NAM-DMZ-to-LAN-default-D]` blocking ports 1514 and 1515 from 172.16.50.3 to 172.16.200.10.

### Step 11: Allow Wazuh Agent Communications (DMZ-to-LAN)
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

### Step 12: Allow Established Connections Back (LAN-to-DMZ)
```bash
configure
set firewall ipv4 name LAN-to-DMZ rule 1 action accept
set firewall ipv4 name LAN-to-DMZ rule 1 state established
set firewall ipv4 name LAN-to-DMZ rule 1 state related
commit
save
exit
```

### Step 13: Check Logs for LAN-to-DMZ Drops
```bash
cat /var/log/messages | grep "SPT=1514" | head -n 1
```

**Result:** Found `[ipv4-NAM-LAN-to-DMZ-default-D]` blocking return traffic.

### Step 14: Fix Missing DMZ-to-LAN Rule 1
```bash
configure
set firewall ipv4 name DMZ-to-LAN rule 1 action accept
set firewall ipv4 name DMZ-to-LAN rule 1 state established
set firewall ipv4 name DMZ-to-LAN rule 1 state related
commit
save
exit
```

**Note:** This was the issue preventing wks01 from accessing web01 initially.

### Step 15: Configure LAN-to-WAN Firewall
```bash
configure
set firewall ipv4 name LAN-to-WAN default-action drop
set firewall ipv4 name LAN-to-WAN default-log
set firewall ipv4 name LAN-to-WAN rule 1 action accept

set firewall zone WAN from LAN firewall name LAN-to-WAN
commit
save
```

### Step 16: Configure WAN-to-LAN Firewall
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

### Step 17: Test Internet Access from wks01
```bash
# On wks01
curl -I champlain.edu
```

**Result:** Successfully accessed champlain.edu (HTTP 301 redirect to https).

### Step 18: Configure LAN-to-DMZ Specific Rules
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

### Step 19: Test wks01 to web01
```bash
# On wks01 browser
http://172.16.50.3
```

**Result:** Successfully displayed "Web01-derek" page.

### Step 20: Test Wazuh Detection After Firewall
```bash
# On mgmt01
ssh testwazuhafterfirewall@172.16.50.3
# Enter wrong passwords 3 times until connection closes
```

**Result:** Wazuh detected the failed authentication attempt:
- Agent: web01-derek (172.16.50.3)
- Source IP: 172.16.150.10
- Username: testwazuhafterfirewall
- Rule: "sshd: Attempt to login using a non-existent user"

---

## Task 2: Configuring fw-mgmt

### Step 1: Verify fw-mgmt Interfaces
```bash
# On fw-mgmt
show interfaces
```

**Result:**
- eth0: 172.16.150.3/24 (LAN)
- eth1: 172.16.200.2/28 (MGMT)

### Step 2: Create LAN and MGMT Zones
```bash
configure
set firewall zone LAN
set firewall zone MGMT
set firewall zone LAN member interface eth0
set firewall zone MGMT member interface eth1
commit
save
```

### Step 3: Create LAN-to-MGMT Firewall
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

### Step 4: Create MGMT-to-LAN Firewall
```bash
configure
set firewall ipv4 name MGMT-to-LAN default-action drop
set firewall ipv4 name MGMT-to-LAN default-log
set firewall ipv4 name MGMT-to-LAN rule 1 action accept
set firewall ipv4 name MGMT-to-LAN rule 1 description "Allow MGMT to initiate connections to LAN and DMZ"

set firewall zone LAN from MGMT firewall name MGMT-to-LAN
commit
save
```

### Step 5: Add Established/Related to LAN-to-MGMT
```bash
configure
set firewall ipv4 name LAN-to-MGMT rule 1 action accept
set firewall ipv4 name LAN-to-MGMT rule 1 state established
set firewall ipv4 name LAN-to-MGMT rule 1 state related
commit
save
exit
```

### Step 6: Verify Configuration
```bash
show firewall zone
show firewall ipv4 name LAN-to-MGMT
show firewall ipv4 name MGMT-to-LAN
```

### Step 7: Test from mgmt02
```bash
# Test HTTP to web01
Invoke-WebRequest http://172.16.50.3

# Test ping to mgmt01
ping -c 1 172.16.150.10

# Test ping to Internet
ping champlain.edu

# Test curl
curl http://172.16.50.3
```

**Results:**
- HTTP to web01: Success (StatusCode 200, Content: Web01-derek)
- Ping to mgmt01: Success (0% packet loss)
- Ping to champlain.edu: Success (0% packet loss)

### Step 8: Test Wazuh Detection from mgmt01 (fw-mgmt test)
```bash
# On mgmt01
ssh fw-mgmt-test@172.16.50.3
# Enter wrong passwords 3 times
```

**Result:** Wazuh detected the attempt:
- Agent: web01-derek
- Source IP: 172.16.150.10
- Username: fw-mgmt-test
- Rule: "sshd: Attempt to login using a non-existent user"

### Step 9: Export Configurations
```bash
# On fw01
show configuration commands > /tmp/fw01-config.txt

# On fw-mgmt
show configuration commands > /tmp/fw-mgmt-config.txt
```

---

## Key Learnings

1. **Zone-based firewalls segment network effectively** - Organizing into WAN/DMZ/LAN/MGMT made traffic control clear
2. **Default-drop is critical** - Starting with deny-all and explicitly allowing traffic prevents accidental exposure
3. **Stateful rules are essential** - Without established/related rules, return traffic gets blocked
4. **Logs are the best debugging tool** - `/var/log/messages` immediately showed what was being dropped
5. **Bidirectional rules required** - Every allowed service needs both inbound and outbound rules

---

## Challenges

1. **Understanding return traffic** - Initially didn't realize established/related rules were needed for responses
2. **Missing rule 1 on DMZ-to-LAN** - Caused wks01 → web01 to fail until rule 1 was added
3. **Proxmox noVNC issues** - Console wouldn't connect, had to use SSH instead
4. **Log file locations** - Took time to find logs in `/var/log/messages`

---

## Appendix: Exported Configurations

### fw01 Configuration
```
[Run on fw01: show configuration commands]
[Paste output here]
```

### fw-mgmt Configuration  
```
[Run on fw-mgmt: show configuration commands]
[Paste output here]
```