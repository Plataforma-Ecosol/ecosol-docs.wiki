# Sprints

Sprints de 2 semanas, com os feriados de 12/10, 02/11 e 20/11 considerados no calendário. As sprints estão agrupadas nas releases do [Plano do Projeto](Plano-do-Projeto).

| Release | Sprint (A4) | Sprint no quadro | Período | Situação |
| --- | --- | --- | --- | --- |
| R1 · MVP | Sprint R1 | MVP | 22/07 a 21/09/2026 | Concluída |
| R2 · Homologação e identidade visual | Sprint 1R2 | Sprint 1 | 28/09 a 09/10/2026 | Concluída |
| R2 · Homologação e identidade visual | Sprint 2R2 | Sprint 2 | 13/10 a 06/11/2026 | Concluída |
| R3 · Área da equipe e Saiba mais | Sprint 1R3 | Sprint 3 | 16/11 a 27/11/2026 | Planejada |

O histórico de cada sprint está nos quadros, com o filtro `sprint:"Sprint N" status:DONE`.

> **Renumeração (14/11/2026):** os períodos que antes se chamavam Sprint 2 (13/10 a 23/10) e Sprint 3 (26/10 a 06/11) viraram uma única Sprint 2. A sprint que começa em 16/11 passou a se chamar Sprint 3. As antigas Sprints 4, 5 e 6 foram apagadas.

## MVP (22/07 a 21/09/2026)

Objetivo: colocar no ar a plataforma mínima com frontend, API e backend integrados.

- **Backend:** projeto Django com CI e proteção da `main`; models do domínio ligados ao Supabase; endpoints públicos de coletivos, eventos e pontos de interesse, com regressão de LGPD; histórico de slug com redirecionamento 301; Django Admin com as seis telas; ambiente local isolado do Supabase; ordenação estável nas listagens.
- **Frontend:** projeto Next.js 16 com CI; camada de acesso à API só no servidor, com contrato tipado; home, listagem com busca, filtros e paginação; perfil por slug; agenda e página de evento com galeria; mapa Leaflet com os pontos de interesse; páginas de erro; SEO (metadados, sitemap e robots).
- **Infra:** Docker do frontend e repositório `ecosol-infra`, que sobe os três serviços com um comando.

## Sprint 1 (28/09 a 09/10/2026)

Objetivo: aplicar os pedidos da reunião de alinhamento com a Casa Azul e publicar a homologação.

- Paleta, tipografia e logo da Casa Azul aplicadas no site e no Admin.
- Django Admin com o tema Unfold.
- Página "Saiba mais" da Casa Paul Singer.
- Componentes de busca, filtros, paginação e contato; fotos no cartão do coletivo e na abertura da home.
- Ambiente de homologação publicado (Vercel e Render).
- Auditoria Lighthouse.
- Link "Área da equipe" na home.
- Promoção da `staging` para a `main`.

## Sprint 2 (13/10 a 06/11/2026)

Objetivo: consolidar a Release 2.

- Rascunho do documento de base legal, retenção e direitos dos titulares (LGPD), que segue em revisão na Sprint 3 (ecosol-backend #35).
- Migração do quadro do Trello para o GitHub Projects (04/11/2026).

## Sprint 3 (16/11 a 27/11/2026)

Objetivo: entregar a Release 3, com o relatório de coletivos para a equipe, o "Saiba mais" em subgrupos editável pelo Admin e a publicação em produção.

As tarefas, os responsáveis e as dependências estão em [Plano do Projeto](Plano-do-Projeto) e na coluna TO DO dos quadros.
