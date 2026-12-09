# Security Architecture & IAM: Defense in Depth and Access Controls

**Cybersecurity Architecture Case Study**  
**Focus:** Layered Security · Identity & Access Management (IAM) · Least Privilege · Zero Trust Alignment

[![Framework](https://img.shields.io/badge/Framework-NIST%20SP%20800--53%20%2F%20800--207-black)](https://csrc.nist.gov/)
[![Focus](https://img.shields.io/badge/Focus-Defense%20in%20Depth%20%26%20IAM-purple)](https://github.com/ElmerCIBS)
[![Model](https://img.shields.io/badge/Model-CISA%20Zero%20Trust-blue)](https://www.cisa.gov/zero-trust-maturity-model)

---

## Presentation Documentation

This section contains the architectural analysis, access-control comparison, and enterprise remediation case study from the presentation **Defense in Depth and Access Controls**.

The study examines how layered defensive controls combine with identity governance, Multi-Factor Authentication (MFA), network segmentation, and the Principle of Least Privilege to prevent unauthorized access and lateral movement.

**Full Presentation (PDF):**

[View / Download – Defense in Depth & Access Controls](./Defense_in_Depth_and_Access_Controls.pdf)

---

## Core Concepts

### 1. Defense in Depth
**Defense in Depth** is a multi-layered security strategy designed to protect systems, networks, and sensitive data so that the compromise of a single control does not expose the entire infrastructure. Effective layered security integrates physical controls, perimeter filtering, network segmentation, identity verification, endpoint protection, encryption, continuous monitoring, and user security awareness.

### 2. Identification, Authentication, and Authorization (IAA)
- **Identification:** Claiming an identity (e.g., username or user ID).
- **Authentication:** Verifying that identity using credentials, tokens, or biometrics.
- **Authorization:** Determining which resources and actions an authenticated identity is permitted to access.

### 3. Access Control Models Comparison

| Model | Full Name | Decision Mechanism | Typical Use Case |
|---|---|---|---|
| **DAC** | Discretionary Access Control | Resource owner determines who has access | File shares, user-managed folders |
| **MAC** | Mandatory Access Control | System enforces access based on security clearances and labels | Government, military, high-classification data |
| **RBAC** | Role-Based Access Control | Permissions are assigned to organizational job roles | Enterprise Active Directory / IAM groups |
| **ABAC** | Attribute-Based Access Control | Dynamic policies evaluate user, resource, and environmental attributes | Cloud workloads, context-aware Zero Trust policies |

---

## Enterprise Case Study: Risk & Remediation Design

### 1. Identified Enterprise Security Risks

| # | Vulnerability / Risk | Potential Impact |
|---|---|---|
| 01 | **Credential Theft** | Attackers gain initial access using compromised user passwords |
| 02 | **Absence of MFA** | Single-factor authentication allows account takeover with a stolen password alone |
| 03 | **Excessive Privileges** | Users can access servers beyond their operational duties |
| 04 | **Lack of Network Segmentation** | Compromised hosts enable unrestricted lateral movement across internal servers |
| 05 | **Unauthorized Data Access** | Insider or compromised account reads or modifies sensitive database records |

### 2. Proposed Access & Architectural Controls

1. **Multi-Factor Authentication (MFA):** Enforce secondary identity verification across all user and remote sessions.
2. **Role-Based Access Control (RBAC):** Align system permissions strictly with job functions.
3. **Principle of Least Privilege:** Restrict accounts to the minimum permissions required to perform assigned tasks.
4. **Network Segmentation (VLANs / ACLs):** Isolate user workstations from critical internal and database servers.
5. **Secured VPN Access:** Require encrypted VPN tunnels backed by MFA for all remote connectivity.

### 3. Six-Layer Defense-in-Depth Architecture

| Defense Layer | Proposed Control | Mitigated Threat |
|---|---|---|
| **1. Physical Security** | Badge access readers and server-room locks | Hardware theft or physical tampering |
| **2. Perimeter Security** | Next-Gen Firewall and MFA-protected VPN | Unauthorized external access |
| **3. Network Security** | VLAN segmentation and Access Control Lists (ACLs) | Attacker lateral movement |
| **4. Identity Security** | Multi-Factor Authentication (MFA) and Active Directory | Credential theft and account impersonation |
| **5. Application Security** | Role-Based Access Control (RBAC) | Unauthorized application privilege abuse |
| **6. Data Security** | Encryption at rest/in transit and strict read/write permissions | Data exfiltration or unauthorized modification |

> **Preventing Compromised-Insider Database Access:** Combining **MFA** (identity verification), **RBAC** (role boundaries), **Network Segmentation** (blocking non-essential paths), and **Least Privilege** (granular database permissions) prevents a compromised employee account from reaching or modifying critical databases.

---

## Alignment with Industry Frameworks

- **NIST SP 800-207 (Zero Trust Architecture):** Replaces implicit network trust with continuous per-request verification across identities, devices, and resources.
- **CISA Zero Trust Maturity Model:** Advances enterprise security maturity across Identity, Devices, Networks, Applications/Workloads, and Data pillars.
- **NIST SP 800-53 (Security and Privacy Controls):** Provides standardized technical and operational control families for Access Control (`AC`), Identification and Authentication (`IA`), and System/Communications Protection (`SC`).

---

## Key Takeaways

1. **No Single Silver Bullet:** Firewalls alone cannot stop credential theft or insider threats; layered controls ensure remaining defenses contain an intrusion when one layer fails.
2. **People & Governance Matter:** Technical tools must be reinforced by clear security policies, procedures, and ongoing user awareness training.
3. **Zero Trust Synergy:** Combining Defense in Depth with Least Privilege and continuous verification minimizes the blast radius of compromised credentials.

---

**Author:** Elmer C.  
**GitHub:** [ElmerCIBS](https://github.com/ElmerCIBS)
