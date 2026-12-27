# LAB 40 – Multi-Area OSPF Configuration Using Cisco Packet Tracer

## Overview
Configure OSPFv2 across three areas using four Cisco 2911 routers, three Cisco 2960 switches and six PCs. R4 is the Area Border Router (ABR), connecting Area 0 to Areas 1 and 2.

## Table of Contents
- [Objectives](#objectives)
- [Topology](#topology)
- [IP Addressing](#ip-addressing)
- [Router Configuration](#router-configuration)
- [Command Reference](#command-reference)
- [Verification](#verification)
- [Learning Outcomes](#learning-outcomes)

## Objectives
- Configure IPv4 interfaces and multi-area OSPF using process ID 15.
- Establish OSPF adjacencies and exchange inter-area routes.
- Verify end-to-end connectivity across all three areas.

## Topology
```text
                   LAN 192.168.2.0/24
                       PC4 / PC5
                         SW2
                          R3
                          |
                  10.10.10.0/30 (Area 2)
                          |
                          R4 (ABR)
                         /  \
          Area 0        /    \       Area 1
      10.10.10.8/30    /      \  10.10.10.4/30
                      R1       R2
                      |         |
                     SW0       SW1
                   PC0/PC1   PC2/PC3
             192.168.1.0/24  192.168.3.0/24
```

## IP Addressing

### Router interfaces
| Router | Interface | IPv4 address | Subnet mask | Area |
|---|---|---|---|---|
| R1 | G0/0 | 10.10.10.10 | 255.255.255.252 | 0 |
| R1 | G0/1 | 192.168.1.1 | 255.255.255.0 | 0 |
| R2 | G0/0 | 10.10.10.6 | 255.255.255.252 | 1 |
| R2 | G0/1 | 192.168.3.1 | 255.255.255.0 | 1 |
| R3 | G0/0 | 10.10.10.2 | 255.255.255.252 | 2 |
| R3 | G0/1 | 192.168.2.1 | 255.255.255.0 | 2 |
| R4 | G0/0 | 10.10.10.9 | 255.255.255.252 | 0 |
| R4 | G0/1 | 10.10.10.5 | 255.255.255.252 | 1 |
| R4 | G0/2 | 10.10.10.1 | 255.255.255.252 | 2 |

### PC configuration
| PC | IP address | Subnet mask | Default gateway | Area |
|---|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 | 0 |
| PC1 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 | 0 |
| PC2 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 | 1 |
| PC3 | 192.168.3.20 | 255.255.255.0 | 192.168.3.1 | 1 |
| PC4 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 | 2 |
| PC5 | 192.168.2.20 | 255.255.255.0 | 192.168.2.1 | 2 |

Set these values under **Desktop → IP Configuration** on each PC. Switches require no additional configuration when using default access VLAN 1.

## Router Configuration

The following commands reconstruct the configuration from the topology, including interface setup. Run on the corresponding router CLI. If interfaces are already configured, start at `router ospf 15` from global configuration mode.

### R1 – Area 0

```cisco
enable
configure terminal
interface gigabitEthernet0/0
 ip address 10.10.10.10 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
router ospf 15
 router-id 1.1.1.1
 network 192.168.1.0 0.0.0.255 area 0
 network 10.10.10.8 0.0.0.3 area 0
end
write memory
```

### R2 – Area 1

```cisco
enable
configure terminal
interface gigabitEthernet0/0
 ip address 10.10.10.6 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet0/1
 ip address 192.168.3.1 255.255.255.0
 no shutdown
 exit
router ospf 15
 router-id 2.2.2.2
 network 192.168.3.0 0.0.0.255 area 1
 network 10.10.10.4 0.0.0.3 area 1
end
write memory
```

### R3 – Area 2

```cisco
enable
configure terminal
interface gigabitEthernet0/0
 ip address 10.10.10.2 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit
router ospf 15
 router-id 3.3.3.3
 network 192.168.2.0 0.0.0.255 area 2
 network 10.10.10.0 0.0.0.3 area 2
end
write memory
```

### R4 – Area Border Router

```cisco
enable
configure terminal
interface gigabitEthernet0/0
 ip address 10.10.10.9 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet0/1
 ip address 10.10.10.5 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet0/2
 ip address 10.10.10.1 255.255.255.252
 no shutdown
 exit
router ospf 15
 router-id 4.4.4.4
 network 10.10.10.8 0.0.0.3 area 0
 network 10.10.10.4 0.0.0.3 area 1
 network 10.10.10.0 0.0.0.3 area 2
end
write memory
```

## Command Reference
| Command | Purpose |
|---|---|
| `router ospf 15` | Starts local OSPF process 15. |
| `router-id` | Sets a unique 32-bit OSPF router identifier. |
| `network ... area ...` | Enables OSPF on matching interfaces and assigns their area. |
| `0.0.0.255` | Wildcard mask for /24 LANs. |
| `0.0.0.3` | Wildcard mask for /30 links. |
| `no shutdown` | Enables an interface. |
| `write memory` | Saves running configuration to startup configuration. |

## Verification

### Router CLI
Run on all routers in privileged EXEC mode:
```cisco
show ip interface brief
show ip ospf
show ip ospf neighbor
show ip ospf interface brief
show ip ospf database
show ip route
show ip route ospf
show ip protocols
show running-config
```

### Expected neighbor relationships
| Router | Neighbor router IDs | Expected state |
|---|---|---|
| R1 | 4.4.4.4 | FULL |
| R2 | 4.4.4.4 | FULL |
| R3 | 4.4.4.4 | FULL |
| R4 | 1.1.1.1, 2.2.2.2, 3.3.3.3 | FULL |

### Expected remote LAN routes
| Router | Destination LANs | Route type |
|---|---|---|
| R1 | 192.168.2.0/24, 192.168.3.0/24 | O IA |
| R2 | 192.168.1.0/24, 192.168.2.0/24 | O IA |
| R3 | 192.168.1.0/24, 192.168.3.0/24 | O IA |
| R4 | All three LANs | O (intra-area) |

`O` denotes an intra-area OSPF route; `O IA` denotes an inter-area OSPF route. Directly connected networks appear as `C`.

### End-to-end testing
From PC0 (Desktop → Command Prompt):
```text
ping 192.168.1.1
ping 192.168.3.10
ping 192.168.3.20
ping 192.168.2.10
ping 192.168.2.20
tracert 192.168.3.10
tracert 192.168.2.10
```
From PC2:
```text
ping 192.168.1.10
ping 192.168.2.10
```
From PC4:
```text
ping 192.168.1.10
ping 192.168.3.10
```
Expected: successful replies after OSPF convergence and ARP resolution. Traceroute between LANs should traverse R4.

### Troubleshooting
Check interface status, subnet masks, PC gateways, matching OSPF area IDs on each link and unique router IDs. If a router ID was changed after OSPF started, a process restart may be required (`clear ip ospf process` in privileged EXEC mode; this temporarily interrupts routing).

## Learning Outcomes
- Understand backbone and non-backbone OSPF areas.
- Configure an ABR and interpret intra-area and inter-area routes.
- Verify OSPF neighbors, link-state databases and connectivity.


