# Microsoft Remote Desktop Troubleshooting Summary

**What was the goal**
I wanted to set up a secure, isolated "Dark Lab" using OPNsense in Proxmox and connect to my internal Windows 11 VM from my Mac using Microsoft Remote Desktop.

**What went wrong**
My Mac kept getting an Error 0x204 (Network Timeout) when trying to RDP into the Windows machine through the firewall's WAN IP. The network traffic was being silently dropped before it could reach the Windows desktop.

**What we have tried**
* Turned off the Windows Defender Firewall on the VM to ensure it wasn't blocking the connection.
* Disabled the Proxmox Datacenter hardware firewall checkboxes on the virtual network adapters.
* Wrote a firewall rule to allow Ping (ICMP) and ran ping tests from my Mac.
* Pinged the firewall WAN (timed out) and then the Proxmox Host directly (succeeded), which proved my physical home Wi-Fi was innocent and the block was virtual.
* Used the OPNsense Live View log, filtered by my Mac's IP address, to physically watch the packets hit the firewall in real-time.

**What worked**
The OPNsense Live Log caught the issue red-handed: the default deny rule was dropping my RDP packets because my Mac's Remote Desktop app was trying to connect using **UDP** for better performance, but my NAT rule was strictly set to TCP. I edited the Destination NAT (Port Forward) rule, changed the protocol to **TCP/UDP**, and set the filter rule association to **Pass**. Once I applied those changes, the trap door opened and I got in.

**What I have learned**
I learned the difference between a Layer 2 "dumb" switch (like Proxmox `vmbr1`) and a Layer 3 router/firewall (like OPNsense). I learned that enterprise firewalls inherently block everything on the outside (WAN) and trust the inside (LAN). Most importantly, I learned how to stop guessing and systematically trace a network block through the guest OS, the hypervisor, the physical network, and the raw packet logs to find the exact protocol mismatch.