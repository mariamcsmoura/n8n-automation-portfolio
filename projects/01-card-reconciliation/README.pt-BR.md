# Conciliação de cartões

[English](README.md)

**Status:** Protótipo implementado; baixa e implantação exigem validação.

## 1. Objetivo

Conciliar parcelas de cartão com recebíveis do ERP.

## 2. Problema operacional

O cruzamento manual de extratos é repetitivo e sujeito a erros.

## 3. Arquitetura

Extrato XLSX → extração → normalização → consulta ERP → pareamento → auditoria → relatório.

## 4. Nós n8n

Form Trigger, Extract from File, Code e HTTP Request; integrações de relatório.

## 5. Integrações

API REST do ERP, Google Sheets, Gmail, n8n.

## 6. Lógica personalizada

JavaScript normaliza autorização e valores em centavos inteiros; HTTP consulta recebíveis.

## 7. Entrada, processamento, validação e saída

Cruzar autorização e valor da parcela com tolerância de um centavo; separar cancelamentos e duplicidades; reportar exceções.

## 8. Erros e segurança

Auditoria pré-baixa, validação de escopo e requisições autenticadas. Baixa em produção exige aprovação separada; não publicar exports brutos.

## 9. Resultados e evidências

Lógica de cruzamento e relatório desenvolvida; sem alegação de economia medida ou baixa em produção comprovada.

## 10. Possibilidades futuras com IA

Futuro: classificação de exceções com IA e aprovação humana.
