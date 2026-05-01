---
tags:
  - CCNA
---

#### Routing Packets
- packet must be send to their default gateway before routing to destination outside local network
-  when router receives frame it will de-encapsulate and look inside packet to check IP address and find most specific matching route in the routing table
#### Static Route Configuration
- each router in path need two routes between destination to ensure two-way reachability
#### Default route(Gateway of last resort)
- route to least specific address 0.0.0.0/0 or ::/0
- often used to direct traffic to internet or if route doesn't have any more specific routes match the packet
#### Network Route
- route to network address
#### Host Route
- route to host address
#### Config Command
- Directly attached static route - rely on Proxy ARP(exit interface)
```
R1(config)# ip route ?ip-address ?netmask ?exit-interface
```
 - Recursive static route(next-hop)
 ```
 R1(config)# ip route ?ip-address ?netmask ?next-hop
 ```
- Fully Specified Static route(both exit-int and next hop)
```
R1(config)# ip route ?ip-address ?netmask ?exit-int ?next-hop
```