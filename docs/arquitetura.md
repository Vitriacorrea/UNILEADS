# Arquitetura

Aplicação interna baseada em Google Sheets (armazenamento tabular, interfaces e gráficos) e Google Apps Script (orquestração em JavaScript). Relatórios de origem são exportados manualmente.

## Camadas
1. RAW: fontes preservadas; substituição integral de cada exportação.
2. Validação: cabeçalhos, chaves, datas, duplicidades e alertas.
3. Operação: CRMs especializados, filas acionáveis, tarefas e agenda.
4. Histórico: registros de ações, importações, métricas e encerramentos.
5. Apresentação: dashboards e centrais de navegação.
6. Configuração: listas, capacidade, feriados, periodicidade e situações acadêmicas.

## Decisões
- Separar dados importados de campos manuais; preservar responsáveis e histórico.
- Não inferir identidade pelo nome como vínculo confirmado.
- Diferenciar avisos não bloqueantes de erros críticos.
- Evitar exclusão física de abas dependentes; ocultar auxiliares.
- Separar atualização de indicadores da confirmação de importação.
- Utilizar chaves estáveis para deduplicação e reabertura de tarefas.

## Limites
Google Sheets não oferece garantias transacionais de um banco relacional. Considerar quotas do Apps Script, concorrência, permissões, limites de células e crescimento de backups. Não há integração direta autorizada com o sistema de origem documentada nesta versão.
