# Triagem de 2026-12-08 00:00

Coleta iniciada em `2026-12-08T00:07:08Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 00:07:08 GMT` no primeiro pedido; o relógio local está em UTC-3 e marcava
`2026-12-07 21:07`). Estado lido: `baselined: true`, `runs: 76`, **2 entradas** em `repos` e 13 em
`gone`. A execução anterior registrada é a de 2026-12-07 23:00 (`updated`
`2026-12-07T23:16:07Z`): **51 min de intervalo**, sem slot perdido.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). O `ivall/xcl` responde `301` no endpoint antigo e `451` depois do
redirect (`https://api.github.com/repositories/1465852099`). Nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/014196fb...master` = `identical` (`ahead_by` 0, `behind_by` 0); head `014196fbab8fd6e48acf19584d8eea2608a4bdf2` (`2026-12-07T23:06:59Z`), confirmado por `git ls-remote` (`refs/heads/master` = `014196fb`); `pushed_at` `2026-12-07T23:07:04Z` (o mesmo da hora 23:00) e `updated_at` `2026-12-07T23:50:48Z` | **0** — a lista `state=open` devolve 0 PRs; nenhuma acima do cursor `#868` | **0** desde `2026-12-07T23:06:59Z` — o merge mais recente é a `#869` (`merged_at` `23:06:59Z`, merge `014196fb`), exatamente o `last_run`; a página de 100 fechadas por `updated` desc termina em `2026-12-01T21:14:36Z`, abaixo do cursor, então a janela inteira foi coberta | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`, `updated_at` `2026-12-07T23:11:13Z`, era `20:30:55Z` na hora 22:00) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`, head `58006613`) e `#397` (`00:55:24Z`, head `5796a049`), `updated_at` igual ao `created_at`; nenhuma criada nesta janela (27 abertas no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 (`301` → `451`) | NAO VERIFICADO | NAO VERIFICADO | — | fora |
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

- **Soma de `ahead_by` mensurável: 0 commit. Merges na janela: 0.** Nenhum SHA novo em nenhum dos dois
  repositórios ativos. A hora é vazia, a primeira depois das execuções de 18:00, 22:00 e 23:00, todas
  com delta.
- **O `updated_at` do `SixNG` mudou sem código:** `pushed_at` parado em `23:07:04Z` (o envio da `#869` da
  hora anterior) e `compare` `identical`. O endpoint de eventos mostra um `WatchEvent` de
  `garbageplaidskids` às `23:50:47Z` e um `IssueCommentEvent` dela às `23:48:28Z`; o comentário está na
  issue `#863` (2 comentários no total: o de `holdmysocks` de `18:07:31Z` e a resposta do usuário de
  `23:48:28Z`, 1.218 bytes). O `updated_at` da issue marca `2026-12-08T00:03:43Z`, posterior ao próprio
  comentário, sem evento público correspondente na amostra — atribuição **NAO VERIFICADO**; não há
  escrita de código.
- **O `updated_at` do `xbox-emulator` mudou sem escrita:** `2026-12-07T23:11:13Z` contra
  `20:30:55Z` da hora 22:00, com `pushed_at` parado em `2025-11-25T13:47:56Z`, `compare` `identical` e
  nenhum evento público novo (a amostra de 15 eventos termina em `2026-12-06T16:25:43Z`). Atribuição
  **NAO VERIFICADO**; a escrita está descartada por `compare` e `pushed_at`.
- **Estado de PRs:** `SixNG` com 0 abertas (`state=open` vazio) e 1 issue aberta (`#863`, "Skin normal
  maps aren't being baked", de `2026-12-07T18:03:53Z`); `xbox-emulator` com 27 PRs abertas, das quais
  apenas `#397`/`#398` estão acima do cursor `#395`, e a issue mais recente segue `#400`
  (`2026-12-05T09:56:56Z`).
- **Critério 1** (hash de defeito do catálogo): não acionou — nenhum SHA na janela para cruzar com as 24
  linhas `D-xx` do `SixNG` em `catalogo/defeitos.csv`.
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit e nenhum merge na janela.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e não existe como tabela em nenhum arquivo
  do acervo (trigésima nona execução). As duas PRs abertas do `xbox-emulator` já foram conferidas pelo
  diff contra o catálogo em 2026-12-05 22:00: `#397` põe `IID_FACTORY_X_GDK2504` no `factory_qi` do
  `xcrdapi` (`abi.rs`, `objects.rs`, `tests.rs`) e `#398` repete `CreateCommandList` com o IID da lista do
  PC quando a primeira chamada devolve `E_NOINTERFACE` (`d3d12_xs/src/device_wrap.rs`); nenhuma casa com
  `D-01`/`D-13`/`D-15`/`D-22`. Nesta hora não há PR aberta no `SixNG`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum dos 4 slots foi usado. Não há commit, merge nem PR aberta nova em
nenhum dos dois repositórios ativos; os cursores ficam parados nos dois e o próximo ciclo decide.
