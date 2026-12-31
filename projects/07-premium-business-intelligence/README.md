# Premium Business Intelligence

**Full-stack business management and analytics platform** · Created and developed by Maria Moura using Lovable (AI-assisted development).

[Português (BR)](README.pt-BR.md) · [Portfolio](../../README.md)

## 1. Project overview
An internal web application designed to consolidate commercial performance, financial operations, Personal Class management and human resources into a unified environment for multiple business units.

## 2. Operational problem
Sales, goals, payments, student cycles and payroll involve different data sources and business rules. The project addresses fragmented workflows by providing consistent interfaces, structured records, consolidated views and reporting.

## 3. My contribution
I conceived and developed the system end to end using Lovable, defining requirements, business rules, application modules and operational workflows. The development approach combines domain expertise, iterative AI-assisted implementation and technical validation.

## 4. Functional scope
| Module | Responsibilities evidenced in the project |
|---|---|
| Business intelligence | Consolidated commercial indicators, period filters and dashboards |
| Commercial | Sales records, targets, commissions, installments and commercial quality |
| Financial operations | Payment tracking, queries and reports |
| Personal Class | Student records, installment cycles, professional transfers, monthly closings and student status management |
| Human resources | Employee records, time/class tracking, payroll calculations, discounts, receipts and exports |
| Administration | Authentication, permissions, synchronization, backup and error-history components |

## 5. Architecture and data flow
This conceptual diagram summarizes the application layers; it does not represent a verified deployment topology.

```mermaid
flowchart TD
    A[Authorized user] --> B[React application and dashboards]
    B --> C[Domain rules and validation]
    C --> D[Data access and persistence]
    D --> E[(Structured business records)]
    E --> F[Aggregations and calculations]
    F --> G[Dashboards and reports]
    C --> H[Exception handling and review]
```

Data enters through operational forms and import components. Domain-specific rules organize records, calculations and reporting; persistence and synchronization components support the application state. Results are presented through filtered dashboards, operational screens and export components.

## 6. Technical stack
| Layer | Technologies identified in the source repository |
|---|---|
| Application | Lovable, React, TypeScript, TanStack Start and Router |
| UI and visualization | Tailwind CSS, Radix UI, Recharts |
| Data and state | Supabase client, Drizzle ORM and migrations, TanStack Query, Zustand |
| Forms and validation | React Hook Form, Zod |
| Reporting | ExcelJS, XLSX, jsPDF, JSZip |
| Development | Vite, ESLint, source-controlled application files |

## 7. Business logic and engineering
The source tree contains dedicated rule and calculation modules for Personal Class and payroll, sales persistence and aggregation, permission checks, import/export and synchronization. The project also contains automated test files covering permissions, calculations, commercial totals and data persistence. Test execution and coverage were not independently verified for this portfolio review.

## 8. Security and reliability
Authentication middleware, permission-related components, backup and error-history features are present in the source tree. Their existence does not constitute a complete security audit. This public case study excludes production code, private URLs, personal data, credentials and real financial records.

## 9. Results and maturity
A published application and a structured multi-module codebase are confirmed. The application combines operational records, calculations and reporting in one environment. Module-by-module production acceptance and quantified savings have not been independently verified. Integration with the ERP through n8n is documented separately as a development project, not as an established production capability.

## 10. Future opportunities
- Expand validated ERP data integration and operational monitoring.
- Introduce AI-assisted exception classification and anomaly detection.
- Develop natural-language queries over authorized, aggregated business indicators.
- Measure operational time savings and data-quality improvements, retaining human review for financial and payroll decisions.

---
*Public technical case study; proprietary implementation and business records remain private.*
