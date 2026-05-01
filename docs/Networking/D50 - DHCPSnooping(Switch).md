---
tags:
  - CCNA
---

#### Purpose
- filter DHCP messages received on untrusted ports by checking CHADDR
- all port untrusted by default
- usually port configured
	- uplink 
		- port facing toward network = trusted
	- downlink
		- port face toward host = untrusted
#### Operation
- trusted port
	- forward dhcp message without inspection
- untrusted port
	- received dhcp server msg; discard
	- received dhcp client msg; inspect
		- discover/request
			- source MAC match CHADDR forward it otherwise discard
		- release/decline
			- source IP and receiving interface match entry in dhcp snooping binding table; forward otherwise discard
*IP lease from server; dhcp snooping binding table create the entry *
#### Show Command
```
SW1# show ip dhcp snooping binding - view snooping table
SW1# show ip dhcp snooping - view trusted ports
```
#### Config Command
- enable dhcp snooping
	- globally
	- per-vlan
	- disable dhcp relay agent (option 82)
```
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan ?vlan
SW1(config)# no ip dhcp snooping information option
```
- trust switchport
```
SW1(config-if)# ip dhcp snooping trust
```
- set limit rate of dhcp message allowed to enter a port
```
SW1(config-if)# ip dhcp snooping limit rate ?amount 

*port shutdown(err-disable) if overlimit*
```