# 🌐 CCNA Networking Labs

Hands-on networking portfolio documenting Cisco IOS configuration, routing, switching, network services and security using Cisco Packet Tracer.

![Platform](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-049FD9?style=flat-square&logo=cisco&logoColor=white) ![Focus](https://img.shields.io/badge/Focus-Network%20Engineering-2563EB?style=flat-square) ![Status](https://img.shields.io/badge/Status-In%20Progress-238636?style=flat-square)

## Course progress

| Metric | Status |
|---|---:|
| Total labs | 75 |
| Completed labs | <!-- COMPLETED_LABS -->48
| Remaining labs | <!-- REMAINING_LABS -->27
| Overall progress | <!-- PROGRESS_PERCENT -->64%

<!-- PROGRESS_BAR -->
![Progress](https://progress-bar.xyz/55/?title=Progress&width=400&color=238636)

> **Current lab:** Lab <!-- CURRENT_LAB -->45  
> **Next lab:** Lab <!-- NEXT_LAB -->46

## Lab index

Click the lab number to open its documentation. Lab topics are displayed as plain text.

<!-- LAB_TABLE_START -->

| Lab No. | Lab Topic | Status |
|---:|---|:---:|
| [01](./LAB%2001/README.md) | Basic Switch Configuration — Cisco 2960-24TT | ✅ |
| [02](./LAB%2002/README.md) | Basic Router Configuration — Cisco 2911 | ✅ |
| [03](./LAB%2003/README.md) | VLAN Configuration | ✅ |
| [04](./LAB%2004/README.md) | VLAN Trunking Protocol (VTP) | ✅ |
| [05](./LAB%2005/README.md) | Trunk Allowed / Denied VLANs | ✅ |
| [06](./LAB%2006/README.md) | 802.1Q Native VLAN Configuration | ✅ |
| [07](./LAB%2007/README.md) | Remote Access using Telnet | ✅ |
| [08](./LAB%2008/README.md) | Remote Access using SSH | ✅ |
| [09](./LAB%2009/README.md) | EtherChannel using PAgP | ✅ |
| [10](./LAB%2010/README.md) | EtherChannel using LACP | ✅ |
| [11](./LAB%2011/README.md) | Manual EtherChannel Configuration | ✅ |
| [12](./LAB%2012/README.md) | Securing Unused Switch Ports | ✅ |
| [13](./LAB%2013/README.md) | STP PortFast, BPDU Guard & Root Guard | ✅ |
| [14](./LAB%2014/README.md) | VLAN Hopping Attack Prevention | ✅ |
| [15](./LAB%2015/README.md) | DHCP Snooping | ✅ |
| [16](./LAB%2016/README.md) | IP Source Guard, DAI & DHCP Snooping | ✅ |
| [17](./LAB%2017/README.md) | Port Security | ✅ |
| [18](./LAB%2018/README.md) | ACL for VTY Interface | ✅ |
| [19](./LAB%2019/README.md) | Layer 3 Switch Overview | ✅ |
| [20](./LAB%2020/README.md) | Layer 3 EtherChannel — PAgP / LACP / On | ✅ |
| [21](./LAB%2021/README.md) | Connecting Multiple Networks using a Router | ✅ |
| [22](./LAB%2022/README.md) | Telnet Configuration on Router | ✅ |
| [23](./LAB%2023/README.md) | SSH Configuration on Router | ✅ |
| [24](./LAB%2024/README.md) | Inter-VLAN Routing — Router-on-a-Stick | ✅ |
| [25](./LAB%2025/README.md) | Inter-VLAN Routing — Multilayer Switch SVI | ✅ |
| [26](./LAB%2026/README.md) | DHCP Server on Router | ✅ |
| [27](./LAB%2027/README.md) | DHCP Server on Multilayer Switch | ✅ |
| [28](./LAB%2028/README.md) | Inter-VLAN Routing + DHCP on Router | ✅ |
| [29](./LAB%2029/README.md) | Inter-VLAN Routing + DHCP on L3 Switch | ✅ |
| [30](./LAB%2030/README.md) | Dedicated DHCP, DNS & Web Servers | ✅ |
| [31](./LAB%2031/README.md) | Email & FTP Server Configuration | ✅ |
| [32](./LAB%2032/README.md) | DHCP Relay Agent on Router | ✅ |
| [33](./LAB%2033/README.md) | DHCP Relay Agent on Multilayer Switch | ✅ |
| [34](./LAB%2034/README.md) | Static Routing | ✅ |
| [35](./LAB%2035/README.md) | Floating Static Routing — Backup Route | ✅ |
| [36](./LAB%2036/README.md) | Default Static Routing with Backup Route | ✅ |
| [37](./LAB%2037/README.md) | RIPv2 Dynamic Routing | ✅ |
| [38](./LAB%2038/README.md) | EIGRP Routing Protocol | ✅ |
| [39](./LAB%2039/README.md) | Single-Area OSPF | ✅ |
| [40](./LAB%2040/README.md) | Multi-Area OSPF | ✅ |
| [41](./LAB%2041/README.md) | Border Gateway Protocol (BGP) | ✅ |
| [42](./LAB%2042/README.md) | Standard ACL configuration | ✅ |
| [43](./LAB%2043/README.md) | Extended ACL configuration | ✅ |
| [44](./LAB%2044/README.md) | Configuring VTY Lines with ACL | ✅ |
| [45](./LAB%2045/README.md) | Static NAT Configuration | ✅ |
<!-- LAB_TABLE_END -->

## Technical skills covered

| Domain | Practical concepts |
|---|---|
| Switching | VLANs, VTP, 802.1Q, STP, EtherChannel |
| Routing | Static and floating routes, inter-VLAN routing, RIPv2, EIGRP, OSPF, eBGP |
| Network security | Port security, DHCP snooping, DAI, IP Source Guard, ACLs, SSH |
| Network services | DHCP, DNS, HTTP, FTP, email, DHCP relay |
| Troubleshooting | Cisco IOS verification, ping, traceroute, routing and neighbor tables |

## Repository structure

```text
CCNA-NETWORKING-LEARNING-LAB/
├── README.md
├── .github/workflows/update-progress.yml
├── LAB 01/
│   ├── README.md
│   ├── commands.txt
│   ├── topology.png
│   └── topology.pkt
├── LAB 02/
│   └── ...
└── ...
```

| File | Purpose |
|---|---|
| `README.md` | Objectives, topology, addressing, configuration and verification |
| `commands.txt` | Device-wise Cisco IOS commands |
| `topology.png` | Network topology reference |
| `topology.pkt` | Cisco Packet Tracer simulation project |

## Practical methodology

**Understand → Design → Configure → Verify → Troubleshoot → Document**

Each lab focuses on practical implementation and repeatable configuration rather than theory alone. Verification commands and expected outcomes are documented within individual labs.

## Milestones

| Target | Status |
|---|---|
| 10 labs — Fundamentals | ✅ Completed |
| 25 labs — Foundation | ✅ Completed |
| 50 labs — Intermediate | 🔄 In progress |
| 65 labs — Advanced | ⏳ Pending |
| 75 labs — Course completion | ⏳ Pending |

---

**Author:** 
Rutuja Somwanshi 
B.Tech CSE CFIS 
[GitHub](https://github.com/rutujasomwanshi09/) 
[LinkedIn](https://www.linkedin.com/in/rutuja-somwanshi/)
