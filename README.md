# Enterprise Knowledge Management (ECM) System — Integrated Electricity Utility

![Build Status](https://img.shields.io/badge/build-passing-brightgreen?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Version](https://img.shields.io/badge/version-1.0.0-orange?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Microsoft%20365-0078d4?style=flat-square&logo=microsoft)
![Status](https://img.shields.io/badge/status-active-success?style=flat-square)

---

## Executive Summary

The **Enterprise Knowledge Management (ECM) System** is a comprehensive, M365-native knowledge and document management platform purpose-built for an **Integrated Electricity Utility**. It unifies structured and unstructured knowledge across the full utility value chain — from generation and transmission to distribution, operations, and customer services — into a single, governed, intelligent, and compliant digital workspace.

Built entirely on **Microsoft 365**, the ECM system leverages SharePoint Online, Microsoft Teams, Viva Topics, Microsoft Copilot, Power Platform, and Azure services to deliver:

- **Centralised document and knowledge management** across all business units
- **AI-powered knowledge discovery** through Copilot and Azure AI Search
- **Robust security and compliance** aligned to NERC CIP, ISO 27001, and GDPR
- **Governed collaboration** with Zero Trust security architecture
- **Operational excellence** through automation, workflows, and digital runbooks

> ⚠️ **Note:** This system manages critical operational knowledge for electricity infrastructure. All contributors must adhere to the security, governance, and compliance standards documented in this repository.

---

## Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend / UX** | SharePoint Online | Intranet, document libraries, knowledge portal |
| **Frontend / UX** | Microsoft Teams | Real-time collaboration, channels, meetings |
| **Frontend / UX** | Power Apps | Custom ECM self-service portals and forms |
| **Backend** | SharePoint Framework (SPFx) | Custom web parts and extensions |
| **Backend** | Azure Functions | Serverless backend processing and integrations |
| **Backend** | Power Automate | Approval workflows, notifications, automation |
| **Data Layer** | SharePoint Document Libraries | Primary document and content storage |
| **Data Layer** | Microsoft Dataverse | Structured application data |
| **Data Layer** | Azure SQL Database | Relational data for reporting and integrations |
| **Data Layer** | Azure Blob Storage | Large file and media storage |
| **AI / Search** | Microsoft Copilot | AI-powered knowledge assistance |
| **AI / Search** | Azure AI Search (Cognitive Search) | Enterprise search and indexing |
| **AI / Search** | Viva Topics | Automated knowledge curation and topic cards |
| **Integration** | Microsoft Graph API | Unified M365 data access and integration |
| **Integration** | Power Platform Connectors | Third-party system integrations |
| **Identity & Access** | Azure Active Directory (Entra ID) | Identity, authentication, RBAC |
| **Identity & Access** | Azure AD Conditional Access | Context-aware access policies |
| **Identity & Access** | Microsoft Intune | Device management (MDM/MAM) |
| **Security** | Microsoft Purview | Information protection, compliance, DLP |
| **Security** | Microsoft Sentinel | SIEM/SOAR and threat detection |
| **Security** | Defender XDR | Extended detection and response |
| **Analytics** | Power BI | Knowledge dashboards and compliance reporting |
| **Governance** | Microsoft Purview Data Catalog | Data governance and data lineage |

---

## High-Level Architecture

```mermaid
graph TB
    subgraph Users["👤 Users & Devices"]
        U1[Operations Staff]
        U2[Engineering Teams]
        U3[Management]
        U4[External / Vendors]
    end

    subgraph Frontend["🖥️ Frontend Layer"]
        SP[SharePoint Online<br/>Intranet & Document Libraries]
        Teams[Microsoft Teams<br/>Collaboration Channels]
        PA[Power Apps<br/>Self-Service Portals]
        Viva[Viva Topics / Connections<br/>Knowledge Discovery]
    end

    subgraph Backend["⚙️ Backend Layer"]
        SPFx[SharePoint Framework<br/>SPFx Web Parts]
        AF[Azure Functions<br/>Serverless Processing]
        PAuto[Power Automate<br/>Workflows & Approvals]
        Graph[Microsoft Graph API<br/>M365 Integration Hub]
    end

    subgraph Data["🗄️ Data Layer"]
        SDL[SharePoint Document Libraries]
        DV[Microsoft Dataverse]
        AzSQL[Azure SQL Database]
        AzBlob[Azure Blob Storage]
    end

    subgraph AI["🤖 AI & Search Layer"]
        Copilot[Microsoft Copilot<br/>AI Assistant]
        AzSearch[Azure AI Search<br/>Cognitive Search]
        VivaT[Viva Topics<br/>Knowledge Graph]
    end

    subgraph Security["🔒 Security & Compliance"]
        AAD[Azure AD / Entra ID<br/>Identity & Access]
        Purview[Microsoft Purview<br/>Compliance & DLP]
        Sentinel[Microsoft Sentinel<br/>SIEM / SOAR]
        Intune[Microsoft Intune<br/>Device Management]
    end

    Users --> Frontend
    Frontend --> Backend
    Backend --> Data
    Backend --> AI
    Security --> Frontend
    Security --> Backend
    Security --> Data
```

---

## Quick Links

| Document | Description |
|---|---|
| [System Design & Architecture](docs/01-system-design.md) | Full architecture, M365 components, data flow, DR/BCP |
| [Project Phases & Roadmap](docs/02-phases.md) | 6-phase 12-month implementation plan with Gantt table |
| [Collaboration Architecture](docs/03-collaboration.md) | Teams, SharePoint, Viva suite, Power Platform collaboration |
| [Security Architecture](docs/04-security.md) | Zero Trust, IAM, Purview, Sentinel, Intune, NIST/ISO mapping |
| [Governance Framework](docs/05-governance.md) | Information governance, RACI matrix, naming conventions |
| [Compliance & Regulatory](docs/06-compliance.md) | NERC CIP, GDPR, ISO 27001, Purview Compliance solutions |
| [M365 Integration Architecture](docs/07-m365-integration.md) | Graph API, SPFx, Power Platform, Azure integrations |
| [Information Architecture](docs/08-information-architecture.md) | SharePoint taxonomy, content types, term store, metadata |
| [Roles & Permissions Matrix](docs/09-roles-permissions.md) | RBAC matrix, Azure AD groups, access control |
| [Operational Runbook](docs/10-operational-runbook.md) | Daily ops, monitoring, backup, incident response |
| [Adoption & Training Plan](docs/11-adoption-training.md) | ADKAR change management, 6-module training curriculum |
| [Contributing Guidelines](CONTRIBUTING.md) | How to contribute to this project |
| [License](LICENSE) | MIT License |

---

## Getting Started

### Prerequisites

- Microsoft 365 E3 or E5 tenant with appropriate licensing
- Azure subscription linked to the M365 tenant
- Power Platform environment (Production)
- SharePoint Online administrator access
- Node.js 18+ and SPFx toolchain (for custom development)

### Initial Setup

1. **Clone this repository:**
   ```bash
   git clone https://github.com/PurviGandhi0/ecm.git
   cd ecm
   ```

2. **Review the system design:**
   Start with [docs/01-system-design.md](docs/01-system-design.md) to understand the full architecture.

3. **Follow the implementation roadmap:**
   Use [docs/02-phases.md](docs/02-phases.md) to plan your deployment phases.

4. **Configure security and governance:**
   Apply settings from [docs/04-security.md](docs/04-security.md) and [docs/05-governance.md](docs/05-governance.md) before going live.

5. **Assign roles and permissions:**
   Follow [docs/09-roles-permissions.md](docs/09-roles-permissions.md) to set up Azure AD groups and SharePoint permission levels.

6. **Onboard users:**
   Use the training plan in [docs/11-adoption-training.md](docs/11-adoption-training.md) to train your teams.

### Development Setup (SPFx)

```bash
# Install SPFx toolchain
npm install -g @microsoft/generator-sharepoint

# Install project dependencies
npm install

# Trust developer certificate
gulp trust-dev-cert

# Run local workbench
gulp serve
```

---

## Repository Structure

```
ecm/
├── README.md                         # This file
├── CONTRIBUTING.md                   # Contribution guidelines
├── LICENSE                           # MIT License
├── docs/
│   ├── 01-system-design.md          # Architecture & system design
│   ├── 02-phases.md                 # Implementation phases & roadmap
│   ├── 03-collaboration.md          # Collaboration architecture
│   ├── 04-security.md               # Security architecture & controls
│   ├── 05-governance.md             # Governance framework
│   ├── 06-compliance.md             # Compliance & regulatory framework
│   ├── 07-m365-integration.md       # M365 integration architecture
│   ├── 08-information-architecture.md # Information architecture
│   ├── 09-roles-permissions.md      # Roles & permissions matrix
│   ├── 10-operational-runbook.md    # Operational runbook
│   └── 11-adoption-training.md      # Adoption & training plan
└── .github/
    ├── ISSUE_TEMPLATE/
    │   ├── feature_request.md
    │   └── bug_report.md
    └── PULL_REQUEST_TEMPLATE.md
```

---

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

*© 2026 PurviGandhi0 | Enterprise Knowledge Management System — Integrated Electricity Utility*