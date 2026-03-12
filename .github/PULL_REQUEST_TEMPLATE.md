## Pull Request Summary

**Briefly describe what this PR changes and why.**

Closes #<!-- issue number -->

---

## Type of Change

- [ ] 🐛 Bug fix (non-breaking change that fixes an issue)
- [ ] ✨ New feature (non-breaking change that adds functionality)
- [ ] 📝 Documentation update
- [ ] 🔒 Security fix or improvement
- [ ] ♻️ Refactor (no functional change)
- [ ] 🚀 Performance improvement
- [ ] 🧹 Chore (build, tooling, dependency update)
- [ ] ⚠️ Breaking change (fix or feature that changes existing behaviour)

---

## Changes Made

**Provide a detailed description of the changes in this PR:**

- 
- 
- 

---

## ECM Components Affected

- [ ] SharePoint Online configuration or content
- [ ] Microsoft Teams configuration
- [ ] Power Automate flows
- [ ] Power Apps
- [ ] Azure Functions
- [ ] Azure AI Search
- [ ] Microsoft Purview (compliance, labels, DLP)
- [ ] SPFx web parts or extensions
- [ ] Documentation (`docs/` files)
- [ ] GitHub templates or repository configuration
- [ ] Other: _______________

---

## Testing Completed

**Describe how you tested these changes:**

- [ ] Tested in dev/sandbox M365 tenant
- [ ] Tested against UAT M365 tenant
- [ ] Manual testing of affected user flows
- [ ] Verified document approval workflows (if applicable)
- [ ] Verified search indexing (if applicable)
- [ ] Tested on mobile device (if UI change)
- [ ] Tested with guest/external user account (if external access change)

---

## PR Checklist

### Documentation
- [ ] All relevant documentation in `docs/` has been updated
- [ ] Document Control table updated with new version, date, and status
- [ ] Navigation breadcrumbs are correct and working
- [ ] Mermaid diagrams are valid and render correctly
- [ ] README quick links updated if new docs added

### Security & Compliance
- [ ] No credentials, API keys, passwords, or secrets committed
- [ ] No NERC CIP restricted, Highly Confidential, or personal data in any committed file
- [ ] Sensitivity label impact assessed (if content changes)
- [ ] DLP policy impact assessed (if workflow or sharing changes)
- [ ] NERC CIP impact reviewed (if SCADA, BES, or critical infrastructure changes)
- [ ] GDPR/privacy impact reviewed (if personal data processing changes)

### Code Quality (if code changes)
- [ ] Code follows project conventions and style
- [ ] No hardcoded connection strings, tenant IDs, or client secrets
- [ ] Error handling implemented appropriately
- [ ] Azure Functions use managed identity (no stored credentials)
- [ ] Power Automate flows handle failure scenarios

### Governance
- [ ] Change follows the naming conventions in [IA documentation](docs/08-information-architecture.md)
- [ ] SharePoint permission changes comply with [Roles & Permissions](docs/09-roles-permissions.md)
- [ ] Breaking changes are communicated to affected stakeholders

---

## Rollback Plan

**If this PR needs to be rolled back, describe the steps:**

---

## Screenshots (if UI changes)

<!-- Attach before/after screenshots for any UI changes. Do NOT include sensitive data. -->

---

## Related Issues / PRs

<!-- List any related issues or PRs -->

---

> ⚠️ **Reminder:** Do not merge this PR without at least one approval. For changes affecting NERC CIP systems, CISO approval is required before merging to `main`.
