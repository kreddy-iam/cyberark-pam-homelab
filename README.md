# CyberArk PAS / PAM Core Home Lab

## 1. Executive Summary
This repository documents the end-to-end architecture, hardening, deployment, and administration of a self-hosted **CyberArk Privileged Access Security (PAS)** environment built in Oracle VirtualBox.

The lab replicates an enterprise Privileged Access Management (PAM) deployment designed to eliminate standing administrative privileges, automate credential rotation, and isolate and record privileged RDP and SSH sessions across Windows and Linux servers.

### Core Capabilities Implemented
* **Core PAM Infrastructure:** Digital Vault (`VAULT01`), Password Vault Web Access (`PVWA`), Central Policy Manager (`CPM`), and Privileged Session Manager (`PSM`).
* **Access Governance & RBAC:** Custom Safe design, granular user/group permissions (`List`, `Use`, `Retrieve`, `Manage`), and Platform policy tuning.
* **Automated Credential Lifecycle:** Scheduled password rotation, verification, and reconciliation for Windows Domain/Local Administrator accounts and Linux SSH root/sudo accounts.
* **Session Isolation & Auditing:** Zero-exposure RDP and SSH brokering through PSM with keystroke logging and video session playback.

---

## 2. Architecture & Network Topology

![CyberArk PAS Home Lab Architecture](./screenshots/00-architecture-diagram.png)

### Network Segmentation & Communication Flow
The lab is divided into three isolated VirtualBox subnets to protect the Digital Vault from domain-level lateral movement:

1. **User / Admin Access -> PVWA (`HTTPS / TCP 443`):** Administrators authenticate to PVWA over TLS using an internal certificate issued by `DC01`.
2. **PVWA, CPM & PSM -> Digital Vault (`CyberArk Protocol / TCP 1858`):** All Vault communication occurs exclusively over `TCP 1858`.
3. **PSM -> Target Endpoints (`RDP / TCP 3389`, `SSH / TCP 22`):** PSM acts as a bastion proxy; end users connect without ever viewing or copying target passwords.
4. **CPM -> Target Endpoints (`SMB/RPC 445/135`, `WinRM 5985`, `SSH 22`):** CPM verifies and rotates managed credentials on schedule.

---

## 3. Lab Specifications & Virtual Machine Inventory

* **Hypervisor:** Oracle VM VirtualBox 7.x
* **Host Workstation:** Windows 11 (16 GB RAM, NVMe SSD)

| Hostname | Role / Installed Components | OS Version | vCPU | RAM | Storage | IP Address | Domain Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `DC01` | Active Directory, DNS, Root CA | Windows Server 2022 | 2 | 2.0 GB | 60 GB | `10.0.10.10` | `cyberlab.local` (DC) |
| `VAULT01` | CyberArk Digital Vault | Windows Server 2019 | 2 | 3.0 GB | 80 GB | `10.0.30.10` | Workgroup (Hardened) |
| `COMP01` | PVWA, CPM, PSM | Windows Server 2022 | 4 | 5.0 GB | 100 GB | `10.0.20.10` | `cyberlab.local` |
| `WIN-TARGET01` | Managed Windows Server | Windows Server 2022 | 1 | 1.5 GB | 45 GB | `10.0.10.20` | `cyberlab.local` |
| `LNX-TARGET01` | Managed Linux Endpoint | Ubuntu Server 22.04 | 1 | 1.0 GB | 25 GB | `10.0.10.30` | Standalone / SSSD |

---

## 4. Security Hardening & Design Decisions
* **Off-Domain Digital Vault:** `VAULT01` remains in a standalone Windows Workgroup outside `cyberlab.local`. Even if Domain Admin is compromised on `DC01`, attackers cannot authenticate to the Vault OS using domain credentials.
* **Strict Host-Based Firewall:** The CyberArk Vault installer hardened Windows Firewall rules on `VAULT01` to permit inbound traffic strictly on `TCP 1858` from `COMP01` (`10.0.20.10`).
* **Dedicated Service Identities:** Separated `CPM_User`, `PSMConnect`, `PSMAdminConnect`, and `PVWAAppUser` accounts to enforce least privilege across component services.
* **Internal PKI / TLS Trust:** Deployed Active Directory Certificate Services (`AD CS`) on `DC01` to issue trusted server certificates for IIS on `COMP01`, preventing self-signed TLS failures during PVWA login.

---

## 5. Build Guides & Milestone Progress
* [x] [`docs/01-Infrastructure-Setup.md`](./docs/01-Infrastructure-Setup.md) — VirtualBox Host-Only subnets, AD/DNS/CA setup, service accounts, and clean VM snapshots.
* [x] [`docs/02-Core-Deployment.md`](./docs/02-Core-Deployment.md) — Vault installation, firewall verification, and PVWA/CPM/PSM deployment.
* [x] [`docs/03-Onboarding-Workflows.md`](./docs/03-Onboarding-Workflows.md) — Safe RBAC setup, Platform policy configuration, account onboarding, password rotation, and PSM session recording.
* [x] [`docs/04-Troubleshooting-Log.md`](./docs/04-Troubleshooting-Log.md) — Root-cause analysis for IIS certificate bindings, WinRM rotation errors, and PSM shadow user permissions.

---

## 6. Proof of Execution

### PVWA System Health — All Core Components Online
![PVWA System Health](./screenshots/01-pvwa-system-health.png)
*Verified Digital Vault (`10.0.30.10`), CPM, and PSM services reporting active connections in PVWA Administration.*

### Automated Password Rotation via CPM
![CPM Password Rotation](./screenshots/02-cpm-rotation-verified.png)
*CPM successfully rotated and verified the local `Administrator` credential on `WIN-TARGET01` (`10.0.10.20`).*

### Isolated RDP Session & Video Recording via PSM
![PSM Session Monitoring](./screenshots/03-psm-session-recording.png)
*PSM brokered session logged in PVWA Monitoring with full audit trail and video playback.*

---

## 7. Key Lessons Learned & Next Steps
* **Snapshot Discipline Saves Hours:** Taking clean VirtualBox snapshots before Vault hardening and before each component installation allowed instant rollback when testing configuration changes.
* **DNS & TLS First:** Resolving forward/reverse DNS records and binding a CA-signed TLS certificate to IIS before installing PVWA prevented 90% of post-install authentication errors.
* **Future Enhancements:** Add Disaster Recovery (DR) Vault replication and forward Vault/PSM syslog events to a Wazuh SIEM instance for real-time privileged alert correlation.
