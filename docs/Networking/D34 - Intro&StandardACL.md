---
tags:
  - CCNA
---

#### ACL purpose
- filter packet  based on source/destination IP and L4 ports
- tells router to permit/discard specific traffic
#### How it's works?
- configured globally on router
- made up of access control entries(ACE)
- one ACL applied to an interface in or out bound
- router check packet against acl from top to bottom list
- if match any, action taken and all entries below ignored
#### Implicit deny
- packet doesn't match any entries in ACL at the end of list
- so make sure to permit all before end of list
#### Types
- standard
	- match based on source IP
	- should be applied as close to destination as possible
	- Numbered
		- 1-99 and 1300 - 1999
- Extended
	- match based on source/destination IP, L4 ports, etc
	- should be applied as close to source as possible because it's more specific
	- Numbered
		- 100 - 199 and 2000 - 2699
#### Show Command
```
R1# show access-lists - display all kind of ACL on router
R1# show ip access-lists - display IP ACL on router
```
#### Config Command
- configure standard numbered
```
R1(config)# access-list ?number ?permit/deny ?ip-add ?wildcard-mask
```
- configure standard named 
```
R1(config)# ip access-list standard ?name
R1(config-std-nacl)?entry-num ?deny/permit ?ip ?wildcard-mask
```
- configure description
```
R1(config)# access-list number remark ?description

or

R1(config-std-nacl)# remarks ?description
```
- apply ACL on an interface
```
R1(config-if)# ip access-group ?numbered/named-acl ?in/out
```