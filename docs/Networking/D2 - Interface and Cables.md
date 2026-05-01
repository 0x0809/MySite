---
tags:
  - CCNA
---

#### Ethernet?
- collection of network protocols/standards
#### Why we need network protocols?
- to have common way of communicating 
#### Network speed?
- measured in bit per second not byte(8-bit) per second
- 1KB - 1 thousand bits
- 1MB - 1 million bits
- 1GB - 1 bilion bits
- 1TB - 1 trillion bits
#### Ethernet Standards?
- defined in IEEE 802.3 standard
- Institude of Electrical and Electronic Engineers
- Copper(100m):
	- Ethernet(802.3i) - 10Base-T
	- Fast Ethernet(802.3u) - 100Base-T
	- Gigabit Ethernet(802.3ab) - 1000Base-T
	- 10 Gig Ethernet(802.3an) - 10GBase-T
- Fiber Optic:
	- 802.3z
		- 1000Base-LX - 550m (mm) & 5km (sm)
	- 802.3ae
		- 10GBase-SR - 400m(mm)
		- 10GBase-LR - 10km(sm)
		- 10GBase-ER - 30km(sm)
#### UTP Cable
- pairs:
	- 2 pairs(4 wires allows full duplex)
		- 10Base-T
		- 100Base-T
	- 4 pairs(8 wires allows bidirectional)
		- 1000Base-T
		- 10GBase-T
- Type for 2 pairs:
	- Straight through
		- pin connection 1 - 1, 2 -2, 3 - 3, 6 - 6
	- Cross-over
		- pin connection 1-3, 2 - 6, 3 - 1, 6 - 2
- Device pin out:
	- Router/Firewall/PC
		- TX - 1,2
		- RX - 3,6
	- Switch/Hub
		- TX - 3,6
		- RX - 1,2
##### Fiber-Optic Cable
- Structure
	- Core
	- Cladding(reflect lights)
	- Protective Buffer
	- Outer Jacket
- Pairs
	- once side is TX and another side is RX
- Type
	- Multimode 
		- wider core
		- longer cable transmission than utp but shorter than fiber single-mode
		- LED-based SFP
	- Singlemode 
		- narrow core
		- longer cable transmission than utp and multi-mode
		- Laser-based SFP