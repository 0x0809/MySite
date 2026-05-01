---
tags:
  - CCNA
---

#### What is dynamic routing?
- protocols to advertise routes they know to other router
- adjacency formed with adjacent routers to exchange routes
#### Type of dynamic routing
- **IGP** (Interior gateway protocol) - share route within single autonomous system(AS)
	- Distance vector (routing by rumor - advertise it's known route)
		- RIP (Routing information protocol)
		- EIGRP (Enhanced interior gateway routing protocol)
	- Link state (Create connectivity map)
		- OSPF (Open Shortest Path First)
		- IS-IS (Intermediate system to intermediate system)
- **EGP** (Exterior gateway protocol) - share route between different autonomous system
	- Path vector
		- BGP (Border Gateway Protocol)
#### Metrics
- value used to decide the route(low metric = better routes)
- each routing protocol use different metric
- same routing protocol to same destination with same metric both route will be added (Equal Cost Multi-path load-balance)
	- RIP
		- hop count (1 router 1 hop)
	- EIGRP
		- bandwidth & delay (slowest link + delay of all link)
	- OSPF
		- cost (reference bandwidth/interface bandwidth = cost)
	- IS-IS
		- cost (1 router 10 cost)

#### Administrative Distance
- value used to determine which routing protocol is preferred
- lower AD considered more trustworthy
	- AD of route Protocol
		- Directly connected (0)
		- Static (1)
		- External BGP (20)
		- EIGRP (90)
		- IGRP (100)
		- OSPF (110)
		- IS-IS (115)
		- RIP (120)
		- EIGRP External (170)
		- Internal BGP (200)
		- Unusable route (255)

#### Important!
- if multiple route match the IP, longest prefix is preferred first
- then, lowest AD if there's diff routing protocol
- then, lowest Metric if there's same routing protocol
- *This is invalid, because installing routes which require AD/Metric evaluation is control plane meanwhile matching longest prefix is forwarding process which is Data plane*
#### Config Command
- Floating static route
```
R1(config)# ip route ip-add net-mask ?AD_value
```
