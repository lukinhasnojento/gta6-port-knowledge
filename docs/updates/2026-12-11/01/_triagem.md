# Triagem de 2026-12-11 01:00

Coleta em `2026-12-11T01:07:26Z` (UTC real pelo header `Date` do GitHub, que marcava
`Fri, 11 Dec 2026 01:07:26 GMT`). Slot de 01:00 de 2026-12-11. Estado lido: `baselined: true`,
`runs: 90`, **2 entradas** em `repos` e 13 em `gone`. Execução anterior publicada às
`2026-12-11T00:09:19Z` (slot de 00:00): intervalo de **~58 min**, sem slot perdido.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da execução anterior; nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-10T22:33:29Z` e `updated_at` `2026-12-10T19:32:34Z`, os mesmos da hora 00:00; `open_issues_count` **0** | **0** — `pulls?state=open&per_page=100` devolve lista vazia | **0** — a PR mais recente da página de 100 fechadas por `updated` desc é a `#912`, com `merged_at` **`2026-12-10T22:33:24Z`, exatamente o `last_run`** (já documentada às 23:00); a página termina em `2026-12-03T00:30:36Z` e nenhuma das 100 tem `merged_at` acima do cursor | **NÃO** | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` confirmado por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`; `updated_at` `2026-12-11T00:19:08Z` (metadado novo a partir de `2026-12-10T22:09:12Z`, **sem escrita** — a amostra de 20 eventos públicos termina no `WatchEvent` de `mfandino94` em `22:09:12Z`; atribuição NAO VERIFICADO) | **0 novas** — 27 abertas no total; a mais recente é a `#398` (`created_at` `2026-12-03T00:55:27Z`), anterior a esta janela; só `#397` (`00:55:24Z`) e `#398` estão acima do cursor `#395`, ambas já conferidas pelo diff em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | **NÃO** | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `DexNom/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `uiliannn/VItoriaBr` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `fxceless/victory-fork` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `brcly/TuxBox` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |

## Sinais

- **Soma de `ahead_by` mensurável: 0 commits.** Nenhum `diverged`, nenhum histórico reescrito, nenhum
  merge na janela. Os dois cursores de commit apontam para os heads atuais, reconfirmados por
  `git ls-remote`.
- **Critério 1** (hash de defeito do catálogo): não acionou — não há commit nem merge na janela.
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir como tabela; a busca por
  "pistas" em `docs/automacao/` devolve apenas essa linha (quinquagésima terceira execução). Além disso
  **não há PR aberta** no `SixNG` (`pulls?state=open` vazio) e nenhuma PR nova no `xbox-emulator` nesta
  janela — as duas acima do cursor `#395` já foram lidas pelo diff.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum — **0 de 4 slots**, hora vazia. Cursores **parados nos dois**:
`SixNG` em `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` / `2026-12-10T22:33:24Z` / 872 e `xbox-emulator`
em `a618736df799d21d9a565d08893355fc3c96fdf5` / `2026-11-26T04:15:00Z` / 395.

Issues: nenhuma nova nos dois. `SixNG` com `open_issues_count` **0**; `xbox-emulator` com **57** =
30 issues + 27 PRs (`issues?state=open` filtrado por `pull_request == null` = 30), a mais recente a
`#400` (`2026-12-05T09:56:56Z`), anterior à janela.

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
`4.966/5.000` (`used` 34) às `2026-12-11T01:09:14Z`.
