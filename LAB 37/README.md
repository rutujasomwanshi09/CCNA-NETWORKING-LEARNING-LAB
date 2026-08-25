# 🔄 RIP v2 Dynamic Routing Lab

## 📌 Overview

This Cisco Packet Tracer lab demonstrates **RIPv2 (Routing Information Protocol Version 2)** configuration between three routers.

The main objective is to configure dynamic routing so that devices in the:

- `192.168.10.0/24` network
- `192.168.20.0/24` network

can communicate with each other through R1, R2 and R3.

---

## 🎯 Objectives

- Configure IP addresses on routers.
- Configure router-to-router links.
- Configure LAN interfaces.
- Enable RIPv2.
- Disable automatic summarization.
- Advertise all required networks.
- Verify dynamically learned routes.
- Test end-to-end connectivity using ping and traceroute.

---

# 🖥️ Network Topology

```text
                     R2
                2911 Router
              /             \
             /               \
      10.10.10.0/30       20.20.20.0/30
         .2   /               \   .2
            /                 \
         .1                       .1
        R1                         R3
     2911 Router               2911 Router
        |                           |
        |                           |
   192.168.10.0/24            192.168.20.0/24
        |                           |
      Switch                      Switch
     /   |   \                   /  |  \
   PC0  PC1  PC2              PC3 PC4 PC5

 
🌐 IP Addressing Table
Router Interfaces
| Router | Interface | IP Address   | Subnet Mask     | Network         |
| ------ | --------- | ------------ | --------------- | --------------- |
| R1     | G0/0      | 10.10.10.1   | 255.255.255.252 | 10.10.10.0/30   |
| R1     | G0/1      | 192.168.10.1 | 255.255.255.0   | 192.168.10.0/24 |
| R2     | G0/0      | 10.10.10.2   | 255.255.255.252 | 10.10.10.0/30   |
| R2     | G0/1      | 20.20.20.1   | 255.255.255.252 | 20.20.20.0/30   |
| R3     | G0/0      | 20.20.20.2   | 255.255.255.252 | 20.20.20.0/30   |
| R3     | G0/1      | 192.168.20.1 | 255.255.255.0   | 192.168.20.0/24 |

💻 PC Addressing
Left LAN
| Device | IP Address    | Subnet Mask   | Default Gateway |
| ------ | ------------- | ------------- | --------------- |
| PC0    | 192.168.10.10 | 255.255.255.0 | 192.168.10.1    |
| PC1    | 192.168.10.20 | 255.255.255.0 | 192.168.10.1    |
| PC2    | 192.168.10.30 | 255.255.255.0 | 192.168.10.1    |

Right LAN
| Device | IP Address    | Subnet Mask   | Default Gateway |
| ------ | ------------- | ------------- | --------------- |
| PC3    | 192.168.20.10 | 255.255.255.0 | 192.168.20.1    |
| PC4    | 192.168.20.20 | 255.255.255.0 | 192.168.20.1    |
| PC5    | 192.168.20.30 | 255.255.255.0 | 192.168.20.1    |
