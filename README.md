# Hospital Network Security System

## Overview

The Hospital Network Security System is a network security project designed and simulated using Cisco Packet Tracer. The project focuses on designing a secure hospital network that protects sensitive patient information through network segmentation, access control, firewall configuration, and encrypted communication.

The network separates hospital departments into different VLANs to control communication and restrict unauthorized access to sensitive resources.

## Objectives

- Design a secure hospital network infrastructure.
- Protect confidential patient records.
- Implement VLAN-based network segmentation.
- Configure inter-VLAN routing.
- Apply Access Control Lists (ACLs).
- Configure a Cisco ASA firewall and NAT.
- Enable HTTPS encryption for secure server communication.

## Network Architecture

The network consists of the following devices:

- 6 PCs
- 2 Servers
- 1 Multilayer Switch
- 2 Cisco 2811 Routers
- 1 Cisco ASA Firewall

## VLAN and IP Addressing

| Department / Device | VLAN | IP Address |
|---|---|---|
| Doctor PC 1 | 10 | 10.1.10.10 |
| Doctor PC 2 | 10 | 10.1.10.11 |
| Nurse PC 1 | 20 | 10.1.20.10 |
| Nurse PC 2 | 20 | 10.1.20.11 |
| Admin PC 1 | 30 | 10.1.30.10 |
| Admin PC 2 | 30 | 10.1.30.11 |
| Patient Records Server | 100 | 10.1.100.10 |
| Web Server | 100 | 10.1.100.11 |

Subnet Mask: 255.255.255.0

## Security Features

### 1. VLAN Segmentation
Separate VLANs were created for Doctors, Nurses, Administration, and Servers to isolate network traffic and reduce unnecessary broadcasts.

### 2. Inter-VLAN Routing
A multilayer switch was configured with VLAN interfaces to enable controlled communication between different network segments.

### 3. Access Control Lists (ACLs)
ACLs were implemented to enforce department-based access permissions.

- Doctors can access patient records and the internet.
- Nurses have restricted access, with internet access permitted.
- Administrators can access other permitted VLANs but cannot access patient records.

### 4. Cisco ASA Firewall
A Cisco ASA firewall was configured to monitor and filter traffic between the internal hospital network and the external network.

### 5. Network Address Translation (NAT)
NAT was configured to allow internal private IP addresses to communicate with external networks.

### 6. HTTPS Encryption
HTTPS was enabled on both servers to encrypt web communication and help protect sensitive information.

## Testing and Verification

The following tests were performed:

- Doctor-to-Nurse communication: Blocked by ACLs.
- Doctor-to-Patient Records Server: Allowed.
- Admin-to-Patient Records Server: Blocked by ACLs.
- Doctor internet access: Allowed.
- Nurse internet access: Configured with restrictions.

## Technologies and Tools

- Cisco Packet Tracer
- Cisco IOS
- Cisco ASA Firewall
- VLANs
- Inter-VLAN Routing
- Access Control Lists (ACLs)
- Network Address Translation (NAT)
- HTTPS

## Project Outcome

The project demonstrates how network segmentation, firewall protection, access control, and encrypted communication can be combined to build a more secure hospital network.

It provides a practical understanding of network security principles and their application in a healthcare environment.

## Author

**Zainab Sultan**

National Textile University, Faisalabad

BS Computer Science
