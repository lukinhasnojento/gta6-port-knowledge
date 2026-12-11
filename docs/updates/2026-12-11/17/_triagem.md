# Triagem de 2026-12-11 17:00

Coleta em `2026-12-11T17:07:16Z` (UTC real pelo header `Date` do GitHub, que marcava
`Fri, 11 Dec 2026 17:07:16 GMT`). Slot de 17:00 de 2026-12-11. Estado lido: `baselined: true`,
`runs: 92`, **2 entradas** em `repos` e 13 em `gone`. Execução anterior publicada às
`2026-12-11T16:19:09Z` (slot de 16:00): intervalo de **~48 min**.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da execução anterior; nenhum voltou. O
`ivall/xcl` respondeu 451 direto, sem o 301 do endpoint antigo.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-10T22:33:29Z` (o mesmo da hora 01:00 e da 16:00); `updated_at` `2026-12-11T03:49:09Z`, **inalterado desde a hora 16:00** (já explicado então pelo `WatchEvent` de `BossDaily` em `03:49:08Z`, sem escrita); `open_issues_count` **0** | **0** — `pulls?state=open&per_page=100` devolve lista vazia | **0** — a PR mais recente da página de 100 fechadas por `updated` desc é a `#912`, com `merged_at` **`2026-12-10T22:33:24Z`, exatamente o `last_run`** (já documentada às 23:00 de 2026-12-10); a página termina em `2026-12-03T00:30:36Z` | **NÃO** | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` confirmado por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`; `updated_at` `2026-12-11T14:44:37Z`, **inalterado desde a hora 16:00** (metadado novo a partir de `2026-12-11T00:19:08Z`, **sem escrita** — a amostra de 20 eventos públicos termina no `WatchEvent` de `mfandino94` em `2026-12-10T22:09:12Z` e não cobre o horário; atribuição NAO VERIFICADO); `open_issues_count` **57** | **0 novas** — 27 abertas no total; só `#397` (`created_at` `2026-12-03T00:55:24Z`, head `5796a049`, `updated_at` igual ao `created_at`) e `#398` (`00:55:27Z`, head `58006613`, `updated_at` igual ao `created_at`) estão acima do cursor `#395`, ambas já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | **NÃO** | fila |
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
  `git ls-remote`. Os dois `pushed_at` não mudaram desde a execução anterior, e os dois `updated_at`
  também estão idênticos aos da hora 16:00 — nenhum metadado novo em 48 min.
- **Critério 1** (hash de defeito do catálogo): não acionou — não há commit nem merge na janela.
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir como tabela; a busca por
  "pistas" em `docs/automacao/` devolve apenas essa linha (quinquagésima quinta execução). Além disso
  **não há PR aberta** no `SixNG` (`pulls?state=open` vazio) e nenhuma PR nova no `xbox-emulator` nesta
  janela — as duas acima do cursor `#395` já foram lidas pelo diff.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum — **0 de 4 slots**, hora vazia. Cursores **parados nos dois**:
`SixNG` em `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` / `2026-12-10T22:33:24Z` / 872 e `xbox-emulator`
em `a618736df799d21d9a565d08893355fc3c96fdf5` / `2026-11-26T04:15:00Z` / 395.

Issues: nenhuma nova nos dois. `SixNG` com `open_issues_count` **0**; `xbox-emulator` com **57** = 30
issues + 27 PRs, o mesmo número da hora 16:00 (a issue mais recente segue a `#400`, de
`2026-12-05T09:56:56Z`, anterior à janela).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit `4.996/5.000`
(`used` 4) às `2026-12-11T17:09Z`. A sessão começou com `4.998/5.000` (`used` 2).
