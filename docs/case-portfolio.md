# UNILEADS — Case de engenharia de software

## Problema e solução
Controles educacionais dispersos dificultam priorização, rastreabilidade e reconciliação de indicadores. A proposta integra fontes, validações, CRMs, tarefas, indicadores e históricos.

## Arquitetura
Google Sheets, Google Apps Script e JavaScript. Evolução incremental com funções puras, adaptadores de compatibilidade, laboratório isolado de leitura e validações explícitas. Node.js e Python apoiam QA e recuperação de artefatos.

## Decisões técnicas
- Identidade de registro não equivale à identidade de pessoa: preservar observações distintas.
- Fonte indisponível não equivale a zero.
- Divergência de contrato exige revisão e aprovação, não substituição automática.
- Separação entre produção, ambiente sintético e material público.
- Validação de integridade e restauração em destino isolado.

## Evidências locais
| Etapa | Evidência documentada |
| --- | --- |
| S11 | 170 verificações de regressão e 15 grupos diferenciais |
| S12 | 20 verificações de integração com mocks |
| S13 | 25 cenários de diagnóstico de contratos |
| S14 | 11 cenários de atribuição por canal; 20 casos nativos planejados |
| S15 | 18 testes de recuperação; quatro pacotes restaurados byte a byte |
| S16 | 11 verificações da demo em Chromium |

As suítes possuem escopos e sobreposições diferentes; não equivalem a cobertura integral. Não há métricas de impacto operacional validadas.

## Demonstração
[HTML independente](../examples/demo-s16.html): baixe o arquivo e abra no navegador. Sem autenticação, dados reais, acesso a planilhas ou escrita. O código público exemplifica princípios de engenharia, não contém a lógica institucional.

## Conciliação e homologação sintética

A etapa H08-B2 evoluiu o laboratório com prévias comerciais, de pós-venda, pós-graduação, recuperação, evasões, retenção e convênios. A conciliação usa o vínculo quando uma pessoa tem mais de uma matrícula. Uma oferta segue no funil até existir uma matrícula elegível com aceite. O fluxo de recuperação distingue a autorização registrada na captura e a reabertura observada em fonte oficial.

O trabalho integrou levantamento de requisitos, modelagem de identidade, análise de dados e regras de negócio, testes de regressão e design da navegação por área. Foram executados 25 cenários novos e 53 verificações de regressão em dados sintéticos. A cópia de homologação no Google Sheets passou por verificação de fórmulas, recálculo, gráfico e validação de dados. A execução do menu no Apps Script e a escrita operacional seguem pendentes.

## Status
H08-B2 é uma evolução do laboratório interno. A versão 1.0 permanece bloqueada até a homologação das rotinas de escrita, integrações e recuperação de falhas, além da autorização de migração.

## Competências
Análise de requisitos, modelagem, JavaScript, automação, QA, Git, documentação, confiabilidade e gestão de produto. O projeto foi desenvolvido com apoio de IA; a contribuição pessoal deve ser descrita com precisão em entrevistas.
