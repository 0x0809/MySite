---
tags:
  - CCNA
---

#### Formula
- To subnet a network into number of equal size(host)
	- 2^x where x = number of borrowed bits from host bit 
- To subnet a network into number of host per subnet 
	- 2^n - 2 where n = number of host bits
#### Identify the subnet
- Basically just find network address for that host IP
```
Find what subnet the host (192.168.5.57/27) belongs to:

1)identify the network bits
    192.168.5.001|11001
2)change the host bit to 0's
    192.168.5.001|00000
4)there you have it 192.168.5.57 belongs to subnet 192.168.5.32/27
```
#### Tips
- just use fingers and understand formula above
```
    | 2 | 4 | 8 | 16 | 32 | 64 | 128 | ....
bit   1   2   3   4    5    6     7    ....

each section represent network/host bits
```