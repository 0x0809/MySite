---
tags:
  - CCNA
---

#### Topology
- star 
	- all device connected to one central device
- full mesh 
	- each device connected to each others
- partial mesh 
	- some devices connected to each other but not all
#### Campus LAN
- Two-tier(collapsed core)
	- access layer 
		- end host connected to the network
		- focus on who, how and what device connect to 
		- qos marking, security services, poe, vlan and etc
	- distribution layer (core + distribution)
		- aggregates connection from access layer
		- focus on being middleman that apply control and policy
		- routing, optimization, load-balancing, filtering, network segment, redundancy, etc
- Three-tier
	- access layer
	- distribution layer
	- core layer
		- connect distribution layer together in large LAN network
		- focus only for fast transport, low latency, reliability and etc
		- load-balancing, optimization, redundancy, etc
#### Spine-leaf(Clos) architecture
- best for east <-> west traffic in data center
	- have same internal number of hops
	- easy to scale just add leaf to the existing spine
- rules:
	- each leaf connected to every spine 
	- each spine connected to every leaf
	- leaf not connected to leaf
	- spine not connected to spine
	- end host connect to leaf only
#### SOHO
- architecture for small home/office only use few devices
- sometimes single device called home router/wireless router provide many network function