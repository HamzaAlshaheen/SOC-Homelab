# MASTER BLUEPRINT: Hybrid-Cloud SOC & Malware Detonation Lab

This document serves as the official architectural design and execution plan for the localized data center. This environment is engineered as a zero-trust, micro-segmented infrastructure.

---

## 1. THE CORE OBJECTIVE
To build an enterprise-grade Security Operations Center (SOC) simulation on a single, repurposed hardware node. This environment allows for the safe detonation of malware, execution of offensive network attacks (Red Teaming), and the real-time monitoring of security telemetry (Blue Teaming) without jeopardizing the physical local area network (LAN).

## 2. THE PHYSICAL HARDWARE (NODE 1)
* **The Host Machine:** Acer Aspire F5-573 15.6" Laptop
* **Compute / Memory:** Intel Core i5-6267U with **8 GB DDR4 RAM**.
    * *Architectural Constraint:* Due to the 8GB limit, workloads must be orchestrated. 
* **Storage:** 1TB SSD & 96GB SSD (Utilizing LVM-Thin Provisioning for elastic, lightweight virtual disks).
* **Networking:** Gigabit Ethernet LAN (Wired connection configured for Wake-on-LAN remote booting).

## 3. THE HYPERVISOR ENGINE
* **Operating System:** Proxmox Virtual Environment (VE)
* **Type:** Type-1 (Bare-Metal). It replaces the native operating system completely to act as the foundational infrastructure layer.
* **Management:** 100% "Headless" administration. Controlled remotely via the Primary Administration Workstation using the Proxmox Web GUI over HTTPS.

## 4. THE NETWORK TOPOLOGY (MICRO-SEGMENTATION)
The environment is divided into two software-defined virtual switches (bridges):
* **`vmbr0` (The Safe LAN):** The external interface connected to the physical home router. It provides internet access and communicates directly with the Primary Administration Workstation.
* **`vmbr1` (The Dark Lab):** A completely isolated, air-gapped virtual network. Malware and attacks executed here cannot physically escape to `vmbr0`.

## 5. THE VIRTUAL MACHINES (THE ACTORS)
1. **The Border Guard (OPNsense Firewall)**
   * **Type:** VM
   * **Location:** Bridged across both `vmbr0` (WAN) and `vmbr1` (LAN).
   * **Purpose:** Enforces a "Default Deny" inbound rule to protect the physical network, while utilizing Stateful NAT to allow outbound traffic (logs/updates) to escape the isolated lab.
2. **The Victim (Windows 10/11 Enterprise Evaluation)**
   * **Type:** VM
   * **Location:** Isolated on `vmbr1`.
   * **Purpose:** The target of the simulated attacks. The Enterprise Evaluation edition is utilized to legally ensure Microsoft Remote Desktop (RDP) capabilities are fully unlocked.
3. **The Attacker (Kali Linux)**
   * **Type:** VM
   * **Location:** Isolated on `vmbr1`.
   * **Purpose:** The weaponized machine used to launch brute-force attacks, port scans, and malware payloads against the Windows Victim.
4. **The Storage (TurnKey Linux File Server)**
   * **Type:** LXC (Lightweight Linux Container to minimize RAM overhead).
   * **Location:** Placed safely on `vmbr0`.
   * **Purpose:** High-speed NAS file sharing with the Primary Administration Workstation.
5. **The Future Expansion (Windows Server AD)**
   * **Type:** VM
   * **Location:** Isolated on `vmbr1`.
   * **Purpose:** To simulate corporate enterprise domains (powered on only when compute resources are freed by shutting down other VMs).

## 6. TELEMETRY & SECURE REMOTE ACCESS (ZERO-TRUST)
To bypass the OPNsense inbound firewall blocks without compromising the perimeter's security, an overlay mesh VPN is utilized:
* **The Telemetry (Wazuh SIEM):** A Wazuh Agent runs invisibly on the Windows Victim. It captures security alerts (e.g., failed logins from Kali), encrypts them inside a **Tailscale** tunnel, and routes them securely *outbound* to the Wazuh Manager dashboard running on the Primary Administration Workstation.
* **The Management (Remote Desktop):** The Primary Administration Workstation uses the exact same **Tailscale** tunnel to initiate a fluid, high-definition Microsoft RDP connection *inbound* to the Windows Victim. 
* **The Fallback:** The Proxmox `noVNC` web console provides emergency out-of-band management to any VM directly through the hypervisor if the network or Tailscale tunnel fails.

* **Demonstrable Skills:** Deep understanding of network segmentation, hypervisor resource management under compute constraints, stateful firewall logic, and SIEM alert generation.
