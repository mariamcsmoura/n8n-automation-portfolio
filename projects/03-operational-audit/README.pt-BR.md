# Auditoria operacional

[English](README.md)

**Status:** Execução relatada; workflow completo não verificado independentemente.

## 1. Objetivo

Automatizar extração e organização de registros de auditoria operacional.

## 2. Problema operacional

Extração e distribuição manuais consomem esforço operacional.

## 3. Arquitetura

Extração via navegador → webhook → normalização → roteamento por avaliador e cruzamento de pacotes → planilhas.

## 4. Nós n8n

Desenho relatado: Webhook, Code, Switch e Google Sheets Append or Update Row.

## 5. Integrações

Playwright, JavaScript, n8n, Google Sheets.

## 6. Lógica personalizada

Automação de navegador extrai registros; JavaScript normaliza nomes e roteia registros.

## 7. Entrada, processamento, validação e saída

Usar identificador de auditoria para atualização; registrar avaliador desconhecido; cruzar atendimentos e pacotes.

## 8. Erros e segurança

Falhas de login e conexão exigem tratamento; proteger sessões de navegador e acesso ao webhook.

## 9. Resultados e evidências

Extração e separação por avaliador relatadas como bem-sucedidas; sem economia medida.

## 10. Possibilidades futuras com IA

Futuro: priorização de auditorias com IA.
