# Última execução — 2026-12-08 23:00

**Hora da coleta:** `2026-12-08T23:07:09Z` a `2026-12-08T23:09:16Z` (UTC real pelo header `Date` do
GitHub, que marcava `Tue, 08 Dec 2026 23:07:09 GMT` no primeiro pedido HTTP e `23:09:16 GMT` na
conferência final do rate limit). Intervalo de **58 min** desde a execução anterior (`updated` era
`2026-12-08T22:09:32Z`) — janela de uma hora, sem slot perdido.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da hora 22:00; nenhum
voltou).

**Repositórios documentados:** 0. **0 de 4 slots** de deep dive usados — nenhum dos quatro critérios
acionou.

**Commits na janela:** 0. **Merges na janela:** 0. **PRs abertas novas:** 0. **Issues novas:** 0.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
`compare/0af362f1...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0) e
`compare/a618736d...main` = `identical`. Nenhum `diverged`, nenhum histórico reescrito.

**Hora vazia nos dois repositórios:**

- `holdmysocks/SixNG`: head `0af362f14a980db8da5429aaf277f75ff81629c2`, confirmado por `git ls-remote`
  em `refs/heads/master` (o tag `v0.43.1` segue em `014196fb`); é o squash
  `chore: bump version to 0.44.2 (#882)` de `2026-12-08T18:16:21Z`, com o pai único `6c8800cd` já
  documentado às 21:00. `pushed_at` segue `2026-12-08T18:16:28Z`; o `updated_at` subiu de
  `18:25:58Z` para `2026-12-08T23:00:50Z` e a amostra de 30 eventos explica o salto: `WatchEvent` de
  `shadow9owo` em `23:00:49Z`. Depois do `PushEvent` de `16:59:47Z` **não há nenhum `PushEvent`** na
  amostra — só `IssueCommentEvent` (`18:42:57Z`, `18:51:17Z`), `IssuesEvent` (`18:50:55Z`) e esse
  watch —, então é movimento de metadado **sem escrita**. `pulls?state=open&per_page=100` devolve
  **lista vazia**; `open_issues_count` 6, todas issues (`#883`, `#880`, `#878`, `#875`, `#833`,
  `#806`), todas com `updated_at` anterior ao início desta coleta. A página de 100 fechadas por
  `updated` desc tem a `#882` no topo com `mergedAt` `2026-12-08T18:16:22Z` — exatamente o `last_run`,
  já documentada às 21:00 — e termina na `#748` (`2026-12-02T01:00:26Z`), abaixo do cursor, logo a
  janela inteira foi coberta e **0 merges** é resultado de coleta, não de página cortada.
- `omonkeyz/xbox-emulator`: `compare` `identical` em `a618736d`
  (`a618736df799d21d9a565d08893355fc3c96fdf5`, reconferido por `git ls-remote` em `refs/heads/main`);
  `pushed_at` `2025-11-25T13:47:56Z` e `updated_at` `2026-12-08T19:12:19Z`, ambos idênticos à hora
  22:00. 27 PRs abertas, com `#397` (head `5796a049`) e `#398` (head `58006613`) como as únicas acima
  do cursor `#395`, ambas com `updated_at` igual ao `created_at` e já conferidas pelo diff contra o
  catálogo em 2026-12-05 22:00. 0 merges desde `2026-11-26T04:15:00Z`: a página de 100 fechadas por
  `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem
  `merged_at`. 30 issues + 27 PRs = **57**, o `open_issues_count` lido; a issue mais recente segue a
  `#400` (`2026-12-05T09:56:56Z`).

**Sinal e critérios:** critério 1 **não acionou** (nenhum SHA e nenhum merge na janela;
`catalogo/defeitos.csv` tem 306 linhas, 24 delas citando `SixNG`); critério 2 **não acionou** (nenhum
commit novo); critério 3 **não avaliável** (a tabela de pistas é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe como tabela em nenhum arquivo do acervo —
quadragésima nona execução; não há PR aberta no `SixNG` e as duas do `xbox-emulator` acima do cursor
já foram lidas pelo diff); critério 4 não acionou (maior atraso 0).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`.

**Rate limit:** 4.971/5.000 no meio da coleta (`23:07Z`, `used` 29) e 4.967/5.000 em `23:09Z`
(`used` 33).

**O que ficou de fora:** os 4 slots de deep dive (livres). Os dois repositórios mantêm o cursor parado
na triagem; o próximo ciclo decide. `backlog` segue `["omonkeyz/xbox-emulator"]`.

**Estado:** `runs` 86 → **87**; `updated` **`2026-12-08T23:09:16Z`**; `last_error` `null`. Cursores
**parados nos dois**: `SixNG` em `0af362f1` / `2026-12-08T18:16:22Z` / 872 e `xbox-emulator` em
`a618736d` / `2026-11-26T04:15:00Z` / 395. Os 13 `gone` tiveram `checked_at` atualizado para
`2026-12-08T23:09:16Z`.

**NAO VERIFICADO:** nada de conteúdo — não houve diff a conferir nesta execução. O que não foi
verificado é justamente o que exigiria leitura de código: nenhum commit, PR ou merge entrou na janela,
então o acervo não documenta nada novo e nenhuma afirmação de diff é feita aqui.

## Resultado do push

**Commit de documentos `5d4563f` (`docs(updates): 2026-12-08 23:00`): sucesso.** Quatro arquivos
(`docs/updates/2026-12-08/23/_triagem.md` novo, `docs/updates/INDEX.md`, `state/watch.json`,
`state/last-run.md`), 130 inserções e 73 remoções. A `public` foi enviada como
`17b3316..5d4563f public -> main` para `origin` (repositório público) e `git ls-remote origin main`
devolveu `5d4563f00095396455f91b8e47f63b379314896c`, igual ao `HEAD` da `public` no momento do push. A
`main` recebeu **um** `git merge --no-ff public` (`4c01c83`, `merge updates 2026-12-08 23:00`) e foi
enviada como `0dc04d8..4c01c83 main -> main` para `private`; `git ls-remote private main` devolveu
`4c01c835028c19ea75a67e116bce204eb8ecefd9`, igual ao `HEAD` local da `main`.

Este parágrafo de fechamento foi escrito **depois** do merge único do ciclo. Para não abrir um segundo
merge na mesma execução, ele é enviado só para a `public` (segundo push a `origin main`, na mesma
rodada); a `main` privada fica em `4c01c83` e recebe este commit junto do delta do próximo ciclo, no
merge único daquela execução.
