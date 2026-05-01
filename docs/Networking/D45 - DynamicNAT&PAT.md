---
tags:
  - CCNA
---

#### Dynamic NAT
- one to one mapping but router dynamically maps inside local to pool of inside global as needed
- ACL is used to identify which address should be translated
	- permitted will be translated
	- denied will not be translated(won't drop the packet either)
- if NAT pool exhausted(inside global used up), permitted inside local packet  will be dropped

#### PAT
- NAT overload translate both IP address and port number(if necessary)
- by using unique port number for each flow, single inside global address can be used by many inside local
- useful for preserving public IP address
#### Config Command
- configure ACL for NAT
```
R1(config)# access-list ?number permit ?inside-local ?wild-card
```
- create NAT pool
```
R1(config)# ip nat pool ?pool-name ?first-inside-global ?last-inside-global ?netmask/prefix-length
```
- configure dynamic NAT
```
R1(config)# ip nat inside source list ?acl-id pool ?pool-name
```
- configure PAT (pool)
```
R1(config)# ip nat inside source list ?acl-id pool ?pool-name overload
```
- configure PAT (interface)
```
R1(config)# ip nat inside source list ?acl-id interface ?inside-global-interface overload
```