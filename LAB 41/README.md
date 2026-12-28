# LAB 41 — Border Gateway Protocol (BGP) Configuration

Cisco Packet Tracer | CCNA Networking Labs

## Table of Contents
- [Overview](#overview)
- [Network Topology](#network-topology)
- [IP Addressing](#ip-addressing)
- [Router Configuration](#router-configuration)
- [Command Explanation](#command-explanation)
- [Verification](#verification)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)

## Overview
Configure external BGP (eBGP) between three autonomous systems and exchange IPv4 routes to provide end-to-end connectivity between two LANs.

| Parameter | Value |
|---|---|
| Protocol | BGP-4 |
| Type | eBGP |
| Algorithm | Path vector |
| Transport | TCP port 179 |
| Cisco administrative distance | 20 (eBGP), 200 (iBGP) |
| Devices | 3 Cisco 2911 routers, 2 Cisco 2960 switches, 4 PCs |

## Network Topology

```text
                  R1 (AS 35)
                 /          \
     10.10.10.0/30          20.20.20.0/30
               /              \
       R2 (AS 20)            R3 (AS 50)
            |                     |
           SW0                   SW1
          /   \                 /   \
        PC0   PC1             PC2   PC3
     192.168.10.0/24       192.168.20.0/24
```

## IP Addressing

### Router interfaces

| Router | Interface | IP address | Subnet mask | Connected device/network |
|---|---|---|---|---|
| R1 | G0/0 | 10.10.10.1 | 255.255.255.252 | R2 |
| R1 | G0/1 | 20.20.20.1 | 255.255.255.252 | R3 |
| R2 | G0/0 | 10.10.10.2 | 255.255.255.252 | R1 |
| R2 | G0/1 | 192.168.10.1 | 255.255.255.0 | SW0 / LAN |
| R3 | G0/0 | 20.20.20.2 | 255.255.255.252 | R1 |
| R3 | G0/1 | 192.168.20.1 | 255.255.255.0 | SW1 / LAN |

### PC configuration

Configure each PC through **Desktop → IP Configuration**.

| PC | IP address | Subnet mask | Default gateway | AS |
|---|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 | 20 |
| PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 | 20 |
| PC2 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 | 50 |
| PC3 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 | 50 |

### BGP peering summary

| Router | Local AS | Router ID | Neighbor IP | Remote AS |
|---|---|---|---|---|
| R1 | 35 | 3.3.3.3 | 10.10.10.2 | 20 |
| R1 | 35 | 3.3.3.3 | 20.20.20.2 | 50 |
| R2 | 20 | 1.1.1.1 | 10.10.10.1 | 35 |
| R3 | 50 | 2.2.2.2 | 20.20.20.1 | 35 |

## Router Configuration

### R2 — AS 20

```cisco
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
 ip address 10.10.10.2 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
router bgp 20
 bgp router-id 1.1.1.1
 neighbor 10.10.10.1 remote-as 35
 network 192.168.10.0 mask 255.255.255.0
 network 10.10.10.0 mask 255.255.255.252
 exit
end
write memory
```

### R3 — AS 50

```cisco
enable
configure terminal
hostname R3
interface gigabitEthernet 0/0
 ip address 20.20.20.2 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit
router bgp 50
 bgp router-id 2.2.2.2
 neighbor 20.20.20.1 remote-as 35
 network 192.168.20.0 mask 255.255.255.0
 network 20.20.20.0 mask 255.255.255.252
 exit
end
write memory
```

### R1 — AS 35 (Transit Router)

```cisco
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 ip address 10.10.10.1 255.255.255.252
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 20.20.20.1 255.255.255.252
 no shutdown
 exit
router bgp 35
 bgp router-id 3.3.3.3
 neighbor 10.10.10.2 remote-as 20
 neighbor 20.20.20.2 remote-as 50
 network 20.20.20.0 mask 255.255.255.252
 network 10.10.10.0 mask 255.255.255.252
 exit
end
write memory
```

## Command Explanation

| Command | Purpose |
|---|---|
| `router bgp <AS>` | Starts BGP for the local autonomous system |
| `bgp router-id <ID>` | Assigns a unique BGP router identifier |
| `neighbor <IP> remote-as <AS>` | Defines a BGP peer and its autonomous system |
| `network <prefix> mask <mask>` | Originates a prefix if an exact matching route exists in the local routing table |
| `no shutdown` | Enables the interface |
| `write memory` | Saves the running configuration |

BGP uses subnet masks in these network statements, not OSPF-style wildcard masks. The AS numbers and transit-network advertisements follow the supplied lab topology; these are isolated lab settings, not a production routing policy.

## Verification

### Router CLI commands

```cisco
show ip interface brief
show ip bgp summary
show ip bgp neighbors
show ip bgp
show ip route
show ip route bgp
show ip protocols
show running-config
```

Use the full IOS command `show ip bgp neighbors` (American spelling). Packet Tracer support for individual diagnostic commands can vary by version.

### Expected neighbor status

| Router | Expected established peers |
|---|---|
| R1 | 10.10.10.2 and 20.20.20.2 |
| R2 | 10.10.10.1 |
| R3 | 20.20.20.1 |

In `show ip bgp summary`, a numeric State/PfxRcd value indicates an established session. Idle or Active indicates a session that is not established.

### Expected remote LAN routes

| Router | Destination | Next hop | Expected AS_PATH |
|---|---|---|---|
| R2 | 192.168.20.0/24 | 10.10.10.1 | 35 50 |
| R1 | 192.168.10.0/24 | 10.10.10.2 | 20 |
| R1 | 192.168.20.0/24 | 20.20.20.2 | 50 |
| R3 | 192.168.10.0/24 | 20.20.20.1 | 35 20 |

The routing table identifies BGP-learned routes with `B`. Directly connected networks remain `C` routes.

### End-to-end connectivity

From PC0 or PC1 (Desktop → Command Prompt):

```text
ping 192.168.10.1
ping 192.168.20.10
ping 192.168.20.20
tracert 192.168.20.10
```

From PC2 or PC3:

```text
ping 192.168.20.1
ping 192.168.10.10
ping 192.168.10.20
tracert 192.168.10.10
```

Expected forwarding path: PC0 → R2 → R1 → R3 → PC2. Allow BGP convergence and ARP resolution before testing again.

## Troubleshooting

| Issue | Check |
|---|---|
| Neighbor not established | Interface status, peer IP reachability, reciprocal remote-AS values |
| Missing advertised prefix | Exact network and subnet mask in the local routing table |
| Remote LAN unreachable | BGP routes, next-hop reachability, PC gateway and subnet mask |
| Configuration lost after restart | Save using `write memory` |

## Learning Outcomes

- Configure eBGP sessions across multiple autonomous systems.
- Understand AS_PATH, next-hop attributes and BGP route advertisements.
- Verify BGP neighbor relationships and learned routes.
- Test end-to-end connectivity across autonomous systems.

> Documentation note: Configuration is reconstructed from the supplied topology screenshot. Verification results are expected outcomes, not captured CLI output. The Packet Tracer project has not been executed for this README.
