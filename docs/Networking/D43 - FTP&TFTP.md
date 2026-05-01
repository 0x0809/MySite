---
tags:
  - CCNA
---

#### Purpose
- industry standard protocol for file transfer over network
- client-server model
	- copy files from/to server
#### TFTP
- simple file transfer
	- no authentication/encryption
	- connectionless/no reliability(UDP)
- have software built-in reliability
	-  every TFTP data message is acknowledge
	- use lock-step communication alternately send message and wait for reply
- phases
	- connection
	- data transfer
	- connection termination
- TID
	- 1st message destination use udp port 69 but next message source port value is randomized
#### FTP
- file transfer with more function
	- use authentication but no encryption
	- can perform more complex task like navigate, add/remove, list file directories
- two type connection
	- FTP control
		- connection for send command and replies
	- FTP data
		- connection for transfer data
- FTP data connection mode
	- active 
		- server initiates TCP connection
	- passive 
		- client initiates TCP connection
		- firewall not allow outside device initiate conenction
	
#### IOS file system
- disk
	- storage device such as flash memory
	- store cisco ios
- opaque
	- for internal logical function/processes
- nvram
	- internal nvram
	- store config file
- network
	- represent external file system like FTP/TFTP
#### Show Command
```
R1# show file system
R1# show flash
```
#### File system Command
- copy file to device using ftp/tftp
```
R1# copy ?source: ?destination:
```
- delete file in device
```
R1# delete ?filepath(flash:file-name)
```
#### Config Command
- change boot system ios
```
R1(config)# boot system ?filepath(flash:file-name)
R1(config)# do write
```
- configure ftp username/password on device
```
R1(config)# ip ftp username ?username
R1(config)# ip ftp password ?password
```