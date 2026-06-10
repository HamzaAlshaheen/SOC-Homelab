# Building the network

Proxmox defaults to a single virtual switch (`vmbr0`) connected directly to the internet. We must build a second, air-gapped switch (`vmbr1`) for the malware lab.
1. Navigate to **Datacenter -> pve -> Network**.
2. Click **Create -> Linux Bridge**.
3. Name it **`vmbr1`**.
4. **CRITICAL:** Leave the IPv4 and Bridge Ports fields completely blank. This severs all physical connection to the outside world.
5. Add a comment: e.g `Dark-Lab-LAN`.
![](./images%20/building_the_network/vmbr1.png)
6. Click **Apply Configuration** at the top of the screen to lock the software-defined network into the Linux kernel.
