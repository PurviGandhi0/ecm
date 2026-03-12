# Contributing to the ECM System

Thank you for your interest in contributing to the **Enterprise Knowledge Management (ECM) System** for the Integrated Electricity Utility. This guide outlines how to contribute effectively while maintaining the quality, security, and compliance standards of the project.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Pull Request Process](#pull-request-process)
- [Documentation Standards](#documentation-standards)
- [Security Guidelines](#security-guidelines)
- [Branching Strategy](#branching-strategy)
- [Commit Message Guidelines](#commit-message-guidelines)

---

## Code of Conduct

All contributors are expected to:

- Be respectful and professional in all interactions
- Protect confidential, sensitive, and NERC CIP classified information — **never commit secrets, credentials, or sensitive operational data**
- Report security vulnerabilities privately to the project team (do not create public issues for security vulnerabilities)
- Comply with the organisation's information security policy and this project's governance framework

---

## Getting Started

### Prerequisites

- Microsoft 365 E3/E5 developer licence or access to a dev/test M365 tenant
- Node.js 18+ (for SPFx development)
- SharePoint Framework (SPFx) toolchain:
  ```bash
  npm install -g yo @microsoft/generator-sharepoint
  ```
- Git 2.30+
- Access to the project Azure DevOps or GitHub repository

### Development Environment Setup

1. **Fork** the repository (external contributors) or create a **feature branch** (internal contributors)
2. Clone the repository:
   ```bash
   git clone https://github.com/PurviGandhi0/ecm.git
   cd ecm
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Configure your development M365 tenant connection:
   ```bash
   cp .env.example .env
   # Edit .env with your dev tenant values
   ```

---

## How to Contribute

### Documentation Changes

- All documentation lives in the `docs/` directory
- Follow the [Documentation Standards](#documentation-standards) below
- For minor corrections (typos, broken links), you may open a PR directly
- For significant changes to architecture, governance, or compliance content, open an issue first for discussion

### Feature Development (SPFx / Azure Functions / Power Platform)

1. Open an issue describing the feature or bug
2. Discuss the approach with the project team
3. Create a feature branch (see [Branching Strategy](#branching-strategy))
4. Develop and test in a development M365 tenant
5. Ensure all relevant documentation is updated
6. Open a Pull Request following the [Pull Request Process](#pull-request-process)

### Bug Reports

- Use the [Bug Report template](.github/ISSUE_TEMPLATE/bug_report.md) when opening issues
- Include steps to reproduce, expected behaviour, actual behaviour, and environment details
- Do **not** include sensitive data, credentials, or NERC CIP restricted information in bug reports

### Feature Requests

- Use the [Feature Request template](.github/ISSUE_TEMPLATE/feature_request.md)
- Describe the business need and which ECM use case it addresses
- Reference the relevant documentation section if applicable

---

## Pull Request Process

1. **Ensure your branch is up to date** with the `main` branch before raising a PR
2. **Complete the PR checklist** in the [Pull Request Template](.github/PULL_REQUEST_TEMPLATE.md)
3. **Link to the relevant issue** using `Closes #<issue-number>`
4. **Request review** from at least one project team member
5. **Address review comments** promptly; all reviewer comments must be resolved before merge
6. **Ensure CI checks pass** (if CI is configured)
7. **Do not merge your own PR** without at least one approval (for main branch changes)

### PR Review Criteria

| Criteria | Requirement |
|---|---|
| Documentation completeness | All changes are documented; Document Control updated |
| Security review | No credentials, secrets, or sensitive data committed |
| Compliance alignment | Changes comply with NERC CIP, ISO 27001, GDPR as applicable |
| Mermaid diagrams | Valid and render correctly |
| Formatting | Correct Markdown formatting, headers, tables |
| Naming conventions | Files and directories follow naming conventions (see [IA doc](docs/08-information-architecture.md)) |

---

## Documentation Standards

All Markdown documentation must follow these standards:

### Structure
- **H1** (`#`): Document title only — one per document
- **H2** (`##`): Major sections
- **H3** (`###`): Sub-sections
- **H4** (`####`): Detailed sub-sections only where necessary

### Required Sections
Every document in `docs/` must include:
1. **Navigation breadcrumb** at the top
2. **Document Control table** at the bottom

### Navigation Breadcrumb Format
```markdown
**Navigation:** [🏠 README](../README.md) | [Link](other-doc.md) | ...
```

### Document Control Table Format
```markdown
## Document Control

| Version | Author | Date | Status | Reviewed By |
|---|---|---|---|---|
| 1.0 | [Your Name] | YYYY-MM-DD | Draft | Pending |
```

### Diagrams
- Use **Mermaid** for all architecture diagrams, flow diagrams, and process diagrams
- Wrap in ` ```mermaid ` code blocks
- Test diagrams render correctly (use the [Mermaid Live Editor](https://mermaid.live))

### Callout Blocks
Use for important notes, warnings, or cautions:
```markdown
> ⚠️ **Note:** Important information here.
> ℹ️ **Info:** Informational note here.
```

### Tables
- Use Markdown pipe tables with header separator rows
- Include a header row for every table
- Align columns for readability

---

## Security Guidelines

> ⚠️ **IMPORTANT:** This project manages documentation for critical infrastructure. Adhere to these security guidelines absolutely.

- **Never commit:** Passwords, API keys, connection strings, certificates, personal data, SCADA configuration data, BES asset information
- **Use `.env` files** for local development secrets — ensure `.env` is in `.gitignore`
- **Use Azure Key Vault references** for all production secrets in code
- **No NERC CIP restricted data** in any GitHub/repository content — ever
- **Report security issues** privately to the security team; do not open public GitHub issues for security vulnerabilities

---

## Branching Strategy

| Branch | Purpose | Protection |
|---|---|---|
| `main` | Production-ready code and documentation | Protected; PR + approval required |
| `develop` | Integration branch for features | PR required |
| `feature/[issue-number]-[short-description]` | Feature development | None |
| `bugfix/[issue-number]-[short-description]` | Bug fixes | None |
| `docs/[topic]` | Documentation-only changes | None |
| `hotfix/[issue-number]-[description]` | Critical production fixes | PR + approval required |

### Examples
```
feature/42-viva-topics-configuration
bugfix/57-search-indexer-failure
docs/update-security-architecture
hotfix/63-nerc-cip-label-policy
```

---

## Commit Message Guidelines

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <short description>

[optional body]

[optional footer: Closes #<issue-number>]
```

### Types

| Type | Usage |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `docs` | Documentation changes only |
| `style` | Formatting changes (no logic changes) |
| `refactor` | Code refactoring |
| `test` | Adding or updating tests |
| `chore` | Build, tooling, dependency updates |
| `security` | Security-related changes |

### Examples

```
feat(search): add semantic search configuration for Azure AI Search
fix(workflows): correct document approval flow routing for multi-approver scenarios
docs(governance): update RACI matrix with new Data Protection Officer role
security(labels): add NERC CIP Restricted auto-labelling policy
```

---

## Questions?

Contact the ECM project team via:
- **Teams channel:** `ECM-Programme → General`
- **SharePoint:** ECM Programme site → Contacts page
- **GitHub Issues:** Open an issue with label `question`

---

*Thank you for contributing to the ECM System!*
