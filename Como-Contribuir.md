# Como contribuir

## Repositórios de código (backend, frontend e infra)

1. Pegue uma issue da sprint no [quadro](https://github.com/orgs/Plataforma-Ecosol/projects/1) e mova para "Em Andamento". Cada pessoa tem no máximo duas ao mesmo tempo.
2. Crie uma branch **a partir da `staging`**, com prefixo pelo tipo de tarefa: `feat/`, `fix/`, `docs/`, `refactor/` ou `test/`. Exemplo: `feat/email-confirmacao-cadastro`.
3. Faça commits no padrão [Conventional Commits](https://www.conventionalcommits.org/pt-br/), em português. Exemplo: `feat: envia e-mail de confirmação ao cadastrar coletivo`.
4. Abra o PR para a `staging` com `Closes Plataforma-Ecosol/ecosol-gestao#N` na descrição. Assim, a issue vai sozinha para Code Review e, depois do merge, para Concluído.
5. Descreva o que muda e por quê. Mudança visual leva print.
6. O PR precisa do CI verde e da aprovação de outra pessoa, seguindo o guia de revisão (`docs/GUIA_REVISAO_PR.md` no backend).

| Repositório | O que o CI verifica |
| --- | --- |
| ecosol-backend | ruff, paridade entre models e migrations, pytest (com a regressão de LGPD) |
| ecosol-frontend | ESLint, checagem de tipos, Vitest, next build |
| ecosol-infra | compose válido, três serviços declarados e Host aceito pelo Django |

A `main` e a `staging` são protegidas. A `main` recebe a `staging` no release.

## Repositório de documentação (ecosol-docs)

Aqui não existe `staging`: a branch sai da `main` com prefixo `docs/`, e o PR volta para a `main` com o check "Verificar documentação" verde e uma aprovação. A cada entrega da disciplina, registre a versão na tabela "Controle de versões" do `.docx` e gere o PDF de novo.

## Esta Wiki

Edite pelo próprio GitHub ou clone `https://github.com/Plataforma-Ecosol/ecosol-docs.wiki.git`. A Wiki não passa por PR, então decisões importantes também vão para [Decisões técnicas](Decisões-Técnicas) e para a documentação técnica.

## Regras de convivência

- Tudo em português: código, commits, documentação e Wiki.
- Nada de dados pessoais, senhas ou chaves em repositórios e páginas públicas.
- Revisão critica o trabalho, nunca a pessoa.
