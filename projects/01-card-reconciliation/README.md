# Credit Card Reconciliation

[Português](README.pt-BR.md)

**Status:** Prototype implemented; settlement and deployment require validation.

## 1. Objective

Reconcile card installments against ERP receivables.

## 2. Operational problem

Manual matching of statements is repetitive and error-prone.

## 3. Architecture

XLSX statement → extraction → normalization → ERP lookup → matching → audit → report.

## 4. n8n nodes

Form Trigger, Extract from File, Code and HTTP Request; reporting integrations.

## 5. Integrations

ERP REST API, Google Sheets, Gmail, n8n.

## 6. Custom logic

JavaScript normalizes authorization and amounts in integer cents; HTTP reads receivables.

## 7. Input, processing, validation and output

Match authorization and installment amount with one-cent tolerance; separate cancellations and duplicates; report exceptions.

## 8. Errors and security

Pre-settlement audit, scope checks and authenticated requests. Production settlement must be separately approved; never publish raw exports.

## 9. Results and evidence

Matching and reporting logic developed; no measured time savings or verified production settlement claimed.

## 10. Future AI opportunities

Future: AI-assisted exception classification, with human approval.
