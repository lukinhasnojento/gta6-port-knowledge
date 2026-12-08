# Triagem de 2026-12-08 01:00

Coleta iniciada em `2026-12-08T01:07:21Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 01:07:21 GMT` no primeiro pedido; o relógio local está em UTC-3 e marcava
`2026-12-07 22:07`). Estado lido: `baselined: true`, `runs: 77`, **2 entradas** em `repos` e 13 em
`gone`. A execução anterior registrada é a de 2026-12-08 00:00 (`updated` `2026-12-08T00:08:49Z`):
**59 min de intervalo**, sem slot perdido — o cursor de commits (`014196fb`) e o de merges
(`2026-12-07T23:06:59Z`) cobrem todo o intervalo.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`,
`DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
`trustno1-coder/VIctory-NVIDIA`) e **quatro 404** (`avatarmanz/VIctory-7900XTX`,
`Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`, `walkthestars/GTA6-Asset-Info`). O `ivall/xcl`
respondeu `451` já na primeira resposta, sem o `301` do endpoint antigo que as execuções anteriores
viam. Nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/014196fb...master` = `identical` (`ahead_by` 0, `behind_by` 0); head `014196fbab8fd6e48acf19584d8eea2608a4bdf2` (`2026-12-07T23:06:59Z`), confirmado por `git ls-remote` (`refs/heads/master` e `refs/tags/v0.43.1` = `014196fb`); `pushed_at` foi para `2026-12-08T01:05:05Z` e `updated_at` continua `2026-12-07T23:50:48Z` | **1 acima do cursor `#868`**: `#871` (`created_at` `2026-12-08T01:05:07Z`, head `cee21c9a`, `+1554/-121` em 8 arquivos, `MERGEABLE`/`BLOCKED`, 3 checks `pending`) | **0** desde `2026-12-07T23:06:59Z` — o merge mais recente segue a `#869` (`merged_at` `23:06:59Z`, merge `014196fb`), exatamente o `last_run`; a página de 100 fechadas por `updated` desc termina em `2026-12-01T21:14:36Z`, abaixo do cursor, então a janela inteira foi coberta e nenhuma das 100 tem `merged_at` posterior ao cursor | **SIM** — `#871` é correção declarada da issue `#863` ("Skin normal maps aren't being baked"), assunto vizinho de `D-03` (normal map em frame tangente errado) | **2** (critério 2: correção) |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` (`pushed_at` `2025-11-25T13:47:56Z`, `updated_at` `2026-12-07T23:11:13Z`, o mesmo da hora 00:00), confirmado por `git ls-remote` | **0 novas** — 25 abertas no total, das quais só `#397` (`2026-12-03T00:55:24Z`, head `5796a049`) e `#398` (`00:55:27Z`, head `58006613`) estão acima do cursor `#395`, e as duas já foram conferidas pelo diff em 2026-12-05 22:00; nenhuma criada desde `2026-12-08T00:08:49Z` | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 (sem o `301` desta vez) | NAO VERIFICADO | NAO VERIFICADO | — | fora |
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

- **Soma de `ahead_by` mensurável: 0 commit. Merges na janela: 0.** Nenhum SHA novo na branch default
  de nenhum dos dois repositórios ativos.
- **O `pushed_at` do `SixNG` (`2026-12-08T01:05:05Z`) é o envio do branch da PR `#871`, não escrita no
  `master`.** A prova é dupla: `compare/014196fb...master` = `identical` e `git ls-remote` devolve o
  mesmo `014196fb` para `refs/heads/master`. O `PullRequestEvent` de `holdmysocks` às `01:05:07Z` abre a
  `#871` a partir do branch `shaders/six-258-skin-cloth-detail-normals` (head
  `cee21c9aa40d1f6050db1b49db25618ee264cdf8`), com base `014196fb`.
- **PR aberta nova dentro da janela: uma** — `#871`, "Bake skin micro-detail and cloth tilenormalmap
  normals on export", aberta 2 min antes da coleta. Corpo declara `Fixes #863 (Plane SIX-258)`. Estado de
  merge `BLOCKED` com os três builds `pending`. É a única PR aberta do repositório (`state=open` devolve
  1) e está acima do cursor `#868`, que não avançou na hora 00:00 porque a lista estava vazia.
- **Issue nova na janela:** `#870`, "New helper bone rigging script AND muscle normal maps?", de
  `2026-12-08T00:26:51Z`, 1 comentário, aberta. A `#863` (de `2026-12-07T18:03:53Z`) recebeu o sétimo
  comentário e segue aberta; as `#858` e `#762` seguem fechadas (últimos `updated_at`
  `2026-12-07T23:20:52Z` e `2026-12-07T19:52:42Z`). `open_issues_count` do `SixNG` = 3 (a `#871` + `#863`
  + `#870`), consistente com 1 PR aberta e 2 issues abertas.
- **`xbox-emulator` sem qualquer delta:** 25 PRs abertas (a mais nova é a `#398`, de `2026-12-03`), 0
  criadas nesta janela, 0 merges desde `2026-11-26T04:15:00Z` e nenhuma issue nova — a mais recente segue
  a `#400`, de `2026-12-05T09:56:56Z`. `open_issues_count` = 58 (25 PRs + 33 issues). O `updated_at` do
  repositório não mudou desde a hora 00:00 (`2026-12-07T23:11:13Z`).
- **Critério 1** (hash de defeito do catálogo): não acionou — não há commit na janela, e o head da `#871`
  (`cee21c9a`) não aparece em `catalogo/defeitos.csv`.
- **Critério 2** (correção/regressão/reversão): **acionou** — a `#871` se declara correção (`Fixes #863`) e
  o diff muda o caminho de exportação para escrever os normais que a issue dizia saírem crus. É o único
  deep dive da hora.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em nenhum arquivo
  do acervo (quadragésima execução). As duas PRs abertas do `xbox-emulator` acima do cursor já foram
  conferidas pelo diff contra o catálogo em 2026-12-05 22:00: `#397` põe `IID_FACTORY_X_GDK2504` no
  `factory_qi` do `xcrdapi` (`abi.rs`, `objects.rs`, `tests.rs`) e `#398` repete `CreateCommandList` com o
  IID da lista do PC quando a primeira chamada devolve `E_NOINTERFACE`
  (`d3d12_xs/src/device_wrap.rs`); nenhuma casa com `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** 1 de 4 slots usados — `holdmysocks/SixNG` (`#871`). Os outros três ficam
livres; o `xbox-emulator` mantém o cursor parado e o próximo ciclo decide.

**Rate limit:** 4.964/5.000 restantes no último pedido (`Date: Tue, 08 Dec 2026 01:11:54 GMT`). Nenhum
403, nenhum retry.
