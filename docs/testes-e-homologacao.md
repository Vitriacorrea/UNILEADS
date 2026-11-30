# Testes e homologação

Registro de escopo e resultados reportados pela operadora durante o desenvolvimento; não é relatório de CI independente.

| Etapa | Resultado reportado |
|---|---|
| RAW_LEADS v6/v6.1 | 24 + 7 itens aprovados após correção de avisos |
| Agendamentos v7.2 | Correção visual confirmada; validação geral pendente |
| Fidelização v8 | 22 itens aprovados |
| Alertas de retenção v9 | 23 itens aprovados |
| Produtividade VI v1 | 20 itens aprovados |
| Inteligência acadêmica VI v2 | 23 itens aprovados |
| Importações VI v3/3.1 | Problemas de seleção; revisão consolidada em RC1/RC2 |
| RC2 | Homologação integral pendente |

## Regressão recomendada
- Cabeçalhos válidos e inválidos; relatório vazio.
- Avisos versus bloqueios; ausência de identificador.
- Duplicidade verdadeira e múltiplos vínculos legítimos.
- Preservação de responsáveis, fórmulas e históricos.
- Prazos, cancelamentos, datas futuras e capacidade ausente.
- Backup, confirmação e alteração não confirmada.
- Gráficos nativos, migração de cabeçalhos, navegação de abas ocultas.
- Gatilhos e permissões em ambiente de teste.

Resultados reais devem ser registrados sem dados pessoais. Testes sintéticos não substituem execução no Google Sheets.
