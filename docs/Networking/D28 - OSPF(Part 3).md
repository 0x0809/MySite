---
tags:
  - CCNA
---

#### Loopback Interface?
- virtual interface that always up/up(unless manually shut)
- provide consistent IP add to reach/identify router
#### OSPF Network Types
- type of connection between OSPF neighbour
	- broadcast
		- default on **Ethernet/Fiber Distributed Data Int** 
		- DR/BDR elected on each subnet and the rest will be DRother
		- all OSPF router form full adjacency with DR/BDR only
		- default timer 10 sec hello and 40 sec dead
	- point-to-point
		- default on **Point to Point Protocol(Open Standard)/High-level Data Link Control int(Cisco default)**
		- DR/BDR not elected (only 2 connection so no point for election)
		- form full adjacency directly
		- default timer 10 sec hello and 40 sec dead
	- non-broadcast (NBMA)
		- default on **Frame Relay/X.25 int**
		- default timer 30 sec hello and 120 dead
#### DR/BDR
- reduce LSA flood where DRother only talk to DR/BDR
- message multicast to 224.0.0.6(DR/BDR router)
- election is non-preemptive(will keep role until reset)
- elected by  highest OSPF:	
	- interface priority(default = 1)
	- router ID
#### Serial Interface?
- older tech for point to point connection
- default encapsulation cisco HDLC(no mac-address fields in frame)
- interface:
	- Data Communication Equipment
		- clock rate(speed) need to be configured
	- Data Terminal Equipment
#### Neighbor Requirement
- interface not in passive mode
- same area
- same subnet
- ospf process up
- unique router-id
- same hello/dead timer
- same auth setting
- same IP MTU setting
	- if not OSPF process stuck at Exstart
- same network type
	- if not will not learn ospf route
#### OSPF LSA
- router (1)
	- generate by OSPF router
	- identify router using Router-ID
	- list network attached to router OSPF-activated interface
- network (2)
	- generate by DR
	- list router attached to multi-access network
- as-external (5)
	- generate by ASBR
	- describe route to outside of OSPF domain
#### Show Command
```
R1# show ip ospf interface brief - view all ospf simple info 
R1# show controllers ?interface - view Serial interface type
```
#### Config Command
- change OSPF int priority
```
R1(config-if)# ip ospf priority ?val
*val = 0, DR/BDR not elected
```
- change interface encapsulation type
```
R1(config-if)# encapsulation ?type
```
- configure fix interface network type(broadcast/point-to-point/non-broadcast)
```
R1(config-if)# ip ospf network ?type
```
- shutdown OSPF
```
R1(config-router)# shutdown
```
- set authentication on interface and enable it for OSPF
```
R1(config-if) ip ospf authentication-key ?password
R1(config-if) ip ospf authentication
```
- change interface MTU size
```
R1(config-if)# ip MTU ?value
```