# Processo Scrum

O time trabalha com Scrum em sprints de 2 semanas. O quadro fica no GitHub Projects da organização e as issues ficam no repositório `ecosol-gestao`.

- Quadro: <https://github.com/orgs/Plataforma-Ecosol/projects/1>
- Responsável pelo quadro: Jean Macedo

## Colunas (campo Status)

Informações do Projeto → **Product Backlog → Sprint Backlog → Em Andamento → Code Review → Teste / QA → Concluído** · Fora do escopo

- O Product Backlog é ordenado por prioridade. O topo entra primeiro na sprint seguinte.
- Cada pessoa tem no máximo **2 issues em andamento** ao mesmo tempo.
- Automações: issue nova vai para o Product Backlog; PR ligado move para Code Review; PR mergeado ou issue fechada move para Concluído; issue reaberta volta para Em Andamento.

## Visões do quadro

| Visão | Para que serve |
| --- | --- |
| Quadro | Board por Status |
| Sprint atual | Só o que está na sprint corrente |
| Backlog | Tabela na ordem de prioridade |
| Sprints | Tabela agrupada por sprint, com a soma de pontos |
| Roadmap | Linha do tempo |

## Campos, etiquetas e títulos

- **Campos:** Status, Sprint (iteração), Pontos e Épico.
- **Título:** `[Épico] Título · N pts`.
- **Etiquetas:** História de usuário, Tarefa técnica, Spike (pesquisa ou decisão), Bug, Bloqueado, Alta prioridade e Informações.
- **Story points:** Fibonacci (1, 2, 3, 5, 8). Acima de 8 a issue deve ser quebrada.
- Modelos de issue no `ecosol-gestao`: história de usuário, tarefa técnica, spike e bug.

## Definição de Preparado (DoR)

Uma issue entra na sprint quando:

- tem a história no formato "Como [usuário], quero [ação] para [objetivo]", ou um objetivo claro, se for tarefa técnica;
- tem critérios de aceite escritos;
- está estimada em até 8 pontos;
- o endpoint da API de que ela depende já existe, ou a dependência está anotada;
- o time entendeu a tarefa.

## Definição de Pronto (DoD)

Uma issue vai para Concluído quando:

- os critérios de aceite foram atendidos;
- o CI está verde (frontend: lint, tsc, vitest e next build; backend: ruff, paridade de migrations e pytest);
- o PR foi revisado e aprovado por outra pessoa;
- a lógica principal tem testes;
- funciona no celular e no computador;
- a regressão de LGPD passa;
- houve merge na `staging`, com o PR ligado à issue.

## Cerimônias

| Cerimônia | Quando | Duração |
| --- | --- | --- |
| Sprint Planning | 1º dia da sprint | até 1 h |
| Daily | todo dia (pode ser assíncrona) | 15 min |
| Sprint Review | último dia, com demo para a ITES e a Casa Paul Singer, de preferência em homologação | até 45 min |
| Retrospectiva | último dia | até 30 min |

## Fechamento da sprint

- As colunas não são renomeadas. O histórico de uma sprint é o filtro `sprint:"Sprint N" status:Concluído`.
- O que sobrou passa para a sprint seguinte com o filtro `sprint:@previous -status:Concluído` e edição em lote.
- No Planning, puxa-se issues do topo do backlog até cerca de 15 a 20 pontos.

Calendário e histórico em [Sprints](Sprints).
