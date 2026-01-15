## Basic Configuration Workflow
```bash
configure          # Enter configuration mode
commit             # Apply changes to running config
save               # Make changes persistent across reboots
exit               # Leave configuration mode
```

## Setting Hostname
```bash
configure
set system host-name fw1-derek
commit
save
exit
```

## Interface Configuration

### Check for DHCP (remove if present)
```bash
show interfaces
delete interfaces ethernet eth0 dhcp    # If DHCP is configured
```

### Set Interface Descriptions
```bash
configure
set interfaces ethernet eth0 description SEC350-WAN
set interfaces ethernet eth1 description DMZ
set interfaces ethernet eth2 description LAN
commit
save
```

### Set IP Addresses
```bash
configure
set interfaces ethernet eth0 address 10.0.17.110/24
set interfaces ethernet eth1 address 172.16.50.2/29
set interfaces ethernet eth2 address 172.16.150.2/24
commit
save
```

## Gateway and DNS Configuration
```bash
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```

## NAT Configuration
```bash
configure
set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```

## DNS Forwarding Configuration
```bash
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding cache-size 150
commit
save
```

## Verification Commands
```bash
show interfaces                    # View all interfaces
show nat source rules              # View NAT rules
show service dns forwarding        # View DNS forwarding config
show ip route                      # View routing table
ping google.com                    # Test internet connectivity
reset dns forwarding all           # Reset DNS forwarding service
```

## Important Notes
- Always commit changes before saving
- Interface numbering in Proxmox (net0, net1, net2) maps directly to VyOS (eth0, eth1, eth2)
- **Critical**: Proxmox bridge assignments must match VyOS IP configuration
  - If eth1 is configured for DMZ (172.16.50.2), then net1 must be connected to the DMZ bridge in Proxmox
  - Mismatched bridges will cause connectivity failures between network segments

## Troubleshooting
- If DNS isn't resolving: `reset dns forwarding all`
- If routing issues persist: Verify Proxmox bridge assignments match interface configurations
- Check interface status: `show interfaces` (look for "u/u" status)