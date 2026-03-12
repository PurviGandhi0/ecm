# System Design & Architecture

**Navigation:** [🏠 README](../README.md) | [📋 Phases](02-phases.md) | [🤝 Collaboration](03-collaboration.md) | [🔒 Security](04-security.md) | [📐 Governance](05-governance.md) | [✅ Compliance](06-compliance.md)

---

## 1. Vision & Objectives

### Vision

To establish a single, intelligent, and governed knowledge ecosystem for the Integrated Electricity Utility — where every employee, from control room operators to executive leadership, can instantly discover, create, share, and act on accurate, up-to-date operational and institutional knowledge.

### Strategic Objectives

| # | Objective | Success Metric |
|---|---|---|
| 1 | Eliminate information silos across generation, transmission, distribution, and corporate functions | 100% of business units onboarded to ECM within 12 months |
| 2 | Reduce time-to-find critical operational knowledge | Average search-to-find time < 30 seconds |
| 3 | Ensure regulatory compliance (NERC CIP, ISO 27001, GDPR) | Zero compliance violations in annual audit |
| 4 | Enable AI-powered knowledge discovery via Microsoft Copilot | 80% user adoption of Copilot within 6 months of launch |
| 5 | Digitise and automate document lifecycle management | 95% of documents under managed retention policy |
| 6 | Support operational resilience with accessible, versioned runbooks | All critical operational procedures available offline and online |

---

## 2. High-Level Architecture

```mermaid
graph TB
    subgraph Clients["Client Tier"]
        Browser[Web Browser]
        MTeams[Microsoft Teams Client]
        Mobile[Mobile / Tablet - Intune Managed]
        PowerAppsClient[Power Apps Mobile]
    end

    subgraph M365["Microsoft 365 Platform Layer"]
        subgraph Collaboration["Collaboration & Presentation"]
            SPO[SharePoint Online<br/>Sites & Document Libraries]
            Teams[Microsoft Teams<br/>Channels & Chat]
            Viva[Viva Suite<br/>Topics, Connections, Insights, Engage]
            PA[Power Apps<br/>Custom Portals]
        end

        subgraph Platform["Platform & Automation"]
            SPFx[SharePoint Framework<br/>SPFx Web Parts & Extensions]
            PAuto[Power Automate<br/>Workflow Engine]
            PBI[Power BI<br/>Analytics & Dashboards]
            GraphAPI[Microsoft Graph API<br/>M365 Integration Hub]
        end

        subgraph AISearch["AI & Knowledge Discovery"]
            Copilot[Microsoft 365 Copilot<br/>AI Assistant]
            MSSearch[Microsoft Search<br/>Unified Search]
            VivaTopics[Viva Topics<br/>Knowledge Graph & Topic Cards]
        end

        subgraph DataPlatform["Data & Content Platform"]
            DocLibs[SharePoint Document Libraries<br/>Primary Document Store]
            Dataverse[Microsoft Dataverse<br/>App Data]
            PurviewCatalog[Microsoft Purview<br/>Data Catalog & Governance]
        end
    end

    subgraph Azure["Azure Services Layer"]
        AzFunctions[Azure Functions<br/>Serverless Compute]
        AzAISearch[Azure AI Search<br/>Cognitive Search]
        AzSQL[Azure SQL Database<br/>Relational Data]
        AzBlob[Azure Blob Storage<br/>File & Media Storage]
        AzKeyVault[Azure Key Vault<br/>Secrets & CMK]
        AzMonitor[Azure Monitor<br/>Diagnostics & Logs]
    end

    subgraph Security["Security & Identity Layer"]
        EntraID[Azure AD / Entra ID<br/>Identity & Access Management]
        ConditionalAccess[Conditional Access<br/>Zero Trust Policies]
        Intune[Microsoft Intune<br/>MDM / MAM]
        Purview[Microsoft Purview<br/>Information Protection & DLP]
        Sentinel[Microsoft Sentinel<br/>SIEM / SOAR]
        DefenderXDR[Microsoft Defender XDR<br/>Threat Detection]
    end

    subgraph External["External Systems"]
        SCADA[SCADA / OT Systems]
        ERP[ERP / SAP]
        AssetMgmt[Asset Management System<br/>GIS / CMMS]
        Vendors[External Vendors & Partners<br/>B2B Azure AD]
    end

    Clients --> M365
    M365 --> Azure
    Security --> M365
    Security --> Azure
    External --> GraphAPI
    External --> AzFunctions
```

---

## 3. Component Breakdown

### 3.1 Frontend Layer

#### SharePoint Online
- **Purpose:** Primary knowledge portal, document libraries, intranet, departmental sites
- **Components:** Hub sites, Communication sites, Team sites, Modern pages, SPFx web parts
- **Utility-specific sites:** Corporate, Operations, Engineering, Safety, Finance, HR, Projects, Regulatory, Archive

#### Microsoft Teams
- **Purpose:** Real-time collaboration, operational communication, meeting management
- **Components:** Departmental teams, project channels, external guest access, Teams tabs with SPFx apps
- **Utility channels:** Grid Operations, SCADA Monitoring, Asset Management, Safety & Compliance, Engineering, Finance

#### Power Apps
- **Purpose:** Custom self-service portals for ECM functions (document submission, knowledge requests, incident reports)
- **Components:** Canvas apps, Model-driven apps, Power Pages (external portal)

---

### 3.2 Backend Layer

#### SharePoint Framework (SPFx)
- **Purpose:** Custom web parts, application customisers, field customisers
- **Key components:** Document viewer web part, Knowledge card web part, Search results web part, Quick links web part

#### Azure Functions
- **Purpose:** Serverless backend processing for integrations, data transformation, scheduled jobs
- **Triggers:** HTTP, Timer, Service Bus, Event Grid, Blob Storage
- **Key functions:** Document ingestion pipeline, SCADA data connector, ERP integration adapter, Retention processing engine

#### Power Automate
- **Purpose:** Business process automation, document approval workflows, notifications, lifecycle management
- **Key flows:** Document approval routing, Records declaration trigger, Sensitivity label enforcement, New employee onboarding, Incident notification chain

---

### 3.3 Data Layer

| Component | Technology | Data Type | Retention |
|---|---|---|---|
| Primary documents | SharePoint Document Libraries | Office documents, PDFs, CAD drawings | Per retention policy |
| Application data | Microsoft Dataverse | Structured business records | As per data classification |
| Reporting data | Azure SQL Database | Aggregated analytics, audit trails | 7 years |
| Large files / media | Azure Blob Storage | Video training, large engineering drawings | Per content type |
| Secrets & keys | Azure Key Vault | API keys, certificates, CMK | Indefinite |

---

### 3.4 AI & Search Layer

#### Microsoft Copilot
- **Use cases:** Document summarisation, meeting notes, procedure lookup, regulatory query assistant, draft generation for operational reports
- **Data boundary:** Microsoft 365 data only; no external data leakage

#### Azure AI Search (Cognitive Search)
- **Purpose:** Enhanced search across SharePoint, Blob Storage, and external content sources
- **Features:** Semantic search, AI enrichment (OCR, entity extraction, key phrase extraction), synonyms, faceted navigation

#### Viva Topics
- **Purpose:** Automated knowledge curation, topic cards, expert discovery
- **Topic examples:** "SCADA", "NERC CIP", "Asset Lifecycle", "Protection Relay", "Distribution Substation"

---

### 3.5 Integration Layer

#### Microsoft Graph API
- **Purpose:** Unified API for M365 services access, automation, and external system integration
- **Key endpoints:** `/sites`, `/drives`, `/users`, `/groups`, `/teams`, `/security/alerts`

#### Power Platform Connectors
- **Custom connectors:** SCADA data connector, SAP/ERP connector, GIS system connector, CMMS connector
- **Standard connectors:** SharePoint, Teams, Outlook, Azure services, Dataverse

---

### 3.6 Identity & Access

#### Azure Active Directory (Entra ID)
- **Directory:** Single tenant with B2B federation for vendors and contractors
- **Groups:** Dynamic security groups aligned to business units and roles
- **Authentication:** MFA enforced for all users; passwordless for privileged accounts

#### Conditional Access
- **Policies:** Device compliance required, location-based restrictions, MFA step-up for sensitive content, block legacy authentication

---

## 4. Data Flow Diagrams

### 4.1 Document Submission & Approval Flow

```mermaid
sequenceDiagram
    actor Author as Content Author
    participant SPO as SharePoint Online
    participant PAuto as Power Automate
    participant Approver as Document Approver
    participant Purview as Microsoft Purview
    participant Search as Azure AI Search

    Author->>SPO: Upload document to draft library
    SPO->>PAuto: Trigger: New document uploaded
    PAuto->>Purview: Apply sensitivity label (auto-classification)
    PAuto->>Approver: Send approval request (Teams adaptive card)
    Approver->>PAuto: Approve / Reject
    alt Approved
        PAuto->>SPO: Move to published library, set metadata
        PAuto->>Purview: Declare as official record (if applicable)
        SPO->>Search: Index document for enterprise search
        PAuto->>Author: Notify: Document published
    else Rejected
        PAuto->>Author: Notify: Rejected with comments
        Author->>SPO: Revise and resubmit
    end
```

### 4.2 Knowledge Discovery Flow

```mermaid
sequenceDiagram
    actor User as Utility Employee
    participant Teams as Microsoft Teams
    participant Copilot as Microsoft Copilot
    participant Search as Azure AI Search
    participant SPO as SharePoint Online
    participant VivaT as Viva Topics

    User->>Teams: Ask question (natural language)
    Teams->>Copilot: Forward query
    Copilot->>Search: Semantic search across ECM content
    Search->>SPO: Retrieve relevant documents
    Search->>VivaT: Retrieve related topics and experts
    Copilot->>Teams: Return summarised answer with citations
    Teams->>User: Display answer + links to source documents
    User->>SPO: View full document (if needed)
```

### 4.3 SCADA Data Integration Flow

```mermaid
sequenceDiagram
    participant SCADA as SCADA / OT System
    participant AzFunc as Azure Functions
    participant AzSQL as Azure SQL
    participant SPO as SharePoint Online
    participant PBI as Power BI

    SCADA->>AzFunc: Push operational event data (HTTPS)
    AzFunc->>AzSQL: Store structured event records
    AzFunc->>SPO: Create/update linked knowledge article
    AzSQL->>PBI: Feed operational dashboards
    PBI->>SPO: Embed dashboard in Operations portal
```

---

## 5. Technology Stack Table

| ECM Function | M365 / Azure Service | Edition Required |
|---|---|---|
| Document management | SharePoint Online | M365 E3/E5 |
| Collaboration | Microsoft Teams | M365 E3/E5 |
| Workflow automation | Power Automate | M365 E3 + Power Automate Premium |
| AI knowledge assistant | Microsoft 365 Copilot | Copilot for M365 add-on |
| Enterprise search | Azure AI Search | Azure Standard tier |
| Knowledge curation | Viva Topics | Viva Suite |
| Custom portals | Power Apps | Power Apps Premium |
| Analytics & BI | Power BI | Power BI Pro / Premium |
| Information protection | Microsoft Purview | M365 E5 / Purview add-on |
| Identity management | Azure AD (Entra ID) | Azure AD P2 |
| Device management | Microsoft Intune | M365 E3/E5 |
| Threat detection | Microsoft Sentinel | Azure Sentinel workspace |
| Extended detection | Defender XDR | M365 E5 Security |
| Serverless compute | Azure Functions | Consumption or Premium plan |
| Relational database | Azure SQL Database | Standard tier |
| Blob storage | Azure Blob Storage | LRS or GRS |
| Key management | Azure Key Vault | Standard tier |

---

## 6. Scalability & Availability Design

### SharePoint Online
- **Storage:** SharePoint Online provides 1 TB base storage + 10 GB per licensed user; expandable
- **Throughput:** Microsoft-managed; 99.9% uptime SLA
- **Document libraries:** Max 30 million items per library; planned taxonomy keeps libraries within 5 million items

### Azure Services
- **Azure Functions:** Auto-scaling consumption plan; Premium plan for VNet integration and pre-warmed instances
- **Azure AI Search:** Scaling via replicas (read) and partitions (storage); minimum 3 replicas for production HA
- **Azure SQL:** Geo-redundant backup enabled; zone-redundant configuration for production databases

### Content Delivery
- Microsoft 365 CDN enabled for SharePoint assets
- Regional routing via Microsoft's global network (no additional CDN configuration required for M365)

---

## 7. Disaster Recovery & Business Continuity

### RPO / RTO Targets

| Service | RPO | RTO | Strategy |
|---|---|---|---|
| SharePoint Online | 1 hour | 4 hours | Microsoft geo-redundant replication |
| Microsoft Teams | 1 hour | 4 hours | Microsoft global datacenter failover |
| Azure SQL Database | 5 minutes | 1 hour | Active geo-replication to secondary region |
| Azure Blob Storage | 15 minutes | 2 hours | GRS with read access (RA-GRS) |
| Azure Functions | Near real-time | 30 minutes | Multi-region deployment with Traffic Manager |
| Azure AI Search | 1 hour | 2 hours | Replicated index in secondary region |

### BCP Considerations

- **Critical operational knowledge** (grid switching procedures, emergency response plans, SCADA runbooks) is also maintained in offline/printed format
- **Teams phone system** enables communications continuity if email is unavailable
- **Power Apps offline mode** enables field operations teams to access procedures without connectivity
- **Runbooks** stored in Azure Blob Storage with offline download capability for field teams

> ⚠️ **Note:** For NERC CIP-compliant systems, all DR procedures must be documented, tested annually, and approved by the CISO and Operations Director.

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Architecture Review Board |
