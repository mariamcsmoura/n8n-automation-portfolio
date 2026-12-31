# Invoice Monitoring

[Português](README.pt-BR.md)

**Status:** Planned; no implemented workflow verified.

## 1. Objective

Identify installments requiring invoice review.

## 2. Operational problem

Manual receipt matching and invoice lookup require repeated searches.

## 3. Architecture

Proposed: reconciled installments → invoice lookup → comparison → pending report → manual review.

## 4. n8n nodes

Proposed n8n HTTP Request, Code, IF and Google Sheets; not implemented.

## 5. Integrations

ERP invoice consultation API and Google Sheets proposed.

## 6. Custom logic

Proposed authenticated GET requests, pagination and deterministic matching.

## 7. Input, processing, validation and output

Compare eligible installments with existing invoices; flag missing or uncertain records for review.

## 8. Errors and security

Read-only first; avoid duplicate issuance; validate fiscal eligibility with responsible staff.

## 9. Results and evidence

Concept and reporting requirement defined; no execution or savings claimed.

## 10. Future AI opportunities

Future: AI-assisted prioritization, not autonomous fiscal decisions.
