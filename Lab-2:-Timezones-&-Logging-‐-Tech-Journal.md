## Time Settings for OS Logs

### Enhanced Timestamp Configuration (Xubuntu/Rocky Linux)

**Edit rsyslog config:**
```bash
sudo nano /etc/rsyslog.conf
```

**Comment out traditional format:**
```
#$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
```
or
```
# module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat")
```

**Restart and test:**
```bash
sudo systemctl restart rsyslog
logger -t test "timingiseverything"
sudo cat /var/log/syslog | grep timingiseverything
```

**Result:** `2026-01-28T18:15:10.150461-05:00` instead of `Jan 28 18:07:34`

---

## VyOS Password Management
```bash
configure
set system login user vyos authentication plaintext-password
commit
save
exit
```

---

## SSH Key-Based Authentication

**From mgmt01 to log01/web01:**
```bash
ssh-keygen -t rsa -b 4096
ssh-copy-id derek@172.16.50.5
ssh-copy-id derek@172.16.50.3
ssh derek@172.16.50.5
```

---

## Linux Authentication Logging (authpriv)

**On web01-derek:**
```bash
sudo nano /etc/rsyslog.d/50-default.conf
```

**Add:**
```
authpriv.* @172.16.50.5:514
```

**Restart:**
```bash
sudo systemctl restart rsyslog
```

---

## Rsyslog Server Configuration (log01)

**Download custom config:**
```bash
cd /etc/rsyslog.d/
sudo curl -o 03-sec350.conf https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
sudo systemctl restart rsyslog
```

**Verify listening:**
```bash
sudo ss -ulnp | grep 514
```

**Check logs:**
```bash
cd /var/log/remote-syslog
tree
```

---

## VyOS Syslog Forwarding

**Configure fw01:**
```bash
configure
set system syslog host 172.16.50.5 facility authpriv level info
commit
save
exit
```

**Verify:**
```bash
show system syslog
show configuration commands | grep syslog
```

**Test:**
```bash
exit  # exit until forced to re-login, type wrong password
```

**Check on log01:**
```bash
sudo tree /var/log/remote-syslog/
sudo cat /var/log/remote-syslog/fw01-derek/[date]/sshd.log
```

---

## Reflections

**Layer 1 first:** Spent 2.5 hours troubleshooting firewall/NAT/SELinux when mgmt01 was just connected to WAN instead of LAN. Always check physical/logical connectivity first.

**Sudo matters:** Permission denied usually means you forgot sudo, not file permission issues.

**Verify everything:** Forgot to make log01 listen on UDP 514 initially - always check with `ss -ulnp | grep 514`.

**Template conflicts:** Old `RSYSLOG_TraditionalFileFormat` interfered with new template on web01 - had to comment it out first.

**CRD issues:** Chrome Remote Desktop kept crashing, SSH from mgmt01 works fine anyway.