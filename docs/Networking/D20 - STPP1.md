---
tags:
  - CCNA
---

#### Broadcast Storm
- happened when broadcast frame loop around the network indefinitely causing:
	- network congestion
	- mac address flapping(switch update interface for mac continuously)
#### Spanning Tree Protocol
- classic STP - IEEE 802.1D
- prevent L2 loop by blocking redundant ports and act as backup(create single path to/from each point)
- interface in blocking state only sent/received STP messages (BPDU)
#### STP BPDU
- Hello BDPU sent out every 2 sec
- only root bridge sent generated BDPU
- Bridge ID consist of:
	- Bridge Priority (16 bits)
	- MAC Address (48 bits)
- Updated version Bridge ID(PVST):
	- Bridge Priority (4 bits)
	- Extended System ID (12 bits)
	- MAC Address (48 bits)
#### Process of creating loop free L2 LAN
- Root bridge selection:
	- switch with lowest bridge ID
- Root port selection:
	- interface with lowest root cost
	- neighbor with/received lowest bridge ID
	- neighbor with/received lowest port ID
		- port priority(128 default) + port number
	- lowest local Port ID
		- case if connection is in same segment(via hub)
- Designated port selection:
	- interface on switch, with lowest root cost
	- interface on switch, with lowest bridge ID
	- interface on switch, with lowest local port ID
		- case if connection is in same segment(via hub)
- Other ports in collision domain will be non-designated
- *every collision domain has a single designated port*
#### STP cost
- 10Mbps - 100
- 100Mbps - 19
- 1Gbps - 4
- 10Gbps - 2
#### Cost calculation
- total cost of outgoing interfaces along the path to root bridge
- root bridge advertise outgoing interface cost always 0
- total cost = advertise cost + it's own interface cost
#### Show Command
```
SW1# show spanning-tree - view spanning tree info
```