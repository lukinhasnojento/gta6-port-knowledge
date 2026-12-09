# Triagem de 2026-12-08 21:00

Coleta iniciada em `2026-12-08T21:29:30Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 21:29:30 GMT` no primeiro pedido HTTP). Estado lido: `baselined: true`, `runs: 84`,
**2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada é a de 2026-12-08 07:00
(`updated` `2026-12-08T07:10:00Z`): **14 h 19 min de intervalo**, com os slots das 08:00 às 20:00 sem
execução (buraco de agendamento, não de coleta — o cursor de commits `0c216c3d` e o de merges
`2026-12-08T01:54:29Z` cobrem todo o intervalo).

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da hora 07:00, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **7** — `compare/0c216c3d...master` = `ahead` (`ahead_by` 7, `behind_by` 0, `total_commits` 7); head `0af362f14a980db8da5429aaf277f75ff81629c2`; `pushed_at` `2026-12-08T18:16:28Z` e `updated_at` `2026-12-08T18:25:58Z` | **0** — `pulls?state=open&per_page=100` devolve lista vazia; `open_issues_count` 6, todos issues (#883, #880, #878, #875, #833, #806) | **7** desde `2026-12-08T01:54:29Z` — `#873` `76e1e33b` (13:48:19Z), `#874` `1f52a552` (15:08:03Z), `#876` `7010e884` (15:33:03Z), `#877` `ae3eeea4` (16:59:46Z), `#879` `096010a6` (17:14:07Z), `#881` `6c8800cd` (17:31:33Z), `#882` `0af362f1` (18:16:22Z); a página de 100 fechadas por `updated` desc termina na `#738` (`2026-12-01T21:43:06Z`), abaixo do cursor, e a PR seguinte ao cursor (`#872`) tem `mergedAt` exatamente igual a ele | SIM — critério 2 (`Fixes #870` na #873, `Fixes #858` na #877, `Fixes #762` na #874, `Fixes #833` na #881 e `Refs #833` na #879; 5 dos 7 commits são correção declarada) | **deep dive** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5`; `pushed_at` `2025-11-25T13:47:56Z` e `updated_at` `2026-12-08T19:12:19Z` | **0 novas** — **27** abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`, head `5796a049`) e `#398` (`00:55:27Z`, head `58006613`) estão acima do cursor `#395`, ambas com `updated_at` igual ao `created_at`; já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 7 commits, todos no `SixNG`.** Os 7 SHA de `compare` são exatamente
  os 7 `merge_commit_sha` das PRs fechadas na janela, cada um com **um único pai** (cadeia linear
  `0c216c3d` → `76e1e33b` → `1f52a552` → `7010e884` → `ae3eeea4` → `096010a6` → `6c8800cd` →
  `0af362f1`), ou seja, squash sem reescrita de histórico. Nenhum `diverged`, nenhum histórico reescrito.
- **`xbox-emulator` sem delta e sem escrita**: `pushed_at` parado em `2025-11-25T13:47:56Z`; o
  `updated_at` mudou para `2026-12-08T19:12:19Z` (era `2026-12-07T23:11:13Z`) sem commit novo — movimento
  de metadado, atribuição NAO VERIFICADO.
- **Sinal do `SixNG` é amplo, não marginal:** duas issues fecharam nesta janela (#870 às 13:48:21Z pela
  #873, #858 às 16:59:47Z pela #877) e as duas outras referências (#762 e #833) são correção de defeito
  de exportação/visual. Os 7 commits somam **+1777/-238** (soma por PR: 774+451+4+165+124+255+4
  adições e 63+47+4+53+49+18+4 remoções) em **12 arquivos distintos** (`README.md`,
  `scripts/blender_helper_constraints.py`, `scripts/tests/test_blender_helper_constraints.py`,
  `crates/sixng-core/src/{export,fabric,outfit,packparts}.rs`,
  `crates/sixng-gui/src/{model_view.rs,fabric.rs,shader.wgsl}`, `Cargo.toml`, `Cargo.lock`).
- **Critério 1** (hash de defeito do catálogo): não acionou. `grep` dos 7 SHAs e dos 7 `merge_commit_sha`
  em `catalogo/defeitos.csv` = 0; nenhuma das 24 linhas `D-xx` do `SixNG` trata de tecido/UDIM, Toksvig,
  constraints de Blender ou pesos de helper (`D-03` é normal map em frame tangente, `D-22` é contagem de
  mips, ambas vizinhas de assunto e não tocadas).
- **Critério 2** (correção/regressão/reversão): **acionou** — cinco dos sete commits são correção
  declarada, com issue fechada no mesmo minuto em dois casos.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em nenhum arquivo
  do acervo (quadragésima sétima execução; a busca por "pistas" em `docs/` devolve só essa própria linha).
  Nesta hora não há PR aberta em nenhum dos dois repositórios.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **7**.

**Deep dive nesta execução:** `holdmysocks/SixNG` — **1 de 4 slots** usados, 7 de 7 commits
documentados (o teto de 40 não cortou). `omonkeyz/xbox-emulator` mantém o cursor parado na triagem.

**Falhas:** nenhuma de coleta nesta hora. Nenhum 403 autenticado, nenhum retry, nenhum `_falhas.md`.
