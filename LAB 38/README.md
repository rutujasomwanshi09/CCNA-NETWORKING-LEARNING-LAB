# LAB 38 — EIGRP Routing Protocol Configuration

## Overview

Configure classic IPv4 Enhanced Interior Gateway Routing Protocol (EIGRP) with AS 30 across four Cisco 2911 routers in a redundant diamond topology. The lab demonstrates dynamic route discovery, neighbor formation, DUAL and alternate paths.

## Table of Contents

- [Topology](#topology)
- [IP Addressing](#ip-addressing)
- [PC Configuration](#pc-configuration)
- [Router Configuration](#router-configuration)
- [Command Reference](#command-reference)
- [Verification](#verification)
- [Learning Outcomes](#learning-outcomes)

## Topology

```text
                    R2
                  /    \
       10.10.10.0/30    10.10.10.8/30
                /        \
PC0/PC1 -- S1 -- R1      R4 -- S2 -- PC2/PC3
                \        /
       10.10.10.4/30    10.10.10.12/30
                  \    /
                    R3
 LAN: 192.168.1.0/24     LAN: 192.168.2.0/24
```

## IP Addressing

| Router | Interface | IPv4 address | Subnet mask | Connected device |
|---|---|---|---|---|
| R1 | G0/0 | 10.10.10.1 | 255.255.255.252 | R2 |
| R1 | G0/1 | 10.10.10.5 | 255.255.255.252 | R3 |
| R1 | G0/2 | 192.168.1.1 | 255.255.255.0 | S1 |
| R2 | G0/0 | 10.10.10.2 | 255.255.255.252 | R1 |
| R2 | G0/1 | 10.10.10.9 | 255.255.255.252 | R4 |
| R3 | G0/1 | 10.10.10.6 | 255.255.255.252 | R1 |
| R3 | G0/0 | 10.10.10.13 | 255.255.255.252 | R4 |
| R4 | G0/0 | 10.10.10.10 | 255.255.255.252 | R2 |
| R4 | G0/1 | 10.10.10.14 | 255.255.255.252 | R3 |
| R4 | G0/2 | 192.168.2.1 | 255.255.255.0 | S2 |

> LAN gateway addresses ending in .1 and R2's 10.10.10.2 are inferred from the topology. Confirm existing interface addresses before applying commands.

## PC Configuration

In Packet Tracer, select each PC → Desktop → IP Configuration → Static.

| PC | IP address | Subnet mask | Default gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.20 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.20 | 255.255.255.0 | 192.168.2.1 |

## Router Configuration

The following commands provide a complete reproducible configuration, including interface setup. If interfaces already have correct addresses, skip the interface blocks. `no auto-summary` is an explicit recommended addition to the screenshot configuration.

### R1

```cisco
enable
configure terminal
hostname R1
interface G0/0
 ip address 10.10.10.1 255.255.255.252
 no shutdown
 exit
interface G0/1
 ip address 10.10.10.5 255.255.255.252
 no shutdown
 exit
interface G0/2
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
router eigrp 30
 network 192.168.1.0 0.0.0.255
 network 10.10.10.0 0.0.0.3
 network 10.10.10.4 0.0.0.3
 no auto-summary
end
write memory
```

### R2

```cisco
enable
configure terminal
hostname R2
interface G0/0
 ip address 10.10.10.2 255.255.255.252
 no shutdown
 exit
interface G0/1
 ip address 10.10.10.9 255.255.255.252
 no shutdown
 exit
router eigrp 30
 network 10.10.10.0 0.0.0.3
 network 10.10.10.8 0.0.0.3
 no auto-summary
end
write memory
```

### R3

```cisco
enable
configure terminal
hostname R3
interface G0/1
 ip address 10.10.10.6 255.255.255.252
 no shutdown
 exit
interface G0/0
 ip address 10.10.10.13 255.255.255.252
 no shutdown
 exit
router eigrp 30
 network 10.10.10.4 0.0.0.3
 network 10.10.10.12 0.0.0.3
 no auto-summary
end
write memory
```

### R4

```cisco
enable
configure terminal
hostname R4
interface G0/0
 ip address 10.10.10.10 255.255.255.252
 no shutdown
 exit
interface G0/1
 ip address 10.10.10.14 255.255.255.252
 no shutdown
 exit
interface G0/2
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit
router eigrp 30
 network 192.168.2.0 0.0.0.255
 network 10.10.10.8 0.0.0.3
 network 10.10.10.12 0.0.0.3
 no auto-summary
end
write memory
```

## Command Reference

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `interface G0/0` | Select an interface |
| `ip address` | Assign IPv4 address and subnet mask |
| `no shutdown` | Enable the interface |
| `router eigrp 30` | Enable classic EIGRP using AS 30 |
| `network 192.168.1.0 0.0.0.255` | Enable EIGRP on matching LAN interfaces |
| `network 10.10.10.0 0.0.0.3` | Enable EIGRP on matching /30 interfaces |
| `no auto-summary` | Disable automatic classful summarization |
| `end` | Return to privileged EXEC mode |
| `write memory` | Save running configuration |

## Verification

Run on each router in privileged EXEC mode:

```cisco
show ip interface brief
show ip eigrp neighbors
show ip eigrp topology
show ip route
show ip route eigrp
show ip protocols
show running-config
```

| Router | Expected EIGRP neighbors | Expected remote LAN routes |
|---|---|---|
| R1 | R2, R3 | 192.168.2.0/24 |
| R2 | R1, R4 | 192.168.1.0/24, 192.168.2.0/24 |
| R3 | R1, R4 | 192.168.1.0/24, 192.168.2.0/24 |
| R4 | R2, R3 | 192.168.1.0/24 |

EIGRP internal routes appear with code `D` and administrative distance 90. Equal-cost paths may both be installed if their metrics match.

### End-to-End Connectivity

From PC1 → Desktop → Command Prompt:

```text
ping 192.168.2.10
ping 192.168.2.20
tracert 192.168.2.10
```

From PC2:

```text
ping 192.168.1.10
ping 192.168.1.20
tracert 192.168.1.20
```

Expected: successful replies after convergence. The screenshot's traceroute note uses 192.168.20.10; this is corrected to 192.168.2.10 to match the actual LAN label.

### Optional Redundancy Test

On R1, temporarily shut down G0/0, then test connectivity from PC1 to PC2 again after convergence. Restore the link afterward.

```cisco
configure terminal
interface G0/0
 shutdown
end
show ip route eigrp
```

Restore:

```cisco
configure terminal
interface G0/0
 no shutdown
end
```

Expected: traffic can use R3 when the alternate path is available. Actual ping and failover results have not been independently tested.

## Learning Outcomes

- Configure classic EIGRP with a common autonomous system number.
- Calculate /24 and /30 wildcard masks.
- Verify EIGRP neighbors, topology and dynamically learned routes.
- Understand DUAL, successors, feasible successors and redundant paths.
- Troubleshoot end-to-end connectivity using ping and traceroute.
