# Governance Framework

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🤝 Collaboration](03-collaboration.md) | [🔒 Security](04-security.md) | [✅ Compliance](06-compliance.md)

---

## 1. Governance Principles

The ECM governance framework ensures the knowledge management system remains well-organised, compliant, secure, and fit for purpose throughout its operational lifecycle.

| Principle | Description |
|---|---|
| **Accountability** | Every content asset has a defined owner responsible for its accuracy and currency |
| **Consistency** | Uniform naming conventions, metadata schemas, and content types across all business units |
| **Least Privilege** | Access rights granted on a need-to-know basis, reviewed quarterly |
| **Lifecycle Management** | All content has a defined lifecycle: creation → review → publication → archive → disposition |
| **Proactive Compliance** | Governance controls prevent compliance violations before they occur |
| **Continuous Improvement** | Governance policies are reviewed and improved on a regular cadence |

---

## 2. Information Governance

### 2.1 Content Lifecycle Management

```mermaid
stateDiagram-v2
    [*] --> Draft: Content created
    Draft --> Review: Submitted for review
    Review --> Draft: Returned for revision
    Review --> Approved: Review completed
    Approved --> Published: Published to production library
    Published --> ScheduledReview: Review date reached
    ScheduledReview --> Published: Re-approved (version incremented)
    ScheduledReview --> Superseded: Replaced by updated document
    Superseded --> RetentionHold: Enters retention period
    RetentionHold --> DispositionReview: Retention period expired
    DispositionReview --> Archived: Decision: retain further
    DispositionReview --> PermanentlyDeleted: Decision: dispose
    PermanentlyDeleted --> [*]
    Archived --> [*]
```

### 2.2 Records Management (Microsoft Purview)

- **Records declaration:** Documents declared as records are immutable (no edit or delete without declassification process)
- **Regulatory records:** NERC CIP evidence, safety incident reports, and compliance submissions declared as regulatory records automatically on publication
- **File plan:** Maintained in Microsoft Purview File Plan for complete records retention schedule
- **Physical records:** Linked to digital records via metadata reference; physical location tracked

### 2.3 Retention Schedules for Electricity Utility

| Content Type | Retention Period | Trigger | Disposition Action | Regulation |
|---|---|---|---|---|
| NERC CIP Evidence | 3 years | Document publication date | Disposition review | NERC CIP |
| Safety Incident Reports | 7 years | Incident closure date | Archive (permanent for fatalities) | Health & Safety regulations |
| Engineering Drawings (current) | Asset lifecycle + 5 years | Asset decommission date | Archive | Company policy |
| Engineering Drawings (superseded) | 10 years | Superseded date | Disposition review | Company policy |
| Operational Procedures | 5 years after supersession | Superseded date | Disposition review | Company policy |
| Financial Records | 7 years | Financial year end | Dispose | Companies Act / HMRC |
| HR Records — Employee | 7 years post-employment | Employment end date | Dispose (personal data) | GDPR / Employment law |
| Contract Documents | 12 years | Contract expiry | Disposition review | Limitation Act |
| Meeting Minutes (board) | Permanent | Meeting date | Archive | Company policy |
| Meeting Minutes (departmental) | 3 years | Meeting date | Dispose | Company policy |
| Training Records | 5 years post-employment | Employment end date | Dispose | Health & Safety |
| Correspondence — Regulatory | 7 years | Date of correspondence | Archive | Regulatory requirements |

### 2.4 Disposition Review Workflows

1. **Automated notification:** Power Automate sends disposition review notification to content owner 30 days before retention expiry
2. **Review by content owner:** Owner assesses whether the content has ongoing business or legal value
3. **Escalation:** If content owner is unavailable, escalates to Department Owner then Records Manager
4. **Decision recorded:** Decision (archive, extend, dispose) recorded in Microsoft Purview with justification
5. **Execution:** Purview executes disposition action; audit trail retained permanently

---

## 3. SharePoint & Teams Governance

### 3.1 Site Provisioning Policies

| Provisioning Type | Process | Approver | SLA |
|---|---|---|---|
| Departmental SharePoint site | IT request form → IT review → Automated provisioning (Power Automate) | IT Manager | 2 business days |
| Project Teams / SharePoint site | ServiceNow request → Department manager approval → IT provisioning | Department Manager + IT | 1 business day |
| External collaboration site | IT request form → Security review → Management approval | CISO + Department Head | 3 business days |
| Hub site association | Architecture review required | SharePoint Architect | 5 business days |

### 3.2 Naming Conventions

| Asset Type | Naming Convention | Example |
|---|---|---|
| SharePoint Hub Site | `[BU] Hub` | `Operations Hub` |
| SharePoint Communication Site | `[BU] [Function] Portal` | `Engineering Standards Portal` |
| SharePoint Team Site | `[BU]-[Function]` | `OPS-GridOperations` |
| Document Library | `[ContentType]s` | `Procedures`, `Policies`, `Drawings` |
| Microsoft 365 Group / Team | `[BU]-[Function]-[Optional Qualifier]` | `ENG-Protection`, `OPS-SCADA-Monitoring` |
| Azure AD Security Group | `ECM-[Role]-[Scope]` | `ECM-KnowledgeManager-Operations` |
| Folders (avoid where possible) | `[YYYY]-[Topic]` | `2026-GridSwitching` |
| Document files | `[DocType]-[Title]-[Version]-[Status]` | `PROC-GridSwitching-001-v2.0-Approved` |

### 3.3 Ownership Model

| Resource | Primary Owner | Backup Owner | Responsibility |
|---|---|---|---|
| SharePoint Hub Site | Hub Site Owner (IT Architect) | Deputy IT Architect | Navigation, hub association, theme |
| SharePoint Team Site | Department Head (or delegate) | IT Site Admin | Permissions, content governance |
| Microsoft Teams team | Team Owner (Department Manager) | Deputy Manager | Membership, channels, settings |
| Document Library | Library Owner (Knowledge Manager) | Content Author | Metadata, content types, views |
| M365 Group | Group Owner (Department Head) | Deputy | Membership, guest access |

### 3.4 Guest Access Review Cycles

- **Frequency:** Quarterly (every 3 months)
- **Tool:** Azure AD Access Reviews (automated)
- **Reviewer:** Department Owner of the team/site where guest has access
- **Outcome:** Approve (retain access), Deny (remove access)
- **Auto-action on reviewer non-response:** Remove guest access after 14 days of no review response

### 3.5 Inactive Site Management

| Status | Criteria | Action |
|---|---|---|
| **At-risk** | No activity in 90 days | Automated notification to site owners |
| **Inactive** | No activity in 180 days | Confirmation request sent; site archived if no response in 14 days |
| **Archived** | No activity in 1 year | Site archived (read-only); deletion pending review |
| **Deleted** | 2 years post-archive with no reinstatement request | Soft deleted (recoverable for 93 days) |

---

## 4. Data Governance

### 4.1 Data Classification Taxonomy

| Level | Label | Description | Examples |
|---|---|---|---|
| 1 | **Public** | Approved for public release | Press releases, published annual reports |
| 2 | **Internal** | Internal use only; no significant harm if disclosed | Internal newsletters, non-sensitive procedures |
| 3 | **Confidential** | Business sensitive; restricted distribution | Financial reports, contracts, HR data |
| 4 | **Highly Confidential** | Highest business sensitivity; strict access control | Executive strategy, M&A documents, legal matters |
| 5 | **NERC CIP Restricted** | Critical infrastructure data subject to NERC CIP | BES cyber asset inventories, SCADA configs, access control lists |

### 4.2 Data Stewardship Roles

| Role | Responsibility |
|---|---|
| **Data Owner** | Accountable for the data domain; approves classification, access decisions, and data sharing agreements |
| **Data Custodian** | Responsible for technical implementation of data controls; manages storage, backup, and security configurations |
| **Data Steward** | Day-to-day data quality management; ensures metadata completeness and accuracy |
| **Data Consumer** | Uses data within authorised purposes and access levels; reports data quality issues |

### 4.3 Microsoft Purview Data Catalog

- **Purpose:** Enterprise data catalogue for data asset discovery, lineage, and governance
- **Registered sources:** SharePoint Online, Azure SQL Database, Azure Blob Storage, Microsoft Dataverse
- **Business glossary:** Electricity utility domain terms (e.g., "BES" — Bulk Electric System, "CIP" — Critical Infrastructure Protection)
- **Data lineage:** Tracks data flow from source systems (SCADA, ERP, GIS) through to ECM

---

## 5. AI Governance

### 5.1 Microsoft Copilot Usage Policies

> ⚠️ **Note:** Microsoft 365 Copilot only accesses data that the user already has permission to access. It does not circumvent SharePoint permissions or sensitivity label restrictions.

| Policy | Rule |
|---|---|
| **Data boundary** | Copilot operates within Microsoft 365 data boundary — no external data egress |
| **Prohibited uses** | Do not use Copilot to generate NERC CIP compliance reports without human review |
| **Output review** | All Copilot-generated content published to document libraries must be reviewed and approved by a human |
| **Attribution** | Documents substantially generated by Copilot must be noted in document metadata |
| **No personal data in prompts** | Do not include personal data (names, NI numbers, salary details) in Copilot prompts |
| **Audit** | Copilot interaction logs retained for 180 days for compliance review |

### 5.2 Responsible AI Principles

- **Fairness:** Knowledge enrichment processes reviewed for bias; diverse review panels for knowledge topic curation
- **Reliability:** AI-suggested topic assignments reviewed by human knowledge managers before publication
- **Privacy:** Copilot data processing governed by Microsoft's Data Protection Addendum and EU AI Act requirements
- **Transparency:** Employees informed that AI tools assist in knowledge discovery and summarisation

---

## 6. RACI Matrix for Governance Roles

| Governance Activity | CISO | CIO | Knowledge Manager | Records Manager | Compliance Officer | Department Owner | IT Admin | End User |
|---|---|---|---|---|---|---|---|---|
| Information architecture design | C | A | R | C | C | I | I | I |
| Sensitivity label policy | A | C | C | C | R | C | I | I |
| DLP policy creation | A | C | I | C | R | C | I | I |
| Retention policy creation | C | C | C | A/R | R | C | I | I |
| Site provisioning approval | I | A | C | I | I | R | R | I |
| Guest access approval | A | C | I | I | C | R | R | I |
| Content classification | I | I | R | C | C | C | I | A/R |
| Records declaration | I | I | C | A/R | C | C | I | R |
| Disposition decision | I | I | C | A | R | R | I | I |
| Access review | R | C | I | I | C | A | R | I |
| Governance policy review | A | C | R | R | R | C | C | I |
| Copilot usage governance | A | C | R | I | C | I | I | I |
| Viva Topics curation | I | I | A/R | I | I | C | I | C |
| Naming convention enforcement | I | A | C | I | I | C | R | I |

**Key:** R = Responsible | A = Accountable | C = Consulted | I = Informed

---

## 7. Governance Review Cadence

| Activity | Frequency | Owner | Forum |
|---|---|---|---|
| ECM Governance policy review | Annual | Knowledge Manager | ECM Steering Committee |
| Guest access review | Quarterly | IT Security | Azure AD Access Reviews |
| Sensitivity label coverage review | Quarterly | Compliance Officer | Compliance Committee |
| Inactive site review | Quarterly (automated) | IT Admin | IT Operations |
| Retention policy compliance review | Semi-annual | Records Manager | Records Management Committee |
| Data stewardship review | Quarterly | Knowledge Manager | Data Governance Forum |
| Copilot usage audit | Monthly | CISO | Security Committee |
| RACI review | Annual | Programme Sponsor | ECM Steering Committee |

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Governance Review Board |
