# Installing Proxmox VE (Bare-Metal Hypervisor)

## Phase 1: Getting Proxmox Ready for Installation
Before touching the server hardware, we must prepare the installation media using the Primary Administration Workstation.

**1. Download the ISO File:**
* Download the official Proxmox Virtual Environment (VE) ISO Installer from the official site: [Proxmox Downloads Page](https://www.proxmox.com/en/downloads)
* Ensure you have a USB flash drive with at least 8GB of storage space.

**2. Flash the USB Drive:**
We use **BalenaEtcher** to cleanly flash the ISO file onto the USB drive, making it a bootable device.
* Open BalenaEtcher.
* Click **Flash from file** and select the downloaded Proxmox `.iso` file.
* Click **Select target** and choose your USB flash drive. 
* Click **Flash!** and wait for the validation to complete.

---

## Phase 2: Installing Proxmox on the Bare Metal

**1. Hardware Boot Override:**
* Plug the flashed USB drive into the target PC/Server.
* Turn on the PC and immediately spam **F2** (or **F12** depending on the motherboard) to enter the BIOS menu.
* *Note: Ensure "Secure Boot" is disabled in the BIOS security settings, or the Linux kernel will not boot.*
* Navigate to the **Boot** tab using the `->` `<-` arrow keys.
* Locate your USB drive (often labeled `USB HDD`) and move it to the absolute top of the priority list (usually by pressing **F6**).
* Press **F10** and hit `Enter` to save the configuration and exit.

**2. The Installation Process:**
The PC will reboot and launch the Proxmox GRUB bootloader. The setup remains straightforward but requires precise network and storage configurations.

![](./images%20/installing_proxmox/proxmox.home.png)

* **Boot Menu:** Select **Install Proxmox VE (Graphical)**.
* **EULA:** Read and accept the End User License Agreement.
* **Target Hard Disk:** *CRITICAL STEP.* Select the exact drive where the Proxmox OS (The Brain) will live (e.g., the 96GB SSD). Do *not* select your mass storage vault drive here. You can click "Options" to verify the filesystem (leave as default `ext4`).
* **Location and Timezone:** Select your Country, Timezone, and Keyboard Layout.
* **Administration Password and Email:** * **Password:** Create a highly secure password. This is your `root` master key for the entire data center.
  * **Email:** Enter a valid email address. Proxmox will use this to send critical system alerts and hardware failure warnings.
* **Management Network Configuration:** *This dictates how you will remotely access the server.*
  * **Management Interface:** Select the active physical Ethernet port connecting the server to the router.
  * **Hostname (FQDN):** Name your server (e.g., `pve.soclab.local`).
  * **IP Address:** Assign a static IP outside of your router's normal DHCP range (e.g., `192.168.x.x`).
  * **Gateway:** Enter your home router's IP address (e.g., `192.168.x.x`).
  * **DNS Server:** Enter your router's IP or a public DNS like `1.1.1.1` or `8.8.8.8`.

Click **Next**, verify the summary, and click **Install**. 

Once the installation successfully completes, the server will reboot. **(Remove the USB drive during this reboot so it doesn't start the installer again!).** A black terminal screen will appear showing the web access IP address.

![](./images%20/installing_proxmox/proxmox.ip.webp)

---

## Phase 3: Accessing Proxmox on the Web Interface

The server is now running headless. All further management is done remotely from your Primary Workstation.

**1. Navigate to the Web GUI:**
* Open a web browser on your Workstation.
* Type the static IP address you assigned during setup, appended with the secure port `8006`. 
* Example: **`https://192.168.100.1:8006`**

**2. Bypass the Security Warning:**
* Your browser will throw a severe warning saying "Your connection is not private." This is completely normal for Enterprise IT labs. It happens because Proxmox generates its own self-signed SSL certificate rather than buying a public one.
* Click **Advanced** -> **Proceed to [IP Address] (unsafe)**.

**3. The Login Screen:**
* **Username:** `root`
* **Password:** The master password you created during Phase 2.
* **Realm:** Leave as `Linux PAM standard authentication`.
* Click **Login**. *(If a "No valid subscription" box pops up, simply click OK to dismiss it. The free version is fully functional).*