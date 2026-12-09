# Última execução — 2026-12-08 22:00

**Hora da coleta:** `2026-12-08T22:07:14Z` a `2026-12-08T22:09:32Z` (UTC real pelo header `Date` do
GitHub, que marcava `Tue, 08 Dec 2026 22:07:19 GMT` no primeiro pedido HTTP e `22:09:32 GMT` na
conferência do rate limit). Intervalo de **27 min** desde a execução anterior (`updated` era
`2026-12-08T21:40:00Z`) — janela curta, sem slot perdido.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da hora 21:00; nenhum
voltou).

**Repositórios documentados:** 0. **0 de 4 slots** de deep dive usados — nenhum dos quatro critérios
acionou.

**Commits na janela:** 0. **Merges na janela:** 0. **PRs abertas novas:** 0. **Issues novas:** 0.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
`compare/0af362f1...master` = `identical` (`ahead_by` 0, `behind_by` 0) e `compare/a618736d...main` =
`identical`. Nenhum `diverged`, nenhum histórico reescrito.

**Hora vazia nos dois repositórios:**

- `holdmysocks/SixNG`: head `0af362f14a980db8da5429aaf277f75ff81629c2`, confirmado por `git ls-remote`
  em `refs/heads/master` (o tag `v0.43.1` segue em `014196fb`). `pushed_at`
  `2026-12-08T18:16:28Z` e `updated_at` `2026-12-08T18:25:58Z`, **os mesmos valores da hora 21:00** — é
  a primeira hora desde 2026-12-07 em que nem o `updated_at` se move (nas horas 07:00 e 21:00 ele tinha
  subido por `WatchEvent`/`IssueCommentEvent` de terceiros). `pulls?state=open&per_page=100` devolve
  **lista vazia**; `open_issues_count` 6, todas issues (`#883`, `#880`, `#878`, `#875`, `#833`, `#806`).
  A página de 100 fechadas por `updated` desc tem a `#882` no topo com `mergedAt` `2026-12-08T18:16:22Z`
  — exatamente o `last_run`, já documentada às 21:00 — e termina na `#748` (`2026-12-02T01:00:26Z`),
  abaixo do cursor, logo a janela inteira foi coberta e **0 merges** é resultado de coleta, não de
  página cortada.
- `omonkeyz/xbox-emulator`: `compare` `identical` em `a618736d`
  (`a618736df799d21d9a565d08893355fc3c96fdf5`); `pushed_at` `2025-11-25T13:47:56Z` e `updated_at`
  `2026-12-08T19:12:19Z`, também idênticos à hora 21:00. 27 PRs abertas, com `#397` (head `5796a049`) e
  `#398` (head `58006613`) como as únicas acima do cursor `#395`, ambas com `updated_at` igual ao
  `created_at` e já conferidas pelo diff contra o catálogo em 2026-12-05 22:00. 0 merges desde
  `2026-11-26T04:15:00Z`: a página de 100 fechadas por `updated` desc termina em
  `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at`. 30 issues + 27
  PRs = **57**, o `open_issues_count` lido; a issue mais recente segue a `#400`
  (`2026-12-05T09:56:56Z`).

**Sinal e critérios:** critério 1 **não acionou** (nenhum SHA e nenhum merge na janela; `grep` de
`0af362f1`, `76e1e33b` e `SixNG` em `catalogo/defeitos.csv`, 306 linhas, = 0); critério 2 **não
acionou** (nenhum commit novo); critério 3 **não avaliável** (a tabela de pistas é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe como tabela em nenhum arquivo do acervo —
quadragésima oitava execução; não há PR aberta no `SixNG` e as duas do `xbox-emulator` acima do cursor já
foram lidas pelo diff); critério 4 não acionou (maior atraso 0).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`.

**Rate limit:** 4.935/5.000 na abertura (`22:07:19Z`, `used` 65) e 4.900/5.000 em `22:09:32Z` (`used`
100).

**O que ficou de fora:** os 4 slots de deep dive (livres). Os dois repositórios mantêm o cursor parado na
triagem; o próximo ciclo decide. `backlog` segue `["omonkeyz/xbox-emulator"]`.

**Estado:** `runs` 85 → **86**; `updated` **`2026-12-08T22:09:32Z`**; `last_error` `null`. Cursores
**parados nos dois**: `SixNG` em `0af362f1` / `2026-12-08T18:16:22Z` / 872 e `xbox-emulator` em
`a618736d` / `2026-11-26T04:15:00Z` / 395. Os 13 `gone` tiveram `checked_at` atualizado para
`2026-12-08T22:09:32Z`.

**NAO VERIFICADO:** nada de conteúdo — não houve diff a conferir nesta execução. O que não foi verificado
é justamente o que exigiria leitura de código: nenhum commit, PR ou merge entrou na janela, então o
acervo não documenta nada novo e nenhuma afirmação de diff é feita aqui.

## Resultado do push

**Commit de documentos `029bf81` (`docs(updates): 2026-12-08 22:00`): sucesso.** Quatro arquivos
(`docs/updates/2026-12-08/22/_triagem.md` novo, `docs/updates/INDEX.md`, `state/watch.json`,
`state/last-run.md`), 132 inserções e 100 remoções. A `public` foi enviada como
`52b6bbb..029bf81 public -> main` para `origin` (repositório público) e `git ls-remote origin main`
devolveu `029bf810fc4b29c6d519666eb583942a61e1be2c`, igual ao `HEAD` da `public` no momento do push. A
`main` recebeu **um** `git merge --no-ff public` (`0dc04d8`, `merge updates 2026-12-08 22:00`) e foi
enviada como `60c80bc..0dc04d8 main -> main` para `private`; `git ls-remote private main` devolveu
`0dc04d8e3b4c2a6910ca66613dcf9c3d9938e61f`, igual ao `HEAD` local da `main`.

Este parágrafo de fechamento foi escrito **depois** do merge único do ciclo. Para não abrir um segundo
merge na mesma execução, ele é enviado só para a `public` (segundo push a `origin main`, na mesma
rodada); a `main` privada fica em `0dc04d8` e recebe este commit junto do delta do próximo ciclo, no
merge único daquela execução.
