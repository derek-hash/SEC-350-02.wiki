

## Removing the Static Route on rw01

Removed the static route from rw01 that was exposing the DMZ network to the WAN. 
Verified with `ip route show` that the DMZ route was no longer present, only the 
default route and local network routes remained.

## Port Forwarding on fw01

Added a NAT destination rule on fw01 to forward any port 80 traffic hitting the 
WAN interface (eth0) to web01. Verified by curling fw01's eth0 IP (10.0.17.110) 
from rw01 and getting the Web01-derek response back.

## Jump Box Configuration

Deployed jump into the DMZ network with IP 172.16.50.4/29. Initially the curl from 
jump to web01 (172.16.50.3) wasn't working after an hour of troubleshooting I 
realized the VM was connected to the WAN bridge instead of the DMZ bridge — the 
Derek Special. Fixed the network connection and the curl to web01 returned 
Web01-derek successfully.

## Deliverables 4 & 5

By the time I returned to finish the lab, the jump boxes had been removed from the 
environment so these could not be completed.