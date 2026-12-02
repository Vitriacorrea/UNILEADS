# Histórico de evolução

## 2026-12-02 — H08-A: consolidação da visão de leitura

- Candidata sintética de leitura integra interfaces S12, motor de elegibilidade H06-A, snapshot H06-B e painel agregado comercial/AVA. Helpers puros extraídos do legado; executor de escrita, log e canal não incorporados. ID não configurado, publicação e escrita desabilitadas.
- 25/25 novos testes no bundle; 169/169 regressões nas suítes originais S12 e H06-A/B/C/D (194 verificações parcialmente sobrepostas). Testes locais; ZIP e manifesto verificados. Matriz de integração e pacote interno arquivados privadamente.
- Pendentes: homologação visual e nativa em cópia exclusiva, catálogo institucional, integração de consumidores legados e demais CRMs, políticas adicionais, segurança global, aplicação normal e escrita ampliada. Captura sequencial não garante snapshot atômico. Release bloqueada; produção preservada.

## 2026-12-02 — H07-B: consulta nativa após restauração

- Operadora relatou retorno REVERTIDO, lado ANTES, nove eventos após reinstalação do código na cópia de recuperação. Nova comparação direta dos quatro intervalos confirma igualdade com o backup em valores, fórmulas, formatação retornada, validações e notas. Referências encadeadas e configuração regional preservadas.
- Evidência privada arquivada. Consulta nativa aprovada no cenário sintético; instalação relatada, hashes não recalculados independentemente nesta etapa. Não houve escrita na cópia restaurada. Escopos, acionadores, inspeção visual, backup fora da conta, aplicação normal e integração dos demais módulos pendentes. Release bloqueada; produção preservada.

## 2026-12-02 — H07-A: backup nativo e restauração de teste

- Criadas duas cópias independentes e privadas: backup do laboratório de escrita e restauração derivada do backup. Comparação dos quatro intervalos contratados confirma igualdade dos valores, fórmulas, formatos de célula, validações, notas e dados efetivos retornados; estrutura e configuração regional preservadas, nove eventos no diário.
- Código de restauração parametrizado exclusivamente para a cópia de teste, com alteração apenas de ID e título e verificação sintática. Plano de contingência e evidências privadas arquivados. Nenhuma execução do script restaurado; teste de consulta, escopos, acionadores, inspeção visual e verificação global pendentes.
- Cópias no mesmo Drive não equivalem a backup independente da conta. Produção e laboratório de origem não alterados. Release bloqueada.

## 2026-12-02 — H06-E: ciclo nativo de reversão concluído

- Retorno da operadora REVERTIDO confirmado por leitura direta. Valores e fórmulas dos intervalos monitorados de CRM e RAW coincidem com o backup inicial; quatro abas visíveis e marcador preservados. Nove eventos sequenciais com referências encadeadas, incluindo REVERTENDO e REVERTIDO.
- Aprovação restrita ao ciclo sintético de três células. Hashes não recalculados nesta etapa, formatação e validações não reavaliadas independentemente. Evidência privada arquivada; aplicação normal, permissões, acionadores, integridade global, cenários negativos adicionais e restauração externa pendentes. Release bloqueada.

## 2026-12-02 — H06-E: recuperação após escrita nativa

- Operadora relatou APLICADO_RECUPERADO. Leitura direta confirmou sete eventos sequenciais com referências encadeadas, três campos oficiais preenchidos e preservação dos campos manuais e da fórmula no intervalo monitorado. Tentativa intermediária bloqueada por fase não reconciliada e posteriormente reconciliada.
- Evidência privada arquivada. Hashes não recalculados nesta etapa; reversão, integridade global, permissões e backup externo pendentes. Release bloqueada.

## 2026-12-02 — H06-E: interrupção antes da escrita e reconciliação

- Resultados da operadora confirmam interrupção simulada anterior à escrita e reconciliação SEM_ESCRITA. Leitura direta limitada confirma três eventos encadeados, três campos oficiais ainda vazios, campos manuais, fórmula e fonte iguais ao baseline. SHA-256 dos dois novos eventos recalculados localmente e coincidentes; evento inicial não recalculado nesta etapa.
- Evidência privada arquivada. Próximo teste: interrupção após gravação restrita e reconciliação. Restauração, integridade global, escopos, acionadores e release pendentes. Produção não alterada.

## 2026-12-02 — H06-E: preparação nativa do plano

- Resultado fornecido pela operadora: PREPARADO, três patches. Leitura direta dos intervalos sintéticos confirma primeiro evento do diário com backup, hash do plano coincidente, campos oficiais ainda vazios, campos manuais e fórmula preservados. Evidência privada arquivada; hash do evento não revalidado independentemente nesta leitura.
- Próximo gate: simular interrupção anterior à escrita e reconciliar, antes de testar interrupção posterior. Backup integral externo, permissões e demais cenários pendentes. Release bloqueada.

## 2026-12-02 — H06-E: setup nativo e estado de referência

- Capturas da operadora e leitura direta confirmam quatro abas sintéticas, configuração regional, marcador, linha fictícia do CRM com três campos oficiais vazios, campos manuais preenchidos, fórmula de controle preservada, fonte de referência e diário sem eventos no intervalo inspecionado.
- Evidência privada arquivada. Instalação relatada pela operadora; nenhum comando de atualização executado pelo assistente. Validação de dados apenas observada na captura; escopos, acionadores e integridade global pendentes.
- Próximo gate: preparar backup e plano nativo de três patches, antes de qualquer aplicação. Release e demais módulos bloqueados.

## 2026-12-02 — H06-E: conferência pré-instalação

- Nova planilha sintética exclusiva identificada; título, marcador, localidade e fuso confirmados por leitura. Detectada divergência de nome da aba inicial, cuja correção precede o setup.
- Candidata parametrizada privadamente, anotação de escopo existente posicionada no topo do arquivo, sintaxe verificada e 28/28 testes com dublês do pacote original reexecutados. Nenhuma instalação ou escrita nativa; homologação e release pendentes.

## 2026-12-02 — H06-E: candidata de laboratório de escrita dedicado

- Executor restrito a fixture literal de uma linha comercial e três células, com guard de ID/título/marcador/abas, lock de documento, backup de intervalos e diário persistente encadeado, reconciliação de interrupções e reversão condicionada à integridade.
- 28/28 novos cenários com dublês dos serviços, regressões H06-D/C/B/A 31/37/26/55 aprovadas; 177 verificações parcialmente sobrepostas. Nenhuma execução nativa. Manifesto verificado; pacote interno arquivado privadamente.
- Diário no próprio arquivo não substitui backup externo; lock não impede edição humana, não há transação nativa atômica nem autoria autenticada. Estado divergente exige intervenção. Escopo AVA e demais módulos, restauração integral e release pendentes. Próximo gate: instalação exclusivamente em nova fixture e evidências da execução nativa. Produção preservada.

## 2026-12-02 — H06-D: integridade e reversão simulada

- Planos determinísticos com fingerprints SHA-256 das entradas contratadas, recálculo antes de aplicar em memória, proteção de campos e fórmulas, histórico encadeado com referência externa, bloqueio de replay e reversão da última operação sem sobrescrever edições posteriores.
- 31/31 novos testes locais; regressões H06-C 37/37, H06-B 26/26 e H06-A 55/55, com sobreposição parcial. Manifesto e ZIP verificados. Escopo restrito aos módulos comercial e AVA; nenhum executor nativo ou gravação.
- Histórico e backup apenas em memória, sem autenticação de autoria, persistência, lock ou transação nativa. Planos em revisão bloqueados provisoriamente; distinguir avisos importáveis de erros críticos antes da escrita. Fixture ampliada, recuperação após falhas, demais módulos e políticas adicionais pendentes. Release bloqueada; pacote interno privado.

## 2026-12-02 — H06-C: planejamento seguro de atualização de CRMs

- Prévia local de importação AVA por identidade completa do registro, prioridade operacional aprovada, adoção inequívoca de legado e preservação de campos manuais; atualização restrita de três campos oficiais do CRM comercial; verificação de autorização de recuperação por chave exata, sem presumir reabertura.
- 37/37 novos testes, 26/26 regressões H06-B e 55/55 H06-A (suítes parcialmente sobrepostas). Testes com matrizes fictícias, sem escrita nativa. Fixture anterior de leitura exige ampliação de contrato para homologação de escrita.
- Identidade de snapshots legados, validações, fórmulas de novas linhas, atuais fontes de autorização, demais CRMs, histórico, backup e rollback ainda exigem integração e homologação. Pacote interno privado; não instalar. Produção preservada e release bloqueada.

## 2026-12-02 — H06-B: consumidores comerciais em modo sombra

- Prévia compartilhada de métricas por período, aceites por evento, verba semestral e segmento de matrículas do log. Totais observados separados de totais aptos a comparação; publicação sempre desabilitada.
- 26/26 novos testes locais e 55/55 regressões H06-A, incluindo fixture sintética S14, metas duplicadas, preservação do histórico em matrizes e recálculo da análise quando a base muda. Suítes com sobreposição parcial.
- Consumidores originais permanecem intactos. Não houve gravação, homologação nativa ou migração definitiva. Pendentes: catálogo real, políticas adicionais de duplicatas idênticas e canal entre meses, funil e demais campos de planejamento, atualização de CRMs e recuperação nativa. Release bloqueada.

## 2026-12-02 — H06-A: motor candidato e comparação de atribuição

- Implementação parcial de motor puro de elegibilidade por vínculo, classificação, eventos por aceite, verba por semestre e faixas de prioridade. Adaptador experimental do consumidor por canal, sem alterar o legado.
- 55/55 testes locais aprovados, inclusive comparação com o consumidor antigo e reprodução de limitação de atribuição entre meses. Duplicatas comerciais idênticas mantidas em revisão por critério conservador, sujeito a confirmação; outras decisões de compatibilidade documentadas.
- Log, demais consumidores, catálogo real, integração AVA, escrita, integridade e restauração nativa ainda pendentes. Pacote interno arquivado privadamente. Não instalar; release bloqueada e produção preservada.

## 2026-12-02 — H05: aprovação das oito políticas de negócio

- Supervisão confirmou as duas políticas restantes de classificação comercial, eventos e verba cooperada. Matriz final 8/8 arquivada em privado, preservando a matriz parcial.
- Aprovação de negócio não equivale a verificação independente das fontes institucionais nem implementação. H06 deve integrar os consumidores legados e executar regressão, comparação por registro e testes em cópia sintética separada, com restauração testada.
- Integridade global, testes negativos adicionais, migração, homologação mutadora e restauração nativa pendentes. Release bloqueada; produção preservada.

## 2026-12-02 — H05: aprovação parcial das políticas de negócio

- Supervisão confirmou seis das oito políticas da matriz S14: elegibilidade com flag negativa, critérios compartilhados entre consumidores comerciais, revisão de dados inconsistentes, bloqueio de vínculos conflitantes, validação de identidade/datas e faixas operacionais de prioridade. Matriz de decisões arquivada em privado.
- P06 (classificação de eventos e modalidades) e P07 (classificação e período de verba) permanecem pendentes de validação das fontes de referência. Aprovação não equivale à implementação, homologação integral ou autorização de implantação. Sem alteração de produção.

## 2026-12-02 — H04: conferência de acionadores

- Captura fornecida pela operadora mostra zero acionadores instalados visíveis na conta examinada. A evidência não exclui acionadores simples no código ou acionadores instalados por outras contas.
- Revisão de configuração e evidências funcionais de leitura concluídas no escopo observado. Integridade global, testes negativos adicionais, regras de negócio, rotinas de escrita e restauração nativa permanecem pendentes.
- Próxima etapa: H05, aprovação das políticas divergentes sem alteração da produção. Release bloqueada.

## 2026-12-02 — H04: revisão de configuração e escopos

- Capturas da operadora confirmam fuso de São Paulo no projeto vinculado à fixture, V8 ativo e dois escopos OAuth (interface do contêiner e planilha atual). O segundo admite escrita, portanto não comprova isolamento somente leitura por si só.
- Painel de sete dias mostra 19 execuções, 0% de erros exibidos e um usuário; não equivale a 19 testes aprovados. Evidências privadas arquivadas com identificador do projeto ocultado.
- Tela de acionadores ainda não recebida; integridade global, testes negativos e mutadores, políticas e restauração nativa pendentes. Release bloqueada.

## 2026-12-02 — H04: reexecução integrada e detalhes de consulta

- Operadora forneceu nova saída nativa S12 após ajuste regional: seis blocos de resultados coincidem integralmente com H02, incluindo 10 indicadores de referência. Consulta expandida confirma dois vínculos distintos, três linhas brutas AVA (duas distintas), acompanhamento e recuperação sem autorização presumida.
- Duas fontes sintéticas conferidas diretamente pelo conector; evidência privada arquivada. Execução Apps Script relatada, não observada diretamente. Repetibilidade demonstrada para este cenário, não para todos os dados.
- Revisão de escopos/gatilhos, fuso do projeto, integridade global, cenários negativos e mutadores, políticas e restauração nativa continuam pendentes. Release bloqueada; nenhuma alteração em produção.

## 2026-12-02 — H04: consistência de consultas e configuração regional (parcial)

- Capturas da operadora confirmam consulta positiva com duas linhas de vínculos oficiais, três linhas brutas de alertas e registros de acompanhamento; consulta negativa apresenta zero resultados nas 11 fontes.
- Metadados nativos confirmam localidade pt_BR, fuso America/Sao_Paulo e 42 abas visíveis. Evidências privadas arquivadas.
- Pendentes: detalhes expandidos, reexecução integrada após ajuste regional, fuso do projeto Apps Script, revisão de escopos/gatilhos e verificação de integridade. Release permanece bloqueada; sem alteração em produção.

## 2026-12-02 — H03: verificação visual e funcional de leitura

- Cinco interfaces verificadas com capturas e saídas fornecidas pela operadora: visão gerencial, auditoria, gestão, ficha de consulta e navegação simulada. Evidências privadas arquivadas; links e detalhes não exercitados integralmente.
- Simulação indica redução de 42 para 20 abas visíveis (22 candidatas à ocultação); aba desconhecida preservada. Leitura posterior de metadados confirmou 42 abas ainda visíveis, sem aplicação da simulação.
- Melhoria proposta: distinção visual entre linhas, registros distintos e pessoas, filtros por estado de auditoria, resumo por vínculo e padronização de fuso. Fuso da fixture divergente detectado, sem alteração automática. Integridade de todos os valores/fórmulas, permissões, gatilhos, regras e testes mutadores pendentes. Release bloqueada.

## 2026-12-02 — H02: validação integrada nativa

- Resultado textual da operadora para o laboratório S12: 7/7 valores de referência conformes. Oito de nove fontes gerenciais legíveis, coerente com a ausência prevista de uma fonte na fixture. AVA sinaliza grupo para revisão; comparação comercial permanece experimental.
- Evidência privada arquivada. Execução relatada pela operadora, não observada diretamente pelo assistente. Resultados não equivalem a aprovação das políticas, testes negativos, integridade antes/depois ou homologação integral.
- Próximos gates: reexecução, interfaces restantes, testes negativos em ambiente isolado e revisão de escopos/gatilhos. Release bloqueada; produção preservada.

## 2026-12-02 — H01: primeiro checklist nativo de leitura

- Resultado do checklist S06-laboratorio enviado pela operadora: 8/8 verificações PASS em ambiente sintético nativo. Evidência textual arquivada privadamente; execução não observada diretamente pelo assistente.
- Validação limitada às oito condições de leitura, consulta, reconhecimento de auditorias, painéis e simulação de navegação. Não comprova integração S12, invariância de toda a planilha, permissões/gatilhos ou rotinas mutadoras.
- Próximo gate: execução do painel integrado S12 e comparação com a fixture sintética. Release 1.0 continua bloqueada; sem alteração em produção.

## 2026-12-02 — H01: ambiente sintético nativo confirmado

- Operadora converteu a fixture para Google Sheets. Conferidos tipo nativo, ID distinto de produção, 42 abas na ordem esperada, marcador de isolamento e amostras de registros fictícios.
- Bundle de laboratório configurado com o identificador privado da fixture, com verificação de sintaxe local. Identificador e código configurado permanecem privados.
- Instalação, revisão de permissões e execução dos testes no Apps Script continuam pendentes. Nenhuma alteração em produção.

## 2026-12-02 — H01: início da homologação nativa

- Regressão S12 reexecutada localmente: 20/20. Fixture XLSX comparada com a referência sintética: 42/42 abas, 361 células preenchidas, zero divergências.
- Roteiro de homologação separado por ambiente: laboratório de leitura, testes de consumidores e teste mutador posterior. Nova tentativa de conversão nativa recusada pelo conector; instalação e execução Apps Script não confirmadas.
- Próximo gate: conversão privada pelo operador e validação do ambiente sintético. Nenhuma alteração em produção; release 1.0 bloqueada.

## 2026-12-02 — S16: consolidação do portfólio

- Case técnico, apresentação em PDF, roteiro de entrevistas e demonstração independente com dados fictícios preparados. Publicação do HTML demonstrativo e do case técnico, sem código institucional.
- 11/11 verificações executadas no Chromium: deduplicação, identidade de pessoas e registros, filtros, busca, indisponibilidade, reset, layout móvel e ausência de erros JavaScript no fluxo testado.
- As 16 sprints planejadas possuem entregáveis documentados. A release 1.0 continua bloqueada por homologação nativa, aprovação de políticas, migração e restauração autorizada. Nenhuma alteração em produção; métricas de impacto operacional não validadas.

## 2026-12-02 — S15: segurança e recuperação de artefatos

- Restaurador local com validação de manifesto, tamanho, SHA-256 e caminhos, sem sobrescrever destinos existentes. 18/18 testes aprovados, incluindo arquivos adulterados, ausentes, duplicados e caminhos inseguros.
- Ensaio local recuperou 4/4 pacotes S11–S14 byte a byte, conferiu 41 hashes internos, reconstruiu a candidata S11 e verificou a estrutura do XLSX sintético de 42 abas.
- Runbook de backup, interrupção e rollback preparado. A restauração local não equivale à restauração de uma planilha nativa, dados operacionais, projeto vinculado ou gatilhos. RPO/RTO e aprovação institucional pendentes. G09 parcialmente atendido; release bloqueada.
- Nenhuma mudança em produção nem publicação de dados reais ou código interno.

## 2026-12-02 — S14: preparação da homologação funcional

- 11/11 cenários locais de atribuição por canal confirmados com dados sintéticos, incluindo duplicidade, ambiguidade e recorte mensal. Divergências legadas reproduzidas, não corrigidas.
- Regressões S12 (20/20) e S13 (25/25) reexecutadas separadamente. Matriz de 20 cenários de homologação e 8 decisões de política preparadas.
- Fixture sintética de 42 abas gerada; conversão nativa recusada pelo conector. Homologação no Apps Script, decisões de negócio, teste de restauração e migração autorizada pendentes. Nenhuma alteração em produção; código interno não publicado.

## 2026-12-02 — S13: auditoria de contratos e consumidores

- Inventário lexical de dependências comerciais e comparação reproduzível de contratos antigos e experimentais. Foram identificados dois consumidores de produtividade ainda vinculados a um predicado de elegibilidade distinto.
- 25/25 cenários sintéticos confirmados, incluindo divergências em flags, ingresso, datas, duplicidade, classificação de eventos e categorias de apuração. Resultado confirma o diagnóstico, não a resolução das divergências. Regressões S04 (33/33) e S12 (20/20) reexecutadas separadamente.
- Candidata S11 preservada. A correção independente de fidelização não foi incorporada porque a candidata já trata a identidade de registros e encaminha casos incompletos à revisão.
- Próximos gates: aprovação das políticas divergentes, homologação nativa sintética, comparação dos consumidores e migração autorizada com restauração testada. Sem dados reais, código interno publicado ou alteração em produção.

## 2026-12-02 — S12: integração do laboratório de leitura

- Laboratório sintético separado combina consulta, auditoria, painel gerencial, priorização experimental de alertas e validação comercial; preserva os contratos dos motores anteriores e não instala rotinas de escrita.
- Comparação preliminar entre fontes de planejamento e elegibilidade com resultados inconclusivos quando faltam dados. Concordância não comprova exatidão oficial; regras divergentes continuam pendentes de aprovação.
- 20/20 novas verificações de integração com mocks. Reexecução separada das suítes originais: 170/170 S11, 19/19 S07, 24/24 S08 e 15/15 grupos diferenciais. Não constitui cobertura integral ou homologação em Apps Script.
- Candidata técnica S11 preservada. Próximos gates: homologação em ambiente sintético nativo, revisão de consumidores e políticas divergentes, validação institucional autorizada e teste de restauração. Nenhuma mudança em produção, nem publicação de código interno ou dados reais.

## 2026-12-02 — S11: refatoração incremental

- Núcleo de seis funções puras compartilhadas, com 13 pontos de adaptação entre a candidata integrada e os protótipos comerciais. Contratos legados e experimentais não equivalentes preservados.
- Bundle reproduzível com os módulos S06, S09 e S10; os novos motores ainda não substituem consumidores oficiais. 170 verificações de regressão e 15 grupos diferenciais aprovados localmente, sem diferenças nas amostras sintéticas testadas.
- Integração dos demais protótipos, migração de consumidores e homologação no Apps Script continuam pendentes. Não houve alteração em produção.


## 2026-12-02 — S10: elegibilidade comercial experimental

- Motor puro de classificação por registro, com justificativas de exclusão e revisão, validação de datas, identidade composta e atribuição de evento separada da apuração por período.
- 42 verificações sintéticas aprovadas e 12 comparações diretas com o legado (9 classificações coincidentes e 3 mudanças intencionais verificadas).
- Sem execução em produção: integração, validação de vocabulário e identidade, reconciliação oficial e homologação no Apps Script continuam pendentes. Nenhum dado institucional publicado.


## 2026-12-02 — S09: reconciliação comercial

- Revisão de consistência entre snapshots de metas e planejamento por código de evento; divergências sinalizadas sem escolher uma fonte automaticamente.
- Separação entre conversão de etapas comerciais e proporção de aceites atribuídos por inscrição, sem confundir bases distintas.
- Protótipo de validação de metas e cálculo de limites por modalidade, com 24 verificações locais aprovadas. Metas ausentes permanecem indisponíveis; fontes divergentes não produzem atingimento validado.
- Evidências internas preservadas separadamente; não houve alteração em produção nem recontagem individual de vendas. Homologação e integração seguem pendentes.


## 2026-12-02 — S08: arquitetura e painel experimental

- Separação inicial da candidata S06 em cinco partes com reconstrução verificável por SHA-256, sem alterar os bytes originais. O legado ainda não foi refatorado por domínio.
- Novo painel experimental de leitura agregada, com distinção entre registros e identificadores únicos; fontes indisponíveis não são interpretadas como zero e categorias desconhecidas são agrupadas.
- Laboratório sintético atualizado, sem implantação em produção. 24 novas verificações locais aprovadas e 104 verificações de regressão S06 reexecutadas com sucesso.
- Indicadores oficiais de vendas, metas e demais regras de elegibilidade, modularização completa e homologação Apps Script seguem pendentes.


## 2026-12-02 — S07: preparação de release

- Protótipo independente e somente leitura de priorização de alertas por grupo; parâmetros explícitos ainda sujeitos a aprovação.
- Contagens divergentes sinalizadas para revisão, sem soma de observações distintas como alertas únicos. 19 verificações locais aprovadas.
- Critérios de aceite, impedimentos de release e plano de rollback documentados. O plano de restauração ainda não foi executado.
- S06 permanece a candidata integrada; homologação real, instalação e publicação da versão 1.0 continuam pendentes.


## 2026-12-02 — Laboratório seguro S06

- Subconjunto de leitura isolado para homologação das interfaces, sem rotinas legadas de escrita nem gatilhos de atualização.
- Verificação de ID e marcador do ambiente sintético; escopo restrito à planilha atual.
- 14 verificações locais aprovadas com a fixture sintética, incluindo 8 cenários de checklist para execução manual no Apps Script.
- Conversão nativa e instalação não concluídas pelo conector; homologação real e release continuam pendentes. Nenhuma alteração em produção.


## 2026-12-02 — Sprint 06 (Alpha integrada, não homologada)

- Integração dos protótipos de inventário, central de auditoria e consulta em uma única candidata, preservando comandos anteriores.
- Simulação de navegação sem aplicar mudanças; nomes desconhecidos preservam visibilidade e organização automática requer opção explícita.
- 104 verificações locais aprovadas na candidata integrada (89 regressões e 15 verificações adicionais), sem equivalência a homologação no Sheets.
- Fixture exclusivamente sintética para testes de interface e plano de homologação; execução real, revisão de escopos e gatilhos, redesign integral e implantação continuam pendentes.

Código interno e metadados institucionais não publicados.

## 2026-12-02 — Sprint 05 (Alpha, não homologada)

- Protótipo integrado de interface lateral com navegação gerencial pelos cinco painéis e indicação da data de consolidação, sem confundir essa data com atualidade das fontes.
- Consulta individual somente leitura em 11 fontes por identificador exato, mantendo registros e vínculos separados, com indicação de fontes indisponíveis e limites de exibição.
- Fontes sem identificador inequívoco ficaram fora da consulta; campos retornados limitados ao necessário.
- 28 verificações locais da interface e da lógica de consulta aprovadas, além de 33 verificações de regressão da candidata anterior. Demonstração sintética preparada.
- 18 cenários de homologação S05 pendentes; redesign integral, indicadores e integração das sprints anteriores ainda não concluídos.

Nenhuma implantação em produção nesta sprint. Código interno e dados reais não publicados.

## 2026-12-02 — Sprint 04 (Alpha, não homologada)

- Alinhamento da identidade de registros entre auditoria e importação, distinguindo linhas idênticas de observações distintas.
- Processamento independente de fontes, mantendo as dependências oficiais compartilhadas e sinalizando falhas parciais.
- Validação de elegibilidade por vínculo e ciclo, sem presumir autorização operacional por situação acadêmica.
- Revisão da semântica dos indicadores de registros e pessoas únicas.
- 33 verificações locais aprovadas, incluindo execução do importador com infraestrutura simulada; 16 cenários de homologação em ambiente separado ainda pendentes.

Nenhuma implantação em produção realizada nesta sprint. Código interno e evidências restritas permanecem fora deste repositório público.

## 2026-12-02 — Evolução 1.0 (em desenvolvimento)

- RC12.5 adotada como referência de revisão, sem declarar homologação integral.
- Sprint 01: diagnóstico estático, requisitos e identificação de conflitos entre validação e importação.
- Sprint 02: classificação de navegação e protótipo de inventário somente leitura; proteção de abas não classificadas.
- Sprint 03: inventário de metadados e protótipo de centralização de auditorias com testes locais.
- Documentação de produto e demonstração sintética preparadas separadamente do ambiente interno.

As entregas são de diagnóstico e prototipação; implantação e testes integrados continuam pendentes.

## Parte I — Gestão operacional
Dashboard comercial, elegibilidade de metas, tarefas e pós-venda.

## Parte II — CRM e operações
CRM unificado, auditoria, SLA e agenda.

## Parte III — CRMs especializados
Pós-graduação, recuperação, fidelização, evasões, convênios e prévia comercial.

## Parte IV — Históricos e planejamento
Controle acadêmico, listas, históricos de CRM e métricas, tarefas concluídas, manuais, metas e verba.

## Parte V — Bases RAW
v1 adimplência; v2 reaberturas; v3 pré-análise e central; v4 matrículas; v5 situações; v5.1 classificação acadêmica; v6 leads; v6.1 avisos não bloqueantes; v7 agenda e biblioteca visual; v7.1/v7.2 correções de opções de gráfico e migração de cabeçalhos; v8 fidelização; v9 alertas de retenção.

## Parte VI — Integração final
v1 produtividade; v2 inteligência acadêmica; v3 central de importações; v3.1 seleção pela linha (limitação de usabilidade); RC1 seleção explícita de base e organização de abas; RC2 menu operacional simplificado e sequência de atualização.

A RC2 é candidata à produção; não constitui homologação integral.
