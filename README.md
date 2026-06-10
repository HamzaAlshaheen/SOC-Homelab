# Hybrid-Cloud SOC Homelab

**Author:** Hamza Alshaheen (ICT Engineering Student)
*Please reference this repository when utilizing or sharing this architecture.*

> ⚠️ **Documentation Notice:** > This is the master index file for the SOC Homelab project. Each section provides a high-level overview of the phase. For detailed, step-by-step instructions, please click the integrated documentation links within each specific section.

---

## Introduction
As an ICT engineering student majoring in cybersecurity, my objective was to engineer a Zero-Trust Security Operations Center (SOC) homelab. This environment serves as a practical, real-world arena to simulate cyber attacks, analyze telemetry, and practice threat hunting. 

This project represents the culmination of academic theory combined with practical engineering, utilizing AI-assisted planning to bring the architecture to life. Everything from the ground up has been documented. Feel free to follow along with this repository to construct your own lab, or reach out to discuss the architecture and suggest improvements. 

The following diagram illustrates the final infrastructure of the lab:

![](./images%20/main_diagram.png)

## Hardware Requirements
To simulate this enterprise environment on a budget, the lab was built using limited physical resources:
* **Host Server:** 1x Laptop (8GB RAM)
* **Networking:** Standard Ethernet cabling

---

## 1. Architecture & Planning
Prior to touching the hardware, the environment was logically mapped. I defined the project requirements and drafted a comprehensive network blueprint to ensure a smooth deployment. 

The core requirements included:
* **Kali Linux:** The designated offensive/attacker node.
* **Windows 11:** The designated vulnerable victim/endpoint node.
* **OPNsense:** The edge firewall routing rules and controlling traffic flow.

🔗 **[View the Master Blueprint](SOC-blueprint.md)**

## 2. Hypervisor Installation (Proxmox VE)
To maximize the limited 8GB of hardware RAM, I chose Proxmox VE. Proxmox is a Type-1 (bare-metal) hypervisor, meaning it replaces the base operating system entirely. This provides vastly superior performance, resource allocation, and container (LXC) support compared to Type-2 hypervisors like VirtualBox.

🔗 **[View the Proxmox Installation Guide](installing_proxmox.md)**

## 3. Engineering the Isolated Network
A core requirement of malware analysis and attack simulation is containment. If something goes south, the home network must remain entirely protected. 

In this phase, I engineered a strictly isolated virtual bridge (`vmbr1`) inside Proxmox. This acts as an "invisible network" that traps the Windows and Kali VMs, with all inbound and outbound traffic strictly regulated by the OPNsense firewall.

🔗 **[View the Network Engineering Documentation](building_the_network.md)**

## 4. Preparing the Virtual Machines
Before provisioning the infrastructure, the necessary operating system ISO files for the firewall, attacker, and victim machines were procured and uploaded to the hypervisor storage.

🔗 **[View the ISO & VM Preparation Guide](preparing_VMs_and_firewall.md)**

## 5. Provisioning the Virtual Machines
With the ISOs staged and the network isolated, the virtual machines were formally built, allocated hardware resources, and connected to the `vmbr1` internal network.

🔗 **[View the VM Build Documentation](building_VMs.md)**

## 6. Post-Build: Remote Management
To manage the SOC efficiently without relying on the Proxmox web console, Remote Desktop Protocol (RDP) was configured to allow seamless administrative access to the virtualized nodes.
* 🔗 **[Windows RDP Configuration](./troubleshoting/windows_remote_desktop.md)**
* 🔗 **[Kali Linux RDP Configuration](./troubleshoting/kali_remote_desktop.md)**

### 6.1 Network Validation (ICMP Routing)
A critical post-build step was validating the routing between the Kali and Windows machines. Initially, ping requests failed due to strict endpoint firewalls. This required digging into the Windows Defender Firewall to write custom rules allowing ICMP traffic from the Kali subnet.
🔗 **[View the Ping/ICMP Troubleshooting Guide](./troubleshoting/windows_custom_rule_to_allow_ping.md)**

## 7.  Deploying the SIEM (Wazuh)
Wazuh acts as the brain of the SOC, detecting anomalies and ingesting system logs. In this phase, the Wazuh Manager was deployed on the macOS workstation, and the Wazuh Agent was installed on the vulnerable Windows VM. Both endpoints were successfully configured to establish a secure handshake.

🔗 **[View the Wazuh SIEM Deployment Guide](./wazuh/README.md)**

## 8. Establishing the Overlay Network (Tailscale)
Because the macOS workstation resides on the external Home WAN and the Windows VM resides within the isolated Proxmox LAN, standard routing was blocked. Instead of compromising the OPNsense firewall by opening unnecessary ports, Tailscale was deployed. This created an encrypted, NAT-traversing VPN tunnel to securely stream Wazuh telemetry between the two networks.

🔗 **[View the Tailscale Configuration Guide](./tailscale/README.md)**

## 9. Deploying Centralized Storage (NAS)
To maintain an efficient lab, a dedicated Network Attached Storage (NAS) server was deployed. To conserve RAM, this was built using a lightweight TurnKey Linux Container (LXC) rather than a heavy VM. It serves as a central data holder and personal cloud storage.

🔗 **[View the NAS Container Deployment Guide](./NAS/README.md)**

## 10 The Total Isolation 
The objective of this phase was to finalize the logical isolation of the Hybrid-SOC homelab. We needed to ensure that virtual machines on the `vmbr1` isolated network could access the public internet for realistic threat simulation, but were completely blocked from routing traffic to the host's physical home network (`vmbr0`).

🔗 **[View the Rule Execution Guide](isolation_rule.md)**

## 11. Finalizing the Lab (Disaster Recovery)
The final and most crucial phase of building a production-grade lab is ensuring disaster recovery. With the SOC fully operational, a comprehensive backup strategy was executed. Full snapshot-mode backups of all VMs and data were pushed to the NAS, ensuring the pristine state of the lab can be instantly restored at any time.

🔗 **[View the Lab Backup & Recovery Guide](./SOC-lab-backup/README.md)**

## 12. Lessons Learned & Core Competencies Acquired
Building this Hybrid-SOC from scratch provided hands-on experience with enterprise-grade infrastructure, networking, and security operations. Here are the key technical takeaways from this project:

### System Administration & Virtualization
* **Bare-Metal Hypervisors (Proxmox VE):** Learned to provision and manage a Type-1 hypervisor, including configuring virtual bridges (`vmbr1`) and managing storage pools.
* **Resource Optimization:** Discovered the architectural differences between heavy Virtual Machines (VMs) and lightweight Linux Containers (LXCs) by deploying the TurnKey NAS, maximizing the limited 8GB of host RAM.
* **Disaster Recovery Strategy:** Learned the critical, real-world distinction between **Snapshots** (temporary delta-file save states for risky changes) and **Full Backups** (permanent, compressed archives for disaster recovery), as well as utilizing **Templates** for rapid scaling.

### Advanced Networking & Firewall Engineering
* **Network Isolation:** Successfully implemented a strict Zero-Trust boundary using OPNsense to isolate the malware sandbox from the physical home network.
* **NAT Traversal & Overlay Networks:** Bypassed complex edge firewall port-forwarding by engineering a WireGuard-based Tailscale overlay network (Tailnet). This allowed secure, cross-platform log streaming between a cloud-connected macOS host and an internal, air-gapped Proxmox VM.
* **Host-Based Firewalls:** Gained experience troubleshooting and writing custom Windows Defender Firewall rules to allow ICMP (ping) traffic across specific subnets.

### Security Operations & SIEM Management (Wazuh)
* **SIEM Deployment:** Successfully deployed the Wazuh manager stack (v4.8.0) via Docker Compose, navigating and resolving complex host-level file permission and architecture translation issues (Apple Silicon/Rosetta 2).
* **Endpoint Telemetry:** Mastered the Wazuh Agent enrollment process, including diagnosing and resolving cryptographic key mismatches (`client.keys`) to establish secure TLS handshakes.
* **Threat Hunting Fundamentals:** Learned to ingest, parse, and analyze raw JSON telemetry, identifying both baseline informational logs (Level 3) and critical security incidents like authentication failures (Level 10).