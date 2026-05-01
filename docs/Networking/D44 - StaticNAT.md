---
tags:
  - CCNA
---

#### Short term solution for IPv4 exhaustion
- CIDR
- Private IPv4(RFC 1918)
	- 10.0.0.0/8
	- 172.16.0.0/12
	- 192.168.0.0/16
- NAT
####  NAT
- modify source/destination IP address of packet to allow private IP address host communicate over internet
#### Static NAT
- permanent one to one mapping of private IP address to public IP address
- inside local map to inside global
- allow external host to access internal host via inside global address
#### IP Address perspective
- inside/outside
	- location of the host
- local/global
	- perspective 
#### Debug Command
```
R1# debug ip nat - use for troubleshooting
```
#### Show Command
```
R1# show ip nat translation - show translated IP
R1# show ip nat statistic - translation counter
```
#### Clear Command
```
R1# clear ip nat translation *
```
#### Config Command
- define inside/outside interface for NAT
```
R1(config)# ip nat inside/outside
```
- configure static NAT
```
R1(config)# ip nat inside source static ?inside-local-ip ?inside-global-ip
```