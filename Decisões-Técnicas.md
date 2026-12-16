# Decisões técnicas

Registro das principais decisões de arquitetura e de processo. As cinco primeiras vêm do PRD Técnico (seção 8), no repositório `ecosol-backend`.

## 1. Next.js com renderização no servidor na parte pública

- **Decisão:** o portal público é um projeto Next.js separado, que renderiza as páginas no servidor e consome a API do Django.
- **Motivo:** descoberta é o propósito da plataforma. Uma aplicação só no navegador não é bem indexada e não gera prévia de link.
- **Custo:** um runtime a mais (Node.js), além de Django e PostgreSQL.

## 2. Django no centro, Supabase só como PostgreSQL e Storage

- **Decisão:** esquema, autenticação e regras ficam no Django. Do Supabase, usamos só o banco e o armazenamento de imagens; Auth, RLS e a API automática ficam de fora.
- **Motivo:** usar os dois "completos" criaria duas fontes de verdade e dois sistemas de permissão.
- **Consequência:** trocar o Supabase por outro PostgreSQL é só mudar a configuração.

## 3. Sessão do Django em vez de JWT

- **Decisão:** a equipe entra com a sessão nativa do Django (cookie httpOnly).
- **Motivo:** só a equipe faz login. JWT no navegador fica exposto a XSS e exige renovação de token, sem necessidade hoje.
- **Futuro:** JWT pode ser adicionado se houver aplicativo.

## 4. Área administrativa no Django Admin

- **Decisão:** no MVP, a área administrativa é o Django Admin, e não uma aplicação própria.
- **Motivo:** a Pessoa tem cerca de 25 campos, vários sensíveis, e há cadastro completo de cinco entidades. O Admin entrega isso com login e permissões prontos.
- **Complemento (Sprint 1):** tema Unfold com a identidade da Casa Azul. Uma página Next.js para a equipe, com indicadores, fica para uma versão futura.

## 5. Docker desde o início e serviços gerenciados no MVP

- **Decisão:** tudo empacotado em Docker; a homologação roda na Vercel (frontend) e no Render (backend).
- **Motivo:** mesmo ambiente para todo o time e reaplicação por outras redes com um comando, sem trabalho de infraestrutura no MVP.
- **Render ou Railway:** ficou o Render, porque o plano gratuito mantém um serviço o mês inteiro; o do Railway é só um crédito de teste.
- **Futuro:** migrar para um servidor próprio (VPS) e um domínio próprio está em avaliação.

## 6. Aptidão do coletivo calculada, não marcada à mão

- **Decisão (reunião com a Casa Azul):** um coletivo é apto quando **todas** as pessoas concluíram **todas** as etapas de formação em Economia Solidária.
- **Consequência:** a aptidão é calculada pelo sistema a partir das etapas de cada pessoa.

## 7. Quadro no GitHub Projects (04/11/2026)

- **Decisão:** o quadro Scrum saiu do Trello e foi para um GitHub Project da organização, com as issues no repositório privado `ecosol-gestao`.
- **Motivo:** issues, PRs e quadro no mesmo lugar, com automações (PR ligado move a issue para Code Review; merge move para Concluído).
- **Atualização:** as issues saíram do `ecosol-gestao`. Hoje há um quadro por repositório de código, e as issues ficam no próprio `ecosol-backend` e no `ecosol-frontend`, ao lado dos PRs (ver [Processo Scrum](Processo-Scrum)).

## 8. Repositório próprio para a documentação (09/11/2026)

- **Decisão:** a documentação técnica e esta Wiki ficam no repositório público `ecosol-docs`.
- **Motivo:** a documentação trata da plataforma inteira, não de um repositório de código. O repositório precisa ser público para ter Wiki no plano gratuito.
