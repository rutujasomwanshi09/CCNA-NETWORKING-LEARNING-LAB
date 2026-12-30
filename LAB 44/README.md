# Lab 44 — Configuring VTY Lines with Access Control List

**Cisco Packet Tracer | SSH | Standard ACL | Network Security**

## Table of Contents
- [Objective](#objective)
- [Network Topology](#network-topology)
- [IP Addressing](#ip-addressing)
- [Access Control Policy](#access-control-policy)
- [Router Configuration](#router-configuration)
- [Command Explanation](#command-explanation)
- [Verification](#verification)
- [Connectivity Testing](#connectivity-testing)
- [Troubleshooting](#troubleshooting)
- [Learning Outcomes](#learning-outcomes)

## Objective

Secure remote administrative access to router R1 using SSH and numbered standard ACL 20. Permit only the two IT hosts to establish remote VTY sessions and deny all other source addresses.

## Network Topology

![Lab 44 topology](topology.png)

```text
                 R1 (Cisco 2911)
                 G0/0: 192.168.10.1/24
                         |
                      Fa0/1
                   Cisco 2960
                /     /     \     \
            IT-PC0 IT-PC1 HR-PC2 HR-PC3
              .10    .20    .30    .40
```


## IP Addressing

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | — |
| IT-PC0 | Fa0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| IT-PC1 | Fa0 | 192.168.10.20 | 255.255.255.0 | 192.168.10.1 |
| HR-PC2 | Fa0 | 192.168.10.30 | 255.255.255.0 | 192.168.10.1 |
| HR-PC3 | Fa0 | 192.168.10.40 | 255.255.255.0 | 192.168.10.1 |

Configure each PC using **Desktop → IP Configuration → Static**. The gateway is inferred from the SSH destination shown in the topology. The switch requires no additional configuration for this single-LAN lab if its ports remain in the default VLAN.

## Access Control Policy

| Source | SSH access to R1 | Rule |
|---|---|---|
| 192.168.10.10 | Permit | Explicit permit |
| 192.168.10.20 | Permit | Explicit permit |
| 192.168.10.30 | Deny | Deny any |
| 192.168.10.40 | Deny | Deny any |
| All other sources | Deny | Deny any |

## Router Configuration

### Step 1 — Configure R1 interface and identity

```cisco
enable
configure terminal
hostname R1
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
ip domain-name gtech.com
username cisco password cisco
```

### Step 2 — Enable SSH and configure VTY lines

```cisco
crypto key generate rsa
```

When prompted for the modulus size, enter `1024` if supported by the simulated IOS (otherwise use a supported size for the lab).

```cisco
ip ssh version 2
line vty 0 15
login local
transport input ssh
exit
enable password cisco
end
write memory
```


### Step 3 — Verify SSH before applying ACL

From a PC, open **Desktop → Command Prompt**:

```text
ssh -l cisco 192.168.10.1
```

Enter the lab password `cisco`. Exit the session before testing the ACL.

### Step 4 — Configure and apply standard ACL 20 on R1

```cisco
enable
configure terminal
access-list 20 permit host 192.168.10.10
access-list 20 permit host 192.168.10.20
access-list 20 deny any
line vty 0 15
access-class 20 in
exit
end
write memory
```

Apply this configuration from the console to avoid accidental remote lockout. If the IOS exposes fewer VTY lines, configure all available lines instead.

## Command Explanation

| Command | Purpose |
|---|---|
| `hostname R1` | Sets router identity |
| `ip domain-name gtech.com` | Sets domain for RSA key generation |
| `username cisco password cisco` | Creates local authentication account |
| `crypto key generate rsa` | Generates RSA keys for SSH |
| `ip ssh version 2` | Enables SSH version 2 |
| `line vty 0 15` | Selects virtual terminal lines |
| `login local` | Uses local username/password database |
| `transport input ssh` | Allows SSH and disables inbound Telnet |
| `enable password cisco` | Sets lab privileged EXEC password |
| `access-list 20 permit host 192.168.10.10` | Permits IT-PC0 |
| `access-list 20 permit host 192.168.10.20` | Permits IT-PC1 |
| `access-list 20 deny any` | Explicitly denies other sources |
| `access-class 20 in` | Filters incoming VTY connections by source IP |
| `write memory` | Saves running configuration to startup configuration |

## Verification

Execute on R1 in privileged EXEC mode:

```cisco
show ip interface brief
show ip ssh
show access-lists
show ip access-lists 20
show running-config
show startup-config
show users
show ssh
```

Confirm G0/0 is up/up, SSH is enabled, ACL 20 contains the two permit rules followed by deny any, and all configured VTY lines contain `login local`, `transport input ssh` and `access-class 20 in`. Some show commands may vary by Packet Tracer IOS version.

## Connectivity Testing

Run these commands from each PC:

```text
ping 192.168.10.1
ssh -l cisco 192.168.10.1
```

| Device | Expected Ping | Expected SSH |
|---|---|---|
| IT-PC0 | Success | Success with valid credentials |
| IT-PC1 | Success | Success with valid credentials |
| HR-PC2 | Success | Denied |
| HR-PC3 | Success | Denied |

Also test `telnet 192.168.10.1` from an IT PC; it should fail because only SSH is enabled. VTY ACLs restrict management sessions, not ordinary ICMP traffic or PC-to-PC communication. ACL entries are evaluated top-down, first match wins, with an implicit deny at the end.

## Troubleshooting

| Issue | Check |
|---|---|
| Router unreachable | PC IP/mask, cabling, G0/0 status |
| SSH unavailable | RSA keys, domain name, SSH version, VTY transport |
| Authentication fails | Local username and password, `login local` |
| Authorized host denied | Source IP, ACL order, `access-class 20 in` |
| Unauthorized host allowed | ACL applied to every available VTY line |
| Configuration lost | `write memory` and startup configuration |

## Learning Outcomes

- Configure secure remote management using SSH and local authentication.
- Implement source-based VTY access restrictions using standard ACLs.
- Distinguish `access-class` on VTY lines from `ip access-group` on routed interfaces.
- Verify and troubleshoot administrative access without blocking ordinary LAN traffic.

## Result

Expected outcome: only IT-PC0 and IT-PC1 can establish new SSH sessions to R1 with valid credentials; HR hosts are denied remote management access. These are expected results based on the supplied topology, not independently executed Packet Tracer tests.

---
**Lab 44 / 75 — CCNA Networking Learning Labs**
