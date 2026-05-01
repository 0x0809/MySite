---
tags:
  - CCNA
---

#### Syslog?
- used to log events such as changes with system, configuration and etc
- can be logs to
	- CLI
		- console line
		- vty line (telnet/ssh)
	- RAM
		- buffer
	- Syslog server(external)
- Message format
	- seq - order of msg
	- time stamp - time it's generated
	- facility - which process
	- severity - seriousness of event
	- mnemonic - short code for event
	- description - detailed info of event
- severity level
	- EA,CEW,NID
	- start from level 0 -> 7

```
R1# seq:time stamp: %facility-severity-Mnemonic:description
```
#### Show Command
```
R1# show logging - view syslog message in buffer/ram
R1# terminal monitor - display log in telnet/ssh session
```
#### Config Command
- change log level for console line(level 7 default)
```
R1(config)# logging console ?level
```
-  log to vty line
```
R1(config)# logging monitor ?level
```
- change log level and memory size for buffer
```
R1(config)# logging buffered ?size ?level
```
- log to external server
```
R1(config)# logging ?ip-add
or
R1(config)# logging host ?ip-add
```
- change log level for external server
```
R1(config)#logging trap ?level
```
- prevent logs from cutting typing line in vty line
```
R1(config)# line console 0
R1(config-line)# logging synchronous
```
- enable timestamp
```
R1(config)# service timestamps log ?datetime/uptime
```
- enable sequence number
```
R1(config)# service sequence-numbers
```