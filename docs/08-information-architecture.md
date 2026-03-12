# Information Architecture (IA)

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🤝 Collaboration](03-collaboration.md) | [🔒 Security](04-security.md) | [📐 Governance](05-governance.md)

---

## 1. IA Principles for Electricity Utility ECM

| Principle | Description |
|---|---|
| **Operational First** | IA is designed around how operational staff (SCADA, field technicians, engineers) find and use information daily |
| **Regulatory Alignment** | Document classification and taxonomy mirrors NERC CIP, ISO 27001, and internal regulatory structures |
| **Findability** | Any document must be discoverable through search, navigation, or AI (Copilot/Viva Topics) within 3 clicks or 30 seconds |
| **Single Source of Truth** | Each knowledge asset exists in exactly one authoritative location; no duplicates |
| **Scalable Structure** | IA can accommodate growth in content volume, new business units, and new asset types without restructuring |
| **Metadata-Driven** | Navigation and search rely on metadata, not folder structures; folder depth limited to 2 levels maximum |

---

## 2. SharePoint Taxonomy & Hub Site Hierarchy

### 2.1 Hub Site Hierarchy

```mermaid
graph TB
    Home[🏠 ECM Home Site<br/>sharepoint.com/sites/ecm-home]

    Home --> Corp[🏢 Corporate Hub<br/>/sites/corp-hub]
    Home --> Ops[⚡ Operations Hub<br/>/sites/ops-hub]
    Home --> Eng[🔧 Engineering Hub<br/>/sites/eng-hub]
    Home --> Safety[🦺 Safety & EHS Hub<br/>/sites/safety-hub]
    Home --> Projects[📁 Projects Hub<br/>/sites/projects-hub]
    Home --> Archive[🗄️ Archive Hub<br/>/sites/archive-hub]

    Corp --> CorpComms[Corporate Communications<br/>/sites/corp-comms]
    Corp --> HR[Human Resources<br/>/sites/hr]
    Corp --> Finance[Finance<br/>/sites/finance]
    Corp --> IT[IT & Technology<br/>/sites/it]
    Corp --> Legal[Legal & Compliance<br/>/sites/legal]
    Corp --> Exec[Executive<br/>/sites/executive]

    Ops --> OpsPortal[Operations Portal<br/>/sites/ops-portal]
    Ops --> SCADA[SCADA Operations<br/>/sites/scada-ops]
    Ops --> GridOps[Grid Operations<br/>/sites/grid-ops]
    Ops --> AssetMgmt[Asset Management<br/>/sites/asset-mgmt]
    Ops --> FieldOps[Field Operations<br/>/sites/field-ops]
    Ops --> Dispatch[Control Room & Dispatch<br/>/sites/control-room]

    Eng --> EngPortal[Engineering Portal<br/>/sites/eng-portal]
    Eng --> ProtControl[Protection & Control<br/>/sites/protection]
    Eng --> CivilStructural[Civil & Structural<br/>/sites/civil]
    Eng --> TechStandards[Technical Standards<br/>/sites/tech-standards]
    Eng --> Substation[Substation Engineering<br/>/sites/substation]

    Safety --> SafetyPortal[Safety Portal<br/>/sites/safety-portal]
    Safety --> PTW[Permit to Work<br/>/sites/ptw]
    Safety --> Incidents[Incidents & Near Miss<br/>/sites/incidents]
    Safety --> EmergResp[Emergency Response<br/>/sites/emergency]

    Projects --> ActiveProj[Active Projects<br/>/sites/projects-*]
    Projects --> ProjArchive[Completed Projects<br/>/sites/projects-archive]
```

### 2.2 Site Structure Reference

| Site Name | URL | Type | Hub Association | Purpose |
|---|---|---|---|---|
| ECM Home | `/sites/ecm-home` | Home Site | None | Global navigation, search, news |
| Corporate Hub | `/sites/corp-hub` | Hub Site | ECM Home | Corporate content aggregation |
| Operations Hub | `/sites/ops-hub` | Hub Site | ECM Home | Operational content aggregation |
| Engineering Hub | `/sites/eng-hub` | Hub Site | ECM Home | Engineering content aggregation |
| Safety & EHS Hub | `/sites/safety-hub` | Hub Site | ECM Home | Safety content aggregation |
| Projects Hub | `/sites/projects-hub` | Hub Site | ECM Home | Project content aggregation |
| Archive Hub | `/sites/archive-hub` | Hub Site | ECM Home | Archived content (read-only) |
| SCADA Operations | `/sites/scada-ops` | Team Site | Operations Hub | SCADA procedures and configurations |
| Grid Operations | `/sites/grid-ops` | Team Site | Operations Hub | Grid switching, outage management |
| Asset Management | `/sites/asset-mgmt` | Team Site | Operations Hub | Asset records and maintenance docs |
| Protection & Control | `/sites/protection` | Team Site | Engineering Hub | Protection relay settings, control drawings |
| Technical Standards | `/sites/tech-standards` | Team Site | Engineering Hub | IEC/IEEE standards, internal specifications |
| Permit to Work | `/sites/ptw` | Team Site | Safety Hub | PTW procedures and records |
| Incidents | `/sites/incidents` | Team Site | Safety Hub | Incident reports, investigations, CAPA |

---

## 3. Content Types

All content types inherit from a base **ECM Base Document** content type which provides common columns.

### Content Type Definitions

| Content Type | Inherits From | Description | Key Metadata Columns |
|---|---|---|---|
| **ECM Base Document** | Document | Base type for all ECM documents | Department, Document Type, Status, Confidentiality Level, Owner, Review Date |
| **Policy** | ECM Base Document | Organisational or regulatory policy document | Policy Number, Policy Category, Applicable To, Effective Date, Supersedes |
| **Procedure** | ECM Base Document | Step-by-step process instructions | Procedure Number, Process Area, System/Asset Applicable To, Risk Level, Required Competencies |
| **Work Instruction** | Procedure | Specific task-level instructions | Task Code, Equipment Type, Asset ID, Duration, Isolations Required |
| **Technical Drawing** | ECM Base Document | Engineering and technical schematics | Drawing Number, Drawing Type, Revision, Asset ID, System, Scale |
| **Meeting Minutes** | ECM Base Document | Formal meeting records | Meeting Type, Attendees, Action Items, Meeting Date, Chairperson |
| **Project Document** | ECM Base Document | Project-specific deliverables | Project Code, Project Name, Deliverable Type, Phase, Milestone |
| **Report** | ECM Base Document | Formal reports and analysis | Report Type, Period, Regulatory Reference, Approval Level |
| **Form** | ECM Base Document | Blank forms and templates | Form Number, Form Category, Version, Applicable Process |
| **Training Material** | ECM Base Document | Training content and curricula | Module Code, Target Audience, Delivery Method, Duration, Assessment Included |
| **NERC CIP Evidence** | ECM Base Document | NERC CIP compliance evidence | CIP Standard, CIP Requirement, Evidence Type, Audit Year, BES Asset Reference |
| **Asset Record** | ECM Base Document | Equipment and asset documentation | Asset ID, Asset Class, Asset Type, Location, Commissioning Date, Manufacturer |

---

## 4. Managed Metadata (Term Store)

### Term Store Structure

| Term Set | Terms | Usage |
|---|---|---|
| **Department** | Generation, Transmission, Distribution, Operations, SCADA, Engineering, Safety & EHS, Finance, HR, IT, Legal & Compliance, Executive | Assign document to originating department |
| **Document Type** | Policy, Procedure, Work Instruction, Technical Drawing, Meeting Minutes, Project Document, Report, Form, Training Material, Evidence, Asset Record | Primary document classification |
| **Asset Class** | Transformer, Circuit Breaker, Protection Relay, Switchgear, OHL (Overhead Line), Cable, Substation Building, Generator, Wind Turbine, Solar Inverter, Metering, SCADA RTU, Capacitor Bank | Link document to asset type |
| **Regulatory Reference** | NERC CIP-002, NERC CIP-004, NERC CIP-005, NERC CIP-007, NERC CIP-010, NERC CIP-011, ISO 27001, GDPR, Grid Code, Distribution Code, BS 7671, IEC 61850, PSSR 2000, RIDDOR | Regulatory/standards applicability |
| **Status** | Draft, In Review, Pending Approval, Published, Superseded, Archived, Withdrawn | Document lifecycle state |
| **Confidentiality Level** | Public, Internal, Confidential, Highly Confidential, NERC CIP Restricted | Data classification |
| **Project** | [Dynamic — updated per project register] | Link document to specific project |
| **Voltage Level** | 400kV, 275kV, 132kV, 66kV, 33kV, 11kV, 6.6kV, 400V LV | Relevant voltage level |
| **Operational Area** | Generation Plant, Transmission Network, Primary Distribution, Secondary Distribution, Customer Service, Control Room | Geographic/operational scope |

---

## 5. Naming Conventions

### File Naming

| Document Type | Naming Pattern | Example |
|---|---|---|
| Policy | `POL-[DeptCode]-[SequenceNo]-[ShortTitle]-v[Major].[Minor]` | `POL-IT-001-InformationSecurity-v2.0` |
| Procedure | `PROC-[DeptCode]-[SequenceNo]-[ShortTitle]-v[Major].[Minor]` | `PROC-OPS-042-GridSwitching-v1.2` |
| Work Instruction | `WI-[DeptCode]-[SequenceNo]-[ShortTitle]-v[Major].[Minor]` | `WI-ENG-007-ProtRelayTest-v1.0` |
| Technical Drawing | `DRG-[AssetCode]-[DrawingType]-[SequenceNo]-Rev[RevLetter]` | `DRG-SUB7A-SLD-001-RevC` |
| Meeting Minutes | `MIN-[MeetingType]-[YYYY-MM-DD]-[ShortTitle]` | `MIN-BOARD-2026-03-12-BoardMeeting` |
| Report | `RPT-[DeptCode]-[YYYY-MM]-[ShortTitle]` | `RPT-COMP-2026-03-NERCCIP-Audit` |
| Form | `FORM-[DeptCode]-[SequenceNo]-[ShortTitle]-v[Major].[Minor]` | `FORM-SAFE-003-RiskAssessment-v1.0` |
| Training Material | `TRN-[ModuleCode]-[ShortTitle]-v[Major].[Minor]` | `TRN-M02-SharePointDocLibraries-v1.0` |

### Site & Library Naming

| Asset | Naming Pattern | Example |
|---|---|---|
| SharePoint Hub Site | `[BusinessUnit] Hub` | `Operations Hub` |
| SharePoint Team Site (URL) | `/sites/[bu]-[function]` | `/sites/eng-protection` |
| Document Library | `[ContentTypePrefix]s` | `Procedures`, `Policies`, `Drawings`, `Reports` |
| Microsoft 365 Group | `[BU]-[Function]-[Qualifier]` | `OPS-GridOps-Switching` |
| Azure AD Security Group | `ECM-[RoleName]-[Scope]` | `ECM-KnowledgeManager-Engineering` |

---

## 6. Search Schema

### Crawled Properties to Managed Properties Mapping

| SharePoint Column | Crawled Property | Managed Property | Queryable | Retrievable | Refinable | Sortable |
|---|---|---|---|---|---|---|
| Department | `ows_Department` | `RefinableString00` → `ECMDepartment` | ✅ | ✅ | ✅ | ✅ |
| Document Type | `ows_DocumentType` | `RefinableString01` → `ECMDocumentType` | ✅ | ✅ | ✅ | ✅ |
| Status | `ows_Status` | `RefinableString02` → `ECMStatus` | ✅ | ✅ | ✅ | ❌ |
| Confidentiality Level | `ows_ConfidentialityLevel` | `RefinableString03` → `ECMConfidentiality` | ✅ | ✅ | ✅ | ❌ |
| Asset Class | `ows_AssetClass` | `RefinableString04` → `ECMAssetClass` | ✅ | ✅ | ✅ | ❌ |
| Regulatory Reference | `ows_RegulatoryReference` | `RefinableString05` → `ECMRegReference` | ✅ | ✅ | ✅ | ❌ |
| Review Date | `ows_ReviewDate` | `RefinableDate00` → `ECMReviewDate` | ✅ | ✅ | ✅ | ✅ |
| Procedure Number | `ows_ProcedureNumber` | `RefinableString06` → `ECMProcNumber` | ✅ | ✅ | ❌ | ✅ |
| Asset ID | `ows_AssetID` | `RefinableString07` → `ECMAssetID` | ✅ | ✅ | ❌ | ❌ |
| Drawing Number | `ows_DrawingNumber` | `RefinableString08` → `ECMDrawingNumber` | ✅ | ✅ | ❌ | ✅ |
| Voltage Level | `ows_VoltageLevel` | `RefinableString09` → `ECMVoltageLevel` | ✅ | ✅ | ✅ | ❌ |

### Search Verticals

| Vertical Name | Scope | Filters |
|---|---|---|
| **All ECM Content** | All ECM SharePoint sites | None |
| **Procedures & Work Instructions** | All ECM sites | ECMDocumentType:Procedure OR ECMDocumentType:"Work Instruction" |
| **Policies** | All ECM sites | ECMDocumentType:Policy AND ECMStatus:Published |
| **Technical Drawings** | All ECM sites | ECMDocumentType:"Technical Drawing" |
| **Projects** | Projects Hub | All content under /sites/projects-* |
| **NERC CIP** | All ECM sites | ECMRegReference:NERC* |
| **People & Experts** | People scope | Job title and expertise search |

---

## 7. Viva Topics Knowledge Node Design

### Topic Categories

| Topic Category | Example Topics | Auto-discovery Source |
|---|---|---|
| **Technical Systems** | SCADA, EMS, DMS, OMS, AMI, DERMS | SharePoint documents, Teams conversations |
| **Asset Types** | Protection Relay, Circuit Breaker, Power Transformer, OHL Tower, Substation | Engineering site, asset management site |
| **Operational Processes** | Grid Switching, Black Start, System Restoration, Load Shedding, Fault Clearance | Operations site, procedures library |
| **Regulations & Standards** | NERC CIP, ISO 27001, IEC 61850, BS 7671, Grid Code | Compliance site, standards library |
| **Projects** | Smart Metering Project, Grid Modernisation, Renewable Integration | Projects hub |
| **Organisational** | Control Room, System Operator, Protection Engineer, Field Technician | HR site, people data |

### Topic Card Content (example: "Protection Relay")

- **Name:** Protection Relay
- **Description:** A protection relay is an electrical device that detects fault conditions in electrical equipment and de-energises that equipment by tripping a circuit breaker. Critical for protection of the electricity network from damage due to faults.
- **Related documents:** Protection & Control Procedures, IEC 61850 Standard, Protection Relay Testing Work Instructions
- **Related topics:** Circuit Breaker, Switchgear, SCADA, IEC 61850, Substation Engineering
- **Experts:** [Auto-identified from people who work most with protection relay documents]
- **Knowledge manager:** Head of Protection & Control Engineering

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Information Architecture Review Board |
