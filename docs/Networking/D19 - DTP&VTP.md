---
tags:
  - CCNA
---

#### DTP
- dynamically determine interface status (access/trunk)
- cisco proprietary
- two mode:
	- dynamic desirable - actively try form trunk
	- dynamic auto - not actively try to form a trunk
#### VTP
- allow us to configure VLAN database on central VTP server and other switches(VTP client) will synchronize
- cisco proprietary
- mode
	- server(default)
		- can add/modify/delete VLAN
		- store VLAN db in NVRAM
		- increase revision number with changes
		- sync with higher revision number in VTP domain
	- client
		- cannot add/modify/delete VLAN
		- only version 3 store VLAN db in NVRAM
		- sync with highest revision number in VTP domain
	- transparent
		- can add/modify/delete VLAN
		- maintain its own VLAN db in NVRAM
		- not participate in VTP domain(does not sync)
		- forward VTP advertisment if sit in same domain
#### Show Command
```
SW1# show interface ?interface switchport - view switchport settings on interface
SW1# show vtp status - view VTP info
```
#### Config Command
- set DTP on Switchport
```
SW1(config-if)# switchport mode dynamic ?mode
```
- disable DTP negotiation
```
SW1(config-if)# switchport nonegotiate

or

SW1(config-if)#switchport mode access
```
- set VTP domain
```
SW1(config)# vtp domain ?name
```
- set VTP revision number to 0
```
SW1(config)# vtp domain ?unused-domain

or

SW1(config)# vtp mode transparent
```
- change VTP version
```
SW1(config)# vtp version ?number
```