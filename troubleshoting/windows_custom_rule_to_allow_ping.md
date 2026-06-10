# Fixing ping 

During the final validation of the Dark Lab, we encountered a classic network security scenario: the Windows Victim machine could successfully ping the Kali Attacker machine, but Kali's pings to Windows were silently dropped. 

Because traffic successfully flowed one way on the exact same virtual network (`vmbr1`), it proved the Proxmox bridge and OPNsense router were working perfectly. The block was entirely local: the Windows Defender Firewall was acting as a strict bouncer.

Here is the documentation on how we proved it and built the custom VIP pass (ICMPv4 Inbound Rule) to let the attacker "see" the victim.

### 1. The Initial State: One-Way Ping
First, we verified that the network itself was functional. The Windows machine was able to easily reach out and ping Kali.

![](/images%20/troubleshoting/ping/ping_form_win_to_kali.png)

However, when trying to ping from Kali to Windows, the requests timed out. 

### 2. Dropping the Shields (The Test)
To prove Windows Defender was the culprit, we temporarily disabled the firewall entirely. Once confirmed that the ping succeeded with the firewall off, we turned it back on and proceeded to build a secure, surgical bypass.

![](/images%20/troubleshoting/ping/fi.png)

### 3. Opening Advanced Firewall Settings
We opened the **Windows Defender Firewall with Advanced Security** panel and navigated to **Inbound Rules** to build a brand new rule.

![](/images%20/troubleshoting/ping/first.png)

### 4. Creating the ICMPv4 Custom Rule
We selected **Custom Rule**, applied it to "All Programs", and explicitly changed the protocol type to **ICMPv4** (the protocol used by ping).

![](/images%20/troubleshoting/ping/sec.png)

### 5. Allowing the Connection
We set the action to **Allow the connection** and applied it across all network profiles (Domain, Private, and Public) to ensure Windows would answer regardless of how it classified the Dark Lab network.

![](/images%20/troubleshoting/ping/thi.png)

### 6. Naming the Rule
We named the rule `Allow All Pings` so it could be easily identified and managed later.

![](/images%20/troubleshoting/ping/fou.png)

### 7. The Final Validation
With the firewall fully armored but the new ICMP rule in place, we returned to Kali and ran the ping command one last time. The target was officially locked, and the pings returned successfully!

![](/images%20/troubleshoting/ping/ping_from_kali_to_win.png)