## Overview
Rsyslog is a system logging protocol that allows centralized log collection. In this lab, we configured:
- **log01** as the rsyslog server (receives logs)
- **web01** as the rsyslog client (sends logs)

---

## Configuring Rsyslog Server (log01)

### 1. Install rsyslog
```bash
sudo dnf install rsyslog -y
```

### 2. Configure Firewall
Open UDP and TCP port 514 for syslog traffic:
```bash
sudo firewall-cmd --permanent --add-port=514/tcp
sudo firewall-cmd --permanent --add-port=514/udp
sudo firewall-cmd --reload
```

### 3. Edit rsyslog Configuration
```bash
sudo vi /etc/rsyslog.conf
```

Uncomment these lines to enable UDP and TCP reception:
```
# Provides UDP syslog reception
module(load="imudp")
input(type="imudp" port="514")

# Provides TCP syslog reception
module(load="imtcp")
input(type="imtcp" port="514")
```

### 4. Restart rsyslog Service
```bash
sudo systemctl restart rsyslog
sudo systemctl enable rsyslog
```

### 5. Verify rsyslog is Listening
```bash
sudo ss -tulpn | grep 514
```

Should show rsyslog listening on both TCP and UDP port 514.

---

## Configuring Rsyslog Client (web01)

### 1. Install rsyslog
```bash
sudo dnf install rsyslog -y
```

### 2. Create Custom Configuration File
```bash
sudo vi /etc/rsyslog.d/sec350.conf
```

Add this line to forward logs to the server:
```
*.notice @172.16.50.5
```

**Explanation:**
- `*` = all facilities
- `.notice` = notice priority level and above
- `@` = UDP protocol (use `@@` for TCP)
- `172.16.50.5` = IP address of log server (log01)

### 3. Restart rsyslog Service
```bash
sudo systemctl restart rsyslog
sudo systemctl enable rsyslog
```

---

## Testing Rsyslog

### On log01 (server):
Monitor incoming logs in real-time:
```bash
sudo tail -f /var/log/messages
```

### On web01 (client):
Send a test message:
```bash
logger "TEST MESSAGE FROM WEB01-DEREK"
```

### Expected Result:
The test message should appear in log01's `/var/log/messages` file with:
- Timestamp
- Source hostname (web01-derek)
- The test message content

---

## Important Notes
- **UDP (@)** is faster but unreliable (packets can be lost)
- **TCP (@@)** is slower but guarantees delivery
- Common syslog priorities: emerg, alert, crit, err, warning, notice, info, debug
- Logs are stored in `/var/log/messages` by default on Rocky Linux
- Always open firewall ports before testing

## Troubleshooting
- If logs aren't appearing, check:
  - Firewall rules on log server: `sudo firewall-cmd --list-all`
  - rsyslog service status: `sudo systemctl status rsyslog`
  - Port 514 listening: `sudo ss -tulpn | grep 514`
  - Network connectivity: `ping 172.16.50.5` from client