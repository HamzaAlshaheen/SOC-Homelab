# Tailscale installation and configuration

## 1. Objective
The primary objective of this phase was to establish a secure, **Zero-Trust Network Access (ZTNA)** overlay between the **SIEM Management Host (macOS)** and the **Windows 11 Victim Machine** residing within Proxmox. This ensures that all Wazuh agent-to-manager telemetry is encapsulated in an encrypted tunnel, bypassing the need for complex firewall rules or local network exposure.

## 2. Implementation: SIEM Management Node (macOS)
The macOS host acts as the central SOC headquarters, running the Wazuh Manager and Indexer.

*   **Installation:** 
    *   Downloaded via the [Mac App Store](https://apps.apple.com/fi/app/tailscale/id1475387142?mt=12).
    *   *Alternative via Terminal:* `brew install --cask tailscale`
*   **Verification:** Verified the service start and authenticated the session to join the lab "Tailnet."
*   **Assigned Lab IP:** `100.x.x.66`

![alt text](tailscale_mac.png)

## 3. Implementation: Windows 11 (Victim/Agent Node)
The Windows endpoint is a virtualized guest on Proxmox. It required a Tailscale client to route traffic out of the isolated virtual bridge (`vmbr1`) and directly to the macOS host.

### Execution Steps:
1.  Acquired the official Windows installer (`.exe`) from the Tailscale Admin Console.
2.  Provisioned the machine and authenticated it using the same administrative account used on the macOS host.
3.  Extracted the persistent IPv4 address for the virtual interface.
    *   **Assigned Lab IP:** `100.x.x.62`
4.  **Connectivity Audit:** Confirmed the integrity of the encrypted path by executing an ICMP echo request from PowerShell to the SIEM Manager.
    ```powershell
    ping 100.x.x.66
    ```



## 4. Architectural Impact Analysis

### 🔒 Encrypted Telemetry Pipeline
By utilizing the Tailscale interface, the Wazuh Agent's log streaming (Ports 1514/1515) is wrapped in a **WireGuard-based tunnel**. This ensures that sensitive security logs cannot be intercepted even if the underlying physical network is untrusted.

### ⚡ Seamless NAT Traversal
Tailscale utilizes STUN/TURN protocols to perform NAT traversal. This eliminates the requirement for:
*   Manual port-forwarding on the **OPNsense** edge firewall.
*   Complex static routing between the Proxmox virtual environment and the macOS host.
