# UNILEADS

Sistema integrado de gestão educacional e inteligência operacional, desenvolvido com JavaScript, Google Apps Script e Google Sheets.

> Case de portfólio. Documentação anonimizada, sem dados de estudantes, credenciais ou acesso ao ambiente de produção. Evolução 1.0: candidata interna S11, laboratório de conciliação H08-B2 e demonstração pública S16. A versão 1.0 permanece bloqueada.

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

## Explore o case
- [Case técnico e evidências](docs/case-portfolio.md)
- [Demo interativa com dados fictícios](examples/demo-s16.html) — baixe o HTML e abra no navegador; não depende do Apps Script.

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

## Evolução do projeto
As 16 sprints de desenvolvimento e consolidação do case possuem entregáveis documentados. S11 é a candidata interna; S12 integra os protótipos de leitura em laboratório; S13 mapeia divergências; S14 prepara homologação; S15 valida recuperação local de artefatos; S16 disponibiliza o case e a demonstração independente com 11 verificações executadas no Chromium.

Na H08-B2, foram testadas prévias dos CRMs e a planilha sintética foi verificada no Google Sheets. A homologação do Apps Script, as rotinas de escrita, as integrações operacionais, a migração autorizada e a medição de impacto seguem pendentes. A versão 1.0 não está liberada. Não houve atualização em produção nas sprints de reestruturação. Este projeto possui apoio de IA e não é um produto oficial da instituição. Este repositório público não contém código de produção ou dados reais.
