# Provisioning the Virtual Hardware

With the ISO files stored securely in the Vault and our dark network (`vmbr1`) established, the next phase is to build the virtual hardware. This process allocates the strict compute budget (CPU, RAM, Storage) and maps the virtual network interfaces to the hypervisor.

![](./images%20/building_VMs/diagram.png)
---

## Building the VM: OPNsense-Firewall

The Border Guard sits between the physical home network and the isolated lab. It requires two network interfaces to function as a router.

**1. General**
* **Node:** `pve`
* **Name:** `OPNsense-Firewall`
* **VM ID:** `100` (Starts at 100 default).
![General](./images%20/building_VMs/OPNsense-Firewall/general.png)

**2. OS**
* **Storage:** Select `Vault-1TB`.
* **ISO Image:** Choose the `OPNsense...iso` file.
* **Type:** Linux.
![OS](./images%20/building_VMs/OPNsense-Firewall/os.png)

**3. System**
* Leave all settings at their default values for standard Linux routing.
![System](./images%20/building_VMs/OPNsense-Firewall/system.png)

**4. Disks**
* **Storage:** Local LVM or Vault-1TB.
* **Disk size (GiB):** `32` (Firewalls require minimal storage).
![Disks](./images%20/building_VMs/OPNsense-Firewall/disks.png)

**5. CPU**
* **Cores:** `2`
![CPU](./images%20/building_VMs/OPNsense-Firewall/cpu.png)

**6. Memory**
* **Memory (MiB):** `1024` (Allocating 1GB of RAM to fit the compute budget).
![Memory](./images%20/building_VMs/OPNsense-Firewall/memory.png)

**7. Network**
* **Bridge:** `vmbr0` (This acts as the WAN port connecting to the home internet).
![Network](./images%20/building_VMs/OPNsense-Firewall/network.png)

**8. Confirm**
* Review the configuration and click Finish.
![Confirm](./images%20/building_VMs/OPNsense-Firewall/confirm.png)

**9. Connecting to the Dark Lab (Dual-Homing)**
* Go to the hardware tab of the newly created VM.
* Click **Add -> Network Device**.
* Set the bridge to `vmbr1` (This acts as the LAN port connecting to the isolated lab).
![Connecting to Dark Lab](./images%20/building_VMs/OPNsense-Firewall/connecting_to_dark_lab.png)

---

## Building the VM: Windows-Victim

The Target machine requires specific virtual hardware configurations (UEFI and TPM) to satisfy Windows 11 installation requirements.

**1. General**
* **Name:** `Windows-Victim`
![General](./images%20/building_VMs/Windows-victim/general.png)

**2. OS**
* **Storage:** Select `Vault-1TB`.
* **ISO Image:** Choose the Windows 11 Enterprise Evaluation ISO.
* **Type:** Microsoft Windows (11/2022).
![OS](./images%20/building_VMs/Windows-victim/os.png)

**3. System (CRITICAL FOR WIN 11)**
* **Machine:** `q35`
* **BIOS:** `OVMF (UEFI)`
* **Add EFI Disk:** Checked (Select storage).
* **Add TPM:** Checked (Select storage, Version `v2.0`).
![System](./images%20/building_VMs/Windows-victim/system.png)

**4. Disks**
* **Disk size (GiB):** `64` (Minimum required for Windows).
![Disks](./images%20/building_VMs/Windows-victim/disks.png)

**5. CPU**
* **Cores:** `2`
![CPU](./images%20/building_VMs/Windows-victim/cpu.png)

**6. Memory**
* **Memory (MiB):** `4096` (Allocating 4GB of RAM).
![Memory](./images%20/building_VMs/Windows-victim/memory.png)

**7. Network**
* **Bridge:** `vmbr1` (This securely locks the victim inside the air-gapped lab).
![Network](./images%20/building_VMs/Windows-victim/network.png)

**8. Confirm**
* Review the configuration and click Finish.
![Confirm](./images%20/building_VMs/Windows-victim/confirm.png)

---

## Building the VM: Kali-Attacker

The Red Team machine. This is a standard Linux deployment isolated to the dark network.

**1. General**
* **Name:** `Kali-Attacker`
![General](./images%20/building_VMs/Kali-attacker/general.png)

**2. OS**
* **Storage:** Select `Vault-1TB`.
* **ISO Image:** Choose the Kali Linux ISO.
* **Type:** Linux.
![OS](./images%20/building_VMs/Kali-attacker/os.png)

**3. System**
* Leave all settings at their default values.
![System](./images%20/building_VMs/Kali-attacker/system.png)

**4. Disks**
* **Disk size (GiB):** `32`
![Disks](./images%20/building_VMs/Kali-attacker/disks.png)

**5. CPU**
* **Cores:** `2`
![CPU](./images%20/building_VMs/Kali-attacker/cpu.png)

**6. Memory**
* **Memory (MiB):** `2048` (Allocating 2GB of RAM).
![Memory](./images%20/building_VMs/Kali-attacker/memory.png)

**7. Network**
* **Bridge:** `vmbr1` (This ensures all offensive attacks stay within the lab environment).
![Network](./images%20/building_VMs/Kali-attacker/network.png)

**8. Confirm**
* Review the configuration and click Finish.
![Confirm](./images%20/building_VMs/Kali-attacker/confirm.png)