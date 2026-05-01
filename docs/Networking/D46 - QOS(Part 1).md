---
tags:
  - CCNA
---

#### IP Phone
- traditional phone use PSTN/POTS
- IP phone use VoIP enable call over internet
- have internal 3-port switch
	- uplink to external switch
	- downlink to pc
	- connected internally to itself
- recommended to have separate vlan for QOS
#### POE
- allow PSE provide power to PD over ethernet cable
- PSE received AC power from outlet, coverts to DC power and supplies that power to PD
- has process to determine how much power PD need
	- PSE sent low signal, monitor response and determine power PD need
	- if PD need power PSE supplies it
	- PSE continue to monitor PD supply required amount power
- power policing can be configured to prevent PD taking much power
```markdown
|    Name      |   Standard  | watt/wire |
|--------------|-------------|-----------|
|  Cisco ILP   |      -      |   7/2     |
|    POE       |   802.3af   |   15/2    |
|    POE+      |   802.3at   |   30/2    |
|    UPOE      |   802.3bt   |   60/4    |
|    UPOE+     |   802.3bt   |   100/4   |
```
#### QOS
- used to manage:
	- bandwitdh
		- overall capacity of link(bits/sec)
	- delay
		- amount time for traffic from source to destination or/and return (one-way/two-way)
	- jitter
		- variation in one-way delay between packets sent by same apps
		- jitter buffer provide fixed delay to audio packets
	- loss
		- percentage of packet sent that not reach destination
 - recommended interactive audio quality:
	 - one-way delay < 150ms
	 - jitter < 30ms
	 - loss < 1%
#### QOS Queuing
- message place in queue if network device receives faster than it can forward
- message in queue forwarded in FIFO manner
- if queue full packet will be dropped(tail drop)
#### TCP global synchronization
- process:
	- tail drop, tcp sliding window decrease data transfer rate
	- queue almost empty, sliding window increase data transfer rate
	- queue full, tail drop, repeat (this cause all TCP connection sync in wave form)
- solution to prevent tail drop if queue reach certain level :
	- RED 
		- randomly drop packet from select TCP flow
		- specific flow will reduce window size
	- WRED 
		- allow control which packet are dropped depend on traffic class
#### Show Command
```
SW1# show power inline - view poe info
```
#### Config Command
- configure voice vlan on switch connected by IP phone
```
SW1(config-if)# switchport voice vlan ?vlan-number

*port considered as access even if it's have another vlan + one voice vlan on it*
```
- configure power policing(both send syslog)
```
SW1(config-if)# power inline police action err-disable
*too much power = err-disable the port*
or

SW1(config-if)# power inline police action log
*too much power = restart the port*
```