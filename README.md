# Enterprise Network Design for HQ and Branch Infrastructure

## Project Overview

This project presents an enterprise network design for a main headquarters and a branch office. The goal of the project is to redesign and improve an existing basic network infrastructure by introducing a more structured, secure, scalable, and manageable network architecture.

The proposed design includes network segmentation, centralized services, firewall protection, VPN access, server infrastructure, VoIP, Wi-Fi coverage, and a clear IP addressing scheme for both headquarters and branch environments.

Only the final network diagrams are shared in this repository. The original case study document is not included.

---

## Network Design Preview

### HQ Addressing Scheme

![HQ Addressing Scheme](Addressing%20Schema%20HQ%281%29.png)

---

### Branch Addressing Scheme

![Branch Addressing Scheme](Addressing%20Schema%20Branch%281%29.png)

---

## Business and Technical Context

The project models a medium-sized enterprise with two physical locations:

- Main headquarters
- Branch office

The previous network design was simple and lacked advanced control, segmentation, centralized access management, reliable Wi-Fi coverage, and structured server services.

The new design aims to improve:

- Network security
- Network performance
- Department-based segmentation
- Centralized user and device management
- Remote access to internal resources
- Voice communication
- File sharing
- Data backup
- Internet access management
- Future scalability

---

## Main Design Objectives

The proposed solution was designed to achieve the following objectives:

- Replace outdated network equipment with modern managed devices
- Use firewall protection at the edge of the network
- Segment departments using VLANs
- Provide centralized authentication and access control
- Add dedicated servers for key business services
- Improve Wi-Fi coverage and manageability
- Support VoIP communication
- Enable secure remote access through VPN
- Provide a structured IP addressing plan
- Improve monitoring, troubleshooting, and network administration

---

## Proposed Network Components

The proposed design includes the following components:

- FortiGate firewall/router
- Cisco managed switches with VLAN support
- Cisco PoE switches
- Grandstream access points
- VoIP / IP PBX system
- Active Directory server
- SQL server
- File server
- Backup server
- Application server
- Fingerprint / attendance device
- Printers
- Department user devices
- Wi-Fi users
- VPN connectivity between sites

---

## HQ Network Design

The headquarters network uses a structured internal addressing scheme based on the private IP range: `10.0.0.0/24`.

The HQ network includes several VLANs dedicated to different departments and services.

Example segmentation includes:

- Finance Department
- IT Department
- Marketing Department
- Sales Department
- HR Department
- Real Estate Department
- Wi-Fi users
- Servers
- Printers
- VoIP devices

This segmentation helps improve security, reduce unnecessary broadcast traffic, and make network management easier.

---

## Branch Network Design

The branch network uses a separate private addressing range: `192.168.1.0/24`.

The branch also includes VLAN-based segmentation for its internal departments and services.

Example segmentation includes:

- Facility Department
- Purchasing Department
- Warehouse Department
- Follow-up Department
- Wi-Fi users
- Local Active Directory server
- Printers
- Fingerprint / attendance device
- VoIP devices

The branch is connected securely to the headquarters using VPN, allowing access to centralized services and systems.

---

## VLAN and Addressing Strategy

The addressing scheme was designed according to location and department function.

The design uses VLANs to separate departments and network services. This helps provide:

- Better access control
- Improved security
- Easier troubleshooting
- Reduced network congestion
- Clearer responsibility per department
- More flexible network expansion

Each department receives a dedicated IP subnet or VLAN range according to its operational function.

---

## Server Infrastructure

The proposed solution includes centralized server services to support business operations.

The main server roles include:

### Active Directory Server

Used for central user authentication, device management, access control, and domain services.

### SQL Server

Used to host databases for internal business applications and operational systems.

### File Server

Used to store and share employee and departmental files centrally.

### Backup Server

Used to store backup copies of important data, files, and system information.

### Application Server

Used to host business applications and support internal operational workflows.

---

## Security and Remote Access

The design includes firewall and VPN components to strengthen network security.

Key security features include:

- Firewall protection using FortiGate
- VPN access for secure remote connectivity
- Departmental separation using VLANs
- Access permissions for server resources
- Centralized authentication through Active Directory
- Improved control over internal and external access

The VPN connection allows authorized users and branch devices to securely access services hosted at the headquarters.

---

## Wi-Fi and VoIP Improvements

The proposed design improves wireless and communication services by introducing:

- Managed access points
- Better Wi-Fi coverage
- Cloud-based or centralized Wi-Fi management
- VoIP system for employee communication
- PoE switches to support IP phones and access points

These improvements help provide more reliable communication and better service coverage across the organization.

---

## Network Media and Connectivity

The internal network is designed to use Ethernet cabling with Cat6 cables, supporting speeds of up to `1 Gbps`.

The design also assumes fiber-based internet connectivity from the service provider, with VPN communication between the headquarters and branch.

---

## Expected Results

The new network design is expected to provide:

- Better network performance
- Stronger security and access control
- Centralized user and device management
- Improved Wi-Fi coverage
- More reliable VoIP communication
- Easier monitoring and troubleshooting
- Better data protection through backup services
- Secure access between headquarters and branch
- More scalable infrastructure for future expansion

---

## Recommendations

To maintain the network effectively, the following actions are recommended:

- Monitor network performance regularly
- Apply security updates to servers and network devices
- Maintain regular backups
- Review firewall and VPN policies periodically
- Monitor bandwidth usage and network traffic
- Document network changes and configurations
- Use alerting and reporting tools for early issue detection
- Review VLAN and access permissions as the organization grows

---

## Tools and Techniques Used

- Network Design
- IP Addressing
- VLAN Planning
- Firewall and VPN Design
- Server Infrastructure Planning
- Active Directory Design
- VoIP Network Planning
- Wi-Fi Network Planning
- Network Segmentation
- Infrastructure Documentation
- Enterprise Network Architecture

---

## Skills Demonstrated

This project demonstrates skills in:

- Computer Networks
- Network Infrastructure Design
- IP Addressing Scheme Design
- VLAN Segmentation
- Firewall and VPN Planning
- Server Role Planning
- Active Directory Concepts
- Network Security
- Business IT Infrastructure Analysis
- Technical Documentation
- Systems Thinking
- IT Operations Support
- Network Troubleshooting Awareness

---

## Author

**Diaa Abu Arar**  
M.Sc. Informatics | IT, Data & Operations Analytics  
LinkedIn: [linkedin.com/in/diaa-abu-arar](https://www.linkedin.com/in/diaa-abu-arar)
