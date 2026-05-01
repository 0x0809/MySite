---
tags:
  - CCNA
---

#### Wireless Network
- works like hub; half duplex
	- use CSMA/CA to avoid collision
		- frame assembled
		- listen/wait until channel is free before send data
			- transmitting device sent RTS and wait for CTS
		- transmit frame
- use two main band(frequency range)
	- 2.4 Ghz
		- overlapping channel
		- non overlap at channel 1,6 and 11
		- use honeycomb pattern to provide complete coverage w/o interference
	- 5 Ghz
		- non overlapping channel
#### Signal related terms
- absorption
	- signal pass some material
- reflection
	- signal bounce off material
- refraction
	- signal wave bend entering medium(speed change)
- diffraction
	- signal encounter obstacle(create blind spots)
- scattering
	- material cause signal scatter in all direction
#### Radio Frequency
- amplitude
	- maximum strength of electric fields
- frequency
	- measurement number of up/down cycles per given unit of time
	- measured in hertz(one cycle up->down)'
#### 802.11 standard
```markdown
| Standard | Frequency       | Speed      |
|----------|-----------------|------------|
| 802.11   | 2.4ghz          | 2mbps      |
| 802.11b  | 2.4ghz          | 11mbps     |
| 802.11a  | 5ghz            | 54mbps     |
| 802.11g  | 2.4ghz          | 54mbps     |
| 802.11n  | 2.4/5ghz        | 600mbps    |
| 802.11ac | 5ghz            | 6.93gbps   |
| 802.11ax | 2.4/5/6 ghz     | 4 * ac     |
| 802.11be | 2.4/5/6 ghz     | 46gbps     |
```
#### Service Sets
- group of wireless network devices
- device in service set share same SSID
	- human readable name
	- not have to be unique
- main type:
	- independent
		- IBSS
			- wireless device connect directly without AP
			- called ad-hoc network
	- infrastructure
		- BSS
			- client/station connect to each other via AP
			- unique BSSID(wireless mac) used to identify AP
			- signal around AP called BSA
		- ESS
			- create larger wireless coverage by connecting many AP to switch
			- use same SSID
			- each AP use unique BSSID
			- use diff channel to avoid interference
			- roaming when moving between AP
	- mesh
		- MBSS
			- connecting each AP together via wireless
			- Mesh AP use two radio
				- provide BSS to wireless client
				- backhaul network to bridge AP to AP
			- AP connected to wired network call RAP
			- Mesh AP connected via wireless call MAP
#### Distribution System
- in 802.11 upstream to wired network called DS
- usually map to specific vlan
#### Additional AP operational Mode
- repeater
	- extend range of BSS
- workgroup bridge(WGB)
	- operate as wireless client of another AP
	- connect wired device to wireless network
- outdoor bridge
	- used to connect network over long distances
	- use specialized direction focused antenna