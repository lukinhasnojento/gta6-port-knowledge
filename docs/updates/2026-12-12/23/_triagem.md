# Triagem de 2026-12-12 23:00

Coleta em `2026-12-12T23:07:02Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sat, 12 Dec 2026 23:07:02 GMT`; o relógio local da máquina está em UTC-3 e não serve de referência).
Slot de **23:00 de 2026-12-12**. Estado lido: `baselined: true`, `runs: 96`, **2 entradas** em `repos` e
13 em `gone`. Execução anterior publicada às `2026-12-12T22:08:06Z` (slot de 22:00): intervalo de
**~59 min**. Janela sem delta em nenhum dos dois ativos.

`default_branch` reconferido nos dois: `holdmysocks/SixNG` = `master` (igual ao gravado) e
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
| `holdmysocks/SixNG` | **0** — `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `e78164c64b51d4f181111f82b998549ff60f6aae` reconferido por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-12T14:24:15Z` e `updated_at` `2026-12-12T06:15:15Z`, ambos inalterados desde a hora 22:00; `open_issues_count` **6** | **1**, nenhuma nova — `#919` "Fix skin tattoo melanin blending and per-record transparent compositing", `created_at` `2026-12-12T14:24:17Z`, `updated_at` `2026-12-12T15:05:36Z`, head `efbd51e3` e base `e78164c6` inalterados desde a hora 21:00, `last_pr_number` já em **919**. As outras 5 entradas de `issues` abertas são issues, não PRs: `#917` (`2026-12-12T13:18:14Z`), `#903`, `#858`, `#833`, `#806` | **0** depois de `2026-12-12T13:56:15Z` — a PR mais recente da página de 100 fechadas por `updated` desc é a `#918` (`updated_at` `2026-12-12T13:56:17Z`), cujo `mergedAt` é **exatamente** o `last_run`, e a página termina em `2026-12-03T07:33:04Z`, abaixo do cursor. Janela coberta | **NÃO** | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z` e `updated_at` `2026-12-12T00:31:10Z`, ambos inalterados; `open_issues_count` **57** | **0 novas** — 27 abertas no total; as únicas acima do cursor `#395` continuam `#398` (head `58006613`, `created_at`/`updated_at` `2026-12-03T00:55:27Z`) e `#397` (head `5796a049`, `00:55:24Z`), ambas já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido, tem a mais recente em `2026-11-27T11:42:43Z` (`#277`, fechada sem merge) e termina na `#269` (`updated_at`/`closed_at` `2026-11-25T13:08:42Z`, `merged_at` nulo), abaixo do `last_run` | **NÃO** | fila |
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
  reescrito.
- **Critério 1** (hash de defeito do catálogo): não acionou — nenhum SHA na janela e nenhum merge na
  janela, logo não há hash a cruzar com `catalogo/defeitos.csv` (306 linhas, 305 defeitos; 24 citam
  `SixNG`).
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo em nenhum dos dois.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela é citada em
  `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir (a busca por "pistas" em
  `docs/automacao/` devolve apenas essa linha; quinquagésima nona execução). A única PR aberta do
  `SixNG` (`#919`) e as duas do `xbox-emulator` acima do cursor (`#397`/`#398`) já foram lidas pelo
  diff e não casam com `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum. **0 de 4 slots** usados; cursores **parados nos dois** (`SixNG`:
`e78164c6…`, `2026-12-12T13:56:15Z`, 919; `xbox-emulator`: `a618736d…`, `2026-11-26T04:15:00Z`, 395).

Issues: `SixNG` com `open_issues_count` **6** (a mais recente segue `#917`, de `2026-12-12T13:18:14Z`);
`xbox-emulator` com **57** = 30 issues + 27 PRs, a mais recente seguindo a `#400`, de
`2026-12-05T09:56:56Z`. Nenhuma issue nova nesta hora.

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
`4.994/5.000` (`used` 6) às `2026-12-12T23:09Z`, com a janela recém-resetada (`5.000/5.000` no primeiro
pedido).

**Correção de registro:** a página de 100 PRs fechadas do `xbox-emulator` termina na `#269`, com
`updated_at`/`closed_at` **`2026-11-25T13:08:42Z`** (verificado em duas chamadas: a lista paginada e
`pulls/269`, `created_at` `2026-11-23T09:08:57Z`). Os documentos das horas anteriores gravaram
`2025-11-25T13:08:42Z`; a leitura desta hora é **2026**. A conclusão não muda — qualquer das duas datas
está abaixo do `last_run` `2026-11-26T04:15:00Z`, e a página não traz nenhuma PR mesclada.
