---
tags:
  - CCNA
---

#### How it's work?
- multiple routers share single virtual IP/MAC where if active router fails, the backup router takes over
- one router act as active/primary, others as standby/backup role(non-preemptive)
	- gratuitous arp updates swithes MAC table during failover
#### Type
- Hot Standby Router Protocol
	- cisco proprietary
	- active/standby 
	- can configure diff active/standby in each subnet/VLAN(load-balance)
	- version:
		- 1
			- multicast to 224.0.0.2
			- virtual mac is 0000.0c07.acxx(group number)
		- 2
			- multicast to 224.0.0.102
			- support IPv6
			- number of groups increased
			- virtual mac is 0000.0c9f.fxxx(group number)
	- Active Router determined by:
		- Highest priority (default 100)
		- Highest IP address
- Virtual Router Redundancy Protocol
	- open standard
	- master/backup
	- can configure diff active/standby in each subnet/VLAN(load-balance)
	- multicast to 224.0.0.18
	- virtual mac is 0000.5e00.01xx(group number)
- Gateway Load Balancing Protocol
	- cisco proprietary
	- Active Virtual Gateway/Active Virual Forwarding(up to 4 assigned by AVG)
	- load balance on multiple router within single subnet
	- AVF(AVG can be considered) acts as default gateway for portion of the host
	- multicast to 224.0.0.102
	- virtual mac is 0007.b400.xxyy(group and AVF number)
#### Show Command
```
R1# show standby - view HSRP configuration
```
*Tracert useful to see active/backup router taken by host as interface ip the one reply to traceroute*
#### Config Command
- configure HSRP
```
R1(config-if)# standby ?group-number ip ?virtual-ip-add
```
- configure active router(default = 100)
```
R1(config-if)# standby ?group-num priority ?priority-val (0 - 200) 
```
- change preempt (keep their roles even after restart)
```
R1(config-if)# standy ?group-num preempt 
```
- change HSRP version
```
R1(config-if)# standby version ?number
```