# Última execução — 2026-12-08 07:00

**Hora da coleta:** `2026-12-08T07:07:09Z` a `2026-12-08T07:08:52Z` (UTC real pelo header `Date` do
GitHub, que marcava `Tue, 08 Dec 2026 07:07:09 GMT` no primeiro pedido e `07:08:52 GMT` no último).
Intervalo de **57 min** desde a execução anterior (`updated` era `2026-12-08T06:10:00Z`); nenhum slot
perdido — o cursor de commits (`0c216c3d`) e o de merges (`2026-12-08T01:54:29Z`) cobrem todo o
intervalo.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404, os mesmos status da hora 06:00; nenhum voltou).

**Repositórios documentados:** 0. Nenhum dos quatro critérios de deep dive acionou, e o procedimento
proíbe documentação vazia. **0 de 4 slots** usados.

**Commits na janela:** 0. **Merges na janela:** 0. **PRs abertas novas:** 0. **Issues novas:** 0.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
`compare/0c216c3d...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0) e
`compare/a618736d...main` = `identical`. Nenhum `diverged`, nenhum histórico reescrito. O head remoto foi
conferido por `git ls-remote`: `refs/heads/master` = `0c216c3d01ec34795eec510426857b91c6914c2b` e
`refs/heads/main` = `a618736df799d21d9a565d08893355fc3c96fdf5`, ambos iguais aos cursores gravados.

**A coleta de merges devolve o próprio cursor:** na página de 100 PRs fechadas por `updated` descendente
do `SixNG`, a mais recente é a `#872`, com `merged_at` `2026-12-08T01:54:29Z` — exatamente o `last_run`.
O filtro é inclusivo, então ela reaparece em toda hora em que o cursor não andar; contá-la de novo
inflaria a janela. Filtrada a página por `merged_at` acima do cursor, o resultado é **0**. A página
termina em `2026-12-01T21:43:06Z` (`#738`), abaixo do cursor, então nada ficou fora da amostra.

**`SixNG` sem nenhum metadado novo:** `pushed_at` `2026-12-08T01:54:34Z` e `updated_at`
`2026-12-08T05:15:35Z`, os dois idênticos aos lidos às 06:00. A amostra de 15 eventos do repositório não
traz nada posterior ao `WatchEvent` de `abarrios24` (`05:15:34Z`) que já explicava o `updated_at` da hora
anterior; o evento mais recente listado segue sendo o `IssueCommentEvent` de `holdmysocks` em
`01:54:52Z`. `pulls?state=open` devolve lista vazia; `open_issues_count` 1 é só a issue `#870`
(`created_at` `2026-12-08T00:26:51Z`, `updated_at` `00:41:19Z`, anterior ao `last_run`). A lista de
fechadas começa na `#872`, logo **não existe PR de número maior** — não houve PR aberta e fechada entre
as duas coletas.

**`xbox-emulator` sem delta e sem metadado novo:** `pushed_at` parado em `2025-11-25T13:47:56Z`,
`updated_at` `2026-12-07T23:11:13Z` igual ao das horas 00:00 a 06:00. 27 PRs abertas, com `#397`
(`2026-12-03T00:55:24Z`, head `5796a049`) e `#398` (`00:55:27Z`, head `58006613`) como as únicas acima
do cursor `#395` e `updated_at` igual ao `created_at`; 0 merges desde `2026-11-26T04:15:00Z` (página de
100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das
100 tem `merged_at`; a mais recente é a `#277`, fechada sem merge em `2026-11-27T11:42:43Z`); 31 issues +
27 PRs = 58, o `open_issues_count` lido (conferido item a item na lista `issues?state=open`); a issue
mais recente segue a `#400` (`2026-12-05T09:56:56Z`).

**Triagem (os quatro critérios):** critério 1 sem objeto (nenhum SHA na janela para confrontar com
`catalogo/defeitos.csv`); critério 2 sem objeto (nenhum commit ou merge novo); critério 3 **não
avaliável** (a tabela de pistas é citada em `docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe
como tabela em nenhum arquivo do acervo — a busca por "pistas" em `docs/` devolve só essa própria linha,
quadragésima sexta execução — e nesta hora não há PR aberta no `SixNG`, enquanto as duas do
`xbox-emulator` acima do cursor já foram conferidas pelo diff em 2026-12-05 22:00); critério 4 não
acionou (maior atraso 0).

**Falhas:** nenhuma falha de coleta. O `curl` sem token devolveu 403 de cota anônima nos treze `gone`
(medição inválida, não rate limit autenticado); a conferência foi refeita com `gh api -i` e é a
registrada acima. Nenhum 403 autenticado, nenhum retry, nenhum `_falhas.md`.

**Rate limit:** 4.981/5.000 na abertura (`07:07:09Z`, `used` 19) e 4.983/5.000 às `07:08:52Z` (`used` 17,
janela resetada no meio da coleta — o `reset` avançou de `1796713682` para `1796717283`).

**O que ficou de fora:** os 4 slots de deep dive, todos livres. Os dois ativos mantêm o cursor parado; o
próximo ciclo decide.

**NAO VERIFICADO:** nada foi executado sobre código nesta hora — não houve árvore nova para testar, e os
resultados de `cargo test` citados nas horas anteriores não foram reexecutados.

**Estado:** `runs` 83 → **84**; `updated` **`2026-12-08T07:10:00Z`**; `last_error` `null`.
`SixNG`: `last_commit` `0c216c3d`, `last_run` `2026-12-08T01:54:29Z` e `last_pr_number` 872 — todos
parados. `xbox-emulator`: tudo parado (`a618736d`, `2026-11-26T04:15:00Z`, `395`). Os 13 `gone` tiveram
`checked_at` atualizado para `2026-12-08T07:10:00Z`. `backlog` segue `["omonkeyz/xbox-emulator"]`,
consumido por nenhum deep dive.

## Resultado do push

**Commit de documentos `c9581b9` (`docs(updates): 2026-12-08 07:00`): sucesso.** Quatro arquivos
(`docs/updates/2026-12-08/07/_triagem.md` novo, `docs/updates/INDEX.md`, `state/watch.json`,
`state/last-run.md`), 129 inserções e 67 remoções. A `public` foi enviada como
`a748210..c9581b9 public -> main` para `origin` (repositório público) e `git ls-remote origin main`
devolveu `c9581b9ce76afe4011e96b144099b70e8011bc9c`, igual ao `HEAD` da `public` no momento do push. A
`main` recebeu **um** `git merge --no-ff public` (`501250d`, `merge updates 2026-12-08 07:00`) e foi
enviada como `5e57087..501250d main -> main` para `private`; `git ls-remote private main` devolveu
`501250d49c008ae56e89cc1a9f39e8115c10b463`, igual ao `HEAD` local da `main`.

Este parágrafo de fechamento foi escrito **depois** do merge único do ciclo. Para não abrir um segundo
merge na mesma execução, ele é enviado só para a `public` (segundo push a `origin main`, na mesma
rodada); a `main` privada fica em `501250d` e recebe este commit junto do delta do próximo ciclo, no
merge único daquela execução.
