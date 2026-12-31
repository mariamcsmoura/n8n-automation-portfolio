# Integração comercial

[English](README.md)

**Status:** Protótipo de leitura de recibo; integração ponta a ponta não verificada.

## 1. Objetivo

Integrar vendas do ERP a uma aplicação comercial.

## 2. Problema operacional

Digitação manual e confusão entre consultor da venda e operador do pagamento.

## 3. Arquitetura

Consulta de recibo → validação PDF → extração de texto → identificação do consultor; futuro mapeamento de produto e gravação no destino.

## 4. Nós n8n

Manual Trigger, Code, HTTP Request, Convert to File e Extract from File no workflow de teste.

## 5. Integrações

API REST do ERP, PDF, JavaScript, n8n; Lovable como destino previsto.

## 6. Lógica personalizada

GET autenticado, verificação de assinatura PDF em Base64, expressões regulares e normalização de nomes.

## 7. Entrada, processamento, validação e saída

Validar identidade do recibo e consultor responsável inequívoco; mapeamento produto-marca e regras de pagamento combinado previstos.

## 8. Erros e segurança

Rejeitar consultor ambíguo ou ausente; teste sem gravação e sem dados pessoais reais na publicação.

## 9. Resultados e evidências

Protótipo preparado; resultado real do teste de consultor e gravação no destino não confirmados.

## 10. Possibilidades futuras com IA

Futuro: classificação assistida por IA de produtos sem equivalência.
