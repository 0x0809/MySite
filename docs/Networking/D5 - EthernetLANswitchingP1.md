---
tags:
  - CCNA
---

#### Switching?
- process of transferring data from one device to another within same network/different network using switch
#### Ethernet Frame
- Preamble
	-  7 bytes (56 bit)
	- 10101010 * 7
	- allow devices to synchronize receiver clocks
- SFD
	- 1 byte (8 bit)
	- 10101011
	- mark end of preamble and start of rest frame
- Destination & Source
	- 6 byte (48bit)
	- MAC address of devices received/send the frame
- Type/Length
	- 2 byte (16 bit)
	- val <= 1500 indicate length
	- val >= 1536 indicate type
		- IPv4 - 0x0800 (2048 decimals)
		- IPv6 - 0x86DD (34525 decimals)
		- ARP - 0x0806
- FCS
	- 4 byte (32 bit)
	- detects corrupted data by running Cyclic Redundancy Check algorithm over the received data
#### MAC Address
- 6 byte physical address assigned to device when it is made
- also called Burned in Address(BIA) (permanent value)
- globally unique 
	- first 3 byte is Organizationally Unique Identifier unique to organization
	- last 3 byte are unique to device it self
- written in 12 hexadecimal
#### Frame
- unicast frame
	- destined for single target
	- unknown unicast frame
		- switch does not know the destination port
		- frame is flooded to all ports
	- known unicast frame
		- switch know the destination port
		- frame is forwarded to that destination