---
tags:
  - CCNA
---

#### IPv4 Address
- consist of 4 octect(group of 8 bits each) which is series of 32 bits
- prefix/subnetmask tells which the network and host portion
#### Decimals/Base 10/0d
- 3294
	- 3 x 10^3
	- 2 x 10^2
	- 9 x 10^1
	- 4 x 10^0
#### Hexadecimals/Base 16/0x
- CDE
	- C x 16^2 = 12 x 256
	- D x 16^1 = 13 x 16
	- E x 16^0 = 14 x 1
#### Binary/Base 2/0b
- 192 
	- 1 x 2^7 = 128
	- 1 x 2^6 = 64
	- 0 x 2^5
	- 0 x 2^4
	- 0 x 2^3
	- 0 x 2^2
	- 0 x 2^1
	- 0 x 2^0
#### IP Address Class
- A (127 used for loopback)
	- first octet leading bits 0xxx xxxx
	- numeric range 0 - 127
	- prefix is /8 so 2^7 network
	- netmask 255.0.0.0
- B
	- first octet leading bits 10xx xxxx
	- numeric range 128 - 191
	- prefix is /16 so 2^14 network
	- netmask 255.255.0.0
- C
	- first octect leading bits 110x xxxx
	- numeric range 192-223
	- prefix is /24 so 2^21 network
	- netmask 255.255.255.0
- D (multicast use)
	- first octect leading bits 1110 xxxx
	- numeric range 224 - 239
- E (experimental use)
	- first octect leading bits 1111 xxxx
	- numeric range 240 - 255
#### Addresses
- Network
	- host portion of the address bits is all 0's
	- cannot assigned to a host
- Broadcast
	- host portion of the address bits is all 1's
	- cannot assigned to a host