# HiveSpace-Enterprise-Network
A documented office network design and implementation project using Cisco Packet Tracer.

## Project Overview
This project focuses on building a small office network using Cisco Packet Tracer. The network connects two staff PCs through a Cisco switch to a router. Static IP addressing is configured to establish communication between all devices.

## Objectives
- Build a basic LAN using Cisco Packet Tracer.
- Configure one router, one switch, and two PCs.
- Assign static IPv4 addresses to network devices.
- Configure the default gateway.
- Test network connectivity using ping commands.
- Document the network configuration and testing results.

## Network Topology

The network consists of:
- 1 Cisco 2911 Router
- 1 Cisco 2960-24TT Switch
- 2 PCs (PC0 and PC1)

### Network Connections
- PC0 → Switch Fa0/1
- PC1 → Switch Fa0/2
- Router GigabitEthernet0/0 → Switch Fa0/3

## IP Addressing Plan

Network Address: `192.168.10.0/24`

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| Router0 | Gig0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| PC0 | FastEthernet0 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC1 | FastEthernet0 | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| Switch | VLAN 1 | 192.168.10.4 | 255.255.255.0 | 192.168.10.1 |

## Subnetting Calculation

- Network: 192.168.10.0/24
- Subnet Mask: 255.255.255.0
- Total Addresses: 256
- Usable Host Addresses: 254
- Network Address: 192.168.10.0
- First Usable IP: 192.168.10.1
- Last Usable IP: 192.168.10.254
- Broadcast Address: 192.168.10.255

All devices are configured within the same subnet.

## Device Configuration

### Router Configuration
The router interface GigabitEthernet0/0 was configured with IP address `192.168.10.1/24` and enabled using the `no shutdown` command.

### PC Configuration
Both PCs were configured with static IP addresses and the router's IP address as their default gateway.

### Switch Configuration
The switch was assigned a management IP address on VLAN 1 (`192.168.10.4`) to allow remote management.

## Connectivity Testing

Ping commands were used to verify communication between network devices.

| Source | Destination | Purpose |
|---|---|---|
| PC0 | PC1 | Test communication between PCs |
| PC0 | Router | Test gateway connectivity |
| PC1 | PC0 | Test reverse PC connectivity |
| PC1 | Router | Test gateway connectivity |

**Test Results:** See the `outputs/` folder for ping results.

## Repository Structure

- `README.md` – Project overview and documentation.
- `Basic-Network-Configuration.pdf` – Detailed lab report.
- `configs/` – Router and switch configuration files.
- `outputs/` – Ping and verification results.
- `packet-tracer/` – Cisco Packet Tracer project file.

## Conclusion

This lab provided practical experience in basic LAN configuration, static IP addressing, subnet masks, default gateways, and connectivity testing. The successful ping tests demonstrated communication between the network devices.

## Tools Used
- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

