# M365 Integration Architecture

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🔒 Security](04-security.md) | [📐 Governance](05-governance.md) | [✅ Compliance](06-compliance.md)

---

## 1. M365 Services Inventory

| Service | Category | Purpose in ECM | License Required |
|---|---|---|---|
| SharePoint Online | Content & Collaboration | Document libraries, intranet, knowledge portal | M365 E3/E5 |
| Microsoft Teams | Communication & Collaboration | Channels, meetings, file collaboration, tabs | M365 E3/E5 |
| Microsoft 365 Copilot | AI | Knowledge assistance, summarisation, drafting | Copilot for M365 add-on |
| Viva Topics | Knowledge Management | Automated topic cards, knowledge graph | Viva Suite |
| Viva Connections | Intranet | Personalised Teams dashboard/intranet | Viva Suite or M365 E3/E5 |
| Viva Engage | Social & Communities | Communities of practice, Q&A | Viva Suite |
| Power Apps | Low-Code Apps | Self-service ECM portals, mobile forms | Power Apps Premium |
| Power Automate | Workflow Automation | Approval workflows, lifecycle automation | Power Automate Premium |
| Power BI | Analytics | Knowledge dashboards, compliance reporting | Power BI Pro/Premium |
| Power Pages | External Portal | Contractor / vendor knowledge portal | Power Pages |
| Microsoft Dataverse | Data Platform | App data, structured records for Power Platform | Dataverse (included with Power Apps) |
| Microsoft Purview | Compliance & Governance | Sensitivity labels, DLP, retention, eDiscovery | M365 E5 / Purview add-on |
| Microsoft Sentinel | Security (SIEM) | Threat detection, audit, SOAR | Azure Sentinel |
| Azure Active Directory (Entra ID) | Identity | Authentication, authorisation, RBAC | Azure AD P2 |
| Microsoft Intune | Device Management | MDM/MAM for device compliance | M365 E3/E5 |
| Defender XDR | Security | Extended detection and response | M365 E5 Security |
| Defender for Cloud Apps | Security (CASB) | Cloud app governance, anomaly detection | M365 E5 Security |
| Microsoft Graph API | Integration | Unified M365 API access | Included with M365 |
| Exchange Online | Email | Email notifications, eDiscovery | M365 E3/E5 |
| SharePoint Framework (SPFx) | Development | Custom web parts and extensions | Included with SharePoint |
| Azure Functions | Compute | Serverless integration and processing | Azure (consumption) |
| Azure AI Search | Search | Enhanced search, AI enrichment | Azure (Standard tier) |
| Azure SQL Database | Data | Relational data storage for integrations | Azure |
| Azure Blob Storage | Storage | Large files, media, archive content | Azure |
| Azure Key Vault | Security | Secrets, certificates, CMK management | Azure |
| Azure Monitor | Observability | Diagnostics, logging, alerting | Azure |
| Azure Service Bus | Messaging | Async message queue for integrations | Azure |

---

## 2. Microsoft Graph API Integration

### 2.1 Authentication Flows

| Flow | Use Case | Token Type |
|---|---|---|
| **Authorization Code + PKCE** | User-delegated SPFx web parts and browser apps | Delegated (user context) |
| **Client Credentials** | Background Azure Functions, daemon processes | Application (app-only, no user) |
| **On-Behalf-Of (OBO)** | Middle-tier services acting on user's behalf | Delegated via OBO |
| **Device Code** | CLI tools and automation scripts | Delegated |

**App Registration configuration:**
```json
{
  "name": "ECM-GraphIntegration",
  "signInAudience": "AzureADMyOrg",
  "requiredResourceAccess": [
    {
      "resourceAppId": "00000003-0000-0000-c000-000000000000",
      "resourceAccess": [
        { "id": "Sites.Read.All", "type": "Role" },
        { "id": "Files.ReadWrite.All", "type": "Role" },
        { "id": "User.Read.All", "type": "Role" },
        { "id": "Group.ReadWrite.All", "type": "Role" }
      ]
    }
  ]
}
```

### 2.2 Key Graph Endpoints for ECM

| Endpoint | Purpose | Permission Required |
|---|---|---|
| `GET /sites/{site-id}/drives` | List document libraries | Sites.Read.All |
| `GET /drives/{drive-id}/items/{item-id}` | Get document metadata | Files.Read.All |
| `POST /drives/{drive-id}/items` | Upload document | Files.ReadWrite.All |
| `PATCH /drives/{drive-id}/items/{item-id}` | Update document metadata | Files.ReadWrite.All |
| `GET /users/{user-id}/drive/root/search` | Search user's content | Files.Read.All |
| `GET /search/query` | Unified Microsoft Search | Files.Read.All |
| `GET /teams/{team-id}/channels` | List Teams channels | Team.ReadBasic.All |
| `POST /teams/{team-id}/channels/{channel-id}/messages` | Post Teams message | ChannelMessage.Send |
| `GET /security/alerts_v2` | Get security alerts | SecurityAlert.Read.All |
| `GET /informationProtection/sensitivityLabels` | List sensitivity labels | InformationProtectionPolicy.Read.All |
| `POST /users/{user-id}/sendMail` | Send email notification | Mail.Send |
| `GET /groups/{group-id}/members` | Get group members | GroupMember.Read.All |

### 2.3 Throttling Patterns

```javascript
// Exponential backoff retry pattern for Graph API throttling
async function callGraphWithRetry(graphClient, request, maxRetries = 3) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await graphClient.api(request).get();
    } catch (error) {
      if (error.statusCode === 429 && attempt < maxRetries) {
        const retryAfter = error.headers['retry-after'] || Math.pow(2, attempt);
        await new Promise(resolve => setTimeout(resolve, retryAfter * 1000));
      } else {
        throw error;
      }
    }
  }
}
```

**Throttling limits to observe:**
- SharePoint REST API: 600 requests per 60 seconds per app per tenant
- Graph unified search: 25 queries per second per app
- Graph large file upload: Use resumable upload sessions for files > 4 MB

---

## 3. Power Platform Integrations

### 3.1 Custom Connectors

| Connector | Description | Authentication | Key Actions |
|---|---|---|---|
| **SCADA Data Connector** | Read operational data from SCADA historian | OAuth 2.0 (custom) | GetAlarms, GetEvents, GetAssetStatus |
| **SAP/ERP Connector** | Bidirectional ERP integration | SAP OAuth / Basic (via gateway) | GetWorkOrder, CreateDocument, UpdateAsset |
| **GIS / Asset Management Connector** | Spatial and asset data | API Key + OAuth | GetAsset, GetLocation, UpdateDocumentLink |
| **CMMS Connector** | Maintenance management integration | OAuth 2.0 | GetMaintenanceOrder, AttachDocument |
| **Regulatory Portal Connector** | Submit reports to regulatory portals | Certificate auth | SubmitReport, GetSubmissionStatus |

### 3.2 Dataverse Schema (Key Tables)

| Table | Purpose | Key Columns |
|---|---|---|
| `ecm_documentrequest` | Track document creation requests | Title, RequestType, Priority, Status, AssignedTo, DueDate |
| `ecm_knowledgetopic` | Custom knowledge topics (supplement Viva Topics) | TopicName, Domain, SME, Status, LastReviewDate |
| `ecm_reviewschedule` | Document review scheduling | DocumentUrl, ReviewDate, ReviewerEmail, Status |
| `ecm_complianceaction` | Compliance action tracking | ActionRef, Regulation, Description, Owner, DueDate, Status |
| `ecm_assetdocumentlink` | Link asset records to documents | AssetId, AssetName, DocumentUrl, DocumentType, ValidFrom |
| `ecm_trainingcompletion` | Training completion records | EmployeeId, ModuleId, CompletionDate, Score, CertificateUrl |

### 3.3 Power Automate Flow Patterns

#### Document Approval Flow (Standard Pattern)
```
Trigger: SharePoint - When a file is created/modified in draft library
↓
Action: Apply sensitivity label (Purview)
↓
Condition: Does document have all required metadata?
  - No → Send email to author requesting metadata → Terminate
  - Yes → Continue
↓
Action: Create approval (Teams Adaptive Card) → Send to approver
↓
Condition: Approval outcome?
  - Rejected → Notify author with comments → Terminate
  - Approved → Continue
↓
Action: Move file to published library
↓
Action: Set metadata (ApprovedBy, ApprovalDate, Status = Published)
↓
Action (conditional): If document type = Policy/Procedure → Declare as record (Purview)
↓
Action: Index document (trigger Azure AI Search indexer)
↓
Action: Notify author + relevant Teams channel
```

---

## 4. SharePoint Framework (SPFx)

### 4.1 Custom Web Parts

| Web Part | Purpose | Key Features |
|---|---|---|
| **ECM Document Viewer** | In-context document preview with metadata panel | Preview, metadata display, version history, sensitivity label indicator |
| **Knowledge Search** | Azure AI Search powered search widget | Faceted search, semantic ranking, auto-suggest |
| **Topic Card** | Display Viva Topics card with expert contact | Topic name, description, related documents, expert avatars |
| **Operations Dashboard** | Operational KPI cards for control room staff | Live data from SCADA via Azure Functions |
| **Quick Links ECM** | Configurable quick links to key ECM resources | Property pane configuration, icon support, audience targeting |
| **Document Submission Form** | Guided document upload with metadata completion | Metadata validation, content type selection, workflow trigger |

### 4.2 SPFx Extensions

| Extension Type | Extension | Purpose |
|---|---|---|
| Application Customiser | **ECM Header Banner** | Display document status (Draft/Under Review/Published) in page header |
| Field Customiser | **Sensitivity Label Renderer** | Render colour-coded sensitivity label badges in list views |
| Command Set | **ECM Document Actions** | Add "Submit for Review", "Declare as Record", "Request Revision" to document context menu |

### 4.3 Deployment

```bash
# Build SPFx solution
gulp bundle --ship
gulp package-solution --ship

# Deploy to SharePoint App Catalog
# Upload .sppkg to tenant app catalog
# Approve API permissions in SharePoint Admin

# Deploy as tenant-scoped solution (no need to add to each site)
# Set "skipFeatureDeployment": true in package-solution.json
```

---

## 5. Azure Integrations

### 5.1 Azure Functions

| Function | Trigger | Purpose | Runtime |
|---|---|---|---|
| `DocumentIngestionFn` | HTTP POST | Ingest documents from external systems (SCADA, ERP) into SharePoint | Node.js 18 |
| `RetentionProcessingFn` | Timer (daily) | Process expired retention records and trigger disposition review | .NET 8 |
| `SearchIndexerFn` | Service Bus | Trigger Azure AI Search indexer on document changes | Node.js 18 |
| `SCADADataFn` | Event Grid | Process SCADA events and update knowledge articles | .NET 8 |
| `ReportGeneratorFn` | Timer (monthly) | Generate compliance reports and post to SharePoint | Python 3.11 |
| `NotificationFn` | HTTP POST | Send Teams and email notifications from Power Automate | Node.js 18 |

**Managed Identity:** All Azure Functions use managed identity for access to Azure Key Vault, Azure Storage, and Microsoft Graph.

### 5.2 Azure AI Search

**Index Configuration:**
```json
{
  "name": "ecm-documents-index",
  "fields": [
    { "name": "id", "type": "Edm.String", "key": true },
    { "name": "title", "type": "Edm.String", "searchable": true, "analyzer": "en.microsoft" },
    { "name": "content", "type": "Edm.String", "searchable": true, "analyzer": "en.microsoft" },
    { "name": "contentType", "type": "Edm.String", "filterable": true, "facetable": true },
    { "name": "department", "type": "Edm.String", "filterable": true, "facetable": true },
    { "name": "sensitivityLabel", "type": "Edm.String", "filterable": true },
    { "name": "lastModified", "type": "Edm.DateTimeOffset", "sortable": true, "filterable": true },
    { "name": "author", "type": "Edm.String", "filterable": true, "facetable": true },
    { "name": "regulatoryReference", "type": "Collection(Edm.String)", "filterable": true, "facetable": true }
  ],
  "semantic": {
    "configurations": [{
      "name": "semantic-config",
      "prioritizedFields": {
        "titleField": { "fieldName": "title" },
        "contentFields": [{ "fieldName": "content" }]
      }
    }]
  }
}
```

### 5.3 Azure Blob Storage

| Container | Purpose | Access Tier | Retention |
|---|---|---|---|
| `ecm-large-files` | Engineering drawings > 100 MB, video training | Hot | Per retention policy |
| `ecm-archive` | Archived documents (read-only) | Cool | 7+ years |
| `ecm-exports` | eDiscovery and compliance exports | Hot (30 days) | 30 days auto-delete |
| `ecm-backups` | System configuration and metadata backups | Cool | 1 year |

### 5.4 Azure Key Vault

| Secret Type | Name Pattern | Rotation Policy |
|---|---|---|
| App registration client secrets | `ecm-app-{appname}-secret` | Every 90 days |
| Azure AI Search admin key | `ecm-aisearch-adminkey` | Every 180 days |
| SCADA connector API key | `ecm-scada-apikey` | Every 90 days |
| ERP connector credentials | `ecm-erp-credentials` | Every 90 days |
| CMK encryption key | `ecm-cmk-{classification}` | Annual |

---

## 6. Microsoft Teams App Integration

### 6.1 Teams Tab Apps (SPFx)
- **ECM Portal Tab:** Full ECM SharePoint portal embedded in Teams as a tab (SharePoint page)
- **Operations Dashboard Tab:** Real-time operational knowledge dashboard
- **My Documents Tab:** Personal document workspace tab

### 6.2 Messaging Extensions
- **Document Search:** Search ECM document library directly from Teams compose box
- **Knowledge Topic Lookup:** Insert knowledge topic card into Teams message

### 6.3 Adaptive Cards
- **Document Approval Card:** Approve/Reject with comments directly in Teams
- **Document Review Reminder Card:** Review reminder with Accept/Request Extension actions
- **Incident Notification Card:** Safety incident alert with Acknowledge action

---

## 7. Integration Architecture Diagram

```mermaid
graph TB
    subgraph M365["Microsoft 365 Platform"]
        SPO[SharePoint Online]
        Teams[Microsoft Teams]
        PAuto[Power Automate]
        GraphAPI[Microsoft Graph API]
        Purview[Microsoft Purview]
        Copilot[Microsoft Copilot]
    end

    subgraph Azure["Azure Services"]
        AzFunctions[Azure Functions]
        AzAISearch[Azure AI Search]
        AzSQL[Azure SQL]
        AzBlob[Azure Blob Storage]
        AzKeyVault[Azure Key Vault]
        AzServiceBus[Azure Service Bus]
        AzMonitor[Azure Monitor]
    end

    subgraph PowerPlatform["Power Platform"]
        PowerApps[Power Apps]
        PowerPages[Power Pages]
        Dataverse[Microsoft Dataverse]
    end

    subgraph ExternalSystems["External Systems"]
        SCADA[SCADA / Historian]
        ERP[SAP ERP]
        GIS[GIS / Asset Management]
        CMMS[CMMS / Maximo]
        RegPortal[Regulatory Portal]
    end

    SPO <--> GraphAPI
    Teams <--> GraphAPI
    Purview <--> GraphAPI
    GraphAPI <--> AzFunctions

    AzFunctions <--> AzSQL
    AzFunctions <--> AzBlob
    AzFunctions <--> AzAISearch
    AzFunctions --> AzServiceBus
    AzFunctions --> AzKeyVault

    PAuto <--> GraphAPI
    PAuto <--> Dataverse
    PAuto <--> AzFunctions

    PowerApps <--> Dataverse
    PowerApps <--> GraphAPI
    PowerPages <--> Dataverse

    AzFunctions <--> SCADA
    AzFunctions <--> ERP
    AzFunctions <--> GIS
    AzFunctions <--> CMMS
    PAuto <--> RegPortal

    AzMonitor --> AzFunctions
    AzMonitor --> AzAISearch
```

---

## 8. API & Connector Inventory

| Integration | Type | Auth Method | Direction | Owner |
|---|---|---|---|---|
| Microsoft Graph API | REST API | OAuth 2.0 (Azure AD) | Bidirectional | IT / M365 Team |
| Azure AI Search API | REST API | API Key (Key Vault) | ECM → AzSearch | Azure Team |
| SCADA Historian REST API | Custom Connector | OAuth 2.0 | SCADA → ECM | OT / IT Integration Team |
| SAP RFC / OData API | Custom Connector | SAP OAuth (via on-prem gateway) | Bidirectional | ERP Team |
| GIS REST Service | Custom Connector | API Key | GIS → ECM | GIS Team |
| CMMS REST API | Custom Connector | Basic Auth / OAuth | Bidirectional | Maintenance Team |
| Regulatory Portal API | Custom Connector | Client Certificate | ECM → Portal | Compliance Team |
| Azure Service Bus | Message Queue | Managed Identity | Internal | Azure Team |
| Power Automate (HTTP) | Webhook | HMAC signature | Bidirectional | Power Platform Team |

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Integration Architecture Review Board |
