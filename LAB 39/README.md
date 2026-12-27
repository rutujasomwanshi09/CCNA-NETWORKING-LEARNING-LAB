# LAB 39 – OSPF Configuration Using Cisco Packet Tracer

## Overview
This lab demonstrates single-area OSPFv2 dynamic routing across three Cisco 2911 routers connected in a triangular topology. Each router serves a separate LAN. OSPF exchanges routing information and calculates shortest paths using the SPF algorithm.

## Table of Contents
- [Objectives](#objectives)
- [Topology](#topology)
- [IP Addressing](#ip-addressing)
- [Router Configuration](#router-configuration)
- [Verification](#verification)
- [Expected Results](#expected-results)

## Objectives
- Configure OSPF process 11 in backbone Area 0.
- Assign unique router IDs and advertise directly connected networks.
- Verify neighbor adjacencies, learned routes and inter-LAN connectivity.
- Observe dynamic rerouting when an inter-router link fails.

## Topology
```text
                    PC1 — SW1
                  192.168.30.0/24
                         |
                        R3
                       /  \
       10.10.10.0/30  /    \ 30.30.30.0/30
                     R1----R2
                    / 20.20.20.0/30 \
               SW0—PC0              SW2—PC2
           192.168.10.0/24       192.168.20.0/24
```

## IP Addressing

### Router interfaces
| Router | Connected network / peer | IP address | Subnet mask |
|---|---|---|---|
| R1 | LAN | 192.168.10.1 | 255.255.255.0 |
| R1 | R3 | 10.10.10.1 | 255.255.255.252 |
| R1 | R2 | 20.20.20.1 | 255.255.255.252 |
| R2 | LAN | 192.168.20.1 | 255.255.255.0 |
| R2 | R1 | 20.20.20.2 | 255.255.255.252 |
| R2 | R3 | 30.30.30.1 | 255.255.255.252 |
| R3 | LAN | 192.168.30.1 | 255.255.255.0 |
| R3 | R1 | 10.10.10.2 | 255.255.255.252 |
| R3 | R2 | 30.30.30.2 | 255.255.255.252 |

Physical interface names are not visible in the screenshot. Verify them using `show ip interface brief` and assign the above addresses to the corresponding connected interfaces before configuring OSPF. Example interface setup (assuming G0/0 is R1's LAN port):
```cisco
enable
configure terminal
interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
```
Repeat for each connected interface using its actual name and address from the table.

### PC configuration
Configure each PC under Desktop > IP Configuration.

| PC | IP address | Subnet mask | Default gateway |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

### OSPF parameters
| Router | Process ID | Router ID | Area |
|---|---|---|---|
| R1 | 11 | 1.1.1.1 | 0 |
| R2 | 11 | 2.2.2.2 | 0 |
| R3 | 11 | 3.3.3.3 | 0 |

## Router Configuration

### Router 1
```cisco
enable
configure terminal
router ospf 11
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.10.10.0 0.0.0.3 area 0
 network 20.20.20.0 0.0.0.3 area 0
exit
end
write memory
```

### Router 2
```cisco
enable
configure terminal
router ospf 11
 router-id 2.2.2.2
 network 192.168.20.0 0.0.0.255 area 0
 network 30.30.30.0 0.0.0.3 area 0
 network 20.20.20.0 0.0.0.3 area 0
exit
end
write memory
```

### Router 3
```cisco
enable
configure terminal
router ospf 11
 router-id 3.3.3.3
 network 192.168.30.0 0.0.0.255 area 0
 network 10.10.10.0 0.0.0.3 area 0
 network 30.30.30.0 0.0.0.3 area 0
exit
end
write memory
```

### Command explanation
| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `router ospf 11` | Start local OSPF process 11 |
| `router-id` | Set a unique OSPF router identifier |
| `network ... area 0` | Enable OSPF on matching interfaces in Area 0 and advertise their networks |
| `0.0.0.255` | Wildcard mask for /24 |
| `0.0.0.3` | Wildcard mask for /30 |
| `write memory` | Save running configuration |

OSPF process IDs are locally significant; they do not have to match between routers. Router IDs must be unique.

## Verification
Run on each router in privileged EXEC mode:
```cisco
show ip interface brief
show ip ospf
show ip ospf neighbor
show ip ospf interface brief
show ip route ospf
show ip protocols
show ip ospf database
```

### End-to-end connectivity
From PC0:
```text
ping 192.168.10.1
ping 192.168.20.10
ping 192.168.30.10
tracert 192.168.30.10
```
From PC1:
```text
ping 192.168.10.10
ping 192.168.20.10
```
From PC2:
```text
ping 192.168.10.10
ping 192.168.30.10
```

## Expected Results
| Router | Expected neighbors | Remote LAN routes (OSPF code O) |
|---|---|---|
| R1 | 2.2.2.2, 3.3.3.3 | 192.168.20.0/24, 192.168.30.0/24 |
| R2 | 1.1.1.1, 3.3.3.3 | 192.168.10.0/24, 192.168.30.0/24 |
| R3 | 1.1.1.1, 2.2.2.2 | 192.168.10.0/24, 192.168.20.0/24 |

Neighbor adjacencies should reach FULL on the two-router links. All PCs should communicate after convergence. The triangular topology provides an alternate path if one inter-router link fails. Actual routing and ping outputs must be verified in Packet Tracer; the screenshot does not include these outputs.

## Key Learning Outcomes
OSPFv2, link-state routing, SPF, router IDs, wildcard masks, backbone area, neighbor adjacencies, routing table verification and redundancy.

## Author
Rutuja Somwanshi 
CCNA Networking Labs
