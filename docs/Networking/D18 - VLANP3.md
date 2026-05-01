---
tags:
  - CCNA
---

#### Multilayer switch
- can do switching & routing
- can create SVI for each vlan and assign IP address
- can be use for inter-vlan routing
#### Rules for SVI to be up/up state
- vlan must exist on the switch first
- switch must have one access port in vlan in up state or one trunk port allows that vlan in an up state
- vlan is not be shutdown
- SVI must not be shutdown
#### Config Command
- set native vlan on a ROAS
```
(method 1)
R1(config)# int ?interface.vlan-number
R1(config-subif)# encapsulation dot1q ?vlan-number native

(method 2)
R1(config)# no interface ?interface.vlan-number
R1(config)# interface ?interface
R1(config-if)# ip address ?ip-address ?netmask
```
- set routed port
```
SW1(config)# ip routing (enable routing)
SW1(config)# interface ?interface
SW1(config-if)# no switchport (set int as routed port)
SW1(config-if)# ip address ?ip-add ?netmask
SW1(config-if)# exit
SW1(config)# ip route 0.0.0.0 0.0.0.0 ?next-hop-ip
```
- create SVI
```
SW1(config)# interface ?vlan-number/name
SW1(config-if)# ip address ?ip-add ?netmask
SW1(config-if)# no shutdown
```