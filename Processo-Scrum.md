# Processo Scrum

O time trabalha com Scrum em sprints de 2 semanas. São dois quadros no GitHub Projects da organização, um por repositório, e as issues ficam no próprio repositório do código. Assim, cada PR fica ligado à sua issue.

- Quadro do backend: <https://github.com/orgs/Plataforma-Ecosol/projects/2> (issues do `ecosol-backend`, incluindo infraestrutura, deploy e LGPD)
- Quadro do frontend: <https://github.com/orgs/Plataforma-Ecosol/projects/3> (issues do `ecosol-frontend`)
- Responsável pelos quadros: Jean Macedo
- Planejamento por release: [Plano do Projeto](Plano-do-Projeto)

## Colunas (campo Status)

**Product Backlog → TO DO → DOING → Code Review → Teste / QA → DONE** · Fora do escopo

- **TO DO (A Fazer):** tarefas planejadas na sprint e ainda não iniciadas.
- **DOING (Em Andamento):** tarefas em execução. Cada pessoa tem no máximo **2 issues** em DOING ao mesmo tempo.
- **DONE (Concluído):** só quando as condições de conclusão foram atendidas (ver Definição de Pronto).
- O Product Backlog é ordenado por prioridade. O topo entra primeiro na sprint seguinte.
- Automações: issue nova vai para o Product Backlog; PR ligado move para Code Review; PR mergeado ou issue fechada move para DONE; issue reaberta volta para DOING.

## Visões dos quadros

| Visão | Para que serve |
| --- | --- |
| Quadro | Board por Status |
| Sprint atual | Só o que está na sprint corrente |
| Backlog | Tabela na ordem de prioridade |
| Sprint | Tabela agrupada por sprint, com a soma de pontos |
| Roadmap | Linha do tempo |

## Campos, etiquetas e títulos

- **Campos:** Status, Sprint (iteração), Release, Requisito / HU, Pontos e Épico.
- **Release e Sprint:** usam os nomes do [Plano do Projeto](Plano-do-Projeto) (R1 · MVP, R2 · Homologação e identidade visual, R3 · Área da equipe e Saiba mais; MVP, Sprint 1, Sprint 2, Sprint 3).
- **Requisito / HU:** código da [especificação dos requisitos](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/especificacao-requisitos) (por exemplo, `HU21 · RF20`). Tarefas transversais usam o RNF correspondente.
- **Título:** `[Épico] Título · N pts`.
- **Etiquetas:** História de usuário, Tarefa técnica, Spike, Bug, Bloqueado e Alta prioridade. Impedimentos recebem a etiqueta **Bloqueado** e um comentário com o motivo.
- **Story points:** Fibonacci (1, 2, 3, 5, 8). Acima de 8 a issue deve ser quebrada em sub-issues.
- Modelos de issue no `ecosol-backend` e no `ecosol-frontend`: história de usuário, tarefa e bug.

## Definição de Preparado (DoR)

Uma issue entra na sprint quando:

- tem a história no formato "Como [usuário], quero [ação] para [objetivo]", ou um objetivo claro, se for tarefa técnica;
- tem os campos Requisito / HU, Release e Sprint preenchidos e um responsável;
- tem critérios de aceite escritos;
- está estimada em até 8 pontos;
- o endpoint da API de que ela depende já existe, ou a dependência está anotada;
- o time entendeu a tarefa.

## Definição de Pronto (DoD)

Uma issue vai para DONE quando:

- os critérios de aceite foram atendidos;
- o CI está verde (frontend: lint, tsc, vitest e next build; backend: ruff, paridade de migrations e pytest);
- o PR foi revisado e aprovado por outra pessoa;
- a lógica principal tem testes;
- funciona no celular e no computador;
- a regressão de LGPD passa;
- houve merge na `staging`, com o PR ligado à issue (`Closes #N`).

## Cerimônias

| Cerimônia | Quando | Duração |
| --- | --- | --- |
| Sprint Planning | 1º dia da sprint | até 1 h |
| Daily | todo dia (pode ser assíncrona) | 15 min |
| Sprint Review | último dia, com demo para a ITES e a Casa Paul Singer, de preferência em homologação | até 45 min |
| Retrospectiva | último dia | até 30 min |

## Fechamento da sprint

- As colunas não são renomeadas. O histórico de uma sprint é o filtro `sprint:"Sprint N" status:DONE`.
- O que sobrou passa para a sprint seguinte com o filtro `sprint:@previous -status:DONE` e edição em lote.
- No Planning, puxa-se issues do topo do backlog até a capacidade do time (a Sprint 1 entregou 43 pontos).
- Mudanças de escopo são registradas no [Plano do Projeto](Plano-do-Projeto).

Calendário e histórico em [Sprints](Sprints).
