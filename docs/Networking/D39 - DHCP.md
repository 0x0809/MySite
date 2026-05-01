---
tags:
  - CCNA
---

#### DHCP
- used to allow host automatically learn network configuration such IP address, subnet, default gateway dns server and etc
- IP address leased to clients temporarily(till expired/released)
- process (DORA)
	- discover ->
		- sent by host asking dhcp server
	- offer <-
		- reply by server offering IP for lease
	- request ->
		- request by host to use IP offered
	- acknowledge <-
		- inform client you may use the IP now

- *aside from released msg, all msg sent by client always brodcast and BootP flags used to tell server either reply in broadcast/unicast*
- *dhcp server check if that ip available before offering them*
#### DHCPv6
- process based on flag, either SLACC/Stateless/Stateful
- RA/RS message sent to router first then DHCPv6 decided by flag set on router on connected interface
- process:
	- router solicitation ->
		- sent by client to begin process obtain IPv6
	- router advertisement <-
		- reply by router if M and O flag not set client use SLACC, if any flag set DHCPv6 process begin
	- DHCPv6 solicit ->
		- sent to all DHCPv6 server address 
	- DHCPv6 advertise <-
		- unicast sent by server inform it's present
	- request/information-request ->
		- client sent unicast msg request(M flag) or information-request(O flag)
	- reply <-
		- server reply with info needed
#### DHCP Relay
- allow router to forward broadcast dhcp message to remote dhcp server as unicast messages
#### Show Command
```
R1# show ip/ipv6 dhcp binding - view IP leased by router dhcp server
R1# show ip/ipv6 dhcp server statistic - view dhcp msges
R1# show ip/ipv6 dhcp pool
```
#### Config Command
- configure router as dhcpv4 server
	- exclude ip that won't be leased
	- create dhcp pool
		- network address for lease
		- dns-server
		- domain-name
		- default-router(gateway)
		- lease time (days, hours, minutes)

```
R1(config)# ip dhcp excluded-address ?start-ip ?end-ip
R1(config)# ip dhcp pool ?name
R1(dhcp-config)# network ?network-ip/subnet
R1(dhcp-config)# dns-server ?ip-address
R1(dhcp-config)# domain-name ?name
R1(dhcp-config)# default-router ?default-gateway-ip
R1(dhcp-config)# lease ?duration-time
```
- configure relay agent
```
R1(config-if)# ip helper-address ?dhcp-server-ip

*make sure router have route to the dhcp-server address*
```
- configure router as stateless DHCPv6 server (SLACC + DHCPv6)
	- create dhcp pool
		- dns-server
		- domain-name
```
R1(config)# ipv6 unicast-routing
R1(config)# ipv6 dhcp pool ?name
R1(config-dhcpv6)# dns-server ?ip-add
R1(config-dhcpv6)# domain-name ?name

R1(config)# int ?interface-id
R1(config-if)# ipv6 dhcp server ?name
R1(config-if)# ipv6 nd other-config-flag
```
- configure router as stateful DHCPv6 server (DHCPv6)
	- create dhcp pool
		- address prefix
		- dns-server
		- domain-name
```
R1(config)# ipv6 unicast-routing
R1(config)# ipv6 dhcp pool ?name
R1(config-dhcpv6)# address prefix ?prefix/prefix-length lifetime infinite infinite
R1(config-dhcpv6)# dns-server ?ip-add
R1(config-dhcpv6)# domain-name ?name

R1(config)# int ?interface-id
R1(config-if)# ipv6 dhcp server ?name
R1(config-if)# ipv6 nd managed-config-flag
```