# Sales Integration

[Português](README.pt-BR.md)

**Status:** Receipt parsing prototype; end-to-end integration not verified.

## 1. Objective

Integrate ERP sales with a commercial application.

## 2. Operational problem

Manual entry and confusion between sales consultant and payment operator.

## 3. Architecture

Receipt lookup → PDF validation → text extraction → consultant identification; future product mapping and destination write.

## 4. n8n nodes

Manual Trigger, Code, HTTP Request, Convert to File and Extract from File in test workflow.

## 5. Integrations

ERP REST API, PDF, JavaScript, n8n; Lovable as intended destination.

## 6. Custom logic

Authenticated GET, Base64 PDF signature check, regular expressions and name normalization.

## 7. Input, processing, validation and output

Validate receipt identity and unambiguous responsible consultant; product-to-brand mapping and combined payment rules planned.

## 8. Errors and security

Reject ambiguous or missing consultant; test is non-writing and excludes real personal data from publication.

## 9. Results and evidence

Prototype prepared; actual consultant test result and destination write not confirmed.

## 10. Future AI opportunities

Future: AI-assisted classification of unmatched products.
