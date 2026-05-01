---
tags:
  - CCNA
---

#### Duplex
- Half - device cannot send/receive data at same time
- Full - device can send and receive data at same time
#### LAN Hubs
- works at layer 1 and only flood packet
- have one huge collision domain
	- use CSMA/CD
		- Carrier Sense Multiple Access with Collision Detection
		- Listen to collision domain until no device send data before sending data
		- send jam signal info to others if collision happened
		- each device will be in random timeout before send frame again
#### Switch
- works at layer 2
- each segment/ports have their own collision domain
#### Speed/Duplex Autonegotiation
- switch interfaces advertise their capabilities to neighbor
- negotiate best speed/duplex setting they capable
- if autonegotiation fail
	- device will sense speed neighbor operating at
		- if fail will use slowest supported speed
	- if speed is 10/100 switch will use half duplex
	- if speed is 1000 or greater will use full duplex
- *speed missmatch = both interface  go down*
- *duplex missmatch = collision happen*
#### Interface Errors
- Runts - frame smaller than min size(64 bytes)
- Giants - frame larger than max size(1518 bytes)
- CRC - frame failed CRC check (in FCS trailer)
- Frame - frame that have incorrect format (due to error)
- Input error - total various counters(above four)
- Output error - frame switch tried to send but failed
#### Show Command
```
SW1# show ip interface brief - view IP-Add, interface layer 1 and 2 status
SW1# show interfaces status - view switch desc and layer 1(speed/duplex)
SW1# show interfaces ?interface - view layer 1, 2 and some 3 info
```
#### Config Command
- set switch L1 speed
```
SW1(config-if)#speed ?auto/value 
```
- set switch L1 duplex
```
SW1(config-if)#duplex ?auto/half/full
```
- set switch interface description
```
SW1(config-if)# description ?text
```