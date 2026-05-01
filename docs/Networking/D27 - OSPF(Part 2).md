---
tags:
  - CCNA
---

#### Metric
- called **cost** 
- cost to destination = total cost of outgoing/exit interfaces
- calculated by **reference bandwidth/interface bandwidth**
- val less than 1 convert to 1
- default ref bandwidth is **100**
- loopback have cost of 1
- can be modified:
	- change reference bandwidth
	- manual cost config on interface
	- change interface bandwidth
#### Neighbors
- OSPF hello message send out of interface
	-  to introduce router potential neighbor
	- hello timer is 10 sec(eth connection)
	- multicast to 224.0.0.5(all OSPF routers)
	- encapsulated in IP header(protocol val 89)
#### Message Type
- hello
	- type 1
	- neighbor discovery/maintenance
- database description (DBD)
	- type 2
	- summary of LSDB
- link state request (LSR)
	- type 3
	- req specifc LSAs
- link state update (LSU)
	- type 4
	- send specific LSAs full info
- link state Acknowledgement (LSAck)
	- type 5
	- acknowledge router received message
#### States
- Becoming Neighbors
	 - down
		- OSPF active on int
		- hello message with own Router-ID(RID) sent to 224.0.0.5
		- don't know any neighbor yet
	 - init
		 - neighbor receives hello packet(RID added to neighbor table)
		 - own router ID not in hello packet
	- 2- way
		- both neighboring router sent hello packet contain both RID
		- both router have each other RID
		- DR/BDR elected
- Exchange LSA
	- exstart
		- prepare to exchange info on LSDB
		- master(higher RID)/slave(lower RID) elected
			- used DBD for election
	- exchange
		- DBD contain list of LSA in LSDB exchange between neighbors
			- contain basic info about LSA not full
		 - neighbors compare info with DBD received to determine which LSA they need to request
	- loading
		- LSR sent to request LSA needed
		- LSA sent in LSU messages
		- neighbor send LSAck after receiving
- Maintain Info
	- full
		- neighbors have full OSPF adjacency and identical LSDBs
		- hello packet sent/received every 10 sec and reset 40 sec dead timer
		- neighbor is removed if dead timer reach 0 sec
		- continue share LSA to make sure each router has complete network map(LSDB)
#### Show Command
```
R1# show ip ospf neighbor (show ospf entry RID/State/timers/etc)
```
#### Config Command
- Change Reference Bandwidth
```
R1(config-router)# auto-cost reference-bandwidth ?Mbps-val
```
- Change OSPF interface Cost
```
R1(config-if)# ip ospf cost ?val
```
- Change Interface Bandwidth(not recommended)
```
R1(config-if)# bandwidth ?Kilobits-val
```
- Directly active OSPF on interface
```
R1(config-if)# ip ospf ?process-id area 0
```