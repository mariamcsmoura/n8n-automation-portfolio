# Integração do diário financeiro

[English](README.md)

**Status:** Importações anteriormente relatadas como bem-sucedidas; melhorias incrementais em validação.

## 1. Objetivo

Transferir lançamentos financeiros diários do Excel ao Google Sheets.

## 2. Problema operacional

Cópia manual e reimportações podem gerar inconsistências.

## 3. Arquitetura

Arquivo OneDrive → API Graph → seleção por data → transformação → abas de destino e controle de importação.

## 4. Nós n8n

Manual Trigger, Set e HTTP Request no teste incremental; integração de destino no fluxo mais amplo.

## 5. Integrações

Microsoft Graph, OneDrive, Excel, Google Sheets, n8n.

## 6. Lógica personalizada

Requisições HTTP OAuth2 e expressões de data; seleção do dia anterior no fuso local.

## 7. Entrada, processamento, validação e saída

Melhorias aprovadas: importar apenas dias fechados, evitar duplicidades, conferir totais diários e tratar mudança de ano.

## 8. Erros e segurança

Teste incremental somente leitura; validar datas, totais e histórico antes do agendamento.

## 9. Resultados e evidências

Importações bem-sucedidas relatadas durante o projeto; sem indicador quantitativo de eficiência.

## 10. Possibilidades futuras com IA

Futuro: detecção de anomalias e categorização assistida por IA.
