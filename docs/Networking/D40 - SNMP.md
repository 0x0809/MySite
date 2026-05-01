---
tags:
  - CCNA
---

#### SNMP?
- used to monitor status of devices, make configuration changes and etc
- device type in SNMP
	- Managed devices
	- Network management system(NMS/SNMP server) 
- operations
	- managed devices notify NMS of events
	- NMS can ask managed devices current status
	- NMS can tell managed devices to change some config
- version
	- SNMPv1
		- original
	- SNMPv2c
		- allow NMS retrieve more info with single request
		- community stings(password) are used
	- SNMPv3
		- more secure version support encryption and authentication
#### SNMP component
- NMS
	- SNMP manager
		- software that interact with managed devices
	- SNMP application 
		- provide interface for net admin
- managed devices
	- SNMP agent
		- software that interact with snmp manager on NMS
	- Management information base(MIB)
		- structure that contain variables managed by SNMP
		- each variable identified with OID
#### SNMP OID
- organized in hierarchical structure that we can locate specific variable
#### SNMP Messages
- Read
	- Get (request value of an/multiple OID)
	- GetNext (request for OID)
	- GetBulk (efficient version of GetNext)
- write
	- set (request change variable value)
- Notification
	- Trap (unreliable notification)
	- Inform (acknowledge notification)
- Response
	- Response
#### Show Command
```
R1# show snmp - verify snmp configured
R1# show snmp community - verify snmp community
```

#### Config Command
- set snmp location/contact(optional info)
```
R1(config)# snmp-server contact ?text
R1(config)# snmp-server location ?text
```
- configure SNMP community strings
```
R1(config)# snmp-server community ?strings ?access-level(ro/rw)
```
- specify IP of NMS, version and community
```
R1(config)# snmp-server host ?nms-ip version 2c ?strings
```
- configure trap types to sent
```
R1(config)# snmp-server enable traps ?types
```