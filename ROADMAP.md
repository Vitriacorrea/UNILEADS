# Roadmap

## Plano 1.0

- [x] Sprint 01 — diagnóstico estático e levantamento inicial de requisitos.
- [x] Sprint 02 — inventário e proposta de classificação das abas.
- [x] Sprint 03 — protótipo local de central de auditoria.
- [ ] Homologar a navegação e a central em ambiente isolado.
- [x] Sprint 04 — candidata local para consistência de importações, isolamento de fontes e elegibilidade; 33 verificações locais aprovadas.
- [ ] Homologar a candidata S04 em ambiente isolado; revisar demais CRMs e critérios de prioridade.
- [x] Sprint 05 — candidata local de navegação gerencial e consulta individual somente leitura; 28 verificações locais e 33 de regressão aprovadas.
- [ ] Homologar consulta S05, revisar indicadores e concluir redesign dos dashboards.
- [x] Integrar protótipos de navegação e auditoria na candidata S06.
- [x] Executar regressões locais S02–S05 e testes de integração S06: 104 verificações aprovadas.
- [x] Preparar laboratório de leitura isolado e validar 14 verificações locais, incluindo 8 cenários do checklist.
- [ ] Converter fixture sintética, vincular laboratório e executar checklist real no Apps Script.
- [ ] Testar rotinas completas somente em ambiente institucional autorizado.
- [ ] Revisar escopos, gatilhos, propriedades, desempenho, indicadores e plano de rollback.
- [ ] Sprint 06 — testes de regressão e homologação integrada.
- [ ] Sprint 07 — release 1.0, documentação definitiva e plano de rollback.
- [ ] Sprint 08 — portfólio anonimizado, demonstração e métricas autorizadas.

Os itens marcados representam somente as entregas descritas, não a implantação das respectivas funcionalidades.

## Prioridade imediata
- [ ] Homologar integralmente RC12.5 e agendamentos.
- [ ] Confirmar menu, importações, backups e navegação.
- [ ] Revisar dependências de abas antes de qualquer exclusão.

## Evolução
- [ ] Redesign integral dos dashboards, incluindo os sem gráficos nativos.
- [ ] Filtros de período e colaborador, qualidade e complexidade de atendimento.
- [ ] Integração SLA, tarefas, produtividade e histórico.
- [ ] Horas de extensão e conciliação acadêmica.
- [ ] Conciliação segura de identidades e conversão comercial por coorte.
- [ ] Staging de importações, rollback e controle de retenção de backups.
- [ ] Revisar gatilhos, concorrência e limites de execução.
- [ ] Consolidar manuais, treinamento e testes de regressão.
- [ ] Revisão de privacidade e autorização antes de eventual publicação pública.

Não publicar métricas institucionais reais como demonstração.

## Preparação de release S07
- [x] Prototipar priorização de alertas com critérios configuráveis e 19 verificações locais.
- [x] Documentar gates de aceite e plano de rollback.
- [ ] Aprovar critérios de prioridade, validar identidade e conciliar histórico antes de integrar.
- [ ] Demonstrar rollback em ambiente autorizado e obter aceite explícito antes da implantação.

## S08 — Arquitetura e painel experimental
- [x] Separar cinco partes da S06 e comprovar reconstrução idêntica.
- [x] Prototipar painel agregado de leitura e atualizar laboratório sintético.
- [x] Executar 24 novas verificações e repetir 104 verificações S06.
- [ ] Homologar laboratório no Apps Script e validar métricas oficiais e categorias em ambiente autorizado.
- [ ] Refatorar legado por domínio, revisar dependências e validar ordem de inicialização.

## S09 — Reconciliação comercial
- [x] Revisar consistência dos snapshots e mapear divergências de classificação, calendário e contagens.
- [x] Prototipar validação por código e limites semestrais; 24 verificações locais aprovadas.
- [ ] Criar fixture comercial de elegibilidade e reconciliar registros brutos, incluindo exclusões, datas, duplicidades e eventos concorrentes.
- [ ] Validar classificação, período e atualidade das fontes; homologar e integrar ao dashboard.

## S10 — Elegibilidade comercial
- [x] Implementar motor puro experimental com motivos por registro e atribuição separada por evento e período.
- [x] Executar 42 verificações sintéticas e 12 comparações com o algoritmo legado.
- [ ] Aprovar mudanças deliberadas, validar campos oficiais e conciliar apuração em ambiente autorizado.
- [ ] Integrar motor S10 e reconciliação S09, substituir regras duplicadas após regressão e homologar.

## S11 — Refatoração incremental
- [x] Centralizar seis funções puras e preservar contratos de compatibilidade.
- [x] Reexecutar 170 verificações de regressão e 15 grupos diferenciais.
- [ ] Auditar consumidores com políticas distintas e aprovar migração comercial.
- [ ] Integrar S07/S08 e fluxo de validação comercial em laboratório; homologar antes de qualquer release.
