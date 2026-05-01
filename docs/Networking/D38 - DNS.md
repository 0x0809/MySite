---
tags:
  - CCNA
---

#### DNS
- resolve human readable name to IP address
- records
	- A - map names to IPv4
	- AAAA - map names to IPv6
	- MX - mail exchange
	- NS - authorative name server
- queries
	- standard use UDP
	- msg size > 512 bytes use TCP
#### Show Command
```
nslookup ?dns - to ask dns server the IP address
ipconfig/displaydns - show dns cache on windows
R1# show hosts - view hosts records configured
```
#### Config Command
- configure router as dns server
```
R1(config)# ip dns server
```
- add records on router dns server
```
R1(config)#ip host ?hostname ?host-ip-address
```
- set external dns server on router
```
R1(config)#ip name-server ?dns-server-ip-address
```
- allow device to queries(enabled by default)
```
R1(config)# ip domain lookup
```
- configure domain name to router
```
R1(config)#ip domain name ?name

*appended to hostname, so devices can ping unqualified hostname instead FQDN*
```