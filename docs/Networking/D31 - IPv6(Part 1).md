---
tags:
  - CCNA
---

#### Regional Internet Registries
- AFRINIC - africa
- APNIC - asia pasific
- ARIN - canada, many caribbean and north america
- LACNIC - latin america and Caribbean
- RIPE NCC - europe, middle east and central asia
#### IPv6
- long term solution to exhaustive IPv4 address
- Size is 128 bits
- use slash notation to indicate network portion
- consist of 8 hextet(4 hexadecimals digit) separated by colon
#### Abbreviating IPv6 
- Leading 0s can be removed
- Consecutive quartets of all 0s can be replace by double colon (::) * only once
#### Finding IPv6 prefix(network address)
- find where the network portion ends
	- change hexadecimal digit to binary
- change all digit after it to 0
#### Show Command
```
R1# show ipv6 interface brief - view IPv6-add, layer 1 and 2 status
```
#### Config Command
- enable IPv6 routing on router
```
R1(config)# ipv6 unicast-routing
```
- configure IPv6 on router
```
R1(config-if)# ipv6 address ?prefix/prefix-length
R1(config-if)# no shutdown
```