---
tags:
  - CCNA
---

#### Classification
- organizes traffic(packet) into traffic classes(categories)
	- which traffic to give priority to
- method:
	- ACL
		- permit traffic
	- NBAR
		- deep packet inspection L3 -> L7
	- L2/L3 header
		- PCP in 802.1Q tag
		- DSCP in IP header 
#### PCP/COS
- works in trunk/access voice VLAN link only
- usage defined in 802.1p
- 2^3 = 8 possible marking value
```markdown
|  value  |  Traffic type  |
|---------|----------------|
|    0    | Best effort    | <--- default
|    3    | critical apps  |
|    4    | video          |
|    5    | voice          |
```
- IP phone call signal = 3, actual voice = 5
#### DSCP&ECN/TOS
- previously it was 3 bit IPP and 5 bit unused
- standard IPP marking similar to PCP
- current one 6 bit DSCP and 2 bit ECN
-  2^6 = 64 possible marking value
- standard DSCP marking
	- DF 
		- best effort
		- DSCP marking = 0
	- EF
		- low loss/latency/jitter (voice)
		- DSCP marking = 46
	- AF
		- set of 12 standard marking
		- 4 traffic class
			- higher value indicate higher priority
		- 3 drop precedence
			- higher value more chance to drop during congestion
	- CS 
		- set of 8 standard marking(backward compability with IPP)
#### AF value
- AFxy, where x = class and y = drop precedence
```markdown
|-----------------------|
|          DSCP         |
|-----------------------|
| 32| 16| 8 | 4 | 2 | 1 | <--- DSCP value
|-----------------------|
|     x     |   y   |   | <--- 1 bit unused(set to 0)
|-----------------------|
| 4 | 2 | 1 | 2 | 1 | 0 | <--- AF x=class, y=precedence
------------------------
```
- example 
	- AF11 = DSCP10(8+2)
	- AF23 = DSCP22(16+4+2)
- formula convert AF to DSCP
	- 8x+2y
#### CS value
- CSx, where x = value
```markdown
|-----------------------|
|          DSCP         |
|-----------------------|
| 32| 16| 8 | 4 | 2 | 1 | <--- DSCP value
|-----------------------|
|     x     |           | <--- 3 bit unused(set to 0)
|-----------------------|
| 4 | 2 | 1 | 0 | 0 | 0 | <--- CS x=value
------------------------
```
- example
	- CS1 = DSCP8
	- CS7 = DSCP56(8+16+32)
- formula covert CS to DSCP
	- 8x
#### Trust Boundaries
- define where devices trust/don't trust QoS marking of received messages
- trusted, forward without changing marking
- aren't trusted, change marking according to configured policy
#### Queing/Congestion Management
- QoS use multiple queues so it can place traffic in appropriate queue
- device forward one frame at time, so scheduler decide queue traffic forwarded next
- process inside router:
	1) received ingress traffic
	2) perform routing, etc
	3) classification
	4) queuing
	5) scheduling
	6) transmission (one at a time)
- scheduling method:
	- round-robin
		- taken from each queue in order
	- weighted
		- more data taken from high priority queue each time scheduler reach that queue
	- CBWFQ
		- using weighted round-robin and each queue get percentage of interface bandwidth during congestion
- LLQ
	- scheduler always take next packet from this queue until empty
	- reduce delay for voice/video  traffic
#### Shaping/Policing
- tool to control traffic sent/received
- shaping 
	- buffer traffic in queue if traffic reach configured rate
- policing
	- drop traffic if traffic reach configured rate
	- burst traffic allowed for short time(configurable)
#### Show Command
```
R1(config)# show class-map
R1(config)# show policy-map
```
#### Config Command
- configure QOS
	- identify kind of traffic to apply special treatment to
	- specify what kind of treatment we want to give
	- apply the policy to the interface
```
R1(config)# class-map ?name
R1(config-cmap)# match dscp ?marking-value
or
R1(config-cmap)# match protocol ?protocol
```

```
R1(config)# policy-map ?name
R1(config-pmap)# class ?class-map-name
R1(config-pmap-c)# set ip dscp ?AFxy-class (marking traffic)
R1(config-pmap-c)# priority percent ?bandwidth-value (for LLQ)
or
R1(config-pmap-c)# bandwidth percent ?bandwidth-value
```

```
R1(config-if)# service-policy ?output/input ?policy-name
```