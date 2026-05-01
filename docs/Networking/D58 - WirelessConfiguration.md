---
tags:
  - CCNA
---

#### WLC initial setup
- terminate autoinstall
	- no automatically download config from TFTP server
- set name and admin password
- enable LAG
- set IP for management interface 
	- virtual interface in WLC
- set virutal gateway
	- WLC communicate with wireless client
- set multicast IP
	- forwarding traffic to AP
- set network info for initial setup
	- SSID
	- no dhcp bridging
	- allow static IP
	- no radius server 
- set country code same as device regulatory domain
- enable b/a/g/Auto-RF
- set NTP server info
#### WLC Port
- service port
	- dedicated out of band management port
- distribution system port
	- standard network port connected to distribution system(wired network) used for data traffic
- console port
	- standard console port RJ45/USB
- redundancy port
	- connect to another WLC to form HA pair
#### WLC Interface
- management interface
	- for management traffic(access/manage WLC)
	- for AP communicate with WLC(via CAPWAP)
- redundancy management interface
	- used to connect to and manage standby WLC
- virtual interface
	- only for internal communication between WLC and wireless client
	- DHCP relay, web auth redirect, mobility management
	- *like internal ip-helper address build in interface*
- service port interface
	- for out of band management
- dynamic interface
	- used to map wlan to vlan
#### CPU ACL
- used to limit access to CPU of the WLC via telnet/ssh, http/https, retrieve snmp info from wlc and etc
#### Config Command
- set option 43 on dhcp config
```
SW1(dhcp-config)# option 43 ip ?wlc-IP-Address

*might needed if capwap discovery msg won't reach the WLC due to diff subnet*
```