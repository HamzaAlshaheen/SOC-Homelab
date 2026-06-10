# NAS Deployment (TurnKey Linux)

## 1. Phase Objective
The objective of this phase was to deploy a lightweight, dedicated Network Attached Storage (NAS) file server within the Proxmox environment. This NAS will serve as the centralized storage vault for system backups, ISO images, and shared lab resources. To conserve host resources (RAM and CPU), a TurnKey Linux Container (LXC) was utilized instead of a traditional, hardware-emulated Virtual Machine.

---

## 2. Procuring the NAS Image
Rather than downloading a heavy ISO file, the file server image was pulled directly from the integrated Proxmox container registry.

### Execution Steps:
1. Navigated to the Proxmox web interface.
2. Selected the local storage node: **Datacenter -> pve -> local (pve) -> CT Templates**.
3. Clicked **Templates** and queried the cloud repository for `fileserver`.
4. Downloaded the `debian-12-turnkey-fileserver` template directly to the local drive.

---

## 3. Building the Container
With the lightweight template procured, the Linux Container was provisioned and attached to the internal network.

### Execution Steps:
1. **Initialization:** Clicked the blue **Create CT** button in the top right corner of the Proxmox interface.
2. **General Configuration:** * **Hostname:** `NAS-Vault` (or preferred naming convention).
   * **Password:** Configured a strong root password for the container.
   * Unchecked "Unprivileged container" (Note: TurnKey file servers often require privileged access to properly manage SMB/CIFS file sharing permissions).
3. **Template Selection:** Selected the `debian-12-turnkey-fileserver` image downloaded in the previous step.
4. **Disk Allocation:** Allocated standard storage (e.g., `50GB` to `100GB`, depending on backup retention needs).
5. **Compute Resources:** Assigned minimal resources due to the lightweight nature of LXC:
   * **Cores:** `1`
   * **Memory:** `512 MiB` or `1024 MiB`
6. **Network Configuration:**
   * **Bridge:** Selected the appropriate internal bridge (e.g., `vmbr0`).
7. **Confirmation:** Reviewed the deployment summary *(Reference: sum.png)* and clicked **Finish**.
8. **Boot Sequence:** Started the container and opened the Proxmox Console to complete the initial TurnKey automated setup wizard.
![alt text](sum.png)