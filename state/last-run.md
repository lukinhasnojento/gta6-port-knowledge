# Última execução — 2026-12-13 20:00

**Hora da coleta:** `2026-12-13T20:38:54Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 20:38:54 GMT` em `api.github.com`; o relógio local da máquina está em UTC-3 e não
serve de referência), com a última conferência (os 13 `gone`) às `20:40:12Z`. Slot de **20:00 de
2026-12-13**. Intervalo de **~1 h 30 min** desde a execução anterior (`updated` era
`2026-12-13T19:09:23Z`, slot de 19:00) — o dobro das horas vizinhas.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404, os mesmos status da execução anterior; nenhum voltou). O
procedimento fala em "os 14" (e a tabela de nomes tem 15), mas `state/watch.json` tem **2 entradas em
`repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03 — 15 no total, todas contabilizadas.

**Repositórios documentados:** **nenhum**. **0 de 4 slots** de deep dive usados — hora vazia.

**Commits na janela:** **0**. **Merges na janela:** **0**. **PRs abertas novas:** **0**. **Issues novas:**
**0**.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
Heads confirmados por `git ls-remote`: `SixNG` `e78164c64b51d4f181111f82b998549ff60f6aae` em
`refs/heads/master`, `xbox-emulator` `a618736df799d21d9a565d08893355fc3c96fdf5` em `refs/heads/main`.

**Por repositório:**

- `holdmysocks/SixNG` — `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2026-12-12T14:24:15Z` e `updated_at`
  `2026-12-12T06:15:15Z`, ambos inalterados há mais de 16 h. **0 PRs novas**: 1 aberta, a `#919`
  (`created_at` `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), já
  documentada, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas são issues,
  não PRs (`#858` com `updated_at` `2026-12-12T17:33:10Z`, `#833` e `#806` em `14:29:57Z` de 12-12,
  `#903` em `14:24:19Z`, `#917`); `open_issues_count` **6**. **0 merges** depois de
  `2026-12-12T13:56:15Z`: a página de 100 PRs fechadas por `updated` desc tem a mais recente na `#918`
  (`updated_at` `2026-12-12T13:56:17Z`, `merged_at` `2026-12-12T13:56:15Z`, `merge_commit_sha`
  `e78164c6` — o próprio head e exatamente o `last_run`); o merge anterior é a `#916`
  (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a`), e a página termina em
  `2026-12-03T07:33:04Z`, abaixo do cursor. `PushEvent` mais recente da amostra pública:
  `2026-12-12T13:56:16Z` (o merge da `#918`). Cursor parado.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z`, inalterado;
  o `updated_at` **mudou de `2026-12-13T14:15:02Z` para `2026-12-13T19:18:39Z` sem escrita**: o
  `WatchEvent` de `lh631` em `2026-12-13T14:15:02Z` continua sendo o primeiro item de
  `repos/omonkeyz/xbox-emulator/events?per_page=5`, é **anterior** ao novo `updated_at` e não há
  `PushEvent` depois de `2025-11-25` — a atribuição desse metadado é **NAO VERIFICADO**. **0 PRs novas**:
  27 abertas, e só `#397` (head `5796a049`, base `a618736d`, `created_at`/`updated_at`
  `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, `00:55:27Z`) estão acima do cursor `#395` — ambas de
  2026-12-03 com `updated_at` igual ao `created_at`, já conferidas pelo diff em 2026-12-05 22:00.
  **0 merges** desde `2026-11-26T04:15:00Z`: a página de 100 fechadas por `updated` desc devolve **zero**
  PRs com `merged_at`, tem a mais recente na `#277` (`2026-11-27T11:42:43Z`, fechada sem merge) e termina
  na `#269` (`updated_at`/`closed_at` `2026-11-25T13:08:42Z`), abaixo do `last_run`.
  `open_issues_count` **57** = 30 issues + 27 PRs; o item mais recente em `updated_at` segue a `#396`
  (`closed`, `2026-12-08T12:22:30Z`). Cursor parado.

**Triagem:** `docs/updates/2026-12-13/20/_triagem.md` (15 linhas de repositório, das quais 13 marcadas
`gone` / `NAO VERIFICADO`).

**Falhas:** uma falha de **rede** na primeira chamada de `compare` do `SixNG`
(`dial tcp 4.228.31.149:443: connectex: ... o host conectado não respondeu`), recuperada na primeira
repetição; não é 403 nem rate limit, e não houve laço de retry. Nenhum outro erro, nenhum `_falhas.md`
desta hora. Rate limit autenticado: **5.000/5.000** no início da coleta (a janela havia reiniciado) —
nenhum pedido recusado.

**Critérios de deep dive:** o 1 não acionou (nenhum SHA e nenhum merge na janela;
`catalogo/defeitos.csv` com 306 linhas, 305 defeitos, 24 citando `SixNG` e 24 citando `xbox-emulator`); o
2 não acionou (nenhum commit novo); o **3 segue não avaliável** (a tabela de pistas é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe — a busca por "pistas" em `docs/**/*.md`
devolve só essa linha, as do `INDEX.md` e os registros históricos do próprio acervo; **sexagésima sétima
execução**); o 4 não acionou (maior atraso 0).

**Verificação executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos
(`default_branch`, `pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as
branches default; lista de PRs abertas (`pulls?state=open&per_page=100`) nos dois; página de 100 PRs
fechadas ordenada por `updated` desc para a janela de merges, com exame de todos os `merged_at` da
página; lista de issues (`issues?state=all&sort=updated&direction=desc`) nos dois; amostra de eventos
públicos nos dois; 13 requisições `gh api -i` para o status dos `gone`; `Date` do GitHub; headers de rate
limit. Nada foi compilado, baixado por codeload ou executado nesta hora — não havia código novo para ler.

**NAO VERIFICADO:** a atribuição do novo `updated_at` do `xbox-emulator` (metadado mudou sem evento
público correspondente e sem escrita). Fora isso, nada além do acima; não há afirmação nesta execução
que dependa de diff, build ou teste — as afirmações de estado são todas de API/HTTP e estão com hash ou
número.
