# Arquitetura

## Estilo

Arquitetura **cliente-servidor desacoplada**. O portal público (Next.js) e o backend (Django) são projetos separados e conversam só por uma API REST em JSON. No backend, a organização segue as camadas do padrão **MVT** do Django: models, serializers e views da API, e o Django Admin para a área administrativa. No frontend, as rotas do App Router formam as páginas, os componentes ficam em uma pasta própria e toda chamada à API passa por uma camada única (`lib/api.ts`), executada no servidor.

Por que assim:

- A descoberta dos coletivos é o objetivo principal. As páginas precisam ser renderizadas no servidor para serem indexadas e gerarem prévia de link.
- Frontend e backend evoluem em paralelo, em repositórios separados.
- A mesma API pode alimentar um aplicativo no futuro.
- O Django Admin entrega a área administrativa com login e permissões prontos, o que protegeu o prazo do MVP.

## Contexto (C4, nível 1)

![Diagrama de contexto](https://github.com/Plataforma-Ecosol/ecosol-docs/raw/main/docs/documentacao-tecnica/diagramas/c4-nivel1-contexto.drawio.png)

## Contêineres (C4, nível 2)

![Diagrama de contêineres](https://github.com/Plataforma-Ecosol/ecosol-docs/raw/main/docs/documentacao-tecnica/diagramas/c4-nivel2-conteineres.drawio.png)

| Contêiner | Tecnologia | Onde roda |
| --- | --- | --- |
| Aplicação web pública | Next.js 16, React 19, TypeScript, Tailwind CSS 4 | Vercel |
| Aplicação Django (API + área administrativa) | Python 3.12, Django 5.2, DRF, Django Admin + Unfold | Render (Docker) |
| Banco de dados | PostgreSQL | Supabase |
| Armazenamento de imagens | Supabase Storage (compatível com S3) | Supabase |

O mapa usa Leaflet com o OpenStreetMap e roda no navegador. As fontes dos diagramas (`.drawio` para o C4, `.dot` para o diagrama de classes e o modelo lógico) estão em [ecosol-docs](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/documentacao-tecnica/diagramas).

## Repositórios

| Repositório | Conteúdo |
| --- | --- |
| [ecosol-backend](https://github.com/Plataforma-Ecosol/ecosol-backend) | Django, API, Admin, PRDs |
| [ecosol-frontend](https://github.com/Plataforma-Ecosol/ecosol-frontend) | Portal público em Next.js |
| [ecosol-infra](https://github.com/Plataforma-Ecosol/ecosol-infra) | Docker Compose que sobe os três serviços |
| [ecosol-docs](https://github.com/Plataforma-Ecosol/ecosol-docs) | Documentação técnica e esta Wiki |
| `ecosol-gestao` (privado) | Issues do primeiro quadro no GitHub Projects. Hoje as issues ficam no `ecosol-backend` e no `ecosol-frontend` |

Ver também [Modelo de dados](Modelo-de-Dados) e [Decisões técnicas](Decisões-Técnicas).
