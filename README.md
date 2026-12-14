# Small Office Network Lab

## Overview

A small office network built in Cisco Packet Tracer using
VLANs, Router-on-a-Stick, DHCP, DNS, and ACLs.


# Small Office Network Lab

## Overview

A small office network built in Cisco Packet Tracer using
VLANs, Router-on-a-Stick, DHCP, DNS, and ACLs.

## Network Topology

[Topology screenshot]

## Devices

- 1x Cisco 2911 Router
- 1x Cisco 2960 Switch
- 4x PCs
- 1x Server

## VLAN Configuration

| VLAN | Purpose | Network | Gateway |
|------|---------|---------|---------|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Guest | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Server | 192.168.30.0/24 | 192.168.30.1 |

## IP Addressing

| Device | VLAN | IP |
|--------|------|----|
| STAFF-PC1 | 10 | 192.168.10.21 |
| STAFF-PC2 | 10 | 192.168.10.22 |
| GUEST-PC1 | 20 | 192.168.20.21 |
| GUEST-PC2 | 20 | 192.168.20.22 |
| SERVER1 | 30 | 192.168.30.10 |

## Technologies

- Cisco IOS
- VLANs
- 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- DNS
- ACL
- IPv4
- Network Troubleshooting

## Security

Guest VLAN is restricted from accessing:

- Staff network
- Server network

## Verification

- VLAN verification
- DHCP verification
- Inter-VLAN connectivity
- DNS resolution
- ACL testing

## Project File

The Cisco Packet Tracer `.pkt` file is included in this repository.

## Devices

- 1x Cisco 2911 Router
- 1x Cisco 2960 Switch
- 4x PCs
- 1x Server

## VLAN Configuration

| VLAN | Purpose | Network | Gateway |
|------|---------|---------|---------|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Guest | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Server | 192.168.30.0/24 | 192.168.30.1 |

## IP Addressing

| Device | VLAN | IP |
|--------|------|----|
| STAFF-PC1 | 10 | 192.168.10.21 |
| STAFF-PC2 | 10 | 192.168.10.22 |
| GUEST-PC1 | 20 | 192.168.20.21 |
| GUEST-PC2 | 20 | 192.168.20.22 |
| SERVER1 | 30 | 192.168.30.10 |

## Technologies

- Cisco IOS
- VLANs
- 802.1Q Trunking
- Router-on-a-Stick
- DHCP
- DNS
- ACL
- IPv4
- Network Troubleshooting

## Security

Guest VLAN is restricted from accessing:

- Staff network
- Server network

## Verification

- VLAN verification
- DHCP verification
- Inter-VLAN connectivity
- DNS resolution
- ACL testing

## Project File

The Cisco Packet Tracer `.pkt` file is included in this repository.
