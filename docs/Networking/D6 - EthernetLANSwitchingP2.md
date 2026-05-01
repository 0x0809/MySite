---
tags:
  - CCNA
---

#### Ethernet Frame
- minimum size is 64 bytes (header + payload(packet) + trailer)
- Preamble and SFD does not count so header + trailer size is 18 bytes( 6 + 6 + 2 + 4)
- payload(packet) is 46 bytes if less than that padding bytes(val of 0's) is added
#### Address Resolution Protocol (ARP)
- used to discover layer 2 address(MAC Address) of known layer 3 address (IP Address)
- consist of two message:
	- ARP request - broadcast(sent to all host)
	- ARP reply - unicast(sent to one specific host)
- *not being used by switch, switch use CAM/MAC - address table to make L2 frame switching decision(invalid cuz switch can also have l3 connection for management!)*
#### PING
- network utility to test reachability
- measures round-trip time
- use two messages:
	- ICMP echo request
	- ICMP echo reply
#### Show Command
```
> arp -a - used to view arp table in windows/Mac OS/Linux
> ping ?ip-add - test reachability
SW1# show mac address-table - view dynamic mac address
```
#### Clear Command
```
SW1# clear mac address-table dynamic - clear dynamically learn mac address
```