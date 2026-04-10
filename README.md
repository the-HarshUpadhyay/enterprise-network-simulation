# Enterprise Network Topology Simulation 🌐

![Network Topology](assets/images/w_1.png)

[![Cisco Packet Tracer](https://img.shields.io/badge/Cisco_Packet_Tracer-2FA4D9?style=for-the-badge&logo=cisco&logoColor=white)](#)
[![OSPF](https://img.shields.io/badge/OSPF-Dynamic_Routing-success?style=for-the-badge)](#)
[![BGP](https://img.shields.io/badge/BGP-Inter--domain-blue?style=for-the-badge)](#)

> A comprehensive multi-network enterprise topology demonstrating inter-domain and intra-domain routing using OSPF and BGP. 
> *Built for DCCN (CSS 2012) Internal Assessment 4 during my 2nd Year of Computer Engineering.*
> **Author**: Harsh Upadhyay (Reg No: 240911650)

## 📋 Overview

This project simulates a large-scale network architecture mirroring real-world enterprise environments. The topology encompasses three separate local area networks (LANs) interconnected through a core routing infrastructure. It demonstrates the seamless integration of **OSPF (Open Shortest Path First)** for internal routing and **BGP (Border Gateway Protocol)** for external, inter-domain routing across autonomous systems.

## 🎯 Core Objectives & Tasks

1. **Topology Design**: Set up a comprehensive network using Cisco Packet Tracer with 15 hosts, 3 routers, 5 switches, and 3 servers, operating on OSPF and BGP protocols.
2. **Connectivity Validation**: 
   - Verify ICMP connectivity across different subnets using ping.
   - Access Server 0 from PC 0 via a web browser to display the custom HTTP message: *"School of Computer Engineering, Harsh Upadhyay and 240911650"*.
3. **Routing Configuration Check**: Validate the correct propagation of routes via OSPF and BGP by displaying routing tables of all routers.
4. **Packet-Level Inspection**: Analyze the Protocol Data Unit (PDU) flow details across the Data Link, Network, and Transport layers.

## 🏗️ Architecture Design

The network is composed of:
- **15 End Hosts** distributed across 3 distinct subnets.
- **3 Core Routers** managing traffic flow and protocol translations.
- **5 Switches** for local traffic distribution.
- **3 Servers** providing core network services (DNS, NTP, and Web/HTTP).

### Network Subnets
| LAN | Network ID | Subnet Mask | Route Path | Protocol Focus |
|-----|------------|-------------|------------|----------------|
| **LAN A** | `192.168.1.0/24` | `/24` | `Router 1` | OSPF |
| **LAN B** | `192.168.2.0/24` | `/24` | `Router 3` | OSPF / BGP |
| **LAN C** | `192.168.3.0/24` | `/24` | `Router 3` | BGP |

*Note: Routers R1 and R3 are connected via serial links to enable seamless communication across all subnets.*

## 📂 Project Structure & Vital Documents

To make the project highly accessible and transparent to reviewers without Cisco Packet Tracer, the embedded configurations and visual screenshots have been fully extracted and structurally modeled:

```text
├── assets/
│   └── images/                      # Extracted visual proofs (Ping tests, PDU trails, Topology)
├── configs/                         # Routing core logic scripts placeholder
├── docs/
│   ├── Network_Analysis_Report.md   # **[NEW]** Deep-Dive Systems Evaluation & Vulnerability Report 
│   ├── Device_Configurations.md     # Extracted IP & Core Router Config IP Matrices
│   ├── Network_Design_Report.pdf    # Comprehensive legacy report
│   └── Network_Design_Report.docx   # Raw Assessment doc
├── simulation/
│   └── Enterprise_Topology.pkt      # Cisco Packet Tracer simulation file
└── README.md
```

## 🚀 Impact & Resume Quick-Hits

If you're reviewing my resume, here is a quick summary of the technical impact of this project:
- *Designed and simulated an enterprise-scale network topology across 15+ hosts, deploying Cisco IOS routers and layer-2 switches to establish robust intra-network communication.*
- *Integrated OSPF (Area 0) for high-speed internal route convergence and configured eBGP (ASN 65001/65002) to establish inter-domain communication across multiple autonomous systems.*
- *Reverse-engineered and analyzed core network health, identifying unsegmented Layer-2 domain scaling limitations and proposing zero-trust ACL deployments in a subsequent Systems Vulnerability Report.*

## 💻 How to Run

1. Open `simulation/Enterprise_Topology.pkt` in **Cisco Packet Tracer**.
2. Allow STP and OSPF/BGP routing tables to converge.
3. Open the Command Prompt on `PC 0` and ping across domains to verify connectivity.
4. Execute web tests via the Web Browser on `PC 0`.
