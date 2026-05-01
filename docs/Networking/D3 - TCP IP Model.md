---
tags:
  - CCNA
---

#### Protocols and Standards
- protocols is a set of rules defining how data should be communicated between devices over network
- standard is an agreed upon specification that describe how protocol/technology should work
#### TCP/IP model brief explaination
- Application
	- protocols for communication between application process; create and interpret data
- Transport 
	- provide end to end communication between application processes using port numbers
- Internet 
	- provided end to end communication between hosts  across network using IP addresses and routers
- Local Network
	- provide hop to hop delivery within local network using Mac addresses and switches
- Physical
	- send bits as electrical, optical or radio signals over the physical medium
#### Encapsulation & Decapsulation
- Encapsulation is process of adding additional header/trailer as the message move down the stack
- Decapsulation is process of removing that layer so application can process the data
#### Protocol Data Unit(PDU)
- Application - Data
- Transport - segment(TCP)/Datagram(UDP) header
- Internet - Packet header
- Local Network - Frame header/trailer
- Physical - Bits 