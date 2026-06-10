
# Securing the Perimeter (Zero-Trust Enforcement)

### 1. Phase Objective
The objective of this phase was to finalize the logical isolation of the homelab. We needed to ensure that virtual machines on the `vmbr1` isolated network could access the public internet but blocked from routing traffic to the host's physical home network (`vmbr0`).

### 2. Execution Steps
* **Rule Engineering:** Authored a strict `Block` rule on the LAN interface targeting IPv4 traffic originating from `LAN net` and destined for the `RFC1918_Private_Networks` alias.

![](./images%20/building_the_network/aliases.png)

![](./images%20/building_the_network/aliases2.png)

![](./images%20/building_the_network/rule.png)

* **Top-Down Logic Enforcement:** Manipulated the firewall rule hierarchy to prioritize the isolation rule. Placed the explicit RFC 1918 Block rule at the top of the processing list, directly above the system's "Default allow LAN to any" rule. 

![](./images%20/building_the_network/top.png)




* **Validation:** Verified that OPNsense's first-match evaluation logic will now intercept and drop any malicious lateral movement attempts toward private IP spaces before they can trigger the default internet-bound allow rule.

### 3. Current Readiness State
The perimeter is officially secured. The `vmbr1` network now acts as a true malware sandbox. The SOC architecture successfully balances the requirement for external threat intelligence gathering (internet access) with the strict containment of internal cyber threats (private network isolation).