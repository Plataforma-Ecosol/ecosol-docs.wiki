# Requisitos

A lista completa (22 requisitos funcionais, 24 não funcionais e 14 regras de negócio) está na [documentação técnica](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/documentacao-tecnica), seção 1.3. As histórias de usuário (HU01 a HU23), os casos de uso e a matriz de rastreabilidade estão na [especificação dos requisitos](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/especificacao-requisitos). Esta página resume o essencial.

## Funcionais, por perfil

### Público geral (sem login)

- Ver a página inicial com os números da rede, coletivos em destaque e próximos eventos.
- Listar coletivos ativos, buscar por texto e filtrar por categoria e bairro. Busca, filtros e página ficam na URL, para a listagem poder ser compartilhada.
- Ver o perfil de um coletivo pelo slug, com os contatos autorizados.
- Consultar a agenda ("próximos" e "já aconteceram") e a página de cada evento.
- Ver o mapa e a lista dos pontos de interesse.
- Ver a página "Saiba mais" da Casa Paul Singer.

### Administrador (equipe da Casa Paul Singer)

- Entrar e sair da área administrativa.
- Cadastrar, editar e excluir coletivos, pessoas, categorias, eventos, pontos de interesse e usuários.
- Decidir o que é público: ativar ou desativar registros e autorizar cada contato do coletivo.

### Planejados para a Release 3 (Sprint 3)

- **RF20 / HU21:** relatório de coletivos para a equipe, com indicadores, gráficos e filtros, só com dados agregados.
- **RF21 / HU22:** página "Saiba mais" organizada em três subgrupos (Casa Paul Singer, Economia Solidária e ITES/IFRJ).
- **RF22 / HU23:** conteúdo do "Saiba mais" editável pela área administrativa.

Distribuição por release em [Plano do Projeto](Plano-do-Projeto).

## Não funcionais em destaque

- Páginas renderizadas no servidor, indexáveis e com prévia de link.
- Listagens da API em menos de 500 ms, com paginação (20 itens, máximo 100) e ordenação estável.
- Responsivo, utilizável em smartphones básicos, com a identidade visual da Casa Azul.
- Nenhuma escrita sem login; API pública só de leitura; sessão com cookie httpOnly.
- CI bloqueante em todo PR e `main` protegida.
- Sistema completo sobe com um comando via Docker.
- Código aberto (GPLv3) e conformidade com a LGPD.

## Regras de negócio em destaque

- Só registros **ativos** aparecem para o público. Um coletivo inativo responde 404, inclusive por um slug antigo.
- Contatos do coletivo só aparecem com autorização. Sem ela, o campo é **omitido** da resposta.
- Nenhum dado de pessoa é público. Do coletivo, o bairro é público; o endereço completo, nunca.
- Toda pessoa pertence a um coletivo, e um coletivo com pessoas não pode ser excluído.
- Um coletivo válido tem pelo menos 3 pessoas de pelo menos duas famílias. Quem verifica é a equipe, antes do cadastro, e não o sistema.
- Trocar o slug mantém o endereço antigo funcionando, com redirecionamento permanente.

Detalhes de privacidade em [Privacidade e LGPD](Privacidade-e-LGPD).
