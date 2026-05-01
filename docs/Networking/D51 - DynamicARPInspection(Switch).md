---
tags:
  - CCNA
---

#### purpose
- filter ARP messages received on untrusted ports
- all port untrusted by default
- usually port configured
	- uplink 
		- port facing toward network = trusted
	- downlink
		- port face toward host = untrusted
#### operation
- trusted port received ARP msg
	- forward without inspection
- untrusted port received ARP msg
	- basic DAI check
		- ARP message sender MAC and sender IP match entry in DHCP snooping binding table; forward otherwise discard
	- optional check
		- ethernet header src/dst mac match ARP message sender src/dst mac; forward otherwise discard
		- ip option check for invalid/unexpected IP address in ARP messages
	- ARP ACL
		- sender MAC and IP match entry in ARP ACL; forward otherwise discard
#### Show Command
```
SW1# show ip arp inspection interfaces - view ARP switchport
SW1# show ip arp inspection - view type of inspection enabled on vlan
```
#### Config Command
- enable DAI on vlan
```
SW2(config)# ip arp inspection vlan 1
```
- trust switchport
```
SW2(config-if)# ip arp inspection trust
```
- set rate limit ARP messages allowed to enter the port
```
SW1(config-if)# ip arp inspection limit rate ?val burst interval ?val

*port shutdown(err-disable) if overlimit*
```
- configure DAI optional checks
```
SW1(config)# ip arp inspection validate ?options/specify-all-options
```
- create ARP ACL
```
SW2(config)# arp access-list ?name
SW2(config-arp-nacl)# permit ip host ?ip-add mac host ?mac-add
```
- configure ARP ACL check
```
SW2(config)# ip arp inspection filter ?arp-acl-name vlan ?vlan-num
```