---
tags:
  - CCNA
---

#### Maximum Host per Network
- 2^n - 2, where n = number of host bits
- we subtract 2 because of network and broadcast address
#### First/Last Usable Address
- to find first usable, add 1 to network address
- to find last usable, subtract 1 from broadcast address
#### Show Command
```
R1# show ip interface brief - view IPv4-add, interface layer 1 and 2 status
R1# show interfaces ?interface - view layer 1, 2 and some 3 info
R1# show interfaces description

```
#### Config Command
- set IP-Address to interface
```
R1(config-if)# ip address ?ip-add ?netmask
R1(config-if)# no shutdown
```
- set Interface description
```
R1(config-if)# description ?text
```