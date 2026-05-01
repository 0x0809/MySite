---
tags:
  - CCNA
---

#### what is it?
- Layer 2 discovery protocol share and discover info about neighbor devices
#### CDP
- cisco proprietary protocol
- enabled on cisco devices by default
- message multicast to address 0100.0CCC.CCCC
	- every 60 second(timer)
	- hold time 180 second(miss 3 msg, info removed)
	- not forwarded between devices
#### LLDP
- standard protocol 802.1AB
- disabled on cisco devices by default
- message multicast to address 0180.C200.000E
	- every 30 second(timer)
	- hold time 120 second(miss 4 msg, info removed)
	- not forwarded between devices
*we can enable CDP and LLDP at the same time*
#### Show Command
```
R1# show cdp/lldp - view timer,version
R1# show cdp/lldp traffic - view msg traffic tx/rx
R1# show cdp/lldp interface - view timer/version/status on interface
R1# show cdp/lldp neighbors - view table(neighbor info)
R1# show cdp/lldp neighbors detail - view neighbor device details info
R1# show cdp/lldp entry ?device-name - view specific neighbor device details info
```
#### Config Command
- enable cdp globally
```
R1(config)# cdp run
```
- enable cdp on interface
```
R1(config-if)# cdp enable
```
- set cdp timer/holdtime
```
R1(config)# cdp ?timer/holdtime ?seconds
```
- enable lldp globally
```
R1(config)# lldp run
```
- enable lldp on interface
```
R1(config-if)# lldp transmit
R1(config-if)# lldp receive
*apply both so it can sent/receive*
```
- set lldp timer/holdtime/reinitialization
```
R1(config)# lldp ?timer/holdtime/reinit ?seconds
```