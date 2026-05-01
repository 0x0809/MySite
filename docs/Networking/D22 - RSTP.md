---
tags:
  - CCNA
---

#### Spanning Tree version
- 802.1D
	- original STP
	- all vlan share one instance
- PVST+ (Cisco version)
	- upgrade to 802.1D
	- each vlan has own instance(can load balance)
- 802.1w
	- Rapid STP - faster converge to network changes
	- all vlan share one instance
- Rapid PVST+
	- upgrade to 802.1w
	- each vlan has own instance(can load balance)
- 802.1s
	- Multiple STP (modified RSTP mechanics) 
	- can group multiple vlan into different instances
#### RSTP (802.1w)?
- send hello every 2 sec
- not timer-based like 802.1D switch age after lost 3 hello(6 sec)
- use bridge-bridge handshake mechanism(fast adapt to changes)
- root bridge/port role selection still follow 802.1D rules
- All switch send bpdu, unlike 802.1D only root bridge
#### RSTP cost
- 10Mbps - 2m
- 100Mbps - 200k
- 1Gbps - 20k
- 10Gbps - 2k
- 100Gbps - 200
- 1Tbps - 20
#### Port state
- Discard
- Learn
- Forward
#### Port role
- same as 802.1D
- but non-designated port split into:
	- alternate port
		- received bpdu from different switch
		- failover for root port(will be root if root down)
	- backup port
		- received bpdu from same switch on diff interface
		- redundant link for designated port on shared segment(will be designated if designated down)
		- role exist usually due to hub connection
#### RSTP build in features
- Portfast
- uplinkfast
	- move discard state port to forwarding state immediately if  forward state port down
- backbonefast
	- allow to expire max age timers on interface so it can rapidly forward superior bpdu
#### RSTP <-> STP
- 802.1w compatible with 802.1D
- 802.1D will be operated if there's diff mode between that switch interface
#### Protocol version
- 802.1D - 0
- 802.1w - 2
#### Link Type
- Edge 
	- connect to end host
	- move to forward directly
 - point to point
	 - direct connection between switch
- shared
	- connection to hub
	- operate in half-duplex mode
#### Config Command
- change Link type
```
SW1(config-if)# spanning-tree link-type ?link-type
```