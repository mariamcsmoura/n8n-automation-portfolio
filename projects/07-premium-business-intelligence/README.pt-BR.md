# Premium Business Intelligence

**Sistema full-stack de gestão empresarial e inteligência de negócios** · Idealizado e desenvolvido por Maria Moura com Lovable (desenvolvimento assistido por IA).

[English](README.md) · [Portfólio](../../README.pt-BR.md)

## 1. Visão geral e objetivo
Aplicação web interna desenvolvida para consolidar o desempenho comercial, operações financeiras, gestão de Personal Class e recursos humanos em um ambiente integrado para múltiplas unidades de negócio.

## 2. Problema operacional
Vendas, metas, pagamentos, ciclos de alunos e folha de pagamento envolvem diferentes fontes de dados e regras de negócio. O projeto busca reduzir a fragmentação dessas rotinas por meio de interfaces consistentes, registros estruturados, visões consolidadas e relatórios.

## 3. Minha contribuição
Idealizei e desenvolvi o sistema de ponta a ponta utilizando Lovable, definindo requisitos, regras de negócio, módulos e fluxos operacionais. A metodologia combina conhecimento dos processos empresariais, desenvolvimento iterativo assistido por inteligência artificial e validação técnica.

## 4. Escopo funcional
| Módulo | Responsabilidades identificadas no projeto |
|---|---|
| Business intelligence | Indicadores comerciais consolidados, filtros por período e dashboards |
| Comercial | Registro de vendas, metas, comissões, parcelamentos e qualidade comercial |
| Financeiro | Controle de pagamentos, consultas e relatórios |
| Personal Class | Cadastro de alunos, ciclos de parcelas, repasses a profissionais, fechamentos mensais e gestão de status |
| Recursos humanos | Cadastro de colaboradores, controle de ponto/aulas, cálculos de folha, descontos, recibos e exportações |
| Administração | Autenticação, permissões, componentes de sincronização, backup e histórico de erros |

## 5. Arquitetura e fluxo de dados
O diagrama apresenta as camadas conceituais da aplicação, não uma topologia de implantação auditada.

```mermaid
flowchart TD
    A[Usuário autorizado] --> B[Aplicação React e dashboards]
    B --> C[Regras de negócio e validação]
    C --> D[Acesso e persistência de dados]
    D --> E[(Registros empresariais estruturados)]
    E --> F[Agregações e cálculos]
    F --> G[Dashboards e relatórios]
    C --> H[Tratamento de exceções e revisão]
```

A entrada ocorre por formulários operacionais e componentes de importação. Regras específicas organizam registros, cálculos e relatórios; componentes de persistência e sincronização sustentam o estado da aplicação. As saídas incluem painéis filtrados, telas operacionais e exportações.

## 6. Tecnologias
| Camada | Tecnologias identificadas no repositório de origem |
|---|---|
| Aplicação | Lovable, React, TypeScript, TanStack Start e Router |
| Interface e visualização | Tailwind CSS, Radix UI, Recharts |
| Dados e estado | Cliente Supabase, Drizzle ORM e migrações, TanStack Query, Zustand |
| Formulários e validação | React Hook Form, Zod |
| Relatórios | ExcelJS, XLSX, jsPDF, JSZip |
| Desenvolvimento | Vite, ESLint, arquivos de aplicação versionados |

## 7. Regras de negócio e implementação
A estrutura de código inclui módulos específicos de regras e cálculos de Personal Class e folha, persistência e agregação de vendas, verificações de permissões, importação/exportação e sincronização. Também existem arquivos de testes automatizados de permissões, cálculos, totais comerciais e persistência. A execução e cobertura dos testes não foram verificadas independentemente nesta análise.

## 8. Segurança e tratamento de erros
Foram identificados middleware de autenticação, componentes relacionados a permissões, backup e histórico de erros. A presença desses recursos não equivale a uma auditoria completa de segurança. Esta documentação pública não inclui código de produção, URLs privadas, credenciais, dados pessoais ou registros financeiros reais.

## 9. Resultados e estágio
Foi confirmada uma aplicação publicada e uma estrutura de código organizada em múltiplos módulos. A solução reúne registros operacionais, cálculos e relatórios num mesmo ambiente. A homologação de cada módulo em produção e os ganhos quantitativos ainda não foram verificados independentemente. A integração com o ERP via n8n é documentada separadamente como projeto em desenvolvimento, e não como integração produtiva comprovada.

## 10. Expansões futuras
- Ampliar a integração validada de dados do ERP e o monitoramento operacional.
- Explorar classificação de exceções e identificação de anomalias assistidas por IA.
- Possibilitar consultas em linguagem natural sobre indicadores agregados e autorizados.
- Medir ganhos de tempo e qualidade de dados, mantendo revisão humana em decisões financeiras e de folha.

---
*Estudo de caso técnico público; implementação proprietária e registros empresariais permanecem privados.*
