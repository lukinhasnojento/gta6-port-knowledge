# Triagem de 2026-12-12 21:00

Coleta em `2026-12-12T21:37:15Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sat, 12 Dec 2026 21:37:15 GMT`; o relógio local da máquina está em UTC-3 e não serve de referência).
Slot de **21:00 de 2026-12-12**. Estado lido: `baselined: true`, `runs: 94`, **2 entradas** em `repos`
e 13 em `gone`. Execução anterior publicada às `2026-12-11T18:08:54Z` (slot de 18:00): intervalo de
**~27 h 28 min sem execução** (nenhuma hora entre 19:00 de 11-12 e 20:00 de 12-12). O cursor antigo
recuperou a janela inteira pelo `compare` — `ahead_by` 4, nenhum `diverged`.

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
| `holdmysocks/SixNG` | **4** — `compare/2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7...master` = `ahead` (`ahead_by` 4, `behind_by` 0, `total_commits` 4, 4 commits na resposta); head `e78164c64b51d4f181111f82b998549ff60f6aae` confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-12T14:24:15Z` (era `2026-12-10T22:33:29Z`); `updated_at` `2026-12-12T06:15:15Z`; `open_issues_count` passou de 0 para **6** | **1** — `#919` "Fix skin tattoo melanin blending and per-record transparent compositing", `created_at` `2026-12-12T14:24:17Z`, head `efbd51e3c2f2c9e654ef21a28cc203793d87e98b`, base `e78164c6`, +221/-30 em 2 arquivos, `Fixes #903`. As outras 5 entradas de `issues` abertas são issues, não PRs: `#917` (`2026-12-12T13:18:14Z`), `#903`, `#858`, `#833`, `#806` | **4** — `#914` (merge `9b7c665d`, `merged_at` `2026-12-11T19:44:39Z`), `#915` (`260f813e`, `20:24:11Z`), `#916` (`ec47169a`, `20:59:45Z`), `#918` (`e78164c6`, `2026-12-12T13:56:15Z`); 4 merges = 4 commits do `compare`, e cada `merge_commit_sha` é igual ao SHA do commit squash. Janela coberta: a página de 100 fechadas por `updated` desc termina em `2026-12-03T07:33:04Z`, abaixo do `last_run` `2026-12-10T22:33:24Z` | **SIM** — critério 2: `e78164c6` é `fix(groom,blender)` e `#919` é `Fixes #903`; nenhum dos 4 SHAs está em `catalogo/defeitos.csv` (critério 1 não acionou) | **deep dive** (1 de 4) |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` confirmado por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`, inalterado; `updated_at` `2026-12-12T00:31:10Z`; `open_issues_count` **57** | **0 novas** — 27 abertas no total; as únicas acima do cursor `#395` continuam `#397` (head `5796a049`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, `00:55:27Z`), ambas já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run` | **NÃO** | fila |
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

- **Soma de `ahead_by` mensurável: 4 commits**, todos no `SixNG`, todos já em `master` por merge
  squash (cada `merge_commit_sha` da lista de PRs é idêntico ao SHA do commit no `compare`). Nenhum
  `diverged`, nenhum histórico reescrito.
- **Critério 1** (hash de defeito do catálogo): não acionou — `9b7c665d`, `260f813e`, `ec47169a` e
  `e78164c6` não aparecem em `catalogo/defeitos.csv`, e nenhum dos 24 `D-xx` do `SixNG` trata de cloth,
  tabela de estilo de groom ou composição de tatuagem.
- **Critério 2** (correção/regressão/reversão): **acionou** — `e78164c6` é `fix(groom,blender): read
  header style counts for coiled locks…` e a `#919` (aberta) é `Fixes #903`. Deep dive feito nas duas.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela é citada em
  `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir; a busca por "pistas" em
  `docs/automacao/` devolve apenas essa linha (quinquagésima sétima execução).
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **4**.

**Deep dive nesta execução:** `SixNG` (4 de 4 commits). **1 de 4 slots** usados. Cursor do `SixNG`
avançou de `2d2b4f78…` para `e78164c6…`; `last_run` de `2026-12-10T22:33:24Z` para
`2026-12-12T13:56:15Z` (o `merged_at` do último merge documentado, `#918`); `last_pr_number` de 872 para
919. Cursor do `xbox-emulator` parado.

Issues: `SixNG` com `open_issues_count` **6** (uma nova, `#917` de `2026-12-12T13:18:14Z`, sem PR
associada); `xbox-emulator` com **57** = 30 issues + 27 PRs, o mesmo número das horas anteriores (a mais
recente segue a `#400`, de `2026-12-05T09:56:56Z`).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
`4.970/5.000` (`used` 30) às `2026-12-12T21:39:47Z`.
