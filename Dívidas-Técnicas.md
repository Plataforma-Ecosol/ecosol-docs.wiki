# Dívidas técnicas

Registro das dívidas técnicas (DT) da Plataforma Ecosol: o que foi feito, ou deixou de ser feito, de um jeito que compromete a qualidade interna do software e encarece a manutenção. Cada dívida tem tipo, origem, situação e a tarefa que a trata nos quadros. A página reúne as dívidas ainda abertas e as que já foram pagas ao longo do projeto.

## Como registrar

- **Origem:** *intencional* quando a equipe sabia da dívida ao assumi-la, por prazo ou por decisão registrada; *não intencional* quando ela só foi percebida depois.
- **Situação:** Pendente, Tratamento em andamento ou Tratada (paga).
- **Tarefa:** issue no `ecosol-backend` (be) ou no `ecosol-frontend` (fe) com a etiqueta **Dívida Técnica**, acompanhada nos quadros [backend](https://github.com/orgs/Plataforma-Ecosol/projects/2) e [frontend](https://github.com/orgs/Plataforma-Ecosol/projects/3). A dívida paga aponta para o PR que a pagou.
- **Nova dívida:** abra a issue com a etiqueta e acrescente uma linha aqui. Ao pagar, atualize a situação e o link.

## Resumo

| Tipo | Abertas | Tratadas |
| --- | --- | --- |
| Requisitos | 2 | 0 |
| Documentação | 3 | 3 |
| Design e modelagem (C4) | 1 | 0 |
| Arquitetura | 1 | 1 |
| Código | 1 | 1 |
| Banco de dados | 1 | 1 |
| Testes | 1 | 4 |
| Infraestrutura e processo | 3 | 1 |
| **Total** | **13** | **11** |

## Dívidas abertas

| DT | Dívida | Tipo | Origem | Situação | Tarefa |
| --- | --- | --- | --- | --- | --- |
| DT01 | O indicador de aptidão do Relatório conta os coletivos com pelo menos 3 pessoas cadastradas, e não a regra decidida com a Casa Azul: todas as pessoas com todas as etapas de formação ([decisão 6](Decisões-Técnicas)). Os casos de borda da regra ainda aguardam resposta da Casa Azul | Requisitos | Intencional | Pendente | [be #28](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/28) |
| DT02 | A revisão dos requisitos diz que o indicador de aptos ficou fora do RF20, mas a API o entrega como provisório ([be #71](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/71)) | Documentação | Não intencional | Tratamento em andamento | [be #75](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/75) |
| DT03 | O RF22 e a HU23 ainda dizem que o "Saiba mais" é editável pela área administrativa. Em 04/12 a equipe decidiu manter os textos no código do frontend, e o model, a API e a tela do Admin das seções estão sendo removidos | Requisitos | Intencional | Tratamento em andamento | [be #75](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/75) |
| DT04 | Documento de base legal, retenção e direitos dos titulares (LGPD) em revisão desde a Sprint 2. Sem ele, dado real de pessoa não pode entrar em produção | Documentação | Intencional | Tratamento em andamento | [be #35](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/35) |
| DT05 | O diagrama de contêineres (C4, nível 2) ainda é o do MVP: não mostra a área da equipe no Next nem a API da equipe (`/api/equipe/`), que só aceita a sessão do Admin | Design e modelagem | Não intencional | Pendente | [be #76](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/76) |
| DT06 | Os campos de URL do Admin (site do coletivo e da pessoa, link do evento) geravam 13 avisos de remoção do Django 6.0 a cada execução da suíte, e o endereço digitado sem esquema era salvo como `http://` | Código | Não intencional | Tratamento em andamento | [be #77](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/77) |
| DT07 | O bairro é texto livre: "Centro", "centro" e "Centro " são valores diferentes no banco. As opções de filtro e o Relatório agrupam as grafias na leitura, mas o dado gravado continua duplicado | Banco de dados | Intencional | Pendente | [be #78](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/78) |
| DT08 | A regra de "mesmo bairro" está escrita duas vezes, nas opções de filtro (`rede/views.py`) e no Relatório (`rede/relatorio.py`), e o módulo do Relatório importa uma função da view pública | Arquitetura | Intencional | Pendente | [be #79](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/79) |
| DT09 | Não há teste de ponta a ponta: as suítes cobrem componentes e endpoints isolados, mas nenhum teste percorre o site como o usuário | Testes | Intencional | Tratamento em andamento | [fe #27](https://github.com/Plataforma-Ecosol/ecosol-frontend/issues/27) |
| DT10 | As imagens Docker ainda não são publicadas num registry | Infraestrutura e processo | Intencional | Pendente | [be #33](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/33) |
| DT11 | O bucket de imagens não tem versionamento: foto apagada ou trocada não volta | Infraestrutura e processo | Intencional | Pendente | [be #34](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/34) |
| DT12 | Modelos de PR e issue e hooks de commit no backend. Os modelos entraram no [be #54](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/54); o repositório ainda não tem hooks | Infraestrutura e processo | Intencional | Tratamento em andamento | [be #32](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/32) |
| DT13 | [Sprints](Sprints) e o [Plano do Projeto](Plano-do-Projeto) ainda mostram a Sprint 3 (16/11 a 27/11) como "Planejada" | Documentação | Não intencional | Pendente | [be #80](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/80) |

## Detalhes das dívidas abertas

**DT01 · Aptidão provisória.** Está em `rede/relatorio.py` (`MINIMO_DE_PESSOAS_PARA_APTIDAO`) e no cartão de aptidão da página do Relatório, em desenvolvimento no frontend, que avisa que o indicador é provisório. Foi assumida para entregar o RF20 na Sprint 3 sem esperar o cálculo pelas etapas de formação, que depende de mudar o modelo de Pessoa. Tratamento: quando o be #28 entrar, trocar a regra no backend; no frontend muda só o texto do cartão.

**DT02 · Aptidão nos requisitos.** A [revisão dos requisitos](https://github.com/Plataforma-Ecosol/ecosol-docs/blob/main/docs/especificacao-requisitos/revisao-dos-requisitos.md) diz que o indicador ficou fora do RF20. O Plano do Projeto já foi corrigido nesta Wiki. Tratamento: corrigir a revisão no `ecosol-docs` e gerar o PDF de novo.

**DT03 · Saiba mais.** A remoção do código está nas branches `chore/remover-secoes-saiba-mais` do [backend](https://github.com/Plataforma-Ecosol/ecosol-backend/tree/chore/remover-secoes-saiba-mais) e `chore/saiba-mais-sem-api` do [frontend](https://github.com/Plataforma-Ecosol/ecosol-frontend/tree/chore/saiba-mais-sem-api). Tratamento: depois do merge, atualizar o RF22 (seção 1.3 da documentação técnica), a HU23, a matriz de rastreabilidade e o Plano do Projeto.

**DT04 · LGPD.** O rascunho está no PR [be #22](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/22), registrado como dívida técnica desde a Sprint 2. Tratamento: revisão e merge, com a base legal, a política de retenção e o procedimento para pedidos dos titulares.

**DT05 · C4 desatualizado.** A Release 3 criou um caminho que o diagrama não mostra: a equipe entra na área da equipe do Next, que chama a API da equipe no Django com o cookie de sessão do Admin. Tratamento: atualizar o `c4-nivel2-conteineres.drawio` e o `.png` no `ecosol-docs`, com a nova relação e a descrição da API da equipe.

**DT06 · Django 6.0.** No Django 5.2, o campo de URL de um formulário sem `assume_scheme` assume `http` e avisa a cada formulário aberto. Tratamento, nesta atividade: um mixin no Admin passa `assume_scheme="https"` (o padrão do Django 6.0), um teste confere todo campo de URL do Admin, e a suíte passa a tratar como erro qualquer aviso de remoção do Django 6.0.

**DT07 · Bairro em texto livre.** O modelo do MVP guarda o bairro como digitado. Tratamento: normalizar na gravação (tirar espaços sobrando e adotar uma grafia por bairro) com uma migration de dados, ou criar uma tabela de bairros.

**DT08 · Regra duplicada.** As duas cópias têm de mudar juntas; se uma mudar sozinha, o filtro e o Relatório passam a discordar sobre o que é o mesmo bairro. Tratamento: levar as regras de texto (`ordem_alfabetica` e o agrupamento de grafias) para um módulo próprio, usado pela API pública e pelo Relatório.

**DT09 · Testes E2E.** Os casos com Playwright estão na branch [`test/e2e-playwright`](https://github.com/Plataforma-Ecosol/ecosol-frontend/tree/test/e2e-playwright) do frontend. Tratamento: merge e execução no CI.

**DT10 a DT12 · Infraestrutura e processo.** Registradas no backlog do [Plano do Projeto](Plano-do-Projeto) como dívida técnica. Tratamento conforme a prioridade do backlog.

**DT13 · Sprint 3.** Tratamento: registrar a situação real da Sprint 3 nas duas páginas.

## Dívidas tratadas

| DT | Dívida | Tipo | Origem | Situação | Tarefa |
| --- | --- | --- | --- | --- | --- |
| DT14 | A Wiki dizia que as issues ficam no repositório privado `ecosol-gestao` ([decisão 7](Decisões-Técnicas) e [Arquitetura](Arquitetura)), citava só dois testes de LGPD no CI e tratava as fontes de todos os diagramas como `.dot` | Documentação | Não intencional | Tratada (16/12/2026) | [be #80](https://github.com/Plataforma-Ecosol/ecosol-backend/issues/80) |
| DT15 | Testes que passavam com o código errado, e a suíte não isolava o storage de arquivos | Testes | Não intencional | Tratada | [be #12](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/12) |
| DT16 | Os testes do Admin não pegavam as regressões que diziam cobrir | Testes | Não intencional | Tratada | [be #6](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/6) |
| DT17 | A suíte de testes podia criar banco na instância de produção | Testes | Não intencional | Tratada | [be #15](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/15) |
| DT18 | O ambiente local se conectava ao Supabase | Arquitetura | Não intencional | Tratada | [be #11](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/11) |
| DT19 | A ordenação das listagens não tinha desempate, e a paginação podia repetir ou pular itens | Código | Não intencional | Tratada | [be #13](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/13) |
| DT20 | Coordenadas e datas sem restrição de integridade no banco, e um índice redundante | Banco de dados | Não intencional | Tratada | [be #2](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/2) |
| DT21 | O PRD Técnico continuava na versão de antes do MVP, e os guias tinham o caminho errado do compose | Documentação | Não intencional | Tratada | [be #15](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/15) |
| DT22 | O PRD do frontend descrevia algo diferente do que foi implementado | Documentação | Não intencional | Tratada | [fe #8](https://github.com/Plataforma-Ecosol/ecosol-frontend/pull/8) |
| DT23 | Um teste do Relatório dependia da ordenação de texto do banco: passava no ambiente local e falhava no CI | Testes | Não intencional | Tratada | [be #70](https://github.com/Plataforma-Ecosol/ecosol-backend/pull/70) |
| DT24 | O frontend não tinha modelos de PR e de issue | Infraestrutura e processo | Intencional | Tratada | [fe #28](https://github.com/Plataforma-Ecosol/ecosol-frontend/issues/28) |

Ver também [Decisões técnicas](Decisões-Técnicas) e [Plano do Projeto](Plano-do-Projeto).
