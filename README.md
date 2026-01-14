# DHCP Network Configuration Report

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco%20Packet%20Tracer-9.0.0-blue?style=flat-square&logo=cisco)
![Windows 11](https://img.shields.io/badge/Windows%2011-Pro%2064--bit-0078D6?style=flat-square&logo=windows11)
![Build](https://img.shields.io/badge/Build-10.0.26200-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)

## Table of Contents
- [Network Overview](#network-overview)
- [Network Architecture](#network-architecture)
  - [Physical Topology](#physical-topology)
  - [Network Connectivity](#network-connectivity)
  - [Network Topology Diagram](#network-topology-diagram)
- [Configuration Details](#configuration-details)
  - [Server0 (DHCP Server)](#1-server0-dhcp-server)
  - [Cisco 3560 Multilayer Switch](#2-cisco-3560-multilayer-switch-coredistribution)
  - [Switch 1 (Cisco 2960)](#3-switch-1-cisco-2960)
  - [Switch 2 (Cisco 2960)](#4-switch-2-cisco-2960)
  - [Client Computers](#5-client-computers-31-total)
- [Troubleshooting Summary](#troubleshooting-summary)
- [Connectivity Verification](#connectivity-verification)
- [Network Summary](#network-summary)

## Network Overview
Successfully configured a hierarchical three-layer network topology in Cisco Packet Tracer serving 31 client computers with automatic IP address assignment via DHCP.

## Network Architecture

### Physical Topology
- **Core Layer**: Cisco 3560 Multilayer Switch
- **Access Layer**: Two Cisco 2960 Switches
  - Switch 1: 15 computers (Fa0/1-15)
  - Switch 2: 16 computers (Fa0/1-16)
- **Server**: PT Server (Server0) connected to 3560 switch
- **Total Endpoints**: 31 client computers + 1 server

### Network Connectivity
- Switch 1 uplink: Fa0/16 → 3560 Fa0/1
- Switch 2 uplink: Fa0/17 → 3560 Fa0/2
- Server0: Connected to 3560 Fa0/3

### Network Topology Diagram
![Network Topology](images/Cisco%20Packet%20Tracer%20Simulation.png)
*Figure 1: Complete network topology showing hierarchical three-layer design*

## Configuration Details

### 1. Server0 (DHCP Server)
**IP Configuration:**
- IP Address: 192.168.1.10
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.1.1

**DHCP Pool Settings:**
- Pool Name: StudentLab
- Network: 192.168.1.0/24
- IP Range: 192.168.1.50 - 192.168.1.84 (35 addresses)
- Default Gateway: 192.168.1.1
- DNS Server: 192.168.1.10
- DHCP Service: Enabled

### 2. Cisco 3560 Multilayer Switch (Core/Distribution)
**Management Interface:**
- VLAN 1 IP: 192.168.1.1/24 (Network Gateway)
- Status: Enabled

**DHCP Configuration (Redundant):**
- Excluded Addresses: 192.168.1.1 - 192.168.1.49
- DHCP Pool: StudentLab
- Network: 192.168.1.0/24
- Default Router: 192.168.1.1
- DNS Server: 192.168.1.10

**Port Configuration:**
- Fa0/1: Access mode, VLAN 1 (Switch 1 uplink)
- Fa0/2: Access mode, VLAN 1 (Switch 2 uplink)
- Fa0/3: Access mode, VLAN 1 (Server0 connection)

### 3. Switch 1 (Cisco 2960)
**Management Interface:**
- VLAN 1 IP: 192.168.1.2/24
- Status: Enabled

**Port Configuration:**
- Fa0/1-15: Access ports, VLAN 1 (15 computers)
- Fa0/16: Uplink to 3560 Fa0/1, VLAN 1

### 4. Switch 2 (Cisco 2960)
**Management Interface:**
- VLAN 1 IP: 192.168.1.3/24
- Status: Enabled

**Port Configuration:**
- Fa0/1-16: Access ports, VLAN 1 (16 computers)
  - **Note**: Initially misconfigured on VLAN 10; corrected to VLAN 1
- Fa0/17: Uplink to 3560 Fa0/2, VLAN 1

### 5. Client Computers (31 Total)
**IP Configuration Method:** DHCP

**Assigned IP Range:**
- First computer: 192.168.1.50
- Last computer: 192.168.1.82
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.1.1
- DNS Server: 192.168.1.10

## Troubleshooting Summary

### Issues Encountered and Resolved:

1. **VLAN Mismatch (Switch 1)**
   - Problem: Port Fa0/16 configured on VLAN 10
   - Solution: Reconfigured to VLAN 1 using `switchport access vlan 1`

2. **Duplicate Uplink Connection**
   - Problem: Both switches initially connected to same port (Fa0/1) on 3560
   - Solution: Redistributed connections (Switch 1 → Fa0/1, Switch 2 → Fa0/2)

3. **Switch 2 DHCP Failure**
   - Problem: Computer ports on VLAN 10, uplink on VLAN 1 (inter-VLAN communication failure)
   - Solution: Moved all ports Fa0/1-16 to VLAN 1 using `interface range fa0/1-16` command

4. **IP Address Conflict**
   - Problem: Both 2960 switches initially assigned 192.168.1.2
   - Solution: Changed Switch 2 to 192.168.1.3

## Connectivity Verification

### Ping Test Results (Server0 → Last Computer)
![Ping Test](images/Ping%20Test%20Result.png)

*Figure 2: Successful ping test confirming end-to-end connectivity*

```bash
Source: 192.168.1.10 (Server0)
Destination: 192.168.1.82 (PC31)

Packets Sent: 4
Packets Received: 4
Packet Loss: 0%
Round Trip Time:
  - Minimum: 0ms
  - Maximum: 12ms
  - Average: 3ms
```

**Result:** Full connectivity confirmed across all network layers.

## Network Summary

| Device Type | Quantity | IP Range | VLAN |
|-------------|----------|----------|------|
| Server | 1 | 192.168.1.10 | 1 |
| Core Switch | 1 | 192.168.1.1 | 1 |
| Access Switches | 2 | 192.168.1.2-3 | 1 |
| Client Computers | 31 | 192.168.1.50-82 | 1 |

**Subnet:** 192.168.1.0/24  
**Available Host IPs:** 254  
**Used IPs:** 34 (server + switches + 31 computers)  
**Reserved IPs:** 1-49 (infrastructure)  

**DHCP Pool:** 50-84 (35 addresses)  
