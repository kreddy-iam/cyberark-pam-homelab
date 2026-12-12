# Phase 1: Infrastructure, Active Directory & PKI Setup

## 1. Objective & Security Rationale
Set up the foundational single-subnet virtual network, identity services, DNS resolution, and internal certificate authority before deploying CyberArk PAS components:
* **Single Isolated Network (`10.0.0.0/24`):** Keeps lab traffic contained on one virtual subnet while simplifying routing across virtual machines[cite: 1].
* **Domain vs. Workgroup Boundary:** Domain-joins `COMP01` (`10.0.0.30`) and `WIN-TARGET01` (`10.0.0.40`) while keeping `VAULT01` (`10.0.0.20`) in a standalone **Workgroup** for host-level isolation[cite: 1].
* **Internal PKI (`AD CS`):** Provides an Enterprise Root CA on `DC01` (`10.0.0.10`) to issue trusted TLS certificates for IIS (`PVWA` and `CCP`)[cite: 1].

---

## 2. VirtualBox Network & Static IP Configuration

### Hypervisor Network Setup
* **Hypervisor:** Oracle VM VirtualBox
* **Subnet:** `10.0.0.0/24` (`255.255.255.0`)[cite: 1]
* **Addressing Mode:** Static IPv4 assignments across VMs

![VirtualBox Network Configuration](../screenshots/01-virtualbox-network.png)
*VirtualBox network setup for the `10.0.0.0/24` lab environment[cite: 1].*

### Virtual Machine IP & Role Mapping

| Hostname | Role | Static IP | Domain / Workgroup |
| :--- | :--- | :--- | :--- |
| `DC01` | Active Directory, DNS, Root CA[cite: 1] | `10.0.0.10`[cite: 1] | `cyberlab.local` (DC) |
| `VAULT01` | CyberArk Digital Vault[cite: 1] | `10.0.0.20`[cite: 1] | `WORKGROUP`[cite: 1] |
| `COMP01` | PVWA, CPM, PSM, CP/CCP[cite: 1] | `10.0.0.30`[cite: 1] | `cyberlab.local`[cite: 1] |
| `WIN-TARGET01` | Managed Windows Server[cite: 1] | `10.0.0.40`[cite: 1] | `cyberlab.local` |
| `LNX-TARGET01` | Managed Linux Endpoint[cite: 1] | `10.0.0.50`[cite: 1] | Standalone |

### Network Reachability Check
```powershell
# Run from COMP01 (10.0.0.30) to verify reachability across lab hosts
Test-Connection -ComputerName 10.0.0.10,10.0.0.20,10.0.0.40,10.0.0.50 -Count 1
