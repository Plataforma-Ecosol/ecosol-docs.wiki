# Sprints

Sprints de 2 semanas. Feriados considerados no calendário: 12/10, 02/11 e 20/11.

| Sprint | Período | Situação |
| --- | --- | --- |
| MVP | 22/07 a 21/09/2026 | Concluída |
| Sprint 1 | 28/09 a 09/10/2026 | Concluída |
| Sprint 2 | 13/10 a 23/10/2026 | Concluída |
| Sprint 3 | 26/10 a 06/11/2026 | Concluída |
| Sprints 4, 5 e 6 | 09/11 a 18/12/2026 | Planejadas a partir do levantamento com a Casa Azul |

O histórico completo de cada sprint está no quadro, com o filtro `sprint:"Sprint N" status:Concluído`.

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

## Sprints 2 e 3

Ver o histórico no quadro. Na Sprint 3, o quadro saiu do Trello e foi para o GitHub Projects (04/11/2026), e o documento de base legal, retenção e direitos dos titulares (LGPD) entrou em revisão.

## Sprints 4 a 6 (09/11 a 18/12/2026)

Prioridades da Casa Azul ainda abertas:

1. E-mail de confirmação de cadastro.
2. Etapas de formação em ES por pessoa e aptidão do coletivo.
3. E-mail quando o coletivo ficar apto.

Também estão no topo do backlog: dois bugs de acessibilidade e de resolução do mapa, o registro de contatos e da etapa de cadastro dos coletivos e o Spike de login do Admin valendo na página Next.
