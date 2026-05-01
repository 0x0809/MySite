---
tags:
  - CCNA
---

#### More about RIP?
- **R**outing **I**nformation **P**rotocol(industry standard)
- Maximum hop count is 15(unreachable beyond that)
- Message used to communicate:
	- Request(ask neighbor for routing info)
	- Response(sent routing info)
-  Version:
	- RIPv1(IPv4)
		-  only advert classful address(A,B,C)
		- message broadcasted(all device) to **255.255.255.255**
	- RIPv2(IPv4)
		- VLSM/CIDR supported, so specific subnet mask included
		- message multicast(device join that group) to **224.0.0.9**
	- RIPng(IPv6)
#### More about EIGRP?
- **E**nhanced **I**nterior **R**outing **P**rotocol(was cisco prorietary but published openly later)
- Faster react to  network changes
- Message multicast to **224.0.0.10**
- can do unequal cost load balancing by adjusting variance(UCMP)
- Metric weight **K1** and **K3** value is 1(bandwidth slowest link + delay all link )
- EIGRP Terminology
	- **Feasible Distance (FD)** - this router metric val to route dest
	- **Advertise/Reported Distance (AD/RD)** - neighbor metric val to route dest
	- **Successor** - best route to dest (lowest FD)
	-  **Feasible successor** - alt route that meet feasibility condition
		- **Feasibility condition** : RD of alt route < FD of successor route
	- **Variance** 2 - feasible successor routes with FD up to 2x successor route FD can be use for UCMP 
#### Wildcard masks
- Inverted subnet mask bits where it's tells range
-  All 1s become 0 and 0s become 1

#### Router ID
- Unique ID use for EIGRP and OSPF
- Determined by order:
	- Manual config
	- Highest IP on loopback int
	- Highest IP on physical int
#### Show Command
```
R1# show ip protocol - view protocol being used
R1# show ip route - view route learned
R1# show ip eigrp topology - see eigrp in details (Feasible Successor info)
```
#### Config Command
- RIP config
```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary (allow specific subnet to be advert)
R1(config-router)# network 10.0.0.0 (enable RIP on int in this ip range)
R1(config-router)# network 172.16.0.0 (same as above)
```
- Advert default gateway into RIP
```
R1(config-router)# default-information originate
```
 - EIGRP config
```
R1(config)# router eigrp 1 (autonomous system must match between router)
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.0.0 (no wildcard, will assumed classful)
R1(config-router)# network 172.16.1.0 0.0.0.15 (wildcard to tell range)
```
- Stop sent advert to via an Interface
```
R1(config-router)# passive-interface ?int-num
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
R1(config-router)#eigrp router-id ?IP-add-format
```
- Eigrp variance(for UCMP)
```
R1(config)# variance ?num
```