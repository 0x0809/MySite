---
tags:
  - CCNA
---

#### Subnetting?
- process of dividing single IP into small networks for efficient IP address usage
#### CIDR
- allow larger network to be split into smaller subnet by calculating which prefix suitable for the host
- basically use 2^n - 2 where n is number of host bit to find usable address
```
 256 | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
 /24 --------------------------------> /32
```
- We have IP 192.168.0.0/24
- lets say you need 50 usable IP so  /26 prefix is the best
- 64 - 2 so it's 62 usable address
- Add that bits value to find next subnet:
	- Subnet 1 is 192.168.0.0
	- Subnet 2 is 192.168.0.64 
	- Subnet 3 is 192.168.0.128
- This way you will have faster way to find every info