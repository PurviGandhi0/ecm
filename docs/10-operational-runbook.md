# Operational Runbook

**Navigation:** [🏠 README](../README.md) | [🏗️ System Design](01-system-design.md) | [📋 Phases](02-phases.md) | [🔒 Security](04-security.md) | [👥 Roles & Permissions](09-roles-permissions.md) | [🎓 Training](11-adoption-training.md)

---

## 1. Overview

This runbook provides the operational procedures and reference guides for the day-to-day management, monitoring, and maintenance of the ECM system. It is intended for IT Operations, M365 administrators, Knowledge Managers, and on-call support personnel.

> ⚠️ **Note:** This runbook must be reviewed and updated after every significant system change, incident, or quarterly review cycle. It must be accessible offline (printed copy in IT operations room and field operations kits).

---

## 2. Daily Operations Checklist

| # | Task | Tool / Location | Responsible | Est. Time |
|---|---|---|---|---|
| 1 | Check Microsoft 365 Service Health dashboard | M365 Admin Centre → Health → Service Health | IT Admin (on-call) | 5 min |
| 2 | Review Microsoft Sentinel alerts (P1/P2 unresolved) | Azure Portal → Sentinel → Incidents | Security Operations | 10 min |
| 3 | Review SharePoint usage reports for anomalies | M365 Admin → Reports → SharePoint activity | IT Admin | 5 min |
| 4 | Verify Azure AI Search indexer ran successfully | Azure Portal → AI Search → Indexers | IT Admin | 5 min |
| 5 | Check Power Automate flow run failures | Power Automate Admin Centre → Analytics | IT Admin | 5 min |
| 6 | Review DLP incident queue in Purview | Purview Compliance → DLP → Incidents | Security/Compliance | 10 min |
| 7 | Verify Azure Functions health (error rate < 1%) | Azure Portal → Function App → Monitor | IT Admin | 5 min |
| 8 | Check documents overdue for review (> 5 new today) | SharePoint ECM Content Health Dashboard | Knowledge Manager | 5 min |
| 9 | Review active eDiscovery legal holds (any new) | Purview Compliance → eDiscovery | Records Manager | 5 min |
| 10 | Verify overnight backup jobs completed | Azure Backup + SharePoint backup status | IT Admin | 5 min |

---

## 3. Weekly Maintenance Tasks

| # | Task | Tool | Responsible | Est. Time |
|---|---|---|---|---|
| 1 | Run Microsoft Secure Score review and address high-priority actions | M365 Admin → Security → Secure Score | Security Architect | 30 min |
| 2 | Review SharePoint storage consumption | SharePoint Admin Centre → Sites | IT Admin | 15 min |
| 3 | Validate Viva Topics quality — review AI-suggested topics | Viva Topics Admin Centre | Knowledge Manager | 30 min |
| 4 | Review Power Platform connectors — expired credentials | Power Platform Admin Centre → Connections | IT Admin | 15 min |
| 5 | Check Azure Key Vault for expiring secrets/certificates | Azure Portal → Key Vault → Certificates | Security Engineer | 15 min |
| 6 | Clear eDiscovery exports older than 30 days | Purview Compliance → eDiscovery | Records Manager | 10 min |
| 7 | Review Microsoft Defender for Cloud Apps alerts | Defender for Cloud Apps portal | Security Ops | 20 min |
| 8 | Validate Power BI dataset refresh (all dashboards current) | Power BI Admin | BI Developer | 10 min |
| 9 | Review SharePoint inactive site report | SharePoint Admin Centre | IT Admin | 15 min |
| 10 | Process pending disposition reviews (if any due) | Purview Compliance → Records Management | Records Manager | 20 min |

---

## 4. Monthly Maintenance Tasks

| # | Task | Tool | Responsible | Est. Time |
|---|---|---|---|---|
| 1 | Full Microsoft Compliance Manager review | Purview → Compliance Manager | Compliance Officer | 2 hours |
| 2 | Review and update sensitivity label policies | Purview → Information Protection | Compliance Officer | 1 hour |
| 3 | Azure AD access review (guest accounts) | Azure AD → Access Reviews | IT Security | 1 hour |
| 4 | Review Azure Function performance and costs | Azure Cost Management | IT Admin | 30 min |
| 5 | Test DR failover procedure (tabletop exercise) | DR documentation | IT Manager | 1 hour |
| 6 | Patch review: SharePoint, SPFx, Azure Functions | Release notes + deployment pipeline | DevOps Engineer | 2 hours |
| 7 | Knowledge Manager content health review meeting | SharePoint ECM dashboards | Knowledge Manager | 1 hour |
| 8 | Generate compliance report for management | Power BI compliance dashboard | Compliance Officer | 30 min |
| 9 | Review Copilot usage and governance adherence | M365 Admin → Copilot reports | CISO / IT Manager | 30 min |
| 10 | Insider Risk Management case review | Purview → Insider Risk | CISO | 1 hour |

---

## 5. Health Monitoring

### 5.1 M365 Service Health Monitoring

| Service | Health Dashboard URL | Alert Channel |
|---|---|---|
| SharePoint Online | M365 Admin → Health → Service Health | `ITSM-ECM-Alerts` Teams channel |
| Microsoft Teams | M365 Admin → Health → Service Health | `ITSM-ECM-Alerts` Teams channel |
| Exchange Online | M365 Admin → Health → Service Health | `ITSM-ECM-Alerts` Teams channel |
| Power Platform | Power Platform Admin Centre → Health | `ITSM-ECM-Alerts` Teams channel |
| Azure Services | Azure Portal → Service Health | `ITSM-Azure-Alerts` Teams channel |

### 5.2 Key Monitoring Metrics

| Metric | Target | Alert Threshold | Monitoring Tool |
|---|---|---|---|
| SharePoint availability | 99.9% | < 99.5% | M365 Service Health |
| Azure AI Search indexer success rate | 100% | Any failure | Azure Monitor |
| Azure Functions error rate | < 0.5% | > 1% | Azure Monitor (App Insights) |
| Power Automate flow success rate | > 99% | < 95% | Power Automate Analytics |
| Average document search response time | < 2 seconds | > 5 seconds | Azure AI Search diagnostics |
| Sentinel P1 incident response time | < 15 minutes | > 30 minutes | Sentinel |
| DLP policy violations (new daily) | Baseline TBC | > 50% above baseline | Purview DLP |
| Unlabelled document count | < 5% | > 10% | Purview Information Protection |

### 5.3 SharePoint Usage Reports

Access via **M365 Admin Centre → Reports → Usage → SharePoint**:
- **Active users:** Track adoption trends
- **Site usage:** Identify most-used and inactive sites
- **File activity:** Detect unusual access or download volumes
- **Storage used:** Proactively manage storage growth

---

## 6. Backup & Restore Procedures

### 6.1 Backup Coverage

| Service | Backup Method | Frequency | Retention | Restore RTO |
|---|---|---|---|---|
| SharePoint Online | Microsoft built-in (14-day recycle bin + 93-day version restore) | Continuous | 93 days version restore | < 1 hour (item-level) |
| SharePoint Online (long-term) | Microsoft 365 Backup (via Veeam or AvePoint) | Daily | 1 year | < 4 hours |
| Azure SQL Database | Automated backups + geo-redundancy | Full: weekly; Differential: daily; Log: 5–10 min | 35 days (PITR) | < 1 hour |
| Azure Blob Storage | RA-GRS replication + Azure Backup | Continuous | 30 days snapshots | < 2 hours |
| Azure Functions code | Azure DevOps repository | Every commit | Indefinite | < 30 minutes |
| Key Vault secrets | Soft-delete + Azure Backup | Continuous | 90 days soft delete | < 30 minutes |
| SPFx app packages | Azure DevOps + SharePoint App Catalog | Every deployment | Indefinite | < 1 hour |

### 6.2 Restore Procedure (SharePoint Document)

1. **User reports:** User contacts IT helpdesk or uses SharePoint's "Restore library" feature
2. **Check recycle bin first:** User may be able to self-restore from SharePoint recycle bin (Stage 1 or Stage 2)
3. **Version restore:** For corrupted/overwritten documents, restore from version history in SharePoint
4. **Backup restore (if > 93 days):** IT Admin restores from third-party backup tool (AvePoint/Veeam)
5. **Confirm restore:** IT Admin and user confirm restored document is correct
6. **Log incident:** Document restore request and outcome in IT Service Management system

### 6.3 Restore Procedure (Azure SQL Database)

```bash
# Point-in-time restore to a new database
az sql db restore \
  --resource-group ecm-production-rg \
  --server ecm-sql-prod \
  --name ecm-db-production \
  --dest-name ecm-db-restored-YYYY-MM-DD \
  --time "2026-03-12T00:00:00Z"

# Verify restored database
# Redirect application connection string to restored database for verification
# If verified, swap connection strings and decommission old database
```

---

## 7. Incident Response for ECM-Specific Issues

### 7.1 Severity Matrix

| Severity | Description | Examples | Response Time | Resolution Target |
|---|---|---|---|---|
| **P1 — Critical** | Complete ECM outage or data breach | SharePoint completely inaccessible, NERC CIP data exfiltration, ransomware detected | 15 minutes | 4 hours |
| **P2 — High** | Major functionality unavailable; significant impact | Search not returning results, approval workflows failed, critical site inaccessible, suspected insider breach | 30 minutes | 8 hours |
| **P3 — Medium** | Partial functionality degraded; limited impact | Slow search, non-critical workflow failing, isolated site permissions issue | 2 hours | 1 business day |
| **P4 — Low** | Minor issue; workaround available | Single user access issue, non-critical feature unavailable, metadata error | 1 business day | 3 business days |

### 7.2 Incident Response Procedures

#### P1 — SharePoint Outage
1. **Detect:** Automated monitoring alert + user reports to IT helpdesk
2. **Assess:** Check M365 Service Health dashboard; determine if Microsoft-side or tenant-specific
3. **Communicate:** Immediately notify all ECM users via Teams broadcast message and email
4. **Escalate:** If Microsoft incident, raise Sev A support ticket; brief IT Director and operations leadership
5. **Workaround:** Activate offline procedure access (PDFs available in Azure Blob, downloadable before outage)
6. **Resolve:** Follow M365 Service Health updates; restore access and verify
7. **Post-incident:** Document root cause, timeline, and remediation actions within 24 hours

#### P1 — Data Breach / NERC CIP Data Exfiltration
1. **Detect:** Sentinel alert, DLP trigger, or user report
2. **Immediately isolate:** Revoke access for suspected compromised account (Azure AD → User → Revoke sessions)
3. **Notify:** CISO within 15 minutes; Legal within 30 minutes
4. **Preserve evidence:** Do NOT delete any logs; apply legal hold if required
5. **Investigate:** Sentinel + eDiscovery to determine scope of exposure
6. **Regulatory notification:** NERC CIP breach notification within required timeframe; GDPR within 72 hours if personal data
7. **Remediate:** Apply additional controls based on investigation findings
8. **Post-incident:** Full incident report within 72 hours

---

## 8. Onboarding & Offboarding Procedures

### 8.1 New Employee Onboarding (ECM Access)

| Step | Task | Responsible | Timeframe |
|---|---|---|---|
| 1 | HR creates employee record in HR system | HR | Day -1 (before start) |
| 2 | Azure AD account provisioned via HR sync | IT Admin (automated) | Day 0 morning |
| 3 | Assign to role-based Azure AD groups (based on department/role) | IT Admin | Day 0 |
| 4 | Enrol device in Intune (MDM) | IT Support | Day 0 |
| 5 | Complete MFA registration | Employee | Day 0 |
| 6 | Access ECM home site and complete ECM onboarding checklist | Employee | Day 1 |
| 7 | Complete mandatory ECM training (Module 1 + Module 5) | Employee | Week 1 |
| 8 | Manager validates ECM access is correct | Manager | Week 1 |

### 8.2 Employee Offboarding (ECM Access Revocation)

| Step | Task | Responsible | Timeframe |
|---|---|---|---|
| 1 | HR notifies IT of termination date | HR | At least 48 hours before last day |
| 2 | Azure AD account disabled on last day (automated HR sync) | IT Admin (automated) | Last day — end of business |
| 3 | All sessions revoked (Conditional Access + Azure AD) | IT Admin | Last day |
| 4 | Device wiped (Intune remote wipe) | IT Admin | Last day |
| 5 | Insider Risk Management policy triggered | IT Security (automated) | 30 days pre-departure monitoring |
| 6 | Email and OneDrive preserved for 90 days (manager review) | IT Admin | Post departure |
| 7 | Azure AD account permanently deleted after 30 days (if no legal hold) | IT Admin | 30 days post-departure |
| 8 | Guest/external access reviewed and removed | IT Security | Immediate |

---

## 9. Patch & Update Management

| Component | Update Source | Cadence | Test Environment | Approver |
|---|---|---|---|---|
| SharePoint Online | Microsoft-managed | Automatically rolled out | Monitor in test tenant first | IT Manager (monitor only) |
| SPFx custom web parts | Internal DevOps | Monthly or as needed | UAT SharePoint site | Knowledge Manager + IT |
| Azure Functions | DevOps pipeline | Sprint cadence (2 weeks) | Dev → Staging → Production | IT Architect |
| Azure AI Search | Azure-managed (SDK updates) | Quarterly | Dev Azure subscription | IT Architect |
| Power Platform solutions | Power Platform ALM | Monthly | Dev → UAT → Production | Power Platform Admin |
| Azure Key Vault SDK | DevOps dependency updates | Monthly | Dev environment | Security Engineer |
| Microsoft Intune policies | Intune Admin Centre | As needed with change control | Device test group | IT Security |

---

## 10. Escalation Paths

| Issue Type | Level 1 | Level 2 | Level 3 |
|---|---|---|---|
| SharePoint access issues | IT Helpdesk | M365 Administrator | Microsoft Support (Sev B) |
| SharePoint outage | M365 Administrator | IT Manager | Microsoft Support (Sev A) |
| Security incident | IT Security Analyst | CISO | Microsoft DART (if needed) |
| Data breach | CISO | CEO + Legal | Regulatory notification |
| Compliance violation | Compliance Officer | CISO + Legal | Regulator (as required) |
| Power Platform failures | Power Platform Admin | IT Architect | Microsoft Support |
| Azure Services failure | Azure Admin | IT Architect | Microsoft Support (Sev B/A) |
| NERC CIP incident | NERC CIP Compliance Manager | CISO + Legal | NERC/E-ISAC |

---

## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | PurviGandhi0 | 2026-03-12 | Approved | IT Manager & CISO |
