# Sourcing the Architecture 

Before deploying any Virtual Machines, a Systems Architect must secure all necessary Operating System images (ISOs).

## Part 1: Procuring the Virtual Machines
All external operating systems must be downloaded to the Primary Administration Workstation before being pushed to the Proxmox server.

**1. The Attacker (Kali Linux)**
* **Purpose:** The weaponized Red Team machine used to launch exploits.
* **Architecture:** `amd64` (Standard 64-bit).
* **Source:** [Official Kali Linux Downloads](https://www.kali.org/get-kali/) (Select the "Installer Images" -> 64-bit).

**2. The Target (Windows 11 Enterprise Evaluation)**
* **Purpose:** The Blue Team victim machine where malware is detonated and logs are generated. Enterprise edition is required for native RDP (Remote Desktop Protocol) support.
* **Architecture:** `64-bit`.
* **Source:** [Microsoft Evaluation Center](https://www.microsoft.com/en-us/evalcenter/evaluate-windows-11-enterprise)

**3. The Border Guard (OPNsense Firewall)**
* **Purpose:** The perimeter defense that routes secure traffic via Tailscale and blocks malicious internal lab traffic from hitting the physical home router.
* **Architecture:** `amd64`
* **Image Type:** `dvd` (This ensures it downloads as a bootable `.iso`).
* **Source:** [Official OPNsense Downloads](https://opnsense.org/download/)
* **Critical Extraction Step (macOS):** OPNsense downloads as a compressed `.bz2` file. The native macOS Archive Utility will often fail to open this (Error 94). You must extract it via the Unix terminal:
  1. Open Terminal.
  2. Navigate to downloads: `cd ~/Downloads`
  3. Force extraction: `bunzip2 OPNsense-*.bz2`
  4. The result will be a clean `.iso` file.

## Part 2: Stocking the Vault
Once downloaded, all three `.iso` files must be pushed to the Proxmox hypervisor.
1. Log into the Proxmox Web GUI.
2. Navigate to **Datacenter -> pve -> Vault-1TB -> ISO Images**.
![](./images%20/preparing_VMs/upload.png)
3. Click **Upload** and transfer the Kali, Windows, and OPNsense files over the local network.

