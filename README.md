# UNILEADS

Sistema integrado de gestão educacional e inteligência operacional, desenvolvido com JavaScript, Google Apps Script e Google Sheets.

> Case de portfólio. Documentação anonimizada, sem dados de estudantes, credenciais ou acesso ao ambiente de produção. Versão de referência: RC2 (candidata à produção).

## Problema
Processos comerciais, acadêmicos e administrativos distribuídos entre relatórios, controles e históricos dificultavam a priorização de atividades, a rastreabilidade e a análise gerencial.

## Solução
Centralização das fontes, validação de dados, CRMs especializados, filas de trabalho, indicadores, tarefas, agendas, SLA e manuais operacionais.

| Domínio | Entregas |
|---|---|
| Comercial | Leads, matrículas, metas, pré-análise e pós-venda |
| Acadêmico | Obrigações, avaliações, extensão e agenda |
| Retenção | Recuperação, fidelização, evasões e alertas |
| Administração | Tarefas, SLA, produtividade e convênios |
| Governança | Auditorias, importações, backups e históricos |

## Arquitetura
```mermaid
flowchart LR
 A[Relatórios oficiais] --> B[Bases RAW]
 B --> C[Auditoria]
 C --> D[CRMs e filas]
 C --> E[Indicadores]
 D --> F[Tarefas e agenda]
 E --> G[Dashboards]
 D --> H[Históricos]
```

## Documentação
- [Arquitetura](docs/arquitetura.md)
- [Funcionalidades](docs/funcionalidades.md)
- [Regras de negócio](docs/regras-de-negocio.md)
- [Estrutura de dados](docs/estrutura-de-dados.md)
- [Manual operacional](docs/manual-operacional.md)
- [Instalação](docs/instalacao.md)
- [Automações](docs/automacoes.md)
- [Testes e homologação](docs/testes-e-homologacao.md)
- [Identidade visual](docs/identidade-visual.md)
- [Privacidade](PRIVACY.md)
- [Evolução](CHANGELOG.md)
- [Roadmap](ROADMAP.md)
- [Exemplo sintético](examples/atendimentos.csv)

## Estado
Módulos de gestão e bases RAW desenvolvidos incrementalmente e homologados pela operadora em diversos ciclos. RC2 reorganiza o menu; a homologação integral de produção e o redesign completo ainda são pendências. Não há neste repositório código de produção nem dados reais. Não é um produto oficial da instituição.
