# Maria Moura | Automation & Systems Integration

**Business Intelligence · Application Development · Process Automation · Data Integration**

[Português (BR)](README.pt-BR.md) · [Project index](PROJECTS.md) · [Security & privacy](SECURITY.md)

## About this portfolio

A technical portfolio of real-world business applications and automation projects designed to improve data integrity, reduce repetitive operational tasks, and connect business systems. Each case study describes the problem, architecture, technologies, business rules, validation mechanisms, development stage, and future opportunities.

## Featured project — Premium Business Intelligence

**Full-stack business management and analytics platform | Creator and developer: Maria Moura**

Designed and developed end to end with Lovable (AI-assisted development), the application brings together commercial dashboards, sales and performance goals, payment tracking, Personal Class management, and HR/payroll workflows.

**Technical stack:** React · TypeScript · TanStack Start · Supabase · Tailwind CSS · Recharts · Drizzle ORM

**Status:** Published application; module-level validation and quantified outcomes not independently verified.

[Explore the case study (EN)](projects/07-premium-business-intelligence/README.md) · [Documentação (PT-BR)](projects/07-premium-business-intelligence/README.pt-BR.md)

## Automation projects

| Project | Technical focus | Maturity | Documentation |
|---|---|---|---|
| Card payment reconciliation | ERP API, XLSX parsing, deterministic matching and exception reporting | Implemented components; validation ongoing | [EN](projects/01-card-reconciliation/README.md) · [PT](projects/01-card-reconciliation/README.pt-BR.md) |
| Financial data integration | Microsoft Graph, Excel, OneDrive, Google Sheets and incremental imports | Imports reported successful; incremental validation | [EN](projects/02-financial-data-integration/README.md) · [PT](projects/02-financial-data-integration/README.pt-BR.md) |
| Operational auditing | Browser automation, webhooks, data normalization and routing | Execution reported; validation ongoing | [EN](projects/03-operational-audit/README.md) · [PT](projects/03-operational-audit/README.pt-BR.md) |
| Accounts payable automation | ERP integration, category mapping and expense validation | In development | [EN](projects/04-accounts-payable/README.md) · [PT](projects/04-accounts-payable/README.pt-BR.md) |
| Sales integration | REST API, Base64 decoding, PDF parsing and business mapping | Read-only parsing prototype | [EN](projects/05-sales-integration/README.md) · [PT](projects/05-sales-integration/README.pt-BR.md) |
| Invoice monitoring | Reuse of reconciliation data, fiscal lookup and exception reporting | Pilot in development | [EN](projects/06-invoice-automation/README.md) · [PT](projects/06-invoice-automation/README.pt-BR.md) |

## Architecture approach

The diagram illustrates a common design pattern across the automation projects, rather than a single deployed workflow.

```mermaid
flowchart LR
    A[Source systems] --> B[n8n orchestration]
    B --> C[Extract and normalize]
    C --> D{Validate business rules}
    D -->|Valid| E[Reports or destination systems]
    D -->|Exception| F[Review and resolve]
```

## Technical competencies

| Area | Technologies and practices |
|---|---|
| Automation | n8n, workflow orchestration, webhooks, browser automation with Playwright |
| Development | JavaScript, JSON, expressions, PDF parsing, Base64 |
| Integration | REST APIs, HTTP requests, OAuth 2.0, bearer authentication, Microsoft Graph API |
| Data processing | Excel, OneDrive, Google Sheets, ETL, data mapping, reconciliation |
| Reliability | Input validation, duplicate prevention, exception handling, simulation and human review |
| Application development | Lovable, React, TypeScript, TanStack, Supabase, Tailwind CSS, business intelligence and dashboards |
| Application integration | ERP systems and planned n8n-to-Lovable commercial integration |

## Evidence and maturity

Implemented components, prototypes, operational reports and future plans are distinguished throughout the case studies. A workflow existing in n8n is not, by itself, proof of successful production execution. No unmeasured time savings or financial results are presented as verified outcomes.

## Security and privacy

This public repository contains documentation only. Production workflows, credentials, API tokens, personal data, private identifiers, internal URLs and real financial records are excluded. See [SECURITY.md](SECURITY.md).

## Roadmap

- Expand workflow validation and operational monitoring.
- Document verified improvements and measurable operational outcomes.
- Explore AI-assisted anomaly detection, exception classification and decision support, retaining human oversight and deterministic financial rules.

---

**Maria Moura** · Business Process Automation | Systems Integration | Financial Operations
