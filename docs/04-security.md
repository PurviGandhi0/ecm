# Security Architecture & Controls

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🤝 Collaboration](03-collaboration.md) | [📐 Governance](05-governance.md) | [✅ Compliance](06-compliance.md)

---

## 1. Security Principles — Zero Trust Model

The ECM security architecture is built on **Microsoft's Zero Trust framework**, which assumes breach, verifies explicitly, and enforces least-privilege access across every transaction.

> ⚠️ **Note:** As an electricity utility operating critical infrastructure, the ECM system falls within scope for NERC CIP and national critical infrastructure protection requirements. All security controls must be maintained and audited accordingly.

### Zero Trust Pillars Applied to ECM

| Pillar | Zero Trust Principle | ECM Implementation |
|---|---|---|
| **Identity** | Verify every identity explicitly | Azure AD MFA, Conditional Access, PIM |
| **Devices** | Validate device health | Microsoft Intune compliance policies |
| **Applications** | Limit access to authorised apps | App-based Conditional Access, MCAS |
| **Data** | Protect and govern sensitive data | Microsoft Purview, sensitivity labels, DLP |
| **Infrastructure** | Detect and respond to threats | Microsoft Sentinel, Defender XDR |
| **Networks** | Segment and protect network access | Zero Trust Network Access, Defender for Cloud Apps |

---

## 2. Identity & Access Management

### 2.1 Azure Active Directory (Entra ID)

| Component | Configuration |
|---|---|
| **Directory Type** | Single tenant (utility domain) |
| **User accounts** | Synchronised from on-premises AD via Azure AD Connect (hybrid identity) |
| **Guest accounts** | Azure AD B2B for contractors and vendors |
| **Service accounts** | Managed identities for Azure Functions and automation |
| **App registrations** | Registered for all SPFx apps, Power Platform custom connectors, Azure Functions |

### 2.2 Multi-Factor Authentication (MFA)

- MFA enforced for **all users** via Conditional Access (no exceptions)
- **Passwordless** methods preferred: Microsoft Authenticator app (push notifications), FIDO2 security keys
- **Legacy authentication** blocked entirely via Conditional Access
- NERC CIP classified system access requires hardware MFA token or FIDO2 key

### 2.3 Privileged Identity Management (PIM)

| Role | PIM Configuration | Justification Required |
|---|---|---|
| Global Administrator | Just-in-time (JIT) activation, max 2 hours | Yes — business justification required |
| SharePoint Administrator | JIT, max 4 hours | Yes |
| Exchange Administrator | JIT, max 4 hours | Yes |
| Security Administrator | JIT, max 4 hours | Yes |
| Compliance Administrator | JIT, max 8 hours | Yes |
| Knowledge Manager | Permanent eligible | Yes — manager approval |

### 2.4 Conditional Access Policies

| Policy | Conditions | Action |
|---|---|---|
| Require MFA — All Users | All cloud apps, all locations | Require MFA |
| Block Legacy Authentication | All cloud apps, legacy auth clients | Block |
| Require Compliant Device | SharePoint, Teams, Office 365 | Require Intune-compliant device |
| NERC CIP Content — Restrict | Sensitivity label: NERC CIP Restricted | Require MFA + compliant device + approved network |
| Block Unmanaged Devices — Sensitive | Sensitivity label: Highly Confidential | Block on unmanaged devices |
| High Risk Sign-in | Risky sign-in detected | Block + require password reset |
| High Risk User | Compromised user account detected | Block + require admin remediation |
| Contractor / Guest Access | Guest user accounts | Require MFA + limit to specific apps |
| Admin Role Access | Admin roles | Require MFA + compliant device + managed location |

### 2.5 Role-Based Access Control (RBAC)

RBAC is implemented at multiple levels:
- **Azure RBAC:** For Azure resources (Azure Functions, Azure SQL, Azure AI Search, Key Vault)
- **Microsoft 365 RBAC:** For admin roles (SharePoint Admin, Compliance Admin, Security Admin)
- **SharePoint permission levels:** See [Roles & Permissions Matrix](09-roles-permissions.md)

---

## 3. Data Security

### 3.1 Microsoft Purview Sensitivity Labels

| Label | Description | Protection Applied |
|---|---|---|
| **Public** | Approved for public release | No encryption |
| **Internal** | For internal use only | Header/footer watermark |
| **Confidential** | Business sensitive — limited sharing | Encryption + restricted sharing |
| **Highly Confidential** | Highest sensitivity — executive / legal | Encryption + no external sharing + access logging |
| **NERC CIP Restricted** | Critical infrastructure control data | Encryption + NERC CIP access group only + no external sharing |

### 3.2 Auto-Classification Policies

| Content Type | Auto-Label Applied | Detection Method |
|---|---|---|
| Documents containing SCADA IP addresses | NERC CIP Restricted | SIT (Sensitive Information Type) |
| Documents referencing BES assets | NERC CIP Restricted | Keyword + SIT combination |
| Financial reports | Confidential | Document fingerprint + keyword |
| Personal data (employee/customer names + contact) | Confidential | Built-in GDPR SIT |
| Engineering drawings with asset schematics | Confidential | Document type detection |
| HR records | Highly Confidential | Department label + sensitive data types |

### 3.3 Encryption

| Scenario | Encryption Method |
|---|---|
| Data at rest — SharePoint | AES 256-bit (Microsoft managed keys) |
| Data at rest — Azure SQL | Transparent Data Encryption (TDE) |
| Data at rest — Azure Blob | AES 256-bit with optional CMK via Azure Key Vault |
| Data in transit | TLS 1.2/1.3 minimum |
| Email — Confidential+ labels | Microsoft Purview Message Encryption (OME) |
| CMK (Customer Managed Keys) | Azure Key Vault for NERC CIP Restricted content |

### 3.4 Data Loss Prevention (DLP)

| DLP Policy | Scope | Action |
|---|---|---|
| Block Confidential external sharing | SharePoint, OneDrive, Teams | Block with notification |
| Block NERC CIP content email | Exchange | Block and alert Security team |
| Notify on personal data in email | Exchange, Teams chat | Notify + policy tip |
| Block unprotected attachments — Highly Confidential | Exchange | Block unless encrypted |
| Alert on bulk download — Confidential | SharePoint | Alert to Security team |

---

## 4. Network Security

### 4.1 Microsoft Defender for Endpoint
- Deployed on all corporate endpoints (Windows, macOS, iOS, Android)
- Endpoint detection and response (EDR) enabled
- Attack surface reduction (ASR) rules enforced
- Web content filtering enabled

### 4.2 Defender for Cloud Apps (CASB)
- Continuous monitoring of M365 service usage
- Anomaly detection (impossible travel, unusual download volumes)
- OAuth app governance (review and approve third-party app access)
- Session controls for sensitive SharePoint libraries (download restrictions for unmanaged devices)

### 4.3 Zero Trust Network Access
- **No VPN split tunnelling** for M365 traffic — direct routing to Microsoft network
- **Private Access (Entra ID Private Access)** for on-premises legacy application access
- SCADA/OT networks are network-segregated and do not directly access the M365 ECM environment; integration via Azure Functions with dedicated managed identity

---

## 5. Threat Detection & Response

### 5.1 Microsoft Sentinel (SIEM/SOAR)

**Data connectors enabled:**
- Microsoft 365 (Office 365 audit logs)
- Azure Active Directory (sign-in and audit logs)
- Microsoft Defender XDR
- Microsoft Purview (DLP alerts, sensitivity label changes)
- Azure Activity (resource management)
- Azure Functions (diagnostic logs)

**Key analytics rules for ECM:**

| Rule | Description | Severity |
|---|---|---|
| Mass document download | User downloads > 500 documents in 1 hour | High |
| NERC CIP label downgrade | Sensitivity label lowered on NERC CIP document | Critical |
| Impossible travel | Sign-in from impossible geographic location | High |
| Bulk sensitivity label removal | > 10 labels removed in 1 hour | High |
| Guest accessing Confidential content | Guest user reads Confidential documents | Medium |
| Admin PIM activation outside business hours | Admin role activation at unusual time | Medium |
| DLP policy override with business justification | Monitor for abuse of DLP justification bypass | Medium |
| SharePoint site permission inheritance broken | Site or library permissions broken from inheritance | Medium |

### 5.2 Microsoft Defender XDR
- Unified security operations across endpoints, email, identity, apps, and cloud
- Automated investigation and response (AIR) for common attack patterns
- Threat intelligence integration

### 5.3 Incident Response

| Severity | Description | Response Time | Example ECM Scenario |
|---|---|---|---|
| **P1 — Critical** | Active breach of NERC CIP or Highly Confidential data | 15 minutes | NERC CIP data exfiltration detected |
| **P2 — High** | Suspected insider threat, ransomware indicator | 1 hour | Bulk document encryption detected |
| **P3 — Medium** | Policy violation, abnormal access pattern | 4 hours | Guest user accessing unauthorised library |
| **P4 — Low** | Single DLP violation, stale admin role | 1 business day | Admin role not deactivated post-use |

---

## 6. Device Management

### 6.1 Microsoft Intune (MDM/MAM)

| Device Type | Management Mode | Compliance Requirements |
|---|---|---|
| Corporate Windows laptops | Full MDM (Intune enrolled) | Compliant: AV on, disk encrypted, patched |
| Corporate mobile phones | MDM + MAM | Company portal installed, PIN enforced |
| BYOD personal devices | MAM only (app management without enrollment) | Company data sandboxed in managed apps |
| Shared/kiosk devices (control rooms) | Intune kiosk mode | Restricted to specific apps |
| Contractor devices | Conditional Access — managed apps only | MAM + MFA required |

### 6.2 Compliance Policies

- **Windows:** BitLocker encryption required, Windows Defender AV required, patched within 30 days
- **Mobile:** Screen lock PIN required, device encryption required, jailbreak/root not allowed
- **Non-compliant devices:** Blocked from accessing M365 ECM resources until remediated

---

## 7. Security Control Matrix

### NIST CSF & ISO 27001 Mapping

| ECM Security Control | NIST CSF Function | NIST CSF Category | ISO 27001 Control |
|---|---|---|---|
| Azure AD MFA | Protect | PR.AC-7 | A.9.4.2 |
| Conditional Access policies | Protect | PR.AC-3 | A.9.1.1 |
| PIM for admin roles | Protect | PR.AC-6 | A.9.2.3 |
| Sensitivity labels (Purview) | Protect | PR.DS-1 | A.8.2.1 |
| DLP policies | Protect | PR.DS-5 | A.13.2.1 |
| Retention policies | Protect | PR.IP-6 | A.18.1.3 |
| Microsoft Sentinel (SIEM) | Detect | DE.AE-1 | A.12.4.1 |
| Defender XDR | Detect | DE.CM-1 | A.12.6.1 |
| Incident response procedures | Respond | RS.RP-1 | A.16.1.5 |
| Conditional Access risk policies | Respond | RS.MI-1 | A.16.1.6 |
| Business continuity / DR | Recover | RC.RP-1 | A.17.1.2 |
| Intune device compliance | Protect | PR.AC-3 | A.8.1.1 |
| Azure Key Vault (CMK) | Protect | PR.DS-1 | A.10.1.1 |
| Defender for Cloud Apps (CASB) | Detect | DE.CM-7 | A.12.4.1 |
| Purview Audit Logs | Detect | DE.AE-3 | A.12.4.1 |
| eDiscovery | Respond | RS.AN-1 | A.16.1.7 |
| Azure AD B2B (External) | Protect | PR.AC-1 | A.9.2.1 |
| FIDO2 / Passwordless | Protect | PR.AC-7 | A.9.4.2 |

---

## 8. Security Architecture Diagram

```mermaid
graph TB
    subgraph Identity["🔑 Identity & Access"]
        EntraID[Azure AD / Entra ID]
        CA[Conditional Access]
        PIM[Privileged Identity Management]
        MFA[Multi-Factor Authentication]
    end

    subgraph EndpointSec["💻 Endpoint Security"]
        Intune[Microsoft Intune MDM/MAM]
        MDE[Defender for Endpoint]
    end

    subgraph DataSec["📄 Data Security"]
        Purview[Microsoft Purview<br/>Sensitivity Labels]
        DLP[DLP Policies]
        MEncrypt[Message Encryption]
        KeyVault[Azure Key Vault<br/>CMK]
    end

    subgraph NetworkSec["🌐 Network Security"]
        MCAS[Defender for Cloud Apps<br/>CASB]
        ZTNA[Zero Trust Network Access]
    end

    subgraph ThreatSec["🛡️ Threat Detection"]
        Sentinel[Microsoft Sentinel<br/>SIEM / SOAR]
        DefXDR[Defender XDR]
        DefCloud[Defender for Cloud]
    end

    subgraph M365["📦 M365 ECM Platform"]
        SPO[SharePoint Online]
        Teams[Microsoft Teams]
        AzFunc[Azure Functions]
        AzSQL[Azure SQL]
    end

    EntraID --> CA
    CA --> MFA
    CA --> PIM
    CA --> M365

    Intune --> MDE
    MDE --> Sentinel
    Intune --> CA

    Purview --> DLP
    Purview --> MEncrypt
    KeyVault --> DataSec

    MCAS --> M365
    ZTNA --> M365

    M365 --> Sentinel
    DefXDR --> Sentinel
    DefCloud --> Sentinel

    Sentinel --> ThreatSec
```

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | CISO & Security Architecture Review Board |
