# Collaboration Architecture & Design

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🔒 Security](04-security.md) | [📐 Governance](05-governance.md) | [✅ Compliance](06-compliance.md)

---

## 1. Collaboration Principles

The ECM collaboration architecture for the Integrated Electricity Utility is built on the following guiding principles:

| Principle | Description |
|---|---|
| **One Pane of Glass** | Teams is the primary entry point for all collaboration; SharePoint provides the document backbone |
| **Structured by Utility Function** | Collaboration spaces mirror the utility's operational structure (Generation, Transmission, Distribution, Operations, Corporate) |
| **Governed, Not Restricted** | Governance enables trusted, secure collaboration without overly restricting productivity |
| **Externally Secure** | Guest and vendor access is enabled with strict controls aligned to Zero Trust |
| **AI-Augmented** | Copilot and Viva assist employees in finding experts, surfacing knowledge, and accelerating work |
| **Compliance-First** | All collaboration channels capture records as required by NERC CIP, ISO 27001, and records retention policies |

---

## 2. Microsoft Teams Structure

### 2.1 Team Types

| Team Type | Description | Examples |
|---|---|---|
| **Departmental Teams** | Persistent teams for each business unit | Operations, Engineering, Finance, HR, IT, Safety & EHS, Legal, Compliance |
| **Project Teams** | Time-bound teams for capital projects and initiatives | "Substation 7A Upgrade", "Smart Meter Rollout Phase 2", "NERC CIP Audit 2026" |
| **Cross-Functional Teams** | Permanent teams spanning multiple business units | ECM Steering Committee, Health & Safety Council, Innovation Hub, Incident Command |
| **External Collaboration Teams** | Teams with controlled guest access for vendors/contractors | "Substation 7A – ABB Contractor", "Grid Expansion – Siemens Project" |

### 2.2 Channel Taxonomy for Electricity Utility

Each departmental team follows a standard channel structure:

#### Operations Team
| Channel | Purpose |
|---|---|
| General | Announcements and general communications |
| Grid Switching | Daily switching programmes and clearances |
| SCADA Monitoring | Real-time system monitoring discussions and alerts |
| Fault Response | Active fault management coordination |
| Outage Planning | Planned outage scheduling and coordination |
| Asset Inspections | Scheduled and ad-hoc asset inspection workflows |
| Operational Procedures | Access to procedure documents and updates |

#### Engineering Team
| Channel | Purpose |
|---|---|
| General | Announcements and general communications |
| Design & Drawing Management | Engineering drawings, CAD files, design reviews |
| Protection & Control | Protection relay settings, SCADA configuration |
| Civil & Structural | Civil engineering projects and asset records |
| Technical Standards | IEC, IEEE, and internal technical standards |
| Project Engineering | Active project coordination |

#### Safety & EHS Team
| Channel | Purpose |
|---|---|
| General | Safety announcements, bulletins |
| Permit to Work | PTW issuing, tracking, and clearance |
| Incident & Near Miss | Incident reports and investigations |
| Safety Audits | Audit scheduling, findings, and corrective actions |
| Emergency Response | Emergency planning and response coordination |
| Safety Procedures | Safety procedures, MSDS, risk assessments |

#### Finance Team
| Channel | Purpose |
|---|---|
| General | Finance announcements |
| Budgets & Forecasting | Budget documents and financial planning |
| Accounts Payable | Vendor invoicing and approval workflows |
| Regulatory Reporting | Tariff and regulatory financial submissions |

#### HR Team
| Channel | Purpose |
|---|---|
| General | HR announcements |
| Recruitment | Job posting, interview, and onboarding coordination |
| Learning & Development | Training programmes and certifications |
| Policy & Procedures | HR policies and employee handbook |

#### Compliance Team
| Channel | Purpose |
|---|---|
| General | Compliance announcements |
| NERC CIP | NERC CIP evidence management and audits |
| ISO 27001 | ISO 27001 controls, audits, and evidence |
| Regulatory Submissions | Regulatory body reporting and correspondence |
| Internal Audit | Internal audit findings and corrective actions |

### 2.3 Teams Policies

| Policy | Setting | Rationale |
|---|---|---|
| Team creation | Restricted to IT-approved request process | Prevent sprawl |
| Team naming | Must follow naming convention: `[BU]-[Function]-[Qualifier]` | Governance and discoverability |
| Guest access | Enabled with domain restrictions | Controlled external collaboration |
| Team expiry | 1 year for project teams; no expiry for departmental teams | Lifecycle management |
| Private channels | Allowed with manager approval | Sensitive discussions only |
| External meeting join | Enabled with lobby requirements | Security |
| Meeting recording | Auto-recording for compliance-relevant meetings | Audit trail |
| Message retention | 7 years for operational channels; 3 years for general chat | Regulatory compliance |

### 2.4 Guest Access & External Collaboration Policies

> ⚠️ **Note:** Guest access to NERC CIP classified channels is strictly prohibited. All guest invitations must be approved by the relevant department manager and IT Security.

| Rule | Policy |
|---|---|
| Allowed guest domains | Pre-approved list (key contractors, consultants, regulatory bodies) |
| Guest MFA | Mandatory for all guests |
| Guest access scope | Limited to specific team and channels only |
| Guest data access | Cannot access SharePoint sensitive libraries or NERC CIP content |
| Guest invitation | Line manager + IT Security approval required |
| Guest expiry | 90 days maximum; renewable with re-approval |
| Guest review | Quarterly access review by IT Security |

---

## 3. SharePoint Online Collaboration

### 3.1 Hub Sites, Communication Sites & Team Sites Hierarchy

```mermaid
graph TB
    Root[ECM Home Site<br/>SharePoint Start Page]

    Root --> Corp[Corporate Hub Site]
    Root --> Ops[Operations Hub Site]
    Root --> Eng[Engineering Hub Site]
    Root --> Safety[Safety & EHS Hub Site]
    Root --> Projects[Projects Hub Site]

    Corp --> CorpComms[Corporate Communications<br/>Comm Site]
    Corp --> HR[HR Site<br/>Team Site]
    Corp --> Finance[Finance Site<br/>Team Site]
    Corp --> IT[IT & Technology Site<br/>Team Site]
    Corp --> Legal[Legal & Compliance Site<br/>Team Site]

    Ops --> OpsPortal[Operations Portal<br/>Comm Site]
    Ops --> SCADA[SCADA Operations<br/>Team Site]
    Ops --> GridOps[Grid Operations<br/>Team Site]
    Ops --> AssetMgmt[Asset Management<br/>Team Site]
    Ops --> FieldOps[Field Operations<br/>Team Site]

    Eng --> EngPortal[Engineering Portal<br/>Comm Site]
    Eng --> ProtControl[Protection & Control<br/>Team Site]
    Eng --> CivilStruct[Civil & Structural<br/>Team Site]
    Eng --> Standards[Technical Standards<br/>Team Site]

    Safety --> SafetyPortal[Safety Portal<br/>Comm Site]
    Safety --> PTW[Permit to Work<br/>Team Site]
    Safety --> Incidents[Incidents & Near Miss<br/>Team Site]

    Projects --> ProjPortal[Projects Portal<br/>Comm Site]
    Projects --> ActiveProj[Active Projects<br/>Team Sites]
    Projects --> Archive[Archive<br/>Team Site]
```

### 3.2 Co-Authoring & Version Control

| Feature | Configuration |
|---|---|
| **Real-time co-authoring** | Enabled for Office documents (Word, Excel, PowerPoint) |
| **Version history** | Major and minor versions enabled; minimum 500 major versions retained |
| **Check-out required** | Enabled for regulated document libraries (e.g., Technical Standards, Procedures) |
| **Draft visibility** | Drafts visible to authors and approvers only |
| **Published versions** | Major versions only visible to readers |
| **Overwrite protection** | Check-in/check-out enforced for engineering drawings |

### 3.3 Document Lifecycle Management

```mermaid
stateDiagram-v2
    [*] --> Draft: Author creates document
    Draft --> InReview: Submit for review
    InReview --> Draft: Reviewer requests changes
    InReview --> PendingApproval: Reviewer approves
    PendingApproval --> Draft: Approver rejects
    PendingApproval --> Published: Approver approves
    Published --> UnderReview: Scheduled review due
    UnderReview --> Published: Re-approved (new version)
    UnderReview --> Superseded: Replaced by new document
    Published --> Superseded: Manually superseded
    Superseded --> Archived: Retention period active
    Archived --> Disposed: Retention period expired + disposition approved
    Disposed --> [*]
```

---

## 4. Microsoft Viva Suite

### 4.1 Viva Connections
- **Purpose:** Personalised intranet dashboard in Microsoft Teams; home for ECM portal
- **Utility-specific cards:** Daily operational summary, Active outages, Safety alerts, My documents, Pending approvals, Emergency contacts
- **Dashboard target audience:** Operations staff see SCADA-relevant cards; HR staff see HR portal cards

### 4.2 Viva Engage
- **Purpose:** Enterprise social network for knowledge sharing, communities of practice, and leadership communications
- **Key communities:** Grid Modernisation, Safety Champions, Innovation & Technology, Women in Energy, Learning & Development
- **Use case:** Cross-utility knowledge sharing, lessons learned, Q&A forums

### 4.3 Viva Topics
- **Purpose:** AI-powered knowledge curation that automatically identifies topics, creates topic cards, and highlights them in SharePoint, Teams, and documents
- **Electricity utility topic corpus:**
  - **Operations:** SCADA, Load Flow, Grid Switching, Fault Current, Blackstart, Islanding
  - **Assets:** Protection Relay, Transformer, Circuit Breaker, Switchgear, Substation, OHL, Cable
  - **Regulatory:** NERC CIP, ISO 27001, GDPR, Grid Code, Distribution Code, Safety Regulations
  - **Projects:** Capital Works, Smart Metering, Renewable Integration, Grid Upgrade

### 4.4 Viva Insights
- **Purpose:** Productivity and wellbeing insights for employees and managers
- **ECM use case:** Identify knowledge sharing patterns, meeting-heavy teams who may benefit from async knowledge tools, collaboration network analysis

---

## 5. Power Platform Collaboration

### 5.1 Power Apps for ECM Self-Service Portals
| App | Purpose | Users |
|---|---|---|
| **ECM Document Request Portal** | Request creation of new document, procedure or policy | All staff |
| **Knowledge Review Portal** | Subject matter expert review and enrichment of knowledge content | Knowledge managers, SMEs |
| **Permit to Work (PTW) App** | Digital PTW issuance and tracking | Operations, Field Teams |
| **Incident Report App** | Safety incident and near-miss reporting with photo capture | All operational staff |
| **Contractor Onboarding Portal** | External contractor knowledge and compliance induction | Contractors, Vendors |

### 5.2 Power Automate for Collaborative Workflows
| Flow | Trigger | Participants |
|---|---|---|
| Document Approval | New document in draft library | Author → Reviewer → Approver |
| Knowledge Article Review | Document review date reached | Content owner → Knowledge Manager |
| Incident Notification | Incident submitted | Safety Officer → Manager → HSEQ Director |
| PTW Approval | PTW request submitted | Field Supervisor → Control Room → Safety |
| Regulatory Submission Reminder | Due date -30 days | Compliance Officer → Regulatory Manager |

### 5.3 Power BI for Shared Knowledge Dashboards
| Dashboard | Audience | Key Metrics |
|---|---|---|
| ECM Adoption Dashboard | IT, Management | Active users, documents created, search volume |
| Content Health Dashboard | Knowledge Managers | Overdue reviews, missing metadata, stale content |
| Compliance Status Dashboard | Compliance Officers, CISO | Label coverage, DLP violations, retention coverage |
| Operational Knowledge Dashboard | Operations Managers | Procedure access rates, out-of-date procedures, gap analysis |

---

## 6. External Collaboration

### B2B Collaboration (Azure AD B2B)
- **Supported scenarios:** Project collaboration with contractors (e.g., ABB, Siemens, Jacobs), regulatory body access, consultant project teams
- **Controls:** Domain allow-list, MFA enforcement, Conditional Access for B2B users, guest access expiry
- **Prohibited scenarios:** NERC CIP or Highly Confidential content shared externally

### Vendor / Contractor Portal
- **Technology:** Power Pages (public-facing portal) or SharePoint with extranet site
- **Content available:** Contractor safety induction materials, relevant work procedures, project-specific documents
- **Authentication:** Azure AD B2B or Microsoft Entra External ID

---

## 7. Collaboration Governance Rules

| Rule | Policy |
|---|---|
| Microsoft 365 Group creation | Restricted; IT-managed request via ServiceNow |
| Team naming convention | `[Dept]-[Function]` (e.g., `OPS-GridSwitching`, `ENG-Protection`) |
| Team ownership | Minimum 2 owners per team |
| Team review | Quarterly for project teams; annual for departmental teams |
| Inactive teams | Archived after 90 days of inactivity; deleted after 1 year |
| Channel creation | Open to team members; private channels require owner approval |
| SharePoint site ownership | Minimum 2 site owners per site |
| External sharing | Disabled by default; enabled only with IT Security approval |
| DM for operational decisions | Operational decisions must be documented in SharePoint, not left in chat |

---

## 8. Collaboration Architecture Diagram

```mermaid
graph LR
    subgraph Users["Users"]
        OpStaff[Operations Staff]
        EngTeam[Engineering Team]
        SalesTeam[Finance & Corporate]
        ExtUsers[External / Contractors]
    end

    subgraph EntryPoints["Entry Points"]
        TeamsApp[Microsoft Teams]
        SPPortal[SharePoint Intranet]
        VivaConn[Viva Connections]
        PowerAppPortal[Power Apps Portal]
    end

    subgraph CollabPlatform["Collaboration Platform"]
        TeamsChannels[Teams Channels & Chats]
        SPDocLibs[SharePoint Document Libraries]
        SPSites[SharePoint Sites]
        VivaEngage[Viva Engage Communities]
        VivaTopics[Viva Topics]
        OneNote[OneNote Notebooks]
        Planner[Microsoft Planner]
    end

    subgraph Workflows["Automation & Workflows"]
        PAuto[Power Automate Flows]
        Approvals[Approval Workflows]
        Notifications[Notification Flows]
    end

    subgraph External["External Collaboration"]
        B2B[Azure AD B2B]
        GuestTeams[Guest Teams Access]
        PowerPages[Power Pages Portal]
    end

    OpStaff --> TeamsApp
    EngTeam --> TeamsApp
    SalesTeam --> SPPortal
    OpStaff --> VivaConn
    ExtUsers --> PowerPages

    TeamsApp --> TeamsChannels
    TeamsApp --> SPDocLibs
    SPPortal --> SPSites
    VivaConn --> SPSites
    PowerAppPortal --> Workflows

    SPSites --> VivaTopics
    TeamsChannels --> PAuto
    SPDocLibs --> PAuto
    PAuto --> Approvals
    PAuto --> Notifications

    ExtUsers --> B2B
    B2B --> GuestTeams
    B2B --> PowerPages
```

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Collaboration Architecture Review Board |
