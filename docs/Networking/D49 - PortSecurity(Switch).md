---
tags:
  - CCNA
---

#### Purpose
- allow control source MAC allowed to enter the switchport
- action taken if unauthorized MAC enter the port
#### Violation mode
- determine what the switch will do if unauthorized frame enter the port
- shutdown(default)
	- shutdown port put in err-disable state
	- generate syslog/snmp
	- counter 1
- restrict
	- discard traffic
	- generate syslog/snmp
	- counter incremented by 1
- protect
	- discard traffic
	- interface not disabled
	- counter not incremented
#### Secure MAC address aging type
- absolute(default)
	- MAC is removed after timer expires
- inactivity
	- timer start but reset every time frame from secure MAC is received
#### Show Command
```
SW1# show port-security interface ?interface - view port security config on interface
SW1# show port-security - view summary of enabled port security
SW1# show mac address-table secure - view secure mac
SW1# show port-security address - view secure mac
```
#### Config Command
- enable port security on switch port
```
SW1(config-if)# switchport port-security

*only allowed on access/trunk*
```
- change violation mode
```
SW1(config-if)# switchport port-security violation ?mode
```
- change aging type
```
SW1(config-if)# switchport port-security aging type ?type
```
- change aging time
```
SW1(config-if)# switchport port-security aging time ?time
```
- set static mac address
```
SW1(config-if)# switchport port-security mac-address ?mac-address

*wont age out if aging static disabled*
```
- enable aging static
```
SW1(config-if)# switchport port-sercurity aging static
```
- set sticky MAC
```
SW1(config-if)# switchport port-security mac-address sticky

*wont age out*
*can also set current dynamically learned MAC to sticky MAC*
```
- set maximum mac allowed on switchport
```
SW1(config-if)# switchport port-security maximum ?number
```
#### Clear Command
- clear secure mac address from port security mac entry
```
SW1# clear port-security ?all/configured/dynamic/sticky
```