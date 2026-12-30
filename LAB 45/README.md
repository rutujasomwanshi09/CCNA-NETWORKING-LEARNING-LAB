# Lab 45 — Static NAT Configuration on Cisco Router

**Cisco Packet Tracer | Static NAT | OSPF | IPv4 Routing**

## Table of Contents
- [Objective](#objective)
- [Network Topology](#network-topology)
- [IP Addressing](#ip-addressing)
- [Router Configuration](#router-configuration)
- [Command Explanation](#command-explanation)
- [Verification and Testing](#verification-and-testing)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)

## Objective

Configure a permanent one-to-one static NAT mapping for PC0 on R1 and establish connectivity between the internal LAN and the simulated external web server using single-area OSPF.

## Network Topology

```text
PC0 (.10) ---+
             +--- SW1 --- R1 (NAT) --- R2 --- Web Server
PC1 (.20) ---+            G0/1        G0/0     8.8.8.8
 192.168.20.0/24          200.100.50.0/30      8.8.8.0/24
```

![Network Topology](topology.png)

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | NAT router and OSPF router |
| R2 | Cisco 2911 | External network router |
| Switch | Cisco 2960 | LAN connectivity |
| PC0, PC1 | PC-PT | Internal clients |
| Web Server | Server-PT | Simulated external server |

## IP Addressing

### Router Interfaces

| Router | Interface | IP Address | Subnet Mask | Role |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.20.1 | 255.255.255.0 | NAT inside |
| R1 | G0/1 | 200.100.50.1 | 255.255.255.252 | NAT outside |
| R2 | G0/0 | 200.100.50.2 | 255.255.255.252 | Transit |
| R2 | G0/1 | 8.8.8.1 | 255.255.255.0 | Server LAN |

### End Device Configuration

Configure under Desktop > IP Configuration.

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC1 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| Web Server | 8.8.8.8 | 255.255.255.0 | 8.8.8.1 |

### Static NAT Mapping

| Inside Local | Inside Global | Type |
|---|---|---|
| 192.168.20.10 | 200.100.50.1 | Static |

## Router Configuration

### R1 — Interface and OSPF Configuration

```cisco
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 200.100.50.1 255.255.255.252
 no shutdown
exit
router ospf 30
 router-id 1.1.1.1
 network 192.168.20.0 0.0.0.255 area 0
 network 200.100.50.0 0.0.0.3 area 0
exit
end
write memory
```

### R2 — Interface and OSPF Configuration

```cisco
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
 ip address 200.100.50.2 255.255.255.252
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 8.8.8.1 255.255.255.0
 no shutdown
exit
router ospf 30
 router-id 2.2.2.2
 network 8.8.8.0 0.0.0.255 area 0
 network 200.100.50.0 0.0.0.3 area 0
exit
end
write memory
```

### R1 — Static NAT Configuration

```cisco
enable
configure terminal
ip nat inside source static 192.168.20.10 200.100.50.1
interface gigabitEthernet 0/0
 ip nat inside
exit
interface gigabitEthernet 0/1
 ip nat outside
exit
end
write memory
```

The switch requires no additional configuration for this single-LAN topology when ports remain in the default VLAN.

## Command Explanation

| Command | Purpose |
|---|---|
| `router ospf 30` | Starts OSPF process 30 |
| `router-id 1.1.1.1` | Assigns a unique OSPF router ID on R1 |
| `network ... area 0` | Enables OSPF on matching interfaces in area 0 |
| `ip nat inside source static 192.168.20.10 200.100.50.1` | Creates a permanent one-to-one address mapping |
| `ip nat inside` | Identifies the internal interface |
| `ip nat outside` | Identifies the external interface |
| `write memory` | Saves the running configuration |

## Verification and Testing

### Both Routers

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
show ip route ospf
show running-config
```

Expected: R1 and R2 form an OSPF adjacency; R1 learns 8.8.8.0/24 and R2 learns 192.168.20.0/24.

### R1 — NAT Verification

```cisco
show ip nat translations
show ip nat statistics
```

Expected permanent entry (illustrative):

```text
Pro  Inside global   Inside local    Outside local  Outside global
---  200.100.50.1    192.168.20.10   ---            ---
```

### PC0 — Connectivity Test

Run before and after NAT configuration:

```text
ping 8.8.8.8
tracert 8.8.8.8
```



| Test | Expected Result |
|---|---|
| PC0 to default gateway | Successful |
| R1 to R2 transit IP | Successful |
| PC0 to web server | Successful with static NAT |
| PC1 to web server | May succeed through OSPF, without NAT |
| Static NAT table | Permanent PC0 mapping present |

A successful ping alone does not prove NAT is working because OSPF advertises the private LAN to R2. Static NAT does not automatically block untranslated hosts. Confirm translation using the NAT table and packet inspection.

## Troubleshooting

| Issue | Verification / Resolution |
|---|---|
| Interface down | Check cabling, IP settings and `no shutdown` |
| OSPF adjacency missing | Verify transit subnet, area and interface status |
| Server unreachable | Verify gateways and OSPF routes |
| NAT entry missing | Check static mapping and inside/outside roles |
| No translated packets | Generate traffic from PC0 and inspect NAT statistics |

## Learning Outcomes

- Configure IPv4 interfaces and single-area OSPF.
- Understand inside local and inside global addresses.
- Implement and verify static NAT on Cisco IOS.
- Distinguish routing reachability from address translation.



