---
tags:
  - CCNA
---

#### Routing
- process determine path IP packets should take over a network to reach their destination
	- router stores known destination in routing table
	- packets arrived, router look in routing table to find best route to forward that packet
- method
	- Dynamic - use protocols to share routing info automatically
	- Static - route manually configured on the router
#### Connected and Local route
- Connected route is route to the network the interface connected to
- Local route is route to IP configured on the interface (always /32)
#### Matches route
- packet destination IP Address is part of the network most specific in the route
#### Show Command
```
R1# show ip route - view routing table
```