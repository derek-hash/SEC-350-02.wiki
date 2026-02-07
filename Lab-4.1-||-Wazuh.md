# Wazuh SIEM Deployment

## Server Installation

Installed Wazuh on the wazuh server using the single-node deployment script:
```bash
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i
```

The `-i` flag bypasses minimum requirements (2CPU/4GB RAM) for lab environments.

Installation completed and displayed the dashboard URL and admin credentials. When I tried typing the password manually on my management system, it kept giving me an incorrect password error. I concluded I was typing it wrong due to the special characters.

**Solution:** SSH'd into the wazuh machine from management and ran:
```bash
sudo tar -xvf wazuh-install-files.tar
sudo cat wazuh-install-files/wazuh-passwords.txt
```

This showed all passwords in the wazuh configuration. Copied and pasted the password directly and it worked fine.

The tar file contains:
- `wazuh-install-files/root-ca.key`
- `wazuh-install-files/wazuh-indexer.pem`
- `wazuh-install-files/admin-key.pem`
- `wazuh-install-files/wazuh-server-key.pem`
- `wazuh-install-files/wazuh-indexer-key.pem`
- `wazuh-install-files/wazuh-server.pem`
- `wazuh-install-files/admin.pem`
- `wazuh-install-files/wazuh-dashboard.pem`
- `wazuh-install-files/wazuh-dashboard-key.pem`
- `wazuh-install-files/root-ca.pem`
- `wazuh-install-files/wazuh-passwords.txt`
- `wazuh-install-files/config.yml`

## Agent Deployment on web01

Created a "linux" group in Wazuh, then deployed an agent with these settings:
- OS: RedHat/CentOS
- Version: CentOS 6 or higher (works on Rocky)
- Architecture: x86_64
- Server address: 172.16.200.10
- Agent group: linux

Before running the Wazuh-provided installation commands on web01, installed chkconfig:
```bash
sudo dnf install chkconfig -y
```

Then ran the agent installation commands from the Wazuh UI and started the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Agent registered successfully and appeared as "Active" in the dashboard. Shows as:
- Agent ID: 001
- Name: web01-derek
- IP: 172.16.50.3
- Group: linux
- OS: Rocky Linux 9.5
- Status: Active
- Registration: Dec 31, 196... (display bug)
- Last keep alive: Feb 7, 2026

**Note:** The real pain in this part is just finding the different parts like the agents menu and the groups tab in the UI.

## Security Event Detection

Tested Wazuh's detection capabilities by attempting SSH login with an invalid user:
```bash
ssh DerekIsAGenius@172.16.50.3
```

Wazuh captured the failed authentication attempt immediately:

**Event Details:**
- Timestamp: Feb 7, 2026 @ 18:44:10.222
- Rule ID: 5710
- Description: "sshd: Attempt to login using a non-existent user"
- Agent: web01-derek (172.16.50.3)
- Source IP: 172.16.150.10 (mgmt01)
- Source Port: 45264
- Invalid User: DerekIsAGenius
- Decoder: sshd
- MITRE ATT&CK Categories: Credential Access, Lateral Movement, Defense Evasion, Persistence, Privilege Escalation, Initial Access

Full log entry: `2026-02-07T18:42:44.342094-05:00 web01-derek sshd[48970]: Invalid user DerekIsAGenius from 172.16.150.10 port 45264`

## Agent File Structure

Wazuh agent files are located in `/var/ossec/` with the following structure:

**Key Directories:**
- `/var/ossec/etc/` - Configuration files including `ossec.conf`
- `/var/ossec/logs/` - Local agent logs
- `/var/ossec/queue/` - Event queue for server transmission
- `/var/ossec/bin/` - Agent binaries and utilities
- `/var/ossec/ruleset/` - Detection rules and decoders

The main configuration file `/var/ossec/etc/ossec.conf` contains the server address, monitoring settings, and log sources that the agent monitors.

## Agent vs. Syslog

Wazuh's agent-based approach provides several advantages over traditional syslog:

**Agent-Based Benefits:**
- Active security monitoring and scanning
- File integrity monitoring
- Rootkit detection
- Security configuration assessment
- Preprocessed data reduces network overhead
- Real-time event correlation

**Syslog Use Cases:**
- Network devices without agent support
- Legacy systems
- Devices that can't run additional software

Hybrid approach recommended: Use Wazuh agents where possible, fall back to syslog for devices that don't support agents.

## Key Takeaways

1. Save installation credentials immediately - manual password entry is error-prone
2. Extract passwords from `wazuh-install-files.tar` if needed
3. Install `chkconfig` on RHEL-based systems before agent deployment
4. UI navigation takes time to learn - agents/groups menus aren't immediately obvious
5. Events appear in real-time with full context and MITRE ATT&CK mapping
6. Agent-based monitoring provides significantly more visibility than passive syslog collection