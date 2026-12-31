# Operational Auditing

[Português](README.pt-BR.md)

**Status:** Execution reported; full workflow not independently verified.

## 1. Objective

Automate extraction and organization of operational audit records.

## 2. Operational problem

Manual extraction and distribution consume operational effort.

## 3. Architecture

Browser extraction → webhook → normalization → evaluator routing and package cross-check → spreadsheets.

## 4. n8n nodes

Reported design: Webhook, Code, Switch and Google Sheets Append or Update Row.

## 5. Integrations

Playwright, JavaScript, n8n, Google Sheets.

## 6. Custom logic

Browser automation extracts records; JavaScript normalizes names and routes records.

## 7. Input, processing, validation and output

Use audit identifier for updates; log unknown evaluator; compare service records against packages.

## 8. Errors and security

Login and connectivity failures require handling; protect browser sessions and webhook access.

## 9. Results and evidence

Successful extraction and evaluator separation reported; no measured savings.

## 10. Future AI opportunities

Future: AI-assisted audit prioritization.
