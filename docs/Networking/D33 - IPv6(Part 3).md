---
tags:
  - CCNA
---

#### IPv6 Address Representation (RFC 5952)
- leading 0s must be removed
-  must use double colon (::) to shorten the longest string of all 0 quartets 
-  hexadecimal chars must be written using lower case
#### IPv6 header (fix 40 bytes)
- version (4 bit)
	- tell IP version
	- fixed value = 0b0110
- traffic class (8 bit)
	- use for QOS
- flow label (20 bits)
	- use to identify specific traffic flows
- payload length (16 bit)
	- indicate length of payload in bytes not include IPv6 header
- next header (8 bit)
	- indicate type of encapsulated segment TCP/UDP
	- same as protocol in IPv4 header
- hop limit (8 bit)
	- same as TTL
- source/destination  address (128 bit each)
#### Solicited Node multicast address
- FF02::1:ff + last 6 hexa digits of unicast address
#### NDP
- to learn MAC address/peform DAD
	- message used:
		- Neighbor solicitation (ICMPv6 Type 135)
			- sent to solicited address
		- Neighbor Advertisement (ICMPv6 Type 136)
- to automatically discover router on local(SLAAC)
	- message used:
		- Router solicitation (ICMPv6 Type 133)
			- sent to  multicast address FF02::2
		- Router Advertisement (ICMPv6 Type 134)
			- sent to multicast address FF02::1
#### SLAAC
- use to learn IPv6 prefix(network address) of the local link and then automatically generate IPv6 address
- interface identifier randomly generated/EUI-64
#### DAD
- everytime IPv6 enabled/configured it's peform DAD
- check for IPv6 duplicate in local link
#### Show Command
```
R1# show ipv6 neighbor - ARP table like but for IPv6
```
#### Config Command
- set interface IPv6 using SLAAC
```
R1(config-if)# ipv6 address autoconfig
```