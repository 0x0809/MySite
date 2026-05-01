---
tags:
  - CCNA
---

#### SDN Architecture
- application layer
	- contains script/apps that tell SDN controller what network behavior are desired
- control layer
	- contains SDN controller receive and process instruction from application layer
- data layer
	- contains network devices responsible for forwarding 
#### SDN solution/infrastructure/architecture
- SD-Access for campus LAN automation
	- DNA center is controller
- SD-WAN for WAN automation
- ACI for data center
	- APIC is the controller
#### Terms
- underlay
	- underlying physical network of device and connection
 - overlay
	 - virtual network built on top of the physical underlay network
- fabric
	- combination of both
#### SD-Access Underlay
- to support VXLAN tunnel of the overlay
- switch roles
	- edge nodes
		- connect to end host
	- border nodes
		- connect to devices outside of SD-Access domain
	- control nodes
		- use locator ID separation protocol(LISP) to perform control plane function
- DNA center adapts to existing underlay if it's brownfield deployment
- network will adapts to DNA center for optimal design if it's green field deployment 
#### SD-Access Overlay
- LISP
	- provide control plane for SD-Access
	- keep a list mapping of endpoint identifiers(EID) to routing locator(RLOC)
	- EID identify endhost connected to edge switch
	- RLOC identify edge switch that can reach end host
- CTS
	- provides policy control (QoS, security policy, etc)
- VXLAN
	- provide the data plane of SD-Access
	- tunnel use to forward traffic in data plane
#### DNA Center
- network controller and management platform for Cisco IBN in SD-Access
- can use REST API to interact with it