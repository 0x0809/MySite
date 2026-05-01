---
tags:
  - CCNA
---

#### Port Number/Session Multiplexing
- session
	- exchange of data between two/more communicating(temporary connection) devices
- destination port
	- identify application layer protocol
- source port
	- randomly selected by host
	- helps identify the session
- port number designated by IANA
	- well known
		- use for major protocols
		- 0 -1023
	- Registered 
		- must register to use it
		- 1024 - 49151
	- Ephemeral/private/dynamic
		- host source use this range
		- 49152 - 65535
#### Transmission Control Protocol functions
- connection oriented
	- connection established before data exchange
- provide reliable communication
	- destination host must acknowledge each TCP segment received
	- if not it will be resent
- provide sequencing
	- allow destination host to resemble segment in correct order
- provide flow control
	- destination host can tell source host to increase/decrease rate that data is sent
#### TCP Header
- source/destination port (16 bit each)
- sequence number (32 bit)
- acknowledgment number (32 bit)
- flag (1 bit each)
	- ACK
	- SYN
	- FIN
- window size (16 bit)
- checksum(16 bit)
#### Handshake
- Three-way (establish connection)
	- SYN -->
	- <--- SYN & ACK 
	- ACK -->
- Four-way (terminate connection)
	- FIN -->
	- <-- ACK
	- <-- FIN
	- ACK -->
#### Sequencing/Acknowledgment/Retransmission(both ways)
- host set random initial sequence number
- forward acknowledgment used to indicate next segment sequence number the host should receive
- if forward acknowledgment doesn't received by host it will resent
#### Window size
- acknowledging every segment is slow
- window size allow more data to be sent before acknowledgment is required
- sliding window used to adjust window size
#### User Datagram Protocol function
- not connection-oriented
	- data simply sent
- no reliable communication
	- no acknowledgment and no re-transmit mechanism
	- segment sent best-effort
- no sequencing
	- no mechanism to put segment in order
- no flow control
#### UDP Header
- source/destination port (16 bit)
- length (16 bit)
- checksum (16 bit)
#### Port Number
- TCP
	- FTP data (20)
	- FTP control (21)
	- SSH (22)
	- Telnet (23)
	- SMTP (25)
	- HTTP (80)
	- POP3 (110)
	- HTTPS (443)
- UDP
	- DHCP Server(67)
	- DHCP Client (68)
	- TFTP (69)
	- SNMP agent (161)
	- SNMP manager(162)
	- Syslog (514)
- TCP & UDP
	- DNS (53)