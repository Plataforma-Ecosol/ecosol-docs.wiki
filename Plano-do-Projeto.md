# Plano do Projeto

Plano de desenvolvimento incremental da Plataforma Ecosol, feito para a atividade A4 do Projeto Integrador de Engenharia de Software (IFRJ Campus Niterói, 2026.2). Ele organiza os requisitos em releases e sprints e liga cada sprint às issues acompanhadas nos quadros Kanban.

Este plano é atualizado sempre que o escopo ou a distribuição das tarefas mudar. Os nomes das releases, das sprints e os códigos de requisito são os mesmos usados nos campos **Release**, **Sprint** e **Requisito / HU** dos quadros.

## Identificação do projeto

| | |
| --- | --- |
| **Projeto** | Plataforma Ecosol, a plataforma web da rede de Economia Solidária de Niterói |
| **Parceira** | Casa Paul Singer, o Centro Público de Economia Solidária de Niterói (Casa Azul) |
| **Incubadora** | ITES (Incubadora Tecnológica de Empreendimentos Solidários), IFRJ Campus Niterói, com bolsa PIBITI/CNPq |
| **Disciplina** | Engenharia de Software, Projeto Integrador 2026.2 |

### Objetivo geral do MVP

Dar visibilidade aos coletivos da rede de Economia Solidária de Niterói e organizar o cadastro que a Casa Paul Singer mantinha em planilha, protegendo os dados pessoais conforme a LGPD.

### Solução proposta

Uma plataforma web de código aberto (GPLv3) com três partes:

- **Portal público**, sem login, com página inicial, listagem e perfil dos coletivos, agenda de eventos, mapa dos pontos da Economia Solidária e a página "Saiba mais".
- **Área administrativa** no Django Admin, onde a equipe da Casa Paul Singer cadastra os dados e decide o que fica público.
- **API REST pública**, somente leitura, que alimenta o portal.

Mais detalhes em [Visão geral](Visão-Geral) e [Arquitetura](Arquitetura).

## Releases e sprints

O plano segue a estrutura do enunciado: três releases e quatro sprints. As datas são as do calendário real do projeto, que tem sprints de 2 semanas e considera os feriados de 12/10, 02/11 e 20/11. Por isso a duração das sprints não é a mesma da tabela de referência do enunciado.

| Release | Sprint (A4) | Sprint no quadro | Período | Situação | Entrega funcional |
| --- | --- | --- | --- | --- | --- |
| **R1 · MVP** | Sprint R1 | MVP | 22/07 a 21/09/2026 | Concluída | Primeira versão funcional: portal público, área administrativa e API (RF01 a RF19) |
| **R2 · Homologação e identidade visual** | Sprint 1R2 | Sprint 1 | 28/09 a 09/10/2026 | Concluída | Identidade visual da Casa Azul no site e no Admin, página "Saiba mais" e ambiente de homologação publicado |
| **R2 · Homologação e identidade visual** | Sprint 2R2 | Sprint 2 | 13/10 a 06/11/2026 | Concluída | Consolidação: rascunho de LGPD e migração do quadro para o GitHub Projects |
| **R3 · Área da equipe e Saiba mais** | Sprint 1R3 | Sprint 3 | 16/11 a 27/11/2026 | Planejada | Relatório de coletivos para a equipe, "Saiba mais" em subgrupos editável pelo Admin e publicação em produção |

## Requisitos e tarefas por sprint

As histórias de usuário (HU) e os requisitos (RF, RNF) estão na [especificação dos requisitos](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/especificacao-requisitos). Os números das issues são dos repositórios `ecosol-backend` (be) e `ecosol-frontend` (fe).

### Release 1 · MVP — Sprint R1 (MVP)

| Requisito / HU | Entrega | Issues |
| --- | --- | --- |
| HU01 a HU10 (portal público) | Home, listagem com busca, filtros e paginação, perfil por slug, agenda e página de evento, mapa, páginas de erro e SEO | fe #39 a #55 |
| HU11 a HU19 (área administrativa) | Models do domínio e Django Admin com as seis telas | be #43, #46 |
| HU06 (endereço antigo) | Histórico de slug com redirecionamento 301 | be #45, #51 |
| HU20 (API pública) | Endpoints de coletivos, eventos e pontos, com regressão de LGPD e ordenação estável | be #44, #48, #49 |
| RNF09, RNF10, RNF12, RNF13 (transversais) | CI, proteção da `main`, ambiente local e Docker | be #42, #47, #52; fe #41 |
| Documentação | PRD Técnico v4.1 e PRD do Frontend v1.1 | be #50 |

### Release 2 · Homologação e identidade visual — Sprint 1R2 (Sprint 1)

| Requisito / HU | Entrega | Issues |
| --- | --- | --- |
| RNF19 (identidade visual) | Paleta, tipografia, logo, componentes e fotos com a identidade da Casa Azul | fe #31 a #35, #38 |
| HU11, HU19, RNF19 | Tema Unfold e identidade da Casa Azul no Django Admin | be #36, #37 |
| HU10 | Página "Saiba mais" com os contatos da Casa Paul Singer | fe #30 |
| HU11 | Link "Área da equipe" na interface pública | fe #37 |
| RNF24 | Auditoria de acessibilidade e desempenho (Lighthouse) | fe #36 |
| RNF08, RNF10 | Ambiente de homologação e promoção da `staging` para a `main` | be #38, #39 |
| Produto | Pedidos da Casa Azul levados para o backlog | be #40, #41 |

### Release 2 · Homologação e identidade visual — Sprint 2R2 (Sprint 2)

| Tipo | Requisito | Entrega | Issues |
| --- | --- | --- | --- |
| Dívida técnica | RNF17, RNF23 | Rascunho da base legal, retenção e direitos dos titulares (LGPD). Começou nesta sprint e segue em revisão na Sprint 3 | be #35 (PR be #22) |
| Processo | — | Migração do quadro do Trello para o GitHub Projects (04/11/2026) | — |

### Release 3 · Área da equipe e Saiba mais — Sprint 1R3 (Sprint 3)

| Tipo | Requisito / HU | Tarefa | Issues | Responsável |
| --- | --- | --- | --- | --- |
| Implementação | HU21 (RF20) | API de dados agregados do relatório: indicadores, distribuição, acesso restrito e testes de LGPD | be #55 (#56 a #59) | PietroGB16 |
| Implementação | HU21 (RF20) | Página do relatório: cards, gráficos, filtros e testes | fe #66 (#67 a #70) | vini-pontesb |
| Spike | HU21 (RNF16) | Login do Admin valendo na página Next (Vercel × Render), necessário para o acesso restrito do relatório | be #24 | PietroGB16, vini-pontesb |
| Implementação | HU23 (RF22) | Modelo das seções, edição no Unfold e endpoint público | be #60 (#61 a #63) | Jean-Macedo |
| Implementação | HU22 (RF21) | Rotas, navegação, conteúdo inicial, consumo da API e SEO dos subgrupos | fe #71 (#72 a #76) | Jean-Macedo |
| Implementação | RNF08 | Publicação em produção e checklist de lançamento | be #29, fe #26 | vini-pontesb |
| Dívida técnica | RNF17, RNF23 | Revisão e merge do documento de LGPD | be #35 | Jean-Macedo, vini-pontesb |
| Dívida técnica | RNF09, RNF11 | Modelos de PR e issue no frontend (concluída em 13/11, antes do início da sprint) | fe #28 | Jean-Macedo |

Capacidade de referência: a Sprint 1 entregou 43 pontos. A Sprint 3 soma cerca de 57 pontos nas sub-issues.

**Dependências e riscos**

- O acesso restrito do relatório (be #58 e fe #66) depende do Spike be #24, por isso ele entrou na sprint.
- O consumo do conteúdo pela página (fe #75) depende do endpoint público das seções (be #63).
- O indicador de coletivos aptos, citado em be #56, depende do cálculo de aptidão (be #28), que continua no backlog. Na API (be #71) ele entrou como indicador provisório, que conta os coletivos com pelo menos 3 pessoas cadastradas. A troca pela regra definitiva está em [Dívidas técnicas](Dívidas-Técnicas) (DT01).
- O feriado de 20/11 cai dentro da sprint.

### Backlog para as próximas releases

Itens que não entram na Sprint 3 e continuam no Product Backlog dos quadros:

| Tipo | Itens | Issues |
| --- | --- | --- |
| Pedidos da Casa Azul | E-mail de confirmação de cadastro; etapas de formação em ES e aptidão do coletivo; e-mail quando o coletivo ficar apto. Os casos de borda da aptidão aguardam resposta da Casa Azul | be #25, #27, #28 |
| Defeitos | Foco sem nome no mapa (leitor de tela) e quadrados do OpenStreetMap em baixa resolução | fe #22, #23 |
| Evolução | Página pública de privacidade, cluster no mapa, testes E2E, registro de contatos e etapa do cadastro | fe #25, #27, #29; be #23 |
| Dívida técnica | Templates de PR/issue e hooks, imagens Docker em registry, versionamento do bucket | be #32, #33, #34 |
| Spikes | Lista de presença, gráficos socioeconômicos e permissões por papel | be #26, #30, #31 |

## Quadros Kanban

| Quadro | Link | Issues |
| --- | --- | --- |
| Ecosol Backend (SCRUM) | <https://github.com/orgs/Plataforma-Ecosol/projects/2> | [ecosol-backend](https://github.com/Plataforma-Ecosol/ecosol-backend/issues) |
| Ecosol Frontend (SCRUM) | <https://github.com/orgs/Plataforma-Ecosol/projects/3> | [ecosol-frontend](https://github.com/Plataforma-Ecosol/ecosol-frontend/issues) |

Colunas: Product Backlog → **TO DO** → **DOING** → Code Review → Teste / QA → **DONE**. Uma tarefa só vai para DONE quando cumpre os critérios de aceite e a Definição de Pronto. O funcionamento completo está em [Processo Scrum](Processo-Scrum).

## Documentação

| Documento | Link |
| --- | --- |
| Documentação técnica (requisitos e decisões arquiteturais), versão 1.3 | [docs/documentacao-tecnica](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/documentacao-tecnica) |
| Especificação dos requisitos (HU01 a HU23 e casos de uso) | [docs/especificacao-requisitos](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/especificacao-requisitos) |
| Matriz de rastreabilidade | [matriz-de-rastreabilidade.md](https://github.com/Plataforma-Ecosol/ecosol-docs/blob/main/docs/especificacao-requisitos/matriz-de-rastreabilidade.md) |
| Decisões técnicas | [Decisões técnicas](Decisões-Técnicas) |

## Equipe

| Integrante | GitHub | Atuação |
| --- | --- | --- |
| Jean de Pinho Macedo | [Jean-Macedo](https://github.com/Jean-Macedo) | Responsável pelo quadro; na Sprint 3, "Saiba mais" no backend e no frontend |
| Vinícius Pontes Braga | [vini-pontesb](https://github.com/vini-pontesb) | Revisão de PRs da documentação; na Sprint 3, página do relatório e publicação em produção |
| Pietro Gomes Borges | [PietroGB16](https://github.com/PietroGB16) | Especificação dos requisitos (A3); na Sprint 3, API do relatório |

Parceira e cliente: equipe da Casa Paul Singer. Incubadora: ITES/IFRJ Campus Niterói.
