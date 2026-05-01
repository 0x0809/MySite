---
tags:
  - CCNA
---

#### match all protocols
- use "ip" to match all protocols
#### matching tcp/udp port numbers
- when matching tcp/udp protocol we can optionally specify source/destination port number to match
- options used
	- eq - equal
	- gt -greater than
	- lt - less than
	- neq - not equal
	- range - from something to something 
```
R1(config-ext-nacl)# deny tcp/udp src-ip ?options ?src-port-num dest-ip ?options ?dst-port-num
```
#### Show Command
```
R1# show ip interface g0/0 - can be use to view applied acl inbound/outbound
```
#### Config Command
- configure extended numbered
```
R1(config)# access-list ?number ?permit/deny ?protocol ?src-ip ?dest-ip
```
- configure extended named
```
R1(config)# ip access-list extended ?name
R1(config-ext-nacl)# ?seq-num ?permit/deny ?protocol ?src-ip ?dest-ip
```
- delete/edit ace entries in acl (numbered/named)
```
R1(config)# ip access-list ?standard/extended ?named/numbered
R1(config-std-nacl)# no ?sequence-number
R1(config-std-nacl)# ?sequence-number ?deny/permit ?ip ?wild-card
```
- resequence the ace
```
R1(config)# ip access-list resequence ?acl-id ?start-seq-num ?increment
```
- configure IPv6 ACL
```
R1(config)#ipv6 access-list ?name
R1(config-ipv6-acl)#?seq-num ?permit/deny ?protocol ?src-prefix/prefix-length ?dest-prefix/prefix-length

*IPv6 acl support only named ACL + more limitation*
```