# Privacidade e LGPD

O cadastro reúne dados pessoais e sensíveis, como cor/raça, identidade de gênero, orientação sexual, deficiência e situação socioeconômica. A proteção desses dados é requisito do projeto e é garantida no código, não só por combinação entre as pessoas.

## Princípios

- **Blindagem na origem.** Os serializers da API pública declaram os campos um a um, nunca `__all__`. Um campo sensível não chega nem a ser declarado, então uma refatoração futura não o expõe por acidente.
- **Segregação.** Nenhum dado de pessoa sai em rota pública.
- **Bairro sim, logradouro não.** A sede de um coletivo pode ser a casa de alguém.
- **Contato por consentimento.** Telefone, e-mail e Instagram só saem com a autorização de cada um. Sem autorização, a chave é omitida do JSON, em vez de vir vazia.
- **Minimização no próprio Admin.** Os campos sensíveis de Pessoa podem ser editados na ficha, mas nunca viram coluna, filtro ou busca na listagem. Assim, o cadastro não vira ferramenta de segmentação por atributo protegido.

## Garantia automática

Quatro verificações rodam no CI de todo PR do backend:

1. A resposta da API não traz contato sem autorização, endereço nem dado sensível.
2. A listagem do Admin não usa nenhum campo sensível como coluna, filtro ou busca.
3. O Relatório da equipe não traz dado de membro, nem pela chave nem pelo valor ([be #68](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/68)).
4. Toda rota da API da equipe exige a sessão de alguém da equipe e responde sem cache ([be #69](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/69)).

Qualquer mudança que exponha um campo sensível quebra a suíte antes de chegar à `staging`.

## Ambientes

A homologação usa um projeto Supabase separado, **só com dados fictícios**. Dado real de pessoa só entra depois de documentados a base legal do tratamento, a política de retenção e o procedimento para pedidos dos titulares (acesso, correção e exclusão).

## Nesta Wiki e no ecosol-docs

Os dois são públicos. Não publique aqui dados de pessoas ou de coletivos reais, contatos da equipe, senhas, chaves nem URLs de banco.
