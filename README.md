# Cisco Packet Tracer – Lab 02: VLAN Configuration

## Project Overview
This is my second hands-on networking project using Cisco Packet Tracer. In this lab, I configured VLANs on a Cisco switch to logically separate HR and IT departments.

## Lab Objectives
- Create VLAN 10 for the HR department.
- Create VLAN 20 for the IT department.
- Assign switch ports to the respective VLANs.
- Configure access ports.
- Verify VLAN configuration.
- Perform connectivity testing using Ping.

## Network Devices
- Cisco Catalyst 2960 Switch
- PCs for HR and IT departments
- Ethernet cables

## VLAN Configuration

| VLAN ID | VLAN Name |
|---|---|
| 10 | HR |
| 20 | IT |

## Technologies and Concepts
- Cisco Packet Tracer
- Virtual LAN (VLAN)
- VLAN Segmentation
- Access Ports
- Ethernet Switching
- Ping Connectivity Testing

## Verification Commands

```text
enable
show vlan brief
show interfaces status
show mac address-table
```

## Key Learning
- Learned how to create and configure VLANs.
- Understood logical network segmentation.
- Practiced assigning switch ports to VLANs.
- Verified VLAN membership using CLI commands.
- Understood that communication between different VLANs requires Layer 3 routing.

## Project Files
- `Lab02_VLAN_Configuration.pkt` – Packet Tracer project file
- `screenshots/` – Network topology and verification screenshots

## Author
Sai Kumar
