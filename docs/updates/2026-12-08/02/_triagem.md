# Triagem de 2026-12-08 02:00

Coleta iniciada em `2026-12-08T02:07:19Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 02:07:19 GMT` no primeiro pedido; o relógio local está em UTC-3 e marcava
`2026-12-07 23:07`). Estado lido: `baselined: true`, `runs: 78`, **2 entradas** em `repos` e 13 em
`gone`. A execução anterior registrada é a de 2026-12-08 01:00 (`updated` `2026-12-08T01:15:37Z`):
**52 min de intervalo**, sem slot perdido — o cursor de commits (`014196fb`) e o de merges
(`2026-12-07T23:06:59Z`) cobrem todo o intervalo.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`,
`DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
`trustno1-coder/VIctory-NVIDIA`) e **quatro 404** (`avatarmanz/VIctory-7900XTX`,
`Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`, `walkthestars/GTA6-Asset-Info`). Os mesmos treze
status da hora 01:00, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** — `compare/014196fb...master` = `ahead` (`ahead_by` 2, `behind_by` 0); heads `182a93a5` (`2026-12-08T01:23:15Z`) e `0c216c3d` (`01:54:28Z`), este o head atual `0c216c3d01ec34795eec510426857b91c6914c2b` | **0** — `pulls?state=open` devolve lista vazia; o repositório ficou com `open_issues_count` 1, que é só a issue `#870` | **2** desde `2026-12-07T23:06:59Z`: `#871` (`merged_at` `2026-12-08T01:23:16Z`, merge `182a93a5`) e `#872` (`01:54:29Z`, merge `0c216c3d`); a página de 30 fechadas por `updated` desc termina em `2026-12-06T14:51:36Z`, abaixo do cursor, então a janela inteira está coberta | **SIM** — `#871` é a correção declarada de `#863` (normais de pele não assados), e a issue fechou 1 s depois do merge | **1** (critério 2: correção) |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` (`pushed_at` `2025-11-25T13:47:56Z`, `updated_at` `2026-12-07T23:11:13Z`, o mesmo da hora 01:00) | **0 novas** — **27** abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`) e `#398` (`00:55:27Z`) estão acima do cursor `#395`, com `updated_at` igual ao `created_at`; nenhuma criada ou tocada desde `2026-12-08T01:15:37Z` | **0** desde `2026-11-26T04:15:00Z` — a página de 30 fechadas por `updated` desc termina em `2025-11-25T13:50:40Z`, abaixo do `last_run`, e **nenhuma** tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 2 commits. Merges na janela: 2.** Os dois commits de `compare` são
  exatamente os dois `merge_commit_sha` das PRs mescladas (`182a93a5` e `0c216c3d`), 1:1, sem sobra nem
  falta.
- **A `#871` entrou como commit único sobre `014196fb` e tem a árvore do head da PR**: `commit.tree` de
  `182a93a5` e de `cee21c9aa40d1f6050db1b49db25618ee264cdf8` é o mesmo `7d05cc9e…`, e os dois commits
  têm o mesmo pai `014196fb`. O diff de `commits/182a93a5` tem o **mesmo SHA-256** do diff de
  `pulls/871` (`9658404dde5984fba64a65f9c399a2d87a8da6f05c8f996b7a0b8fb3514616fa`, 107.340 bytes nos
  dois).
- **`#863` fechou 1 s depois do merge**: `closed_at` `2026-12-08T01:23:17Z` contra `merged_at`
  `01:23:16Z`. É a issue que a `#871` declara corrigir (`Fixes #863`, Plane `SIX-258`).
- **`#870` segue aberta** (`2026-12-08T00:26:51Z`, 1 comentário, `updated_at` `00:41:19Z`); é a única
  entrada de `open_issues_count` = 1. Nenhuma issue nova nesta janela.
- **`#872` é bump**: `Cargo.toml` (`[workspace.package] version`) e três pacotes em `Cargo.lock`
  (`sixng-cli`, `sixng-core`, `sixng-gui`) passam de `0.43.1` para `0.44.0`, **+4/−4** em 2 arquivos.
- **`xbox-emulator` sem delta**, mas com uma correção de registro: a lista `state=open` devolve **27**
  PRs, não 25 como a execução das 01:00 anotou (as horas 22:00, 23:00 e 00:00 já traziam 27). `27 + 31
  issues = 58`, que é o `open_issues_count` lido nas duas horas.
- **Critério 1** (hash de defeito do catálogo): não acionou — `grep` de `182a93a5`, `0c216c3d`,
  `cee21c9a` e `014196fb` em `catalogo/defeitos.csv` = 0.
- **Critério 2** (correção/regressão/reversão): **acionou** — a `#871` se declara correção (`Fixes #863`)
  e o diff assa os normais de microdetalhe de pele e o `tilenormalmap` de tecido no export, que é
  exatamente o que a `#863` dizia sair cru.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em nenhum arquivo
  do acervo (quadragésima primeira execução). Nesta hora não há PR aberta em nenhum dos dois ativos.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **2**.

**Deep dive nesta execução:** 1 de 4 slots usados — `holdmysocks/SixNG` (critério 2). Os outros três
ficam livres; o `xbox-emulator` mantém o cursor parado e o próximo ciclo decide.

**Rate limit:** 4.963/5.000 restantes no primeiro pedido. Nenhum 403, nenhum retry.
