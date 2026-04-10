# Enterprise Network Device Configurations

This document outlines the detailed configuration parameters for all Layer 2 and Layer 3 devices deployed in the Cisco Packet Tracer simulation.

## IP Address Configuration Table

| Device Name | Interface | Device IP Address | Subnet Mask | Default Gateway |
|-------------|-----------|-------------------|-------------|-----------------|
| **--- LAN A (192.168.1.0/24) ---** | | | | |
| PC1 | Fa0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 (R1) |
| PC2 | Fa0 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 (R1) |
| PC3 | Fa0 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 (R1) |
| PC4 | Fa0 | 192.168.1.13 | 255.255.255.0 | 192.168.1.1 (R1) |
| PC0 | Fa0 | 192.168.1.14 | 255.255.255.0 | 192.168.1.1 (R1) |
| **--- LAN B (192.168.2.0/24) ---** | | | | |
| PC6 | Fa0 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 (R2) |
| PC7 | Fa0 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 (R2) |
| PC8 | Fa0 | 192.168.2.13 | 255.255.255.0 | 192.168.2.1 (R2) |
| PC9 | Fa0 | 192.168.2.14 | 255.255.255.0 | 192.168.2.1 (R2) |
| Server0 | Fa0 | 192.168.2.100 | 255.255.255.0 | 192.168.2.1 (R2) |
| Server1 | Fa0 | 192.168.2.101 | 255.255.255.0 | 192.168.2.1 (R2) |
| **--- LAN C (192.168.3.0/24) ---** | | | | |
| PC10 | Fa0 | 192.168.3.10 | 255.255.255.0 | 192.168.3.1 (R3) |
| PC11 | Fa0 | 192.168.3.11 | 255.255.255.0 | 192.168.3.1 (R3) |
| PC12 | Fa0 | 192.168.3.12 | 255.255.255.0 | 192.168.3.1 (R3) |
| PC13 | Fa0 | 192.168.3.13 | 255.255.255.0 | 192.168.3.1 (R3) |
| PC14 | Fa0 | 192.168.3.14 | 255.255.255.0 | 192.168.3.1 (R3) |
| Server2| Fa0 | 192.168.3.100 | 255.255.255.0 | 192.168.3.1 (R3) |

## Router Configuration Table (OSPF & BGP)

| Router | Section | Command / Detail | Configuration Value | Protocol Role |
|--------|---------|------------------|---------------------|---------------|
| **R1 (OSPF)** | Interface Fa0/0 | IP Address | 192.168.1.1 255.255.255.0 | Gateway for LAN A |
| | Interface Fa1/0 | IP Address | 10.1.1.1 255.255.255.252 | Link to R2 |
| | OSPF 1 | Router ID | 1.1.1.1 | Internal OSPF |
| | | Network Command | 192.168.1.0 0.0.0.255 area 0 | Advertise LAN A |
| | | Network Command | 10.1.1.0 0.0.0.3 area 0 | Link to R2 |
| **R2 (ASBR, Central)**| Interface Fa0/0 | IP Address | 192.168.2.1 255.255.255.0 | Gateway for LAN B |
| | Interface Fa1/0 | IP Address | 10.1.1.2 255.255.255.252 | Link to R1 (OSPF) |
| | Interface Fa0/1 | IP Address | 10.1.1.5 255.255.255.252 | Link to R3 (BGP) |
| | OSPF 1 | Router ID | 2.2.2.2 | Connects R1 & LAN B |
| | | Network Command | 10.1.1.0 0.0.0.3 area 0 | Link to R1 |
| | | Network Command | 192.168.2.0 0.0.0.255 area 0 | Advertise LAN B |
| | | Redistribution | redistribute bgp 65001 subnets | Advertise LAN C to OSPF |
| | BGP 65001 | Router ID | 2.2.2.2 | AS 65001 |
| | | Neighbor Command | neighbor 10.1.1.6 remote-as 65002 | eBGP Peering with R3 |
| | | Network Command | network 192.168.2.0 mask 255.255.255.0 | Advertise LAN B |
| | | Redistribution | redistribute OSPF1 | Advertise LAN A/B to BGP |
| **R3 (BGP)** | Interface Fa0/0 | IP Address | 192.168.3.1 255.255.255.0 | Gateway for LAN C |
| | Interface Fa0/1 | IP Address | 10.1.1.6 255.255.255.252 | Link to R2 |
| | BGP 65002 | Router ID | 3.3.3.3 | AS 65002 |
| | | Neighbor Command | neighbor 10.1.1.5 remote-as 65001 | eBGP Peering with R2 |
| | | Network Command | network 192.168.3.0 mask 255.255.255.0 | Advertise LAN C |

*Extracted directly from the original project specification.*
