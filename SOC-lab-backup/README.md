# Infrastructure Resilience & Backup Strategy

## 1. Objective
As the final stage of the foundational lab build, this phase establishes a robust disaster recovery (DR) pipeline. The objective is to ensure that all critical infrastructure nodes can be rapidly restored in the event of corruption, catastrophic failure, or intentional destructive testing (e.g., malware detonation).

## 2. Backup Workflow & Storage Strategy
To ensure redundancy, the lab utilizes a two-tier backup strategy:
1.  **Tier 1 (Local/Fast Recovery):** Initial full backups are generated and stored on the local attached storage pool (`Vault-1TB`).
2.  **Tier 2 (Off-node/Archival):** Backups are subsequently migrated to the dedicated `NAS` storage. This ensures that even if the primary Proxmox host experiences hardware failure, the VM archives remain safe and accessible for restoration.

![alt text](image-1.png)

---

### 4.1 GUI Execution ("One-Click" Method)
A dedicated job is configured at the Datacenter level to process all lab nodes sequentially:
* **Path:** `Datacenter` -> `Backup`
* **Target Storage:** `Vault-1TB`
* **Mode:** `Snapshot` (Zero downtime; backs up VMs while running)
* **Compression:** `ZSTD` (Optimized for speed and ratio)
* **Execution:** Manual trigger via the **Run now** button prior to any major structural changes or destructive testing.
---
![alt text](all.png)


## 4. Proxmox Concept Review: State Preservation Mechanics
To optimize lab operations moving forward, I have realized it is critical to understand the architectural differences between state preservation methods within the Proxmox VE environment.

| Mechanism | Description | Primary SOC Lab Use Case | Storage Impact |
| :--- | :--- | :--- | :--- |
| **Backup** | A complete, compressed archive (`.vma` or `.tar`) of the entire VM (Disk + Config). Independent of the original VM. | **Disaster Recovery.** Restoring a completely destroyed machine or moving a VM to a new physical host. | High (Requires space for the full compressed disk size). |
| **Snapshot** | A point-in-time "frozen" state of the VM's disk and RAM. It relies entirely on the original base disk to function. | **Pre-Detonation/Rollback.** Taking a snapshot *immediately before* executing malware, allowing for a 5-second revert to a clean state. | Low to Medium (Only stores changes made *after* the snapshot is taken). |
| **Template** | A frozen, read-only "golden image" of a VM. Cannot be powered on directly. | **Rapid Scaling.** Creating a pristine Windows 11 template to instantly spin up 5 new victim nodes via "Linked Clones." | Low (Linked clones share the template's base disk). |

---

## Phase 4 Summary: Infrastructure Resiliency
**Step-by-Step Breakdown:**
1.  **Storage Provisioning:** Verified the `Vault-1TB` local datastore and configured the remote `NAS` for off-node retention.
2.  **Archive Generation:** Executed full state backups for all critical infrastructure tiers (Routing, Storage, Offensive, and Defensive nodes).
3.  **Methodology Definition:** Documented the operational distinctions between Backups, Snapshots, and Templates to standardize future lab deployment and rollback procedures.