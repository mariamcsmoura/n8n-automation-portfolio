# Automação de contas a pagar

[English](README.md)

**Status:** Em desenvolvimento; gravações em produção não verificadas.

## 1. Objetivo

Converter registros de despesas em títulos a pagar no ERP.

## 2. Problema operacional

Redigitação manual exige classificação e validação repetidas.

## 3. Arquitetura

Proposta: diário financeiro → mapeamento de categorias → validação de fornecedor e conta → título ERP → confirmação de quitação.

## 4. Nós n8n

Nós n8n propostos: leitura de planilha, Code, IF e HTTP Request; workflow exato não verificado.

## 5. Integrações

Excel, Google Sheets, API REST do ERP, n8n.

## 6. Lógica personalizada

Proposta de correspondência de categorias em JavaScript e requisições autenticadas; endpoints de escrita exigem validação.

## 7. Entrada, processamento, validação e saída

Regras aprovadas: somente saídas, equivalência de categorias, centro de custo por unidade, fornecedor existente, pagamento bancário, documento recibo, vencimento na data do pagamento e prevenção de duplicidade.

## 8. Erros e segurança

Bloquear mapeamentos e fornecedores ausentes; confirmar quitação e validar competência antes da produção.

## 9. Resultados e evidências

Regras de negócio definidas; sem lançamento automático ou economia comprovados.

## 10. Possibilidades futuras com IA

Futuro: sugestões de classificação por IA com aprovação.
