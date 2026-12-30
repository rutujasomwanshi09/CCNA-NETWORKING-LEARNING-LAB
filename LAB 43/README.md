# Lab 43 — Extended ACL Configuration

**Cisco Packet Tracer | Cisco IOS | Network Security**

## Table of Contents
- [Objective](#objective)
- [Network Topology](#network-topology)
- [IP Addressing](#ip-addressing)
- [Access Policy](#access-policy)
- [Router Configuration](#router-configuration)
- [Command Explanation](#command-explanation)
- [Verification](#verification)
- [Connectivity Testing](#connectivity-testing)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)

## Objective

Configure numbered extended ACL 120 to permit two IT hosts to communicate with the DHCP server and deny all other IPv4 traffic entering the router from the client LAN.

## Network Topology

```text
IT-PC0 (.10) ──┐
IT-PC1 (.20) ──┤
HR-PC2 (.30) ──┼── Switch0 ── G0/0 R1 G0/1 ── Switch1 ── DHCP Server (.10)
HR-PC3 (.40) ──┘                                      └── WEB Server (.20)
                 192.168.10.0/24              10.10.10.0/24
```

| Device | Quantity |
|---|---:|
| Cisco 2911 Router | 1 |
| Cisco 2960-24TT Switch | 2 |
| PCs | 4 |
| Servers | 2 |

## IP Addressing

### Router R1

| Interface | IP Address | Subnet Mask | Connected Network |
|---|---|---|---|
| G0/0 | 192.168.10.1 | 255.255.255.0 | 192.168.10.0/24 |
| G0/1 | 10.10.10.1 | 255.255.255.0 | 10.10.10.0/24 |

### End Devices

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| IT-PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| IT-PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| HR-PC2 | 192.168.10.30 | 255.255.255.0 | 192.168.10.1 |
| HR-PC3 | 192.168.10.40 | 255.255.255.0 | 192.168.10.1 |
| DHCP Server | 10.10.10.10 | 255.255.255.0 | 10.10.10.1 |
| WEB Server | 10.10.10.20 | 255.255.255.0 | 10.10.10.1 |



## Access Policy

| Source | DHCP Server (10.10.10.10) | WEB Server (10.10.10.20) |
|---|:---:|:---:|
| IT-PC0 | Permit | Deny |
| IT-PC1 | Permit | Deny |
| HR-PC2 | Deny | Deny |
| HR-PC3 | Deny | Deny |

## Router Configuration

### R1 — Interface Configuration

```cisco
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface gigabitEthernet 0/1
 ip address 10.10.10.1 255.255.255.0
 no shutdown
 exit
end
```

### R1 — Extended ACL Configuration

If ACL 120 already exists with incorrect wildcard masks, remove its existing entries with `no access-list 120` in global configuration mode before recreating it in this lab.

```cisco
enable
configure terminal
access-list 120 permit ip host 192.168.10.10 host 10.10.10.10
access-list 120 permit ip host 192.168.10.20 host 10.10.10.10
access-list 120 deny ip any any
interface gigabitEthernet 0/0
 ip access-group 120 in
 exit
end
write memory
```

The equivalent permit entries using explicit wildcard masks are:

```cisco
access-list 120 permit ip 192.168.10.10 0.0.0.0 10.10.10.10 0.0.0.0
access-list 120 permit ip 192.168.10.20 0.0.0.0 10.10.10.10 0.0.0.0
```


### Switch Configuration

No additional switch configuration is required for this topology if all connected ports are enabled and belong to the same default VLAN on each switch. Both networks are directly connected to R1, so no static or dynamic routing protocol is required.

## Command Explanation

| Command | Purpose |
|---|---|
| `access-list 120 permit ip host ... host ...` | Permit IPv4 traffic between the specified source and destination hosts |
| `access-list 120 deny ip any any` | Explicitly deny all other IPv4 traffic |
| `interface gigabitEthernet 0/0` | Select the client-facing interface |
| `ip access-group 120 in` | Filter traffic entering R1 from the client LAN |
| `no shutdown` | Enable the router interface |
| `write memory` | Save the running configuration |

Extended ACLs match source, destination, protocol and, where applicable, transport-layer ports. Entries are evaluated from top to bottom; the first match determines the action. Unmatched traffic is implicitly denied. ACL 120 belongs to the numbered extended ACL range (100–199).

## Verification

Run on R1 in privileged EXEC mode:

```cisco
show ip interface brief
show ip route
show access-lists
show ip access-lists 120
show ip interface gigabitEthernet 0/0
show running-config
```

Confirm that both interfaces are up/up, both connected networks appear in the routing table, ACL 120 contains the two permit entries followed by the deny entry, and G0/0 has inbound ACL 120. Check ACL match counters after testing.

## Connectivity Testing

Run these commands from each PC's Command Prompt:

```text
ping 10.10.10.10
ping 10.10.10.20
```

| Source | Destination | Expected Result |
|---|---|---|
| IT-PC0 | 10.10.10.10 | Success |
| IT-PC1 | 10.10.10.10 | Success |
| IT-PC0 | 10.10.10.20 | Blocked |
| IT-PC1 | 10.10.10.20 | Blocked |
| HR-PC2 | 10.10.10.10 | Blocked |
| HR-PC2 | 10.10.10.20 | Blocked |
| HR-PC3 | 10.10.10.10 | Blocked |
| HR-PC3 | 10.10.10.20 | Blocked |



## Troubleshooting

- Verify IP addresses, subnet masks, gateways and physical links.
- Verify the ACL uses host keywords or correct wildcard masks.
- Confirm permit rules precede the deny rule.
- Confirm ACL 120 is applied inbound on G0/0.
- Check ACL counters to identify matching rules.
- Same-subnet PC-to-PC traffic does not traverse R1 and is not filtered by this ACL.
- The `permit ip` rules permit all IPv4 protocols to the DHCP server address, not only DHCP. Actual DHCP address assignment across subnets requires separate relay and DHCP-specific ACL considerations; it is not demonstrated by this topology's ACL rules.
- The final deny also blocks other routed IPv4 traffic entering G0/0, including client pings to the router itself.

## Learning Outcomes

- Configure numbered extended ACLs using Cisco IOS.
- Distinguish subnet masks from wildcard masks.
- Filter traffic by source and destination IP address.
- Apply inbound ACLs close to the source.
- Verify ACL behavior using connectivity tests and match counters.

## Result

The intended configuration permits the two IT hosts to reach the designated server while denying other routed IPv4 traffic from the client LAN. Actual results should be confirmed in Cisco Packet Tracer.
