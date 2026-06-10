
# Kali Remote Desktop Troubleshooting Summary


**What was the goal**
I wanted to deploy a Kali Linux attack machine into my isolated Dark Lab network, install a remote desktop translation layer (`xrdp`), and establish a second bridge through the firewall so I could control Kali directly from my Mac. I also needed to verify that the Attack machine and the Victim machine could communicate with each other.

**What went wrong**
First, the Kali installation froze on "Booting from Hard Disk..." inside Proxmox. Once I got it installed and configured XRDP, connecting from my Mac resulted in a brief teal login screen followed by an immediate crash to a black screen. Finally, once both machines were running, Windows could ping Kali, but Kali could not ping Windows.

**What we have tried**
* Attempted to fix the Proxmox boot hang by ejecting the ISO and changing the graphics driver. 
* Checked the XRDP logs (`/var/log/xrdp-sesman.log`) and saw that the XFCE Window Manager was instantly exiting.
* Realized the XFCE desktop environment strictly prohibits a user from having two graphical sessions open at once.
* Turned off the Windows Defender Firewall entirely to prove it was the culprit blocking the internal network pings.

**What worked**
* **The Boot Fix:** Performing a clean reinstall and ensuring the GRUB bootloader was correctly written to the primary hard drive fixed the Proxmox freezing issue.
* **The Black Screen Fix:** Simply logging out of the Kali desktop inside the Proxmox Web Console allowed the XRDP session from my Mac to successfully spawn a new desktop environment.
* **The Network Fix:** I created a [custom Inbound Rule in Windows Defender](windows_custom_rule_to_allow_ping.md)(Advanced Settings) to specifically allow incoming `ICMPv4` traffic. This allowed Windows to remain fully armored while still answering pings from my attacker machine.

**What I have learned**
I learned how to bridge completely different operating system architectures by forcing Linux to speak Microsoft's RDP language. I learned about Linux graphical session limitations. Most importantly, I learned how to identify the "One-Way Mirror" effect in networking: if traffic flows perfectly from Machine A to Machine B, but fails from B to A, the physical network is innocent and a local host firewall is acting as the bouncer.