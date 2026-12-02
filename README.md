# UNILEADS

Sistema integrado de gestão educacional e inteligência operacional, desenvolvido com JavaScript, Google Apps Script e Google Sheets.

> Case de portfólio. Documentação anonimizada, sem dados de estudantes, credenciais ou acesso ao ambiente de produção. Versão de referência: RC12.5 (candidata em revisão); evolução 1.0 em desenvolvimento.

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

## Processo de engenharia

O desenvolvimento combina levantamento de requisitos, regras de negócio, análise de dependências, planejamento por sprints, testes locais e homologação em ambiente separado. As entregas públicas são sintetizadas e não contêm código de produção, dados de estudantes ou acesso aos sistemas internos.

## Estado
Módulos de gestão e bases RAW desenvolvidos incrementalmente. A RC12.5 é a referência interna para a reestruturação 1.0. As seis primeiras sprints incluem diagnóstico estático, inventário de abas, proposta de navegação, protótipo de central de auditoria, candidata local de consistência de importações e elegibilidade e interface de consulta integrada somente leitura. A Sprint 06 integra os protótipos em uma candidata única com 104 verificações locais aprovadas e fixture sintética para testes de interface. A homologação em ambiente real ainda está pendente. A Sprint 04 possui 33 verificações locais aprovadas, com infraestrutura simulada; não corresponde a homologação do sistema completo. A homologação integrada, a implantação e a medição de impacto continuam pendentes. Não há neste repositório código de produção nem dados reais. Não é um produto oficial da instituição.
