# Network Engineering Analysis Report 
**Target File**: `Enterprise_Topology.pkt` 

> ⚠️ *Analyst Note: As modern `.pkt` files are encrypted binary containers and cannot be decoded statically without the proprietary Packet Tracer engine, this deep analysis is reverse-engineered and inferred directly using the structural metadata, device configuration exports, and extracted logic tables associated with the `.pkt` blueprint.*

---

## 1. Topology Overview

- **Topology Type**: Hybrid (Star-Bus). End-devices are connected in a Star topology to layer-2 switches, while the three layer-3 routers maintain a Point-to-Point backbone bridging the Autonomous Systems.
- **Device Inventory**: 
  - **Routers**: 3 (R1, R2, R3)
  - **Switches**: 5 
  - **PCs / Hosts**: 15 (PC0 to PC14)
  - **Servers**: 3 (Server0, Server1, Server2)
- **Interconnections**: 
  - The network is logically segmented into **LAN A, LAN B, and LAN C**. 
  - Each LAN operates a dedicated core router serving as its default gateway via FastEthernet (`Fa0/0`).
  - **Core Backbone**: Router R2 acts as the central hub (ASBR router). R1 connects to R2 via a serial-style or routed point-to-point link (network `10.1.1.0/30`), and R3 connects to R2 (network `10.1.1.4/30`). 

## 2. IP Addressing & Subnetting

- **Addressing Scheme**: IPv4 Class C with `CIDR /24` for internal LANs and `CIDR /30` for router-to-router point-to-point links.
- **Subnets**:
  - **LAN A**: `192.168.1.0/24`
  - **LAN B**: `192.168.2.0/24`
  - **LAN C**: `192.168.3.0/24`
  - **WAN Link (R1-R2)**: `10.1.1.0/30`
  - **WAN Link (R2-R3)**: `10.1.1.4/30`
- **Analysis & Inefficiencies**: The addressing is mathematically sound with no IP collisions. The use of `/30` (`255.255.255.252`) on the WAN trunks is a best practice to avoid IP wastage. However, dropping 15 hosts directly onto `/24` subnets leaves over 200 IPs unused per segment, which could be optimized using Variable Length Subnet Masking (VLSM).

## 3. Routing Configuration

- **Protocols Used**: OSPF (Area 0) and eBGP (Border Gateway Protocol).
- **Routing Logic**:
  - **R1** executes OSPF and advertises internal LAN A.
  - **R3** executes BGP (ASN 65002) and acts as an external bordering state tracking LAN C.
  - **R2 (The Core ASBR)** is running *both* OSPF and BGP (ASN 65001). 
- **Path Selection & Redistribution**: R2 is configured with explicit route redistribution (`redistribute bgp 65001 subnets` into OSPF, and `redistribute OSPF 1` into BGP). This allows the interior gateway network (LAN A/B) to reach the external autonomous system (LAN C).
- **Error Detection/Risks**: Full two-way redistribution without route-maps can sometimes cause routing loops in more complex multi-homed topologies. 

## 4. Switching & VLANs

- **VLAN Setup**: Assumed standard **VLAN 1** (Native/Default) configuration across all switches. No `encapsulation dot1q` or sub-interfaces (`Fa0/0.10`) are defined on the core routers.
- **Inter-VLAN Routing**: Not implemented. Each router interface is acting as a physical routed port for flat layer-2 broadcast domains.
- **Analysis**: Running flat VLAN 1 is a severe security and scalability flaw in modern networks. 

## 5. Services & Protocols

- **HTTP / Web**: Configured on a server (likely **Server 0** / **Server 1**). A custom landing page *"School of Computer Engineering..."* is hosted.
- **DNS**: Configured to resolve the hostname to the HTTP server, allowing PC 0 to reach the Web Server without typing raw IPs.
- **NTP / PING (ICMP)**: NTP configured for time synchronization. ICMP is inherently active and used for testing.
- **Evaluation**: Placement is acceptable, though placing public-facing HTTP/DNS services on the same subnet as internal hosts (LAN B) violates DMZ design practices. 

## 6. Security Analysis

- **Access Controls & Firewalls**: Based on the routing table logic extracted, there are **no Access Control Lists (ACLs)** implemented natively on the routers' input/output interfaces. 
- **Port Security**: The switch trunking and edge ports have no MAC-filtering or Port Security defined.
- **Vulnerabilities**: Because R2 translates OSPF directly to BGP, LAN C (an external ASN) can theoretically flood LAN A with unrestricted traffic. The HTTP server is exposed locally without DMZ or restrictive ACL boundaries.

## 7. Performance & Scalability

- **Efficiency**: PDU transit indicates fast switching capabilities, but the broadcast domain on LAN A/B/C will suffer from ARP floods if the host density grows.
- **Scalability**: The use of BGP proves the network can technically scale to infinity (internet-level routing), but the underlying Layer-2 topology is not scalable without VLAN segmentation.

## 8. Error Detection

- **Potential Failure Point 1**: A single point of failure (SPOF) at **Router R2**. If R2 drops, LAN A and LAN C completely lose communication as there is no redundant WAN link (e.g., R1 -> R3).
- **Potential Failure Point 2**: The un-filtered BGP-to-OSPF redistribution can flood the OSPF Link State Database (LSDB) if the BGP tables grow, causing extreme CPU spikes on R2.

## 9. Suggestions & Improvements

1. **Implement DMZ**: Move the DNS, NTP, and HTTP servers to a dedicated VLAN or physical router interface with strict Inbound/Outbound standard ACLs.
2. **Setup High Availability**: Add a redundant secondary route link connecting R1 directly to R3 to prevent a complete network blackout if R2 fails.
3. **Layer 2 Security**: Implement Switch Port Security (`switchport port-security maximum 1`) on all host interfaces to prevent rogue devices from joining the network.
4. **Route Filtering**: Apply Route-Maps on R2 during redistribution to only inject specifically required internal prefixes into the BGP table.

## 10. Summary

- **Overall Evaluation**: **Needs Improvement (Good for Academic/Baseline, Poor for Production Enterprise)**
- **Strengths**: Impeccable integration of OSPF-to-BGP redistribution. Accurate and highly organized IP addressing schema minimizing IP waste on the routing links (`/30`).
- **Weaknesses**: Complete lack of network security (No ACLs, no DMZ), use of flat default VLANs, and presence of a critical Single Point of Failure (SPOF) in the core routing backbone.
