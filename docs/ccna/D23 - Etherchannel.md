---
tags:
  - Etherchannel
---

>Etherchannel also called **Port Channel**/**LAG**(Link Aggregation Group)

#### What does it do?
- group multiple physical Interface into a group of a single logical interface(behave like single link)
#### EtherChannel Type(Layer)
- **L2** - group of **switchports** operate as single interface(can set trunk port)
- **L3** -  group of **routed ports** operate as single interface(can assign IP)
#### How does it Load-Balance?
- based on **flows**(coms between two nodes)
- same **frame** in a **flow** will be forwarded using **same physical interface**(to avoid out of order/sequence problems)
* **Interface selection calculation**(for flows) is used based on input MAC/IP:
	- Source
	- Destination
	- Source and Destination
		- ex: same source and destination MAC will use same physical interface
#### Mode of etherchannel configuration
- Dynamically negotiate creation/maintenance
	- **PAGP** (Port Aggregation Protocol)
		- Cisco proprietary protocol
		- allow up to 8 interface
		- mode **desirable & auto**
	- **LACP** (Link Aggregation Protocol)
		- Industry standard protocol (IEEE 802.3ad)
		- allow up to 16 interface(8 active 8 standby)
		- mode **active & passive**
- Statically configured
	-  mode **on**
#### Important parameters need to match!
- port in same switch(port-channel) must have same:
	- duplex
	- speed
	- switchport mode(trunk/access)
	- allowed /native vlan
- otherwise the port will be excluded
#### Show Command
```
show etherchannel load-balance -  show flow calc is being used
show etherchannel summary 
show etherchannel port-channel - show detail about po
```
#### Config Command
- L2
```
SW(config)# interface range f0/1 - f0/8
SW(config-if-range)# channel-group ?group-num mode ?mode
```
- L3
```
SW(config)# interface range f0/1 - f0/8
SW(config-if-range)# no switchport
SW(config-if-range)# channel-group ?group-num mode ?mode
```
- Configure the group of physical interfaces
```
SW(config)# interface port-channel ?group-num
SW(config-if)# your desired configuration here!
```
- Change load-balance
```
SW(config)# port-channel load-balance ?method
```
- Set fixed protocol
```
SW#(config-if-range) channel-protocol ?protocol
```