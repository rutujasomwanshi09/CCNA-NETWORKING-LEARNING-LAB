# Lab 46 – Configuring Dynamic NAT on Cisco Router

> Cisco Packet Tracer | Dynamic NAT | OSPF | Standard ACL | Cisco IOS

## Table of Contents
- [Objective](#objective)
- [Network Topology](#network-topology)
- [IP Addressing](#ip-addressing)
- [Router Configuration](#router-configuration)
- [Command Explanation](#command-explanation)
- [Verification](#verification)
- [Connectivity Testing](#connectivity-testing)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)

## Objective
Configure Dynamic NAT on R1 to translate private IPv4 addresses into available global addresses from a NAT pool. Establish connectivity between the internal LAN and a simulated external server using single-area OSPF.

## Network Topology

```text
PC0 (.10) ─┐
           Switch ── R1 (NAT) ────────── R2 ────────── Web Server
PC1 (.20) ─┘       G0/0  G0/1        G0/0 G0/1         8.8.8.8
192.168.20.0/24       200.100.50.0/24       8.8.8.0/24
```

The screenshot labels the devices Router0 and Router1; this document uses R1 and R2 respectively, following the configuration notes. The server is a simulated Packet Tracer endpoint, not the real Google service.

## IP Addressing

### Router interfaces

| Router | Interface | IP Address | Subnet Mask | Purpose |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.20.1 | 255.255.255.0 | NAT inside |
| R1 | G0/1 | 200.100.50.1 | 255.255.255.0 | NAT outside |
| R2 | G0/0 | 200.100.50.2 | 255.255.255.0 | Transit link |
| R2 | G0/1 | 8.8.8.1 | 255.255.255.0 | Server network |

### End devices

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC1 | 192.168.20.20 | 255.255.255.0 | 192.168.20.1 |
| Web Server | 8.8.8.8 | 255.255.255.0 | 8.8.8.1 |

Configure these values under Desktop > IP Configuration. Enable HTTP on the server if browser testing is required. The switch can use its default Layer 2 configuration.

### Dynamic NAT parameters

| Parameter | Value |
|---|---|
| ACL | 15 |
| Eligible source network | 192.168.20.0/24 |
| Pool | DYNAT |
| Pool range | 200.100.50.1–200.100.50.10 |
| Pool mask | 255.255.255.0 |
| Available addresses | 10 |
| Translation type | Dynamic one-to-one (no overload) |



## Router Configuration

### R1 – Interfaces, OSPF and Dynamic NAT

```cisco
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 ip address 192.168.20.1 255.255.255.0
 ip nat inside
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 200.100.50.1 255.255.255.0
 ip nat outside
 no shutdown
exit
router ospf 45
 router-id 4.3.2.1
 network 200.100.50.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
exit
access-list 15 permit 192.168.20.0 0.0.0.255
ip nat pool DYNAT 200.100.50.1 200.100.50.10 netmask 255.255.255.0
ip nat inside source list 15 pool DYNAT
end
write memory
```

### R2 – Interfaces and OSPF

```cisco
enable
configure terminal
hostname R2
interface gigabitEthernet 0/0
 ip address 200.100.50.2 255.255.255.0
 no shutdown
exit
interface gigabitEthernet 0/1
 ip address 8.8.8.1 255.255.255.0
 no shutdown
exit
router ospf 45
 router-id 5.1.2.4
 network 8.8.8.0 0.0.0.255 area 0
 network 200.100.50.0 0.0.0.255 area 0
exit
end
write memory
```

## Command Explanation

| Command | Purpose |
|---|---|
| `router ospf 45` | Starts OSPF process 45 |
| `router-id` | Assigns a unique OSPF router identifier |
| `network ... area 0` | Enables OSPF on matching interfaces in backbone area 0 |
| `access-list 15 permit 192.168.20.0 0.0.0.255` | Selects private source addresses eligible for NAT |
| `ip nat pool DYNAT ...` | Defines the available global address pool |
| `ip nat inside source list 15 pool DYNAT` | Associates eligible inside hosts with the dynamic pool |
| `ip nat inside` | Identifies the internal interface |
| `ip nat outside` | Identifies the external interface |
| `no shutdown` | Enables an interface |
| `write memory` | Saves the running configuration |



## Verification

### Both routers

```cisco
show ip interface brief
show ip ospf neighbor
show ip route
show ip route ospf
show running-config
```

### R1 only

```cisco
show access-lists 15
show ip nat translations
show ip nat statistics
```


## Connectivity Testing

Run on PC0 and PC1:

```text
ping 192.168.20.1
ping 8.8.8.8
tracert 8.8.8.8
```

| Source | Destination | Expected Result |
|---|---|---|
| PC0 | Default gateway | Successful |
| PC1 | Default gateway | Successful |
| PC0 | 8.8.8.8 | Successful with dynamic translation |
| PC1 | 8.8.8.8 | Successful with dynamic translation |


Translations are allocated on demand and can expire. Use `show ip nat translations` immediately after generating traffic. Because OSPF also advertises the private LAN, successful ping alone does not prove NAT is working; inspect the translation table and statistics.

## Troubleshooting

| Issue | Check |
|---|---|
| Interfaces down | IP configuration, cables and `no shutdown` |
| OSPF adjacency missing | Transit subnet, area and router IDs |
| No NAT entries | ACL 15, inside/outside roles, pool binding and generated traffic |
| Pool exhausted | `show ip nat statistics`; wait for translations to expire or expand the non-conflicting pool |
| Server unreachable | Server gateway, routing table and interface status |

## Learning Outcomes

- Configure Dynamic NAT using a standard ACL and address pool.
- Distinguish inside local and inside global addresses.
- Configure single-area OSPF and verify routing.
- Understand address allocation, translation expiry and pool exhaustion.
- Distinguish Dynamic NAT from Static NAT and PAT.

## Result

The expected result is successful dynamic translation for both internal PCs and connectivity to the simulated external server. Configuration is reconstructed from the supplied topology, with the NAT pool corrected as noted above. Results have not been independently executed in Packet Tracer.
