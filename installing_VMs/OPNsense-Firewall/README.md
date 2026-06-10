# Dark Lab: Installing the OPNsense Firewall VM

Here is the documentation of how I installed and configured my OPNsense firewall inside Proxmox to manage my lab network.

### 1. Keymap Selection
When the FreeBSD installer booted up, my first step was to configure the keyboard. I simply chose to **Continue with default keymap**.

![Keymap Selection](/images%20/installing_VMs/OPNsense-Firewall/first.png)

### 2. Installation Mode
Next, the OPNsense Installer asked which task to perform. I selected **Install (UFS)** to proceed with the standard UFS GPT/UEFI Hybrid installation.

![Installation Mode](/images%20/installing_VMs/OPNsense-Firewall/sec.png)

### 3. Target Disk Selection
During the disk configuration step, I had to be careful to install the OS on the virtual hard drive rather than the installer disk. I selected my 32GB virtual disk (`da0` QEMU HARDDISK) to write the OS to, leaving the DVDROM (`cd0`) alone.

![Disk Selection](/images%20/installing_VMs/OPNsense-Firewall/third.png)

### 4. Interface Assignment
After the OS installed and the VM rebooted, it was time to configure the physical network cables (interfaces). I assigned `vtnet0` to be my **WAN** (connecting to my home network for internet) and `vtnet1` to be my **LAN** (the isolated gateway for my Dark Lab). 

![Interface Assignment](/images%20/installing_VMs/OPNsense-Firewall/config_1.png)

This completed the base installation of my firewall, laying the foundation for my secure, isolated lab environment!