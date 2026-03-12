# Project Phases & Implementation Roadmap

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [🤝 Collaboration](03-collaboration.md) | [🔒 Security](04-security.md) | [📐 Governance](05-governance.md) | [✅ Compliance](06-compliance.md)

---

## Overview

The ECM system is delivered through **6 structured phases** over a **12-month programme**, progressing from discovery and foundation through to full go-live and continuous improvement. Each phase has defined objectives, activities, deliverables, and go/no-go criteria.

> ⚠️ **Note:** Phase timelines are indicative. Actual timelines should be adjusted based on organisational readiness, resourcing, and M365 tenant configuration status.

---

## Programme Timeline (Gantt Table)

| Phase | Name | Months | Key Focus |
|---|---|---|---|
| **Phase 1** | Foundation & Discovery | Months 1–2 | Workshops, current state assessment, IA design, tenant review |
| **Phase 2** | Core Platform Build | Months 3–5 | SharePoint, Teams, workflows, permissions, metadata |
| **Phase 3** | Knowledge Enrichment & AI | Months 6–8 | Viva Topics, Copilot, Azure AI Search, Power BI dashboards |
| **Phase 4** | Security, Governance & Compliance Hardening | Months 9–10 | Purview, DLP, retention, eDiscovery, Sentinel |
| **Phase 5** | User Adoption & Training | Month 11 | Change management, training, champions network |
| **Phase 6** | Go-Live & Continuous Improvement | Month 12+ | Hypercare, KPIs, iterative improvement |

### Detailed Month-by-Month Timeline

| Month | Phase | Key Activities |
|---|---|---|
| Month 1 | Phase 1 | Stakeholder workshops, project kick-off, current state assessment |
| Month 2 | Phase 1 | IA design, M365 tenant assessment, taxonomy design, deliverables sign-off |
| Month 3 | Phase 2 | SharePoint Online site provisioning, hub site configuration |
| Month 4 | Phase 2 | Metadata, content types, Teams channels, Azure AD groups |
| Month 5 | Phase 2 | Power Automate workflows, permissions testing, UAT Phase 2 |
| Month 6 | Phase 3 | Viva Topics setup, Microsoft Search configuration |
| Month 7 | Phase 3 | Azure AI Search integration, Copilot enablement |
| Month 8 | Phase 3 | Power BI dashboards, knowledge curation, UAT Phase 3 |
| Month 9 | Phase 4 | Purview sensitivity labels, DLP policies, retention policies |
| Month 10 | Phase 4 | eDiscovery, Sentinel integration, compliance audit, UAT Phase 4 |
| Month 11 | Phase 5 | Training delivery, champions activation, communication campaigns |
| Month 12 | Phase 6 | Go-live, hypercare support, KPI baselining |
| Month 13+ | Phase 6 | Continuous improvement, quarterly reviews, feature iterations |

---

## Phase 1 — Foundation & Discovery (Months 1–2)

### Objectives
- Establish programme governance and project team
- Understand current knowledge management pain points and requirements
- Design the information architecture and M365 deployment blueprint

### Activities

#### 1.1 Stakeholder Workshops & Requirements Gathering
- Facilitated workshops with each business unit: Generation, Transmission, Distribution, SCADA Operations, Engineering, Safety, Compliance, Finance, HR
- Interviews with knowledge managers, records managers, compliance officers, and IT leadership
- Document current knowledge fragmentation, duplicate content hotspots, and compliance gaps
- Define personas and use cases (e.g., "Field Technician", "SCADA Operator", "Compliance Officer", "Executive")

#### 1.2 Current State Assessment
- Inventory of existing document repositories (file shares, legacy SharePoint, email attachments, paper records)
- Assessment of current metadata quality and naming convention compliance
- Volume analysis: document count, file types, size, age distribution
- Identification of NERC CIP, ISO 27001 and other regulatory document requirements

#### 1.3 Information Architecture Design
- Draft SharePoint site taxonomy (hub sites, communication sites, team sites)
- Design content type hierarchy (Policy, Procedure, Work Instruction, Technical Drawing, etc.)
- Design managed metadata term store (Department, Document Type, Asset Class, Regulatory Reference)
- Define naming conventions for sites, libraries, folders, files

#### 1.4 M365 Tenant Assessment & Licensing Review
- Review current M365 tenant configuration (SharePoint, Teams, Purview, Viva settings)
- Identify licensing gaps (Copilot for M365, Viva Suite, Power Platform, Purview add-ons)
- Security baseline review against Microsoft Secure Score
- Azure Active Directory health check (groups, conditional access, MFA adoption)

#### 1.5 SharePoint Online Site Taxonomy Design
- Hub site architecture design
- Navigation taxonomy for utility-specific content (SCADA, Grid Operations, Asset Management, Safety, Compliance)
- Search schema design (crawled properties → managed properties mapping)

### Deliverables

| # | Deliverable | Owner | Due |
|---|---|---|---|
| D1.1 | Programme Initiation Document | Programme Manager | Month 1 Week 2 |
| D1.2 | Stakeholder Workshop Reports | Business Analyst | Month 1 Week 4 |
| D1.3 | Current State Assessment Report | Solutions Architect | Month 2 Week 1 |
| D1.4 | Information Architecture Blueprint | Solutions Architect | Month 2 Week 2 |
| D1.5 | M365 Tenant & Licensing Report | M365 Architect | Month 2 Week 2 |
| D1.6 | Site Taxonomy & Navigation Design | SharePoint Architect | Month 2 Week 3 |
| D1.7 | Phase 1 Sign-off | Programme Sponsor | Month 2 Week 4 |

### Go / No-Go Criteria
- ✅ All business unit requirements documented
- ✅ IA blueprint approved by business and IT leadership
- ✅ M365 licensing confirmed and procurement underway
- ✅ Programme governance structure established

---

## Phase 2 — Core Platform Build (Months 3–5)

### Objectives
- Deploy and configure the core M365 platform infrastructure
- Establish the SharePoint intranet, document libraries, and collaboration spaces
- Configure governance foundations (permissions, metadata, content types)

### Activities

#### 2.1 SharePoint Online Intranet & Document Library Setup
- Provision hub sites, communication sites, and team sites per IA blueprint
- Configure SharePoint home site as the ECM landing page
- Create departmental document libraries with approved naming conventions
- Configure document library templates with pre-defined columns and views
- Enable SharePoint CDN and configure external sharing settings

#### 2.2 Metadata Schema & Content Types Design
- Configure managed metadata service and term store in SharePoint
- Create content types: Policy, Procedure, Work Instruction, Technical Drawing, Meeting Minutes, Project Document, Report, Form, Training Material
- Apply site columns and content types to document libraries
- Configure document sets for multi-document packages (e.g., NERC CIP evidence packages)

#### 2.3 Teams Channels & Collaboration Spaces Setup
- Create Microsoft Teams teams aligned to business units and projects
- Configure channel taxonomy: General, Announcements, Documents, Operations-specific channels
- Set up Teams policies (messaging, meeting, app permission policies)
- Configure Teams apps: SharePoint pages tab, Planner, OneNote, Viva Connections
- Enable Teams Rooms configurations for control room environments

#### 2.4 Power Automate Approval & Notification Workflows
- Document approval and publication workflow
- New employee onboarding knowledge orientation flow
- Document expiry notification and review reminder flow
- Sensitivity label escalation alert flow
- Asset management document update notification to SCADA team

#### 2.5 Azure AD Group Structure & Permissions Model
- Create Azure AD security groups aligned to ECM roles (see [Roles & Permissions](09-roles-permissions.md))
- Configure dynamic group membership rules (department, job title, location)
- Apply SharePoint permission inheritance model
- Configure Microsoft 365 group settings (creation policy, naming policy, expiry policy)
- Implement Privileged Identity Management (PIM) for admin roles

### Deliverables

| # | Deliverable | Owner | Due |
|---|---|---|---|
| D2.1 | SharePoint site collection structure deployed | SharePoint Developer | Month 3 Week 4 |
| D2.2 | Content types and metadata schema deployed | SharePoint Architect | Month 4 Week 1 |
| D2.3 | Teams structure deployed and configured | M365 Architect | Month 4 Week 2 |
| D2.4 | Core Power Automate workflows deployed | Power Platform Developer | Month 4 Week 3 |
| D2.5 | Azure AD groups and permissions configured | IAM Engineer | Month 4 Week 4 |
| D2.6 | Phase 2 UAT report | QA Lead | Month 5 Week 2 |
| D2.7 | Phase 2 Sign-off | Programme Sponsor | Month 5 Week 4 |

### Go / No-Go Criteria
- ✅ All SharePoint sites provisioned and accessible to pilot users
- ✅ Document libraries correctly implement metadata and content types
- ✅ Core workflows tested and approved
- ✅ Permissions model validated with representative user sample
- ✅ No critical security findings from Phase 2 security review

---

## Phase 3 — Knowledge Enrichment & AI (Months 6–8)

### Objectives
- Enable intelligent knowledge discovery through AI and search enhancements
- Activate Microsoft Copilot for ECM use cases
- Build Power BI knowledge dashboards

### Activities

#### 3.1 Viva Topics Configuration & Knowledge Curation
- Enable Viva Topics in M365 admin centre
- Configure topic discovery scope (include SharePoint sites, SharePoint libraries)
- Curate initial topic corpus: SCADA, Grid Switching, NERC CIP, Protection Relay, Asset Lifecycle, Substation Operations, Renewable Integration
- Assign Topic Managers and Knowledge Managers
- Train subject matter experts to review and enrich AI-suggested topics

#### 3.2 Microsoft Search Configuration & Promoted Results
- Configure Microsoft Search connector for SharePoint content
- Configure promoted results for high-priority content (safety procedures, emergency contacts, regulatory documents)
- Set up search verticals: "Procedures", "Regulations", "Technical Drawings", "Projects"
- Enable query suggestions based on utility terminology

#### 3.3 Azure AI Search Integration
- Deploy Azure AI Search service (Standard tier, minimum 3 replicas)
- Configure indexers for SharePoint document libraries, Azure Blob Storage
- Enable AI enrichment pipeline: OCR, entity extraction, key phrase extraction, language detection
- Configure synonyms (e.g., "substation" ↔ "secondary substation", "LV board")
- Implement semantic ranking for improved relevance

#### 3.4 Microsoft Copilot Enablement for ECM Use Cases
- Enable Microsoft 365 Copilot for pilot user group
- Configure Copilot data boundary settings
- Define and document ECM-specific Copilot use cases:
  - "Summarise the latest NERC CIP compliance report"
  - "Draft a procedure for substation maintenance based on previous procedures"
  - "What are the outstanding corrective actions from last safety audit?"
- Develop Copilot usage guidelines and governance policy

#### 3.5 Power BI Knowledge Dashboards
- Deploy knowledge management KPI dashboard (search volume, content freshness, adoption metrics)
- Deploy compliance dashboard (sensitivity label coverage, retention policy coverage, overdue reviews)
- Deploy operational knowledge dashboard (procedure access frequency, out-of-date procedures)
- Embed dashboards in SharePoint communication sites and Teams tabs

### Deliverables

| # | Deliverable | Owner | Due |
|---|---|---|---|
| D3.1 | Viva Topics configuration and initial topic corpus | Knowledge Manager | Month 6 Week 4 |
| D3.2 | Microsoft Search configured with promoted results | M365 Architect | Month 7 Week 1 |
| D3.3 | Azure AI Search deployed and integrated | Azure Architect | Month 7 Week 3 |
| D3.4 | Copilot enablement and usage guidelines | M365 Architect | Month 8 Week 1 |
| D3.5 | Power BI knowledge dashboards deployed | BI Developer | Month 8 Week 2 |
| D3.6 | Phase 3 UAT report | QA Lead | Month 8 Week 3 |
| D3.7 | Phase 3 Sign-off | Programme Sponsor | Month 8 Week 4 |

---

## Phase 4 — Security, Governance & Compliance Hardening (Months 9–10)

### Objectives
- Apply full information protection and DLP controls
- Configure records management and retention policies
- Enable eDiscovery and audit capabilities
- Integrate with Microsoft Sentinel for SIEM

### Activities

#### 4.1 Microsoft Purview Information Protection
- Deploy sensitivity labels: Public, Internal, Confidential, Highly Confidential, NERC CIP Restricted
- Configure auto-labelling policies for SharePoint and email
- Apply default sensitivity labels to document libraries
- Configure Purview Information Protection scanner for on-premises content migration

#### 4.2 DLP, Retention Policies & Labels
- Deploy DLP policies: block external sharing of Confidential+ content, alert on NERC CIP data in email
- Create retention labels for electricity utility content types (NERC CIP records: 3 years, Safety records: 7 years, Engineering drawings: lifecycle of asset)
- Apply file plan and retention policies in Microsoft Purview
- Configure auto-apply retention labels based on keywords and sensitive information types

#### 4.3 eDiscovery Configuration
- Configure eDiscovery Standard and Premium cases
- Establish custodian management process
- Define legal hold procedures aligned to records management policy
- Test eDiscovery with sample data

#### 4.4 Audit Logging & Microsoft Sentinel Integration
- Enable unified audit logging in Microsoft Purview Compliance portal
- Configure audit retention to 1 year (E5) or 90 days (E3)
- Deploy Microsoft Sentinel workspace
- Configure M365 data connectors: Office 365, Azure AD, Defender, Purview
- Create analytics rules for ECM-specific security scenarios
- Build Sentinel workbooks for ECM security monitoring

### Deliverables

| # | Deliverable | Owner | Due |
|---|---|---|---|
| D4.1 | Sensitivity labels deployed and auto-labelling configured | Security Architect | Month 9 Week 2 |
| D4.2 | DLP and retention policies deployed | Compliance Officer | Month 9 Week 3 |
| D4.3 | eDiscovery configuration and legal hold procedures | Records Manager | Month 10 Week 1 |
| D4.4 | Sentinel integration and analytics rules | Security Engineer | Month 10 Week 2 |
| D4.5 | Compliance assessment report | Compliance Officer | Month 10 Week 3 |
| D4.6 | Phase 4 Sign-off | CISO | Month 10 Week 4 |

---

## Phase 5 — User Adoption & Training (Month 11)

### Objectives
- Prepare the organisation for full ECM go-live
- Activate champions network and deliver training
- Ensure high user adoption and positive user experience

### Activities

#### 5.1 Change Management Plan (ADKAR)
- Execute ADKAR change management plan (Awareness → Desire → Knowledge → Ability → Reinforcement)
- Launch ECM awareness campaign: email, Teams posts, digital signage in control rooms
- Leadership communications from executive sponsors (CEO, COO, CISO)
- Departmental town halls led by business unit managers

#### 5.2 Training Materials & Champions Network
- Develop training modules (6 modules — see [Adoption & Training Plan](11-adoption-training.md))
- Record video walkthroughs for SharePoint, Teams, Copilot, and Viva Topics
- Establish ECM Champions network (1–2 champions per department)
- Run champion train-the-trainer sessions
- Deploy training portal on SharePoint

### Deliverables

| # | Deliverable | Owner | Due |
|---|---|---|---|
| D5.1 | ADKAR change management plan executed | Change Manager | Month 11 Week 1 |
| D5.2 | Training materials and videos published | Training Lead | Month 11 Week 2 |
| D5.3 | Champions network activated (min. 80% trained) | Change Manager | Month 11 Week 3 |
| D5.4 | Pre-go-live readiness assessment | Programme Manager | Month 11 Week 4 |

---

## Phase 6 — Go-Live & Continuous Improvement (Month 12+)

### Objectives
- Successfully transition to full production operation
- Monitor KPIs and support users through hypercare period
- Establish a continuous improvement cadence

### Activities

#### 6.1 Hypercare Period (Month 12)
- Dedicated hypercare support team (IT helpdesk, ECM champions, M365 specialists)
- Daily stand-ups to address go-live issues
- Rapid-response for critical operational teams (SCADA, Grid Operations, Safety)
- Issue tracking and resolution within agreed SLAs

#### 6.2 KPIs & Success Metrics

| KPI | Target | Measurement Source |
|---|---|---|
| User adoption rate | ≥ 80% active users within 30 days | M365 Admin usage reports |
| Average search-to-find time | < 30 seconds | User surveys + Viva Insights |
| Documents under retention policy | ≥ 95% | Microsoft Purview reports |
| Sensitivity label coverage | ≥ 90% of documents labelled | Purview Information Protection reports |
| Compliance violations | 0 critical violations | Microsoft Compliance Manager |
| Knowledge champion satisfaction | ≥ 4/5 | Post-training surveys |
| Copilot adoption (M6 post-launch) | ≥ 80% of licensed users | M365 Admin Copilot reports |
| Helpdesk ECM tickets | < 10% of all IT tickets | ServiceNow / helpdesk system |

### Deliverables

| # | Deliverable | Owner | Due |
|---|---|---|---|
| D6.1 | Go-live sign-off | Programme Sponsor | Month 12 Week 1 |
| D6.2 | Hypercare support plan | IT Service Manager | Month 12 Week 1 |
| D6.3 | Month 1 KPI report | Knowledge Manager | Month 13 Week 1 |
| D6.4 | Lessons learned report | Programme Manager | Month 13 Week 2 |
| D6.5 | Continuous improvement backlog | Product Owner | Month 13 Week 4 |
| D6.6 | Quarterly ECM governance review | ECM Steering Committee | Ongoing quarterly |

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | Programme Steering Committee |
