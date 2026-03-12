# Compliance & Regulatory Framework

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🔒 Security](04-security.md) | [📐 Governance](05-governance.md) | [🔗 M365 Integration](07-m365-integration.md)

---

## 1. Regulatory Landscape for Electricity Utilities

The Integrated Electricity Utility operates under a complex, multi-layered regulatory environment. The ECM system is designed to support compliance with all applicable regulations.

> ⚠️ **Note:** Regulatory requirements vary by jurisdiction. This document reflects common requirements for UK/European and North American electricity utilities. Organisations should review and supplement these controls based on their specific regulatory obligations.

### Applicable Regulations

| Regulation | Jurisdiction | Applicability | Focus Area |
|---|---|---|---|
| **NERC CIP** (Critical Infrastructure Protection) | North America | Generation, Transmission (≥ 100kV) | Cybersecurity of Bulk Electric System (BES) assets |
| **ISO 27001** | International | All IT systems | Information security management |
| **GDPR** (General Data Protection Regulation) | EU / UK (UK GDPR) | All systems processing personal data | Data privacy and protection |
| **NIS2 Directive** | EU | Critical infrastructure operators | Network and information security |
| **IEC 62351** | International | SCADA / OT systems | Power system communications security |
| **Grid Code** | National / TSO | Transmission and distribution | Technical and operational compliance |
| **Distribution Code** | National / DNO | Distribution operations | Distribution network compliance |
| **Energy Act** | UK | All licensed electricity operators | Licence conditions and obligations |
| **PUWER / Electricity at Work Regulations** | UK | All operational environments | Workplace and electrical safety |

---

## 2. Microsoft Purview Compliance Solutions

### 2.1 Compliance Manager

- **Purpose:** Assess and improve compliance posture against regulations and standards
- **Key feature:** Pre-built assessment templates for ISO 27001, GDPR, NIST CSF, NERC CIP (community templates)
- **ECM use:** Track implementation status of ECM-specific controls; identify gaps; assign actions to owners

| Assessment | Template | Owner | Target Score |
|---|---|---|---|
| ISO 27001:2022 | Built-in | CISO | > 85% |
| GDPR | Built-in | Data Protection Officer | > 90% |
| NIST CSF | Built-in | Security Architect | > 80% |
| NERC CIP (custom) | Custom | NERC CIP Compliance Manager | Full compliance |

### 2.2 Data Loss Prevention (DLP)

| DLP Policy | Regulation | Content Types Covered | Action |
|---|---|---|---|
| GDPR — Personal Data Protection | GDPR / UK GDPR | UK National Insurance, NHS numbers, passport, credit card | Policy tip + block external sharing |
| NERC CIP — BES Data | NERC CIP | BES asset identifiers, SCADA IP addresses, access credentials | Block + alert Security team |
| Financial Data Protection | Companies Act | Bank account details, financial reports | Block external + notify manager |
| HR Data Protection | GDPR / Employment law | Employee personal data, payroll, HR records | Block external + restrict to HR team |

### 2.3 Communication Compliance

- **Purpose:** Monitor communication channels (Teams chat, email) for policy violations
- **Electricity utility use cases:**
  - Monitor for sharing of SCADA configuration details outside approved channels
  - Detect potential insider threats discussing data exfiltration
  - Compliance with financial communications regulations (for regulated entities)
  - Monitor for safety-critical information not logged in official systems

### 2.4 Insider Risk Management

- **Purpose:** Detect and investigate insider risk activities before they become incidents
- **Key policies for electricity utilities:**
  - **Data leakage:** Detect bulk download of NERC CIP documents before employee departure
  - **Security policy violations:** Detect attempts to circumvent DLP or sensitivity label controls
  - **Risky browser usage:** Detect uploads of ECM content to personal cloud storage
- **Trigger events:** HR data feed (resignation, performance management, dismissal) linked to risk scoring

### 2.5 eDiscovery (Standard & Premium)

| Feature | eDiscovery Standard | eDiscovery Premium |
|---|---|---|
| Case management | ✅ | ✅ |
| Content search | ✅ | ✅ |
| Export for legal review | ✅ | ✅ |
| Custodian management | ❌ | ✅ |
| Advanced indexing | ❌ | ✅ |
| Review sets | ❌ | ✅ |
| Near-duplicate detection | ❌ | ✅ |
| Legal hold notifications | ❌ | ✅ |

**Electricity utility eDiscovery use cases:**
- Regulatory investigation by NERC, Ofgem, or HSE
- Employment tribunal disclosures
- Contract dispute litigation
- Freedom of Information (FOI) requests

### 2.6 Audit

- **Unified audit log:** All M365 activities (SharePoint, Teams, Exchange, Azure AD) logged
- **Audit retention:** 1 year (M365 E5); extendable to 10 years with Microsoft Purview Audit (Premium)
- **Key activities audited:** Document access, download, share, label change, permission change, admin activities
- **NERC CIP requirement:** Electronic Access Control and Monitoring System (EACMS) events must be logged and retained per CIP-007 R5

---

## 3. Retention & Records Management

### 3.1 Retention Policy Matrix

| Content Type | Department | Regulation | Retention Period | Trigger | Disposition |
|---|---|---|---|---|---|
| NERC CIP BES Cyber Asset Records | IT / Compliance | NERC CIP-002 | 3 years | Record creation | Delete |
| NERC CIP Access Control Logs | IT Security | NERC CIP-007 | 3 years | Log entry | Delete |
| NERC CIP Vulnerability Assessment | Compliance | NERC CIP-010 | 3 years | Assessment date | Review |
| NERC CIP Evidence Packages | Compliance | NERC CIP | 3 years | Audit completion | Review |
| Safety Incident Reports | Safety & EHS | RIDDOR / HSE | 7 years (3 years for minor injuries) | Incident closure | Archive |
| Risk Assessments | Safety & EHS | Health & Safety at Work Act | 5 years | Assessment date | Review |
| Electrical Installation Test Records | Engineering | BS 7671 / PSSR | Life of installation + 2 years | Asset decommission | Archive |
| Engineering Drawings (as-built) | Engineering | Company policy | Asset lifecycle + 10 years | Asset decommission | Review |
| Financial Accounts | Finance | Companies Act | 6 years (7 for Limited Companies) | Financial year end | Delete |
| VAT Records | Finance | HMRC | 6 years | Financial year end | Delete |
| Employee Records | HR | GDPR / Employment law | 7 years post-employment | Employment end | Delete |
| Payroll Records | HR | HMRC | 6 years | Financial year end | Delete |
| Contracts | Legal | Limitation Act | 12 years (deeds); 6 years (simple) | Contract expiry | Review |
| Board Minutes | Corporate | Companies Act | Permanent | Meeting date | Archive permanently |
| Regulatory Correspondence | Compliance | Regulatory requirements | 7 years | Correspondence date | Archive |
| Training Records | HR | Health & Safety | 5 years post-employment | Employment end | Delete |

### 3.2 Legal Hold Procedures

1. **Instruction received:** Legal or Compliance receives court order, regulatory notice, or internal trigger
2. **Hold creation:** eDiscovery Premium case created; legal hold created in Microsoft Purview
3. **Custodian identification:** Identify all data custodians relevant to the matter
4. **Hold applied:** Legal hold placed on custodians' mailboxes, OneDrive, Teams, and SharePoint content
5. **Notification issued:** Legal hold notification sent to custodians via eDiscovery workflow
6. **Suspension of retention deletion:** Retention policies paused for held content (hold overrides retention)
7. **Content search:** eDiscovery search executed to identify in-scope content
8. **Export for review:** Content exported to review set (eDiscovery Premium) for legal team
9. **Hold release:** Upon matter resolution, hold released with justification recorded

### 3.3 Records Declaration

- **Automatic:** Power Automate workflow declares approved Policies, Procedures, Safety Reports, and NERC CIP documents as records upon publication
- **Manual:** Any document can be manually declared as a record by a Records Manager or Knowledge Manager
- **Effect of declaration:** Record is locked (immutable); cannot be edited or deleted without declassification
- **Declassification:** Requires Records Manager approval and audit entry

---

## 4. Privacy

### 4.1 Subject Access Requests (SAR)

| Step | Activity | Responsible | Timeframe |
|---|---|---|---|
| 1 | SAR received | Data Protection Officer | Day 0 |
| 2 | Identity verification | DPO | Day 1 |
| 3 | eDiscovery / content search across M365 | IT Security + DPO | Day 5 |
| 4 | Legal review of results | Legal / DPO | Day 20 |
| 5 | Third-party data redaction | Legal | Day 25 |
| 6 | Response issued to data subject | DPO | Day 30 (statutory deadline) |

### 4.2 Privacy by Design

- **Data minimisation:** Only personal data required for the knowledge management function is collected
- **Purpose limitation:** Personal data collected for ECM used only for ECM functions; not repurposed for analytics without consent
- **Default privacy settings:** External sharing off by default; personal data libraries restricted to HR and line managers
- **Retention default:** Personal data retention applied by default to all content containing personal data
- **Privacy impact assessments:** DPIA conducted for new ECM features involving personal data processing

### 4.3 Data Residency in M365

| Service | Data Residency | ECM Configuration |
|---|---|---|
| SharePoint Online | M365 tenant geo | UK / EU geo selected during tenant setup |
| Microsoft Teams | M365 tenant geo | UK / EU geo |
| Exchange Online | M365 tenant geo | UK / EU geo |
| Azure Functions | Azure region selected | UK South (Primary), UK West (Secondary) |
| Azure SQL | Azure region selected | UK South (Primary), UK West (DR) |
| Microsoft Purview | M365 tenant geo | UK / EU geo |
| Azure AI Search | Azure region selected | UK South |

> ⚠️ **Note:** M365 Multi-Geo may be required if the utility has operations in multiple countries with different data residency requirements.

---

## 5. Compliance Monitoring & Reporting

### 5.1 Compliance Dashboard (Power BI + Purview)

| Dashboard | Data Source | Key Metrics | Audience |
|---|---|---|---|
| Compliance Manager Score | Microsoft Purview | Overall score, control status, improvement actions | CISO, Compliance Officer |
| Sensitivity Label Coverage | Purview Information Protection | % labelled, label distribution, unlabelled content | CISO, Compliance Officer |
| DLP Policy Effectiveness | Purview DLP | Policy matches, policy overrides, false positives | Security Team, Compliance |
| Retention Policy Coverage | Purview Compliance | % content under retention, overdue dispositions | Records Manager |
| Insider Risk Score | Purview Insider Risk | Risk levels, active alerts, resolved cases | CISO |
| Audit Activity | Purview Audit | Access patterns, admin activities, anomalies | Security Team |
| eDiscovery Cases | Purview eDiscovery | Open cases, holds in place, export volumes | Legal, Compliance |

### 5.2 Audit Trail Requirements

| Requirement | Standard | Retention | Implementation |
|---|---|---|---|
| All document access events | ISO 27001 A.12.4.1 | 1 year minimum | Unified audit log |
| Admin role activations | NERC CIP CIP-007 | 3 years | PIM audit + Sentinel |
| Sensitivity label changes | Internal policy | 1 year | Purview audit log |
| Permission changes | ISO 27001 A.9.2.1 | 1 year | SharePoint audit log |
| DLP policy overrides | Internal policy | 1 year | DLP reports |
| Legal hold events | Legal requirement | Duration of matter + 7 years | eDiscovery audit |
| Data export events | GDPR / NERC CIP | 1 year | Unified audit log |

---

## 6. Compliance Control Matrix

### Regulation → M365 Control Mapping

| Regulation | Requirement | M365 Control | Implementation |
|---|---|---|---|
| **NERC CIP-002** | BES Cyber Asset identification and classification | Sensitivity labels + Purview Data Catalog | NERC CIP Restricted label on all BES asset documents |
| **NERC CIP-004** | Personnel and training | SharePoint training portal + Power Automate | Training completion tracking; access tied to training completion |
| **NERC CIP-005** | Electronic Security Perimeter | Conditional Access + Defender for Cloud Apps | ESP enforced via Conditional Access; CASB monitoring |
| **NERC CIP-007** | Systems Security Management | Defender for Endpoint + Intune + Sentinel | Patch management; AV; EACMS logging |
| **NERC CIP-010** | Configuration Change Management | SharePoint document control + Power Automate | Change approval workflows; document version control |
| **NERC CIP-011** | Information Protection | Purview sensitivity labels + DLP + Encryption | NERC CIP Restricted label; CMK encryption; DLP blocks |
| **ISO 27001 A.8** | Asset management | Purview Data Catalog + SharePoint metadata | Data asset inventory; classification labels |
| **ISO 27001 A.9** | Access control | Azure AD + Conditional Access + PIM + RBAC | Identity governance; least privilege; JIT access |
| **ISO 27001 A.10** | Cryptography | Azure Key Vault + Purview encryption | CMK management; sensitivity label encryption |
| **ISO 27001 A.12** | Operations security | Sentinel + Defender + Audit Logs | SIEM monitoring; log retention; vulnerability management |
| **ISO 27001 A.16** | Incident management | Sentinel SOAR + Defender IR + eDiscovery | Automated incident response; evidence preservation |
| **ISO 27001 A.18** | Compliance | Compliance Manager + Purview DLP | Compliance posture scoring; policy enforcement |
| **GDPR Art. 5** | Data minimisation & purpose limitation | Purview DLP + retention policies | Default retention; data minimisation policies |
| **GDPR Art. 17** | Right to erasure | Purview eDiscovery + SharePoint search | SAR process; targeted deletion capability |
| **GDPR Art. 25** | Privacy by design | Conditional Access + default settings | Privacy-preserving defaults; data residency |
| **GDPR Art. 32** | Security of processing | Azure AD MFA + encryption + Defender | Encryption at rest/transit; MFA; threat monitoring |
| **NIS2 Art. 21** | Cybersecurity risk management | Sentinel + Defender XDR + Conditional Access | Risk-based security controls; incident detection |

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Compliance Committee & Legal |
