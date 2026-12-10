CyberArk PAS / PAM Core Home Lab


1. Executive Summary

This repository documents the end-to-end architecture, hardening, deployment, and administration of a self-hosted CyberArk Privileged Access Security (PAS) core lab built in Oracle VirtualBox.
The lab replicates an enterprise Privileged Access Management (PAM) environment designed to eliminate standing administrative privileges, automate password rotation, and isolate and record privileged RDP and SSH sessions across dedicated Windows and Linux target servers.

Core Capabilities Implemented

• Core PAM Infrastructure: Digital Vault (VAULT01), Password Vault Web Access (PVWA), Central Policy Manager (CPM), and Privileged Session Manager (PSM).
• Access Governance & RBAC: Custom Safe design, granular user/group permissions (List, Use, Retrieve, Manage), and Platform policy tuning.
• Automated Credential Lifecycle: Scheduled password rotation, verification, and reconciliation for Windows Domain/Local Administrator accounts and Linux SSH root/sudo accounts.
• Session Isolation & Auditing: Zero-exposure RDP and SSH brokering through PSM with keystroke logging and video session playback.

2. Architecture & Network Topology


Network Segmentation & Communication Flow

The lab uses isolated VirtualBox Host-Only networks to protect the Digital Vault from domain-level lateral movement:
1. User / Admin Access -> PVWA (HTTPS / TCP 443): Administrators authenticate to PVWA over TLS using an internal certificate issued by DC01.
2. PVWA, CPM & PSM -> Digital Vault (CyberArk Protocol / TCP 1858): All Vault communication occurs exclusively over TCP 1858.
3. PSM -> Target Endpoints (RDP / TCP 3389, SSH / TCP 22): PSM acts as a bastion proxy so users connect to WIN-TARGET01 and LNX-TARGET01 without ever viewing or copying target passwords.
4. CPM -> Target Endpoints (SMB/RPC 445/135, WinRM 5985, SSH 22): CPM verifies and rotates managed credentials automatically on schedule.

3. Lab Specifications & Virtual Machine Inventory

• Hypervisor: Oracle VM VirtualBox 7.x
• Host Workstation: Windows 11 (16 GB RAM, NVMe SSD)
To optimize hardware resources on a 16 GB host machine, PVWA, CPM, and PSM are consolidated onto COMP01, while lightweight target VMs (WIN-TARGET01 and LNX-TARGET01) are spun up on demand during testing:

Hostname	Role / Installed Components	OS Version	vCPU	RAM	Storage	IP Address	Domain Status
DC01
	Active Directory, DNS, Root CA	Windows Server 2022	2	2.0 GB	60 GB	10.0.10.10	cyberlab.local (DC)
VAULT01
	CyberArk Digital Vault	Windows Server 2019	2	3.0 GB	80 GB	10.0.30.10	Workgroup (Hardened)
COMP01
	Consolidated Component Server (PVWA, CPM, PSM)	Windows Server 2022	4	5.0 GB	100 GB	10.0.20.10	cyberlab.local
WIN-TARGET01
	Managed Windows Server Endpoint (On-Demand)	Windows Server 2019/2022	1	1.5 GB	45 GB	10.0.10.20	cyberlab.local
LNX-TARGET01
	Managed Linux Endpoint (On-Demand)	Ubuntu / RHEL Server	1	1.0 GB	25 GB	10.0.10.30	Standalone


4. Security Hardening & Design Decisions

• Off-Domain Digital Vault: VAULT01 remains in a standalone Windows Workgroup outside cyberlab.local. Even if Domain Admin is compromised on DC01, attackers cannot authenticate to the Vault OS using domain credentials.
• Strict Host-Based Firewall: The CyberArk Vault installer hardened Windows Firewall rules on VAULT01 to permit inbound traffic strictly on TCP 1858 from COMP01 (10.0.20.10).
• Dedicated Service Identities: Separated CPM_User, PSMConnect, PSMAdminConnect, and PVWAAppUser accounts to enforce least privilege across component services.
• Internal PKI / TLS Trust: Deployed Active Directory Certificate Services (AD CS) on DC01 to issue trusted server certificates for IIS on COMP01.

5. Build Progress & Milestones

• [x] Phase 1 — Infrastructure Setup: Configured VirtualBox Host-Only subnets, AD/DNS/CA on DC01, service accounts, and baseline VM snapshots.
• [x] Phase 2 — Core Deployment: Installed and hardened the Digital Vault (VAULT01) and deployed consolidated components (PVWA, CPM, PSM) on COMP01.
• [x] Phase 3 — Safe & Platform Onboarding: Built custom Safes with RBAC permissions, onboarded privileged accounts for WIN-TARGET01 and LNX-TARGET01, and verified automated CPM password rotation.
• [x] Phase 4 — Session Isolation: Configured PSM for isolated RDP and SSH connections with full audit logs and video playback.

6. Proof of Execution


PVWA System Health — All Core Components Online


Verified Digital Vault (10.0.30.10), CPM, and PSM services reporting active connections in PVWA Administration.

Automated Password Rotation via CPM


CPM successfully rotated and verified the local Administrator credential on WIN-TARGET01 (10.0.10.20) and root/sudo credentials on LNX-TARGET01 (10.0.10.30).

Isolated Session & Video Recording via PSM


PSM brokered RDP and SSH sessions logged in PVWA Monitoring with full audit trail and video playback.

7. Key Lessons Learned & Next Steps

• Snapshot Discipline Saves Hours: Taking clean VirtualBox snapshots before Vault hardening and before each component installation allowed instant rollback during testing.
• Linux Sudoers Configuration: Resolved CPM verification permission errors on LNX-TARGET01 by properly configuring wheel group privileges and NOPASSWD rules in /etc/sudoers.
• Future Enhancements: Forward Vault and PSM syslog events to a Wazuh SIEM instance for real-time privileged alert monitoring.
