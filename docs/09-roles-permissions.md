# Roles & Permissions Matrix

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📐 Governance](05-governance.md) | [🔒 Security](04-security.md) | [🏛️ IA](08-information-architecture.md) | [📋 Runbook](10-operational-runbook.md)

---

## 1. Permission Levels in SharePoint

| Permission Level | Description | Rights Included |
|---|---|---|
| **Full Control** | Complete control over a site, library, or item | All permissions |
| **Design** | Create, edit, delete pages and lists; design the site structure | Contribute + Manage Lists + Design |
| **Edit** | Add, edit, delete list items and documents | Contribute + Manage Lists |
| **Contribute** | Add, edit, delete items within existing lists and libraries | View + Add + Edit items + Delete items |
| **Read** | View items and lists only | View pages + View items + Open items |
| **View Only** | View but cannot download | View pages only (no download) |
| **Restricted Read** | View specific libraries only | View items in specific library |
| **Approve** | Approve or reject pending items | Contribute + Approve items |
| **Limited Access** | Access specific content within a site | Minimum permission to access a specific list/item |

---

## 2. Azure AD Group Strategy

### Group Naming Convention
Format: `ECM-[Role]-[Scope]`

Examples:
- `ECM-SysAdmin-Global`
- `ECM-KnowledgeManager-Operations`
- `ECM-ContentAuthor-Engineering`
- `ECM-RecordsManager-Global`
- `ECM-ComplianceOfficer-Global`
- `ECM-DeptOwner-HR`
- `ECM-EndUser-AllStaff`
- `ECM-External-Contractors`

### Group Types

| Group Type | Purpose | Membership |
|---|---|---|
| **Security Group** | SharePoint permissions, Conditional Access, Intune compliance | Static or dynamic (attribute-based) |
| **Microsoft 365 Group** | Teams, SharePoint Team sites, distribution | Teams/SharePoint provisioning |
| **Distribution Group** | Email notifications only | Static |
| **Nested Groups** | Role hierarchy (e.g., all Knowledge Managers group includes all scope-specific Knowledge Manager groups) | Static or dynamic |

---

## 3. ECM Roles

### Role Descriptions

| Role | Description | Typical Job Title |
|---|---|---|
| **System Administrator** | Full control of ECM platform configuration, SharePoint admin, Azure AD admin | IT Systems Administrator, M365 Platform Engineer |
| **Knowledge Manager** | Curates and governs knowledge content; manages Viva Topics; approves knowledge articles | Knowledge Manager, Information Manager |
| **Content Author** | Creates, edits, and submits documents for review | Any employee creating official documents |
| **Records Manager** | Manages records declaration, retention policies, disposition reviews | Records Manager, Information Governance Officer |
| **Compliance Officer** | Manages DLP policies, sensitivity labels, eDiscovery, NERC CIP evidence | Compliance Officer, Data Protection Officer |
| **Department Owner** | Manages their department's SharePoint site and Teams; approves guest access | Department Head, Business Unit Manager |
| **End User** | Uses ECM to find, read, and create documents; standard read/contribute access | All utility employees |
| **External / Guest** | Limited access for contractors, vendors, external auditors | Contractors, Vendors, Consultants |

---

## 4. Full RBAC Matrix

### SharePoint Permissions

| Role | Corp Sites | Ops Sites | Engineering Sites | Safety Sites | Projects Sites | Archive | Admin Centres |
|---|---|---|---|---|---|---|---|
| **System Administrator** | Full Control | Full Control | Full Control | Full Control | Full Control | Full Control | Full Control |
| **Knowledge Manager** | Edit | Edit | Edit | Edit | Edit | Read | Read |
| **Content Author** | Contribute | Contribute (own dept) | Contribute (own dept) | Contribute (own dept) | Contribute (assigned) | Read | None |
| **Records Manager** | Read + Approve | Read + Approve | Read + Approve | Read + Approve | Read | Full Control (Archive) | Compliance Admin |
| **Compliance Officer** | Read | Read | Read | Read | Read | Read | Compliance + Security Reader |
| **Department Owner** | Full Control (own) | Full Control (own) | Full Control (own) | Full Control (own) | Full Control (own) | Read | None |
| **End User** | Read | Read (own dept) | Read (own dept) | Read | Read (assigned) | Read | None |
| **External / Guest** | None | None | None | None | Read (specific library only) | None | None |

### Microsoft Teams Permissions

| Role | Team Creation | Channel Management | Post Messages | Share External | Guest Invitation | Manage Apps |
|---|---|---|---|---|---|---|
| **System Administrator** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Knowledge Manager** | ✅ (via request) | ✅ (own teams) | ✅ | ❌ | ❌ | ❌ |
| **Content Author** | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **Records Manager** | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **Compliance Officer** | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **Department Owner** | ✅ (own dept) | ✅ (own team) | ✅ | ❌ | ✅ (with IT approval) | ❌ |
| **End User** | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| **External / Guest** | ❌ | ❌ | ✅ (specific channels) | ❌ | ❌ | ❌ |

### Power Platform Permissions

| Role | Power Apps (Create) | Power Apps (Use) | Power Automate (Create) | Power BI (Create) | Power BI (View) | Dataverse (Admin) |
|---|---|---|---|---|---|---|
| **System Administrator** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Knowledge Manager** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Content Author** | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ |
| **Records Manager** | ❌ | ✅ | ✅ (own flows) | ❌ | ✅ | ❌ |
| **Compliance Officer** | ❌ | ✅ | ✅ (own flows) | ✅ | ✅ | ❌ |
| **Department Owner** | ❌ | ✅ | ✅ (own flows) | ❌ | ✅ | ❌ |
| **End User** | ❌ | ✅ | ❌ | ❌ | ✅ (shared) | ❌ |
| **External / Guest** | ❌ | ✅ (specific apps) | ❌ | ❌ | ✅ (specific reports) | ❌ |

### Microsoft Purview & Compliance Permissions

| Role | View Compliance Portal | Manage Sensitivity Labels | Manage DLP | Manage Retention | eDiscovery | Audit Logs | Insider Risk |
|---|---|---|---|---|---|---|---|
| **System Administrator** | ✅ | ❌ (security boundary) | ❌ | ❌ | ✅ (technical) | ✅ | ❌ |
| **Knowledge Manager** | ✅ (read) | ❌ | ❌ | ✅ (content type review) | ❌ | ❌ | ❌ |
| **Content Author** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Records Manager** | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ (read) | ❌ |
| **Compliance Officer** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Department Owner** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **End User** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **External / Guest** | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

---

## 5. Sensitive Content Access Control

### NERC CIP Restricted Content

> ⚠️ **Critical:** NERC CIP Restricted content is the highest sensitivity class. Access is restricted to a pre-approved group. External sharing is absolutely prohibited.

| Access Rule | Detail |
|---|---|
| Permitted group | `ECM-NERCCIP-Access` (specific named individuals only) |
| Request process | Formal request to CISO + NERC CIP Manager; documented approval required |
| Review frequency | Quarterly access review |
| Authentication | MFA + compliant managed device + approved network location |
| Audit | Every access event logged and reviewed monthly |
| External sharing | Absolutely prohibited |

### Highly Confidential Content (HR, Legal, Executive)

| Access Rule | Detail |
|---|---|
| Permitted group | Role-based (HR team for HR content; Legal for legal; Executive for executive) |
| Authentication | MFA + compliant device required |
| External sharing | Prohibited by default; case-by-case exception with CISO approval |
| DLP | Blocks download on unmanaged devices; watermarks on print |

---

## 6. Privileged Access Procedures

### Privileged Roles — Just-in-Time (JIT) Access

| Role | Maximum Duration | Approval Required | Justification Required |
|---|---|---|---|
| Global Administrator | 2 hours | 2 x Global Admin peer approval | Yes — mandatory business justification |
| SharePoint Administrator | 4 hours | IT Manager approval | Yes |
| Compliance Administrator | 8 hours | CISO approval | Yes |
| Security Administrator | 4 hours | CISO approval | Yes |
| Exchange Administrator | 4 hours | IT Manager approval | Yes |
| Knowledge Manager (elevated) | 8 hours | CIO approval | Yes |

### Emergency Break-Glass Access

- **Break-glass accounts:** 2 cloud-only Global Admin accounts, not subject to Conditional Access
- **Storage:** Credentials stored in sealed envelope in physical safe; keys held by CISO and CIO
- **Usage trigger:** M365 admin lockout, Azure AD connectivity failure, security incident requiring immediate access
- **Audit:** All break-glass activations are alerted to Security Operations within 5 minutes via Sentinel alert
- **Review:** Break-glass usage reviewed within 24 hours of activation

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | CISO & IT Manager |
