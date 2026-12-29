# Lab 42 — Standard ACL Configuration

![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-blue) ![Topic](https://img.shields.io/badge/Topic-Standard%20ACL-informational)

## Table of Contents
- [Objective](#objective)
- [Network Topology](#network-topology)
- [IP Addressing](#ip-addressing)
- [Access Policy](#access-policy)
- [Router Configuration](#router-configuration)
- [Command Explanation](#command-explanation)
- [Verification](#verification)
- [Connectivity Testing](#connectivity-testing)
- [Learning Outcomes](#learning-outcomes)

## Objective
Configure a numbered standard IPv4 ACL to permit IT department hosts and deny HR department hosts from accessing the remote server network through a Cisco 2911 router.

## Network Topology

```text
IT-PC0 (.10) ──┐
IT-PC1 (.20) ──┤                         ┌── Server0 (.20)
HR-PC2 (.30) ──┼── SW0 ── G0/0 R1 G0/1 ── SW1 ── Server1 (.10)
HR-PC3 (.40) ──┘           ACL 10 IN
  192.168.10.0/24                     10.10.10.0/24
```

| Device | Model / Type | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 1 |
| Switch | Cisco 2960-24TT | 2 |
| PC | PC-PT | 4 |
| Server | Server-PT | 2 |

## IP Addressing

### Router Interfaces

| Device | Interface | IP Address | Subnet Mask | Network |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | 192.168.10.0/24 |
| R1 | G0/1 | 10.10.10.1 | 255.255.255.0 | 10.10.10.0/24 |

### End Device Configuration

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| IT-PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| IT-PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| HR-PC2 | 192.168.10.30 | 255.255.255.0 | 192.168.10.1 |
| HR-PC3 | 192.168.10.40 | 255.255.255.0 | 192.168.10.1 |
| Server0 | 10.10.10.20 | 255.255.255.0 | 10.10.10.1 |
| Server1 | 10.10.10.10 | 255.255.255.0 | 10.10.10.1 |

Configure each end device through **Desktop > IP Configuration**. Both switches can use their default Layer 2 configuration for this topology. No static or dynamic routing protocol is required because both networks are directly connected to R1.

## Access Policy

| Source | ACL Action | Expected Server Access |
|---|---|---|
| 192.168.10.10 | Permit | Allowed |
| 192.168.10.20 | Permit | Allowed |
| 192.168.10.30 | Deny | Blocked |
| 192.168.10.40 | Deny | Blocked |
| All other source addresses entering G0/0 | Deny | Blocked |

## Router Configuration

### Step 1 — Configure Router Interfaces

```cisco
Router> enable
Router# configure terminal
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip address 192.168.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
Router(config)# interface gigabitEthernet 0/1
Router(config-if)# ip address 10.10.10.1 255.255.255.0
Router(config-if)# no shutdown
Router(config-if)# exit
```

### Step 2 — Create Standard ACL 10

```cisco
Router(config)# access-list 10 permit host 192.168.10.10
Router(config)# access-list 10 permit host 192.168.10.20
Router(config)# access-list 10 deny any
```

### Step 3 — Apply ACL to the Inbound Interface

```cisco
Router(config)# interface gigabitEthernet 0/0
Router(config-if)# ip access-group 10 in
Router(config-if)# exit
Router(config)# end
Router# write memory
```

## Command Explanation

| Command | Purpose |
|---|---|
| `access-list 10 permit host 192.168.10.10` | Permits packets sourced from IT-PC0. |
| `access-list 10 permit host 192.168.10.20` | Permits packets sourced from IT-PC1. |
| `access-list 10 deny any` | Explicitly denies all remaining source addresses. |
| `interface gigabitEthernet 0/0` | Selects the client-facing interface. |
| `ip access-group 10 in` | Filters incoming IPv4 packets on G0/0 using ACL 10. |
| `write memory` | Saves the running configuration. |

A standard ACL matches the source IPv4 address only. Entries are evaluated from top to bottom, and the first match determines the action. The `host` keyword is equivalent to wildcard mask `0.0.0.0`. An implicit deny exists at the end of every IPv4 ACL; the explicit deny in this lab makes the policy visible and allows match counters to be inspected.

> **Placement note:** This lab follows the supplied topology and applies ACL 10 inbound on G0/0. Standard ACLs are generally placed close to the destination to avoid blocking unrelated traffic. Here, the inbound ACL also restricts HR traffic to other routed destinations or the router itself through G0/0. It does not isolate IT and HR hosts communicating directly on the same Layer 2 subnet.

## Verification

```cisco
show ip interface brief
show ip route
show access-lists
show ip access-lists 10
show ip interface gigabitEthernet 0/0
show running-config
```

Expected ACL entries (format and counters may vary):

```text
Standard IP access list 10
    10 permit 192.168.10.10
    20 permit 192.168.10.20
    30 deny any
```

Confirm that G0/0 reports inbound access list 10, both router interfaces are up/up, and both /24 networks appear as connected routes. After testing, inspect ACL match counters.

## Connectivity Testing

From each PC, open **Desktop > Command Prompt** and run:

```text
ping 10.10.10.10
ping 10.10.10.20
```

| Source | Server1 (10.10.10.10) | Server0 (10.10.10.20) |
|---|---|---|
| IT-PC0 | Expected success | Expected success |
| IT-PC1 | Expected success | Expected success |
| HR-PC2 | Expected failure | Expected failure |
| HR-PC3 | Expected failure | Expected failure |

Before applying the ACL, verify basic connectivity from all four PCs. After applying it, repeat the tests. A failed initial ping may be caused by ARP resolution; retry before troubleshooting.

### Troubleshooting

- Verify IP addresses, subnet masks and default gateways.
- Check router interface status and ACL direction.
- Ensure permit entries precede the deny entry.
- Inspect ACL counters after generating traffic.
- Confirm that the ACL is attached to G0/0, not G0/1.

## Expected Result

IT department hosts can communicate with both servers, while HR department hosts are blocked from reaching the server network through R1. Same-subnet communication is not controlled by this router ACL.

## Learning Outcomes

- Numbered standard IPv4 ACL configuration
- Source IP filtering and wildcard masks
- Permit, deny and implicit deny behavior
- Inbound ACL placement and packet filtering
- Connectivity testing and ACL verification

---
**Course:** CCNA Networking Labs | **Lab:** 42 | **Platform:** Cisco Packet Tracer


