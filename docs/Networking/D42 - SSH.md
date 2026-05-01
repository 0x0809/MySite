---
tags:
  - CCNA
---

#### L2 Switch Management IP
- IP address that configured on L2 switch SVI for management purpose via telnet/ssh 
#### Telnet
- protocol to remotely access CLI of remote host
- don't have encryption only authentication
#### SSH
- develop to replace less secure protocol telnet
- run version 1.99 if it's support v1 and v2
- have both authentication and encryption
#### Cisco IOS
- NPE(no payload encryption)
	- images have restrictions on encryption technologies
	- do not support cryptographic such as SSH
- K9
	- support ssh encryption
#### Show Command
```
SW1# show version - view device ios info
SW1# show ip ssh - view ssh info
```
#### Connection Command
```
telnet ip-address

ssh -l username ip-address
or
ssh username@ip-address
```
#### Config Command
- configure console port security
	- set password
	- tell device to ask user enter configured password
	- automatically log user out
```
R1(config)# line console 0
R1(config-line)# password ?password
R1(config-line)# login
R1(config-line)# exec-timeout ?min ?sec 

*login local - if username/password configured on device*
```
- configure username and password on device
```
R1(config)# username ?username secret ?password
```
- configure management IP on switch
	- assign IP address to SVI
	- assign default-gateway 
```
SW1(config)# interface ?vlan
SW1(config-if)# ip address ?ip ?netmask
SW1(config-if)# no shut
SW1(config)# ip default-gateway ?router-ip
```
- configure telnet
	- set secret(compulsory)
	- set username/password on device
	- create access-list(optional)
	- enter which vty line to setup
	- ask user to use configured username/password on device
	- automatically log user out
	- allow telnet connection
	- apply acl(optional)
```
SW1(config)# enable secret ?password
SW(config)# username ?username secret ?password
SW(config)# access-list 1 permit host ?host-ip-add
SW(config)# line vty 0 15
SW(config-line)# login local
SW(config-line)# exec-timeout ?min ?sec
SW(config-line)# transport input telnet
SW(config-line)# access-class 1 in
```
- create FQDN and rsa key for ssh
	- create domain name for FQDN(hostname + domain name)
	- generate rsa key(SSHv2 >768 bits)
```
SW(config)# ip domain name ?domain-name
SW(config)# crypto key generate rsa
```
- remove rsa key for ssh
```
SW(config)# crypto key zeroize rsa
```
- configure ssh
	- set secret(compulsory)
	- set username/password on device
	- create access-list(optional)
	- enter which line to configure ssh
	- ask user to use configured username/password on device
	- automatically log user out
	- allow ssh connection
	- apply acl(optional)
```
SW1(config)# enable secret ?password
SW1(config)# username ?username secret ?password
SW1(config)# access-list 1 permit host ?host-ip-add
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# exec-timeout ?min ?sec
SW1(config-line)# transport input ssh
SW1(config-line)# access-class 1 in
```