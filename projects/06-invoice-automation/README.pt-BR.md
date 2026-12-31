# Monitoramento de notas fiscais

[English](README.md)

**Status:** Planejado; nenhum workflow implementado verificado.

## 1. Objetivo

Identificar parcelas que exigem revisão de emissão fiscal.

## 2. Problema operacional

Cruzamento manual de recebíveis e consulta fiscal exigem buscas repetidas.

## 3. Arquitetura

Proposta: parcelas conciliadas → consulta fiscal → comparação → relatório de pendências → revisão manual.

## 4. Nós n8n

Nós n8n propostos: HTTP Request, Code, IF e Google Sheets; não implementados.

## 5. Integrações

API de consulta fiscal do ERP e Google Sheets previstos.

## 6. Lógica personalizada

Proposta de GET autenticado, paginação e cruzamento determinístico.

## 7. Entrada, processamento, validação e saída

Comparar parcelas elegíveis com notas existentes; sinalizar ausências ou incertezas para revisão.

## 8. Erros e segurança

Primeiro somente leitura; evitar emissão duplicada; validar elegibilidade fiscal com responsáveis.

## 9. Resultados e evidências

Conceito e requisito de relatório definidos; sem execução ou economia alegadas.

## 10. Possibilidades futuras com IA

Futuro: priorização assistida por IA, sem decisões fiscais autônomas.
