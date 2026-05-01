---
tags:
  - CCNA
---

#### Trunk Ports
- carry traffic from multiple VLAN over single interface/port
- protocol use vlan tagging
#### VLAN Tagging
- access port - frame always untag
- trunk port - will tag the frame
- two type protocol for vlan tag:
	- ISL - cisco prorietary
	- dot1q - standard 802.1Q
		- tag inserted between source and type/length in ethernet header
		- size of 4 byte
			- TPID (16 bit) - ethertype 0x8100
			- TCI 
				- PCP (3bit)
				- DEI (1bit)
				- VID (12bit)
#### VLAN Range
- Normal  (1 - 1005)
- Extended (1006 - 4094)
	- old device might not support
#### Native VLAN
- configuration to let certain vlan untag over the trunk port 
- so if frame match native vlan configured on trunk port it's passthrough without a tag
#### Router on a stick
- logically divide interface into few sub-interface to allow inter-vlan routing with single interface
- it's operate like few different interface for each sub-interface
- vlan-tag is added when packet is out from that sub-interface
#### Show Command
```
SW1# show interface trunk - show interface info that set to trunk
```
#### Config Command
- set port encapsulation/vlan taggging protocol
```
SW1(config-if)# switchport trunk encapsulation ?encapsulation-type
```
- set port to trunk mode
```
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan ?vlan-number/keywords
```
- set native vlan
```
SW1(config-if)# switchport trunk native vlan ?vlan-number
```
- set ROAS for inter-vlan
```
R1(config-if)# interface ?interface.vlan-number
R1(config-subif)# encapsulation dot1q ?vlan-number
R1(config-subif)# ip address ?ip-add ?netmask 
```