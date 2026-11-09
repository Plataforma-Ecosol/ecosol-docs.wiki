# Modelo de dados

O modelo nasceu da normalização da planilha de cadastro, que misturava pessoa e coletivo na mesma linha. As entidades ficam no app `rede` do backend.

| Entidade | O que representa | Pública? |
| --- | --- | --- |
| Coletivo | Unidade central da rede. Agrupa pessoas e empreendimentos | Parcialmente (ver abaixo) |
| Pessoa | Quem compõe o coletivo, incluindo o bloco socioeconômico | Nunca |
| Categoria | Segmento (artesanato, alimentação, agroecologia, serviços...) | Sim |
| ColetivoSlugAnterior | Endereços antigos do coletivo, para redirecionamento | Não (só usada no redirecionamento) |
| Evento | Agenda da Economia Solidária | Sim, se ativo |
| ImagemEvento | Galeria de divulgação de um evento | Sim |
| PontoDeInteresse | Órgãos da ES, lojas físicas e feiras do Circuito Araribóia. Único com latitude e longitude | Sim, se ativo |
| Usuario | Conta da equipe na área administrativa | Não |

## Relações

- Uma Pessoa pertence a exatamente um Coletivo. O Coletivo não pode ser excluído enquanto tiver pessoas.
- Coletivo e Categoria são N:N.
- Os slugs anteriores e as imagens de evento existem só junto do seu dono (exclusão em cascata).
- Um Ponto de Interesse pode, opcionalmente, apontar para um Coletivo com ponto físico de venda.

## Diagrama de classes

![Diagrama de classes](https://github.com/Plataforma-Ecosol/ecosol-docs/raw/main/docs/documentacao-tecnica/diagramas/diagrama-classes.png)

## Modelo lógico (PostgreSQL)

![Modelo lógico](https://github.com/Plataforma-Ecosol/ecosol-docs/raw/main/docs/documentacao-tecnica/diagramas/modelo-logico.png)

O esquema muda **só por migrations do Django**. Ninguém edita tabela pelo painel do Supabase. O modelo lógico é gerado a partir dos models; para atualizar, siga o README de [docs/documentacao-tecnica](https://github.com/Plataforma-Ecosol/ecosol-docs/tree/main/docs/documentacao-tecnica).

## O que o Coletivo expõe

| Grupo de campos | Público? |
| --- | --- |
| Nome, slug, descrição, bairro, site, foto, categorias | Sim (se ativo) |
| Telefone, e-mail, Instagram | Só com a autorização de cada um |
| CNPJ, data de início, responsável, renda, editais | Não |
| Logradouro, número, complemento, CEP | Nunca |
