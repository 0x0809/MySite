---
tags:
  - CCNA
---

#### what is is?
- public/private network that connect geographically separate LANs
#### Leased Line
- connected over dedicated connection
- use hub and spoke topology(star but for WAN)(*omit ISP*)
- serial connection (PPP/HDCL encapsulation)
	- standard T1, E1, T2, E2, E3, T3 
#### MPLS
- similar to internet, this network are shared infrastructure; many enterprise connect to
- label switching allows VPN to be created over the MPLS infrastructure
- router terms
	- CE - customer edge
	- PE - provider edge
	- P - provider core
- operation
	- PE received frame from CE, label added
	- label used to make forwarding decisions in provider network
	- CE does not use MPLS
- VPN type
	- Layer 3
		- CE and PE peer using dynamic routing protocol to share routing information
	- Layer 2
		- CE and PE do not form peering
		- it's like CE directly connected to another CE; MPLS service provider transparent
#### Internet connection
- DSL
	- connectivity over phone line
	- use DSL modem
- CATV
	- connectivity via cable television line
	- use CATV modem
#### Internet connection Redundancy
- single homed
	- one line, one ISP
- dual homed
	- two line, same ISP
- multi homed
	- one line each from two different ISP
- dual multi homed
	- two line each from two different ISP
#### Internet VPN
- site-to-site
	- vpn tunnel between two device used to connect two site together over internet
	- IPSec process
		- combine ori packet and session key for encryption
		- encapsulate with new VPN and IP header
		- sent via tunnel
		- decrypt to get original packet
		- forward ori packet to destination
	- limitation
		- does not support broadcast and multicast over tunnel
		- full mesh tunnel between many site is labor intensive
	- GRE over IPSec
		- can be use to sent broadcast, unicast and multicast over tunnel
		- GRE alone is not secure but with IPSec it's great
	- DMVPN
		- allow router to dynamically create full mesh of IPSec tunnel without manual configuration every single tunnel
		- IPsec on hub router will share info to spoke router how to form IPsec tunnel with other router
- remote -access
	- point to point connection between two site over internet
	- use TLS(used to called as SSL) for tunneling and also security(HTTPS)
#### Show Command
```
R1# show crypto isakmp sa - view session
R1# show crypto ipsec sa - view phase 2
```
#### Config Command
- configure GRE tunnel on router
	- create tunnel interface
	- set tunnel source interface
	- set tunnel destination interface IP address
	- set IP address for tunnel interface
```
R1(config)# interface tunnel ?number
R1(config-if)# tunnel source ?interface
R1(config-if)# tunnel destination ?dest-ip
R1(config-if)# ip address ?virtual-ip ?mask

*dont forget default route on each GRE router*
```
- IKEv1 and IPSec tunnel configuration
	- Phase 1
	- Phase 2
	- combine it all
	- apply on interface
```
R1(config)# access-list ?number permit ip ?source ?destination
R1(config)# crypto isakmp policy ?priority
R1(config-isakmp)# encryption aes ?bits
R1(config-isakmp)# authentication ?method
R1(config-isakmp)# group ?number
R1(config)# crypto isakmp key ?password address ?IP-add-isakmp-terminate-at

R1(config)# crypto ipsec transform-set ?name-tag ?transform-encryption-type ?bits ?message-authentication-code-type

R1(config)# crypto map ?name ?priority ipsec-isakmp
R1(config-crypto-map)# set peer ?peer-IP-add
R1(config-crypto-map)# set pfs ?group
R1(config-crypto-map)# set security-association lifetime second ?second
R1(config-crypto-map)# set transform-set ?ipsec-name-tag
R1(config-crypto-map)# match address ?access-list

R1(config-if)# crypto map ?crypto-map-name

*source and destination can't be NAT'ed when going through hub and spoke, so update NAT acl to deny it hub to spoke or vice versa first*
*don't forget default route on hub/spoke router*
```