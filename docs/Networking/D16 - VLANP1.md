---
tags:
  - CCNA
---

#### LAN?
- devices that sit in single broadcast domain
#### Broadcast Domain?
- group of device that will receive broadcast frame sent by any one of the members in same domain
- *router does not forward broadcast frame btw*
#### VLAN?
- logically separate broadcast domain in a single switch
#### Switchport Type
- access Port - belongs to single VLAN
- trunk port - carry traffic from multiple VLAN
#### Show Command
```
SW1# show vlan brief - display vlan and ports assigned to it
```
#### Config Command
- VLAN Access Port Configuration
```
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan ?vlan-number
```
- Naming a VLAN
```
SW1(config)# Vlan ?vlan-number
SW1(config-vlan)# name ?name
```