# Triagem de 2026-12-13 17:00

Coleta em `2026-12-13T17:14:48Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 17:14:48 GMT` em `api.github.com`; o relógio local da máquina está em UTC-3 e não
serve de referência), última conferência às `17:18Z`. Slot de **17:00 de 2026-12-13**. Estado lido:
`baselined: true`, `runs: 101`, **2 entradas** em `repos` e 13 em `gone`. Execução anterior publicada
com `updated` em `2026-12-13T03:09:24Z` (slot de 03:00): intervalo de **~14 h 05 min**, sem execução
nos slots de 04:00 a 16:00 (buraco de agendamento, não de coleta — os cursores estavam nos heads e não
havia nada a recuperar).

`default_branch` reconferido nos dois: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. O total continua **15 repositórios** = 2 ativos +
13 em `gone`, e os 13 foram reconferidos por HTTP (`gh api -i repos/<repo>`): **nove 451**
(`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`,
`DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
`trustno1-coder/VIctory-NVIDIA`) e **quatro 404** (`avatarmanz/VIctory-7900XTX`,
`Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`, `walkthestars/GTA6-Asset-Info`). Os mesmos treze
status da execução anterior; nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `e78164c64b51d4f181111f82b998549ff60f6aae` reconferido por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-12T14:24:15Z` e `updated_at` `2026-12-12T06:15:15Z`, ambos inalterados desde a hora 22:00 de 2026-12-12 (15 h+); `open_issues_count` **6** | **1**, nenhuma nova — `#919` "Fix skin tattoo melanin blending and per-record transparent compositing", `created_at` `2026-12-12T14:24:17Z`, `updated_at` `2026-12-12T15:05:36Z`, head `efbd51e3` e base `e78164c6` inalterados desde a hora 21:00 de 2026-12-12, `last_pr_number` já em **919**. As outras 5 entradas de `issues` abertas são issues, não PRs: `#917` (`2026-12-12T13:18:14Z`), `#903` (`2026-12-10T12:05:26Z`), `#858` (último comentário `2026-12-12T17:32:08Z`, de `dtw35`, antes desta janela), `#833`, `#806` | **0** depois de `2026-12-12T13:56:15Z` — a página de 100 PRs fechadas por `updated` desc tem a mais recente na `#918` (`updated_at` `2026-12-12T13:56:17Z`, `merged_at` `2026-12-12T13:56:15Z`, `merge_commit_sha` `e78164c6`, o próprio head e exatamente o `last_run`), o merge anterior a ela é `#916` (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a`) e a página termina em `2026-12-03T07:33:04Z`, abaixo do cursor. Janela coberta | **NÃO** | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`, inalterado; `updated_at` subiu para `2026-12-13T14:15:02Z` **sem escrita** — é o `WatchEvent` de `lh631` em `2026-12-13T14:15:02Z`, primeiro item de `repos/omonkeyz/xbox-emulator/events?per_page=30`, e não há `PushEvent` depois de `2025-11-25`; `open_issues_count` **57** | **0 novas** — 27 abertas no total; as únicas acima do cursor `#395` continuam `#398` (head `58006613`, base `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:27Z`) e `#397` (head `5796a049`, `00:55:24Z`), ambas já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido, tem a mais recente em `2026-11-27T11:42:43Z` (`#277`, fechada sem merge) e termina na `#269` (`updated_at` `2026-11-25T13:08:42Z`), abaixo do `last_run` | **NÃO** | fila |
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

- **Soma de `ahead_by` mensurável: 0 commits** nos dois ativos. Nenhum `diverged`, nenhum histórico
  reescrito. Os cursores já estavam nos heads às 03:00, então o intervalo de 14 h sem execução não deixou
  fila.
- **Critério 1** (hash de defeito do catálogo): não acionou — nenhum SHA e nenhum merge na janela, logo
  não há hash a cruzar com `catalogo/defeitos.csv` (306 linhas, 305 defeitos; 24 citam `SixNG` e 24
  citam `xbox-emulator`).
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo em nenhum dos dois.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela é citada em
  `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir (a busca por "pistas" em
  `docs/automacao/` devolve apenas essa linha; **sexagésima quarta execução**). A única PR aberta do
  `SixNG` (`#919`) e as duas do `xbox-emulator` acima do cursor (`#397`/`#398`) já foram lidas pelo diff
  e não casam com `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum. **0 de 4 slots** usados; cursores **parados nos dois** (`SixNG`:
`e78164c6…`, `2026-12-12T13:56:15Z`, 919; `xbox-emulator`: `a618736d…`, `2026-11-26T04:15:00Z`, 395).

Issues: `SixNG` com `open_issues_count` **6** (1 PR + 5 issues, a mais recente segue `#917`, de
`2026-12-12T13:18:14Z`); `xbox-emulator` com **57** = 30 issues + 27 PRs, a mais recente seguindo a
`#400`, de `2026-12-05T09:56:56Z` (conferida por `issues?state=all&sort=updated&direction=desc`).
Nenhuma issue nova nesta hora.

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit autenticado
`5.000/5.000` (`used` 0, `remaining` 5.000) às `2026-12-13T17:14:48Z`; nenhum pedido recusado.
