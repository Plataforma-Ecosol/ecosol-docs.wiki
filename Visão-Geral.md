# Visão geral

## O problema

O cadastro dos coletivos da Economia Solidária de Niterói ficava em uma planilha que misturava, na mesma linha, dados das pessoas e dados do coletivo. Isso dificultava a consulta, gerava retrabalho e deixava dados pessoais e sensíveis sem proteção adequada. Também não havia um canal público em que consumidores, parceiros e os próprios coletivos descobrissem quem faz parte da rede e como entrar em contato.

A plataforma fortalece a rede pela **descoberta**: mostra quem existe e como falar com cada coletivo. A negociação acontece fora dela.

## Quem usa

| Perfil | O que faz | Login |
| --- | --- | --- |
| Público geral (consumidores, coletivos, interessados) | Busca coletivos, consulta a agenda e o mapa | Não |
| Administrador (equipe da Casa Paul Singer) | Cadastra e mantém coletivos, pessoas, categorias, eventos e pontos de interesse; decide o que é público | Sim |

Não existe autocadastro. Coletivos e pessoas são cadastrados só pela equipe.

## O que o MVP entrega

- **Portal público:** página inicial com os números da rede; listagem de coletivos com busca, filtros por categoria e bairro e paginação; perfil de cada coletivo; agenda de eventos com galeria; mapa dos pontos de interesse; página "Saiba mais" da Casa Paul Singer.
- **Área administrativa:** cadastro completo das entidades no Django Admin, com a identidade visual da Casa Azul e as chaves de visibilidade pública.
- **API REST pública:** somente leitura, com paginação, busca, filtros e ordenação.
- **Proteção de dados:** nenhum dado de pessoa é público, o endereço do coletivo nunca aparece e os contatos só aparecem com autorização. Ver [Privacidade e LGPD](Privacidade-e-LGPD).

O MVP foi concluído em setembro de 2026 e está publicado em homologação. Ver [Ambientes](Ambientes).

## Fora do MVP

- Qualquer transação: escambo, moeda social Araribóia ou pagamentos.
- Autocadastro, login público e área do coletivo.
- Registro de parcerias e troca de mensagens entre coletivos.
- Exibição da localização exata dos coletivos.

Esses itens ficam na coluna "Fora do escopo" do quadro e só voltam ao backlog se forem aprovados em um Spike.

## Próximas entregas

Vindas dos pedidos da Casa Azul. Na Release 3 (Sprint 3, de 16/11 a 27/11/2026):

- Relatório de coletivos para a equipe, com indicadores e gráficos.
- "Saiba mais" organizado em subgrupos, com conteúdo editável pelo Admin.
- Publicação em produção.

Continuam no backlog, sem sprint definida:

- E-mail de confirmação de cadastro.
- Etapas de formação em Economia Solidária por pessoa e cálculo da aptidão do coletivo.
- E-mail quando o coletivo ficar apto.
- Página pública de privacidade.

O planejamento completo está em [Plano do Projeto](Plano-do-Projeto).

Lista de presença automática, gráficos socioeconômicos e permissões por papel dependem de Spikes antes de virar requisito.
