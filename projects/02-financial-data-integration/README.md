# Financial Data Integration

[Português](README.pt-BR.md)

**Status:** Imports previously reported successful; incremental improvements under validation.

## 1. Objective

Transfer daily financial records from Excel to Google Sheets.

## 2. Operational problem

Manual copying and repeated imports can introduce inconsistencies.

## 3. Architecture

OneDrive workbook → Graph API → date-based selection → transformation → destination sheets and import control.

## 4. n8n nodes

Manual Trigger, Set and HTTP Request in incremental test; destination integration in broader workflow.

## 5. Integrations

Microsoft Graph, OneDrive, Excel, Google Sheets, n8n.

## 6. Custom logic

OAuth2 HTTP requests and date expressions; previous-day selection in local timezone.

## 7. Input, processing, validation and output

Approved improvements: import only closed days, prevent duplicates, reconcile daily totals and handle year transition.

## 8. Errors and security

Read-only incremental testing; validate dates, totals and import history before scheduling.

## 9. Results and evidence

Successful imports reported during project work; no quantified efficiency metric.

## 10. Future AI opportunities

Future: anomaly detection and AI-assisted categorization.
