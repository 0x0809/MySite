---
tags:
  - CCNA
---

#### Link State?
- every router "create connectivity map"
- router advert info by passing along to other router in same map of network
	- use this map to calc best route to dest
- use more resources(CPU)
- faster in reacting to changes
#### OSPF?
- **O**pen **S**hortest **P**ath **F**irst(Dijkstra's algorithm)
- Router store Link State Advert(LSA) in organized net struct Link State Database(LSDB)
	- LSA will be **flooded** in OSPF area till every router have same LSDB
	- LSA age every 30min
- Process of OSPF:
	- Become neighbors(same segment) -> Exchange LSAs -> Calc best route	
- Version:
	- v1
		- 1989
		- not used anymore
	- v2
		- 1998
		- for IPv4
	- v3
		- 2008
		- for IPv6(can be used for IPv4 too)
#### OSPF area
-  set of router and link that share same LSDB 
- **backbone** 
	- an area all other area must connected to(usually area 0)
- **backbone router** 
	- router connected to backbone area
- **internal router** 
	- router in same area
- **area border router(ABR)** 
	- router in multiple area
- **autonomous system boundary router(ASBR)**
	- router that connect to an external network
- **intra area route** 
	- route to dest in same area
- **inter area route** 
	- route to dest in different area
#### Rules
- area should be contiguous(an area can't be divided)
- each area must have one ABR connect to backbone
- interface with same subnet must sit in same area
#### Router ID
- Unique ID use for EIGRP and OSPF
- Determined by order:
    - Manual config
    - Highest IP on loopback int
    - Highest IP on physical int
#### Show command
```
R1# show ip ospf database - view LSA in LSDB
R1# show ip ospf interface ?int-id - view ospf in details ex.cost/timer/R-ID/etc)
```
#### Clear command
```
R1# clear ip ospf process - reset ospf on the router
```
#### Config command
- OSPF config
```
R1(config)# router ospf ?process-id (for mgmt purpose can be diff)
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
```
- Stop sent advert to via an Interface
```
R1(config-router)# passive-interface ?int-num
```
- Advert default gateway  into OSPF (ASBR)
```
R1(config-router)# default-information originate
```
- Change Maximum Path(for ECMP)
```
R1(config-router)# maximum-paths ?num
```
- Change AD
```
R1(config-router)# distance ?num
```
- Change router-id
```
R1(config-router)#router-id ?IP-add-format
```