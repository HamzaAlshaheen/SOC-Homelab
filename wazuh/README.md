# Wazuh SIEM & Agent Installation

## Introduction
The objective of this phase is to deploy a centralized Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) solution using Wazuh. 

Our architecture consists of two primary components:
1.  **Wazuh Manager (macOS Workstation):** Acts as the central brain, hosting the Wazuh Server, Indexer, and Dashboard via Docker containers.
2.  **Wazuh Agent (Windows 11 Machine):** The endpoint telemetry collector, which monitors the system and forwards security logs to the Manager.

![alt text](dia.png)

All communication between the Agent and the Manager is securely routed over our established Tailscale Zero-Trust overlay network.

---

## 1. Installing Wazuh SIEM on Mac
Since macOS runs on a Darwin kernel, the most robust method for running the Linux-native Wazuh architecture is by containerizing it. We will use Docker (via OrbStack) to deploy a "Single-Node" Wazuh stack.

### Prerequisites
*   Docker and Docker Compose installed.
*   Tailscale installed and active.
*   Assigned Manager IP (Tailscale): `100.x.x.66`

### Execution Steps
Open your macOS Terminal and execute the following commands to provision the environment:

```bash
# 1. Create a dedicated workspace directory
mkdir -p ~/wazuh-lab && cd ~/wazuh-lab

# 2. Clone the official Wazuh Docker repository
# Note: We are targeting the v4.8.0 branch to ensure stability and compatibility
git clone [https://github.com/wazuh/wazuh-docker.git](https://github.com/wazuh/wazuh-docker.git) -b v4.8.0 wazuh-docker

# 3. Navigate to the single-node deployment directory
cd wazuh-docker/single-node

# 4. Generate the necessary TLS certificates for secure internal node communication
docker-compose -f generate-indexer-certs.yml run --rm generator

# 5. Start the Wazuh stack in detached mode
docker-compose up -d 
```

## Verification

Check the container status to ensure the Manager, Indexer, and Dashboard are running:

```Bash
docker ps
```
* Access the Dashboard: Open your browser and navigate to https://100.x.x.66 (or https://localhost).

* Default Credentials: Username: admin | Password: SecretPassword

# 2. Installing Wazuh Agent on Windows
The Windows 11 machine will act as our "Victim" or monitored endpoint. We will install the agent silently via command line and immediately point it to the Manager's secure Tailscale IP.

Execution Steps

Log into the Windows machine, open PowerShell as Administrator, and run the following commands:

```bash
# 1. Download the installer to the temp directory and execute silent installation in one step
Invoke-WebRequest -Uri [https://packages.wazuh.com/4.x/windows/wazuh-agent-4.8.0-1.msi](https://packages.wazuh.com/4.x/windows/wazuh-agent-4.8.0-1.msi) -OutFile ${env.tmp}\wazuh-agent; msiexec.exe /i ${env.tmp}\wazuh-agent /q WAZUH_MANAGER='100.x.x.66' WAZUH_AGENT_NAME='Windows-victim'

# 2. Start the Wazuh Agent service to initiate communication
NET START WazuhSvc
```

# Verification

To verify the agent was installed successfully and is running, you should see the following output in your PowerShell console:

* The Wazuh service is starting.
* The Wazuh service was started successfully.

You can also verify the successful enrollment by logging into the Wazuh Dashboard on your Mac, navigating to Wazuh > Agents, and confirming the Windows-victim node is listed and "Active."

