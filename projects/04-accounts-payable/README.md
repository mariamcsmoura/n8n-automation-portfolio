# Accounts Payable Automation

[Português](README.pt-BR.md)

**Status:** In development; production writes not verified.

## 1. Objective

Convert expense records into ERP payable entries.

## 2. Operational problem

Manual re-entry requires repeated classification and validation.

## 3. Architecture

Proposed: financial diary → category mapping → supplier and account validation → ERP entry → settlement confirmation.

## 4. n8n nodes

Proposed n8n nodes: spreadsheet reading, Code, IF and HTTP Request; exact workflow not verified.

## 5. Integrations

Excel, Google Sheets, ERP REST API, n8n.

## 6. Custom logic

Proposed JavaScript category matching and authenticated API requests; write endpoints require validation.

## 7. Input, processing, validation and output

Approved rules: expenses only, category equivalence, business-unit cost center, existing supplier, bank payment, receipt document, payment-date due date and duplicate prevention.

## 8. Errors and security

Block missing mappings and suppliers; confirm settlement and validate competency date before production.

## 9. Results and evidence

Business rules defined; no verified automated posting or savings.

## 10. Future AI opportunities

Future: AI-assisted classification suggestions with approval.
