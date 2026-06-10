# Operating System Installation (Windows-Victim) Windows Enterprise Version 

With the virtual hardware provisioned, the next step is to install the operating systems. Windows 11 Enterprise Evaluation requires specific interventions during setup when installed on an enterprise hypervisor like Proxmox, particularly regarding high-speed storage drivers and offline (air-gapped) installation requirements.

---

## Part 1: The Initial Boot & BIOS Handoff

1. Navigate to the **`Windows-Victim`** VM in Proxmox and click on **Console** to view the virtual monitor.
2. Click **Start** at the top right.
3. **CRITICAL:** Immediately click inside the Console window and press **Spacebar** when prompted with *"Press any key to boot from CD or DVD..."* (Failing to do this drops the VM into the UEFI Shell).
4. When the Windows Setup screen appears, select the language and click **Next**, then **Install Now**.
5. Accept the EULA and select **Custom: Install Windows only (advanced)**.

---

## Part 2: The Driver Injection (Resolving "No Drives Found")

**The Problem:** The virtual machine was built using `VirtIO SCSI` for its hard drive controller to maximize enterprise server performance. The default Windows 11 ISO does not contain VirtIO drivers, resulting in a blank storage screen.

**The Solution:**
1. **Source the Drivers:** Download the official enterprise drivers (`virtio-win.iso`) directly from the [Fedora Project Repository](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso) to the Administration Workstation.
2. **Upload to Vault:** Upload the `virtio-win.iso` into the Proxmox `Vault-1TB` ISO Images folder.
3. **Mount the Virtual CD:** * Navigate to the `Windows-Victim` **Hardware** tab.
   * Click **Add -> CD/DVD Drive**.
   * Set Bus to `IDE 0`.
   * Select the `virtio-win.iso` from the Vault.
4. **Inject the Driver:**
   * Return to the Windows Setup **Console**.
   * Click **Load driver** -> **Browse**.
   * Expand the newly mounted CD drive.
   * Navigate to the specific driver path: **`vioscsi` -> `w11` -> `amd64`**.
   * Click **OK**, select the **Red Hat VirtIO SCSI pass-through controller**, and click **Next**.
5. The 64GB unallocated drive will successfully appear. Select it and click **Next** to begin the installation.

---

## Part 3: The Network Bypass (Air-Gapped Setup)

**The Problem:** The `Windows-Victim` machine is deliberately connected to `vmbr1` (The Dark Lab network), meaning it has zero internet connectivity. Windows 11 defaults to blocking installation progress unless connected to the internet to force a Microsoft Account login.

**The Solution:** We must bypass the Out-Of-Box Experience (OOBE) network requirement to create a secure, local offline administrator account.

1. Allow Windows to copy files and reboot multiple times. *(Note: Do NOT press any keys during these automatic reboots).*
2. Wait until the setup reaches the first blue OOBE screen asking: **"Is this the right country or region?"**
3. Click inside the Console and press **Shift + F10** (or `fn + Shift + F10` on Mac).
4. An Administrator Command Prompt will open.
5. Type the following command exactly and press Enter:
   `oobe\bypassnro`
6. The virtual machine will instantly reboot one final time.
7. When the setup screen returns, a new option will appear: **"I don't have internet"**.
8. Click this option, followed by **"Continue with limited setup"**, to successfully create an offline Local Administrator account.