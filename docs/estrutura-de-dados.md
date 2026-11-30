# Estrutura lógica de dados

Descrição conceitual; não é exportação do esquema de produção.

| Entidade | Chave lógica | Atributos mínimos |
|---|---|---|
| Pessoa | Identificador opaco | Referência |
| Vínculo acadêmico | Pessoa + curso + turma | Situação |
| Oportunidade | Contato + curso | Etapa, evento, responsável |
| Atendimento | Identidade + dia + responsável | Tipo de ação |
| Obrigação | ID estável | Categoria, prazo, estado |
| Tarefa | ID de tarefa | Responsável, prazo, prioridade |
| Agendamento | Referência de vínculo + intervalo | Ambiente, resultado |
| Importação | ID da operação | Base, data, resultado, hash |
| Alerta | Vínculo + tipo | Estado, observação restrita |

## Nove fontes conceituais
Situações acadêmicas, matrículas, leads, pré-análise, adimplência, reaberturas, fidelização, alertas de retenção e agendamentos.

Não combinar nomes semelhantes como identidades confirmadas. Em registros históricos sem identificador estável, reportar estimativas separadamente. Campos de observação podem conter dados pessoais e nunca devem ser publicados.
