---
tags:
  - CCNA
---

#### Triad
- Confidentiality
	- only authorized user can access the data
- Integrity
	- data should be correct and authentic not tampered by unauthorized user
- Availability
	- network/system should be accessible to authorized user
#### Security Terms
- vulnerability
	- potential weaknesses
- exploit
	- something that can be used to exploit vulnerability
- threat
	- potential of vulnerability to be exploited
- mitigation
	- something that can protect against treat
- example:
	*windows is vulnerability, stone is exploit and throwing the stone to the windows is threat*
#### common attack
- denial of service
	- attack that making service unavailable
	- common attack
		- TCP SYN flooding, attacker sent SYN msg but never sent ACK thus making the connection incomplete and making TCP table full, others no longer able to reach the service
- spoofing
	- attack that use fake source address(L2/L3)
	- common attack
		- DHCP exhaustion, sending dhcp request with spoof address making DHCP pool full
- reflection/amplification
	- attack that making service unavailable
	- attack that send  spoof source address traffic to reflector(server) making it reply to target IP address
	- amplification happened when large amount traffic sent by reflector
- mitm
	- attack threaten confidentiality and integrity
	- attacker places himself in between source and destination eavesdrop/modify traffic
	- common type
		- dhcp poisoning, where spurious dhcp server act as fake default gateway by sending dhcp offer first to the host making it as default gateway
		- arp poisoning, pc sent gratuitous arp so that all traffic must direct to it first before going to gateway
- reconnaissance
	- information gathering for future attack
- malware
	- harmful programs that can infect computer
	- type
		- viruses - spread when executed
		- worms - spread on their own
		- trojan horse - disguise as legit software
- Social Engineering
	- involve psychological manipulation making target reveal confidential info/perform action
	- type
		- Phising - fraudulent that appear legit
			- spear phising
			- whaling 
			- vishing(voice)
			- smishing(sms)
		- watering hole - compromise site victim frequently visit
		- tailgating - enter restricted area by follow authorized person
- password-related attack
	- guessing
	- dictionary
	- brute force
#### MFA
- proving identity using
	- something you know - password/pin
	- something you have - devices
	- something you are - biometric
#### Digital cert
- proving identity of the cert holder usually used for website
- CSR sent to CA to generate and sign the cert
#### AAA
- framework for control and monitor user computer system
- authentication
	- process verifying user identity
- authorization
	- process granting user access/permission
- accounting
	- process recording user activities
- two protocol
	- RADIUS 
		- UDP 1812/1813
		- open standard
		- only encrypt password
		- Authentication and Authorization function combined
	- TACACS+
		- TCP 49
		- cisco
		- encrypt all data coms between devices
		- separate AAA function more clearly
#### Security program element
- user awareness
	- program to make employee aware of potential threat/risk
- user training
	- program to train/educate user in formal/mandatory fashion
- physical access control
	- only allow authorized user into protected area