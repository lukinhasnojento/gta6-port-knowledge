# Triagem de 2026-12-08 03:00

Coleta iniciada em `2026-12-08T03:07:46Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 03:07:46 GMT` no primeiro pedido; o relógio local está em UTC-3 e marcava
`2026-12-08 00:07`). Estado lido: `baselined: true`, `runs: 79`, **2 entradas** em `repos` e 13 em
`gone`. A execução anterior registrada é a de 2026-12-08 02:00 (`updated` `2026-12-08T02:12:03Z`):
**55 min de intervalo**, sem slot perdido — o cursor de commits (`0c216c3d`) e o de merges
(`2026-12-08T01:54:29Z`) cobrem todo o intervalo.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`,
`DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
`trustno1-coder/VIctory-NVIDIA`) e **quatro 404** (`avatarmanz/VIctory-7900XTX`,
`Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`, `walkthestars/GTA6-Asset-Info`). Os mesmos treze
status da hora 02:00, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/0c216c3d...master` = `identical` (`ahead_by` 0, `behind_by` 0); head `0c216c3d01ec34795eec510426857b91c6914c2b`, confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-08T01:54:34Z`, `updated_at` `2026-12-07T23:50:48Z` (o mesmo das horas 01:00 e 02:00) | **0** — `pulls?state=open` devolve lista vazia; `open_issues_count` 1, que é só a issue `#870` (`created_at` `2026-12-08T00:26:51Z`, `updated_at` `00:41:19Z`, anterior ao `last_run`) | **0** desde `2026-12-08T01:54:29Z` — a busca `merged:>=2026-12-08T01:54:29Z` devolve **uma** PR, a `#872` (`merged_at` `2026-12-08T01:54:29Z`), que é **exatamente o cursor** e já foi documentada na hora 02:00; a página de 30 fechadas por `updated` desc termina em `#838` (`2026-12-06T14:51:36Z`), abaixo do cursor, então a janela está coberta | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5`, confirmado por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z` e `updated_at` `2026-12-07T23:11:13Z`, os mesmos das horas 00:00, 01:00 e 02:00 | **0 novas** — **27** abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`) e `#398` (`00:55:27Z`) estão acima do cursor `#395`, ambas com `updated_at` igual ao `created_at` | **0** desde `2026-11-26T04:15:00Z` — a página de 30 fechadas por `updated` desc termina em `#340` (`2025-11-25T13:50:20Z`), abaixo do `last_run`, e **nenhuma** das 30 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 0 commits. Merges na janela: 0.** Os dois ativos devolveram
  `compare` `identical` contra os próprios cursores, e o head remoto lido por `git ls-remote` coincide
  com o cursor gravado nos dois casos.
- **A única PR devolvida pela busca de merges é o próprio cursor**: `merged:>=` é inclusivo, então a
  `#872` (`merged_at` `2026-12-08T01:54:29Z`) reaparece sempre que o `last_run` do `SixNG` for esse
  instante. Ela foi documentada na hora 02:00; contá-la de novo inflaria a janela.
- **`SixNG` sem movimento de issues**: `issues?state=open` devolve só a `#870`
  (`updated_at` `2026-12-08T00:41:19Z`), anterior ao `last_run`. A `#863` continua fechada desde
  `2026-12-08T01:23:17Z`.
- **`xbox-emulator` sem delta e sem metadado novo**: `pushed_at` parado desde `2025-11-25T13:47:56Z` e
  `updated_at` `2026-12-07T23:11:13Z` igual ao das três horas anteriores. `27` PRs abertas + `31`
  issues = `58`, o `open_issues_count` lido.
- **Critério 1** (hash de defeito do catálogo): sem objeto — nenhum commit e nenhum merge na janela,
  logo nenhum hash novo para confrontar com `catalogo/defeitos.csv`.
- **Critério 2** (correção/regressão/reversão): sem objeto — nenhum commit ou merge novo.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em nenhum arquivo
  do acervo (quadragésima segunda execução). Além disso, nesta hora não há PR aberta no `SixNG` e as duas
  do `xbox-emulator` acima do cursor `#395` estão com `updated_at` igual ao `created_at`, já conferidas
  pelo diff em 2026-12-05 22:00.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum — **0 de 4 slots** usados. Nenhum dos quatro critérios acionou, e o
procedimento proíbe documentação vazia (`docs/automacao/ANALISE_HORARIA.md`, seção "O que cada execução
faz", item 3). `holdmysocks/SixNG` e `omonkeyz/xbox-emulator` mantêm o cursor parado; o próximo ciclo
decide.

**Rate limit:** 4.992/5.000 restantes na leitura de fechamento (`2026-12-08T03:09:15Z`); 8 chamadas
autenticadas consumidas na execução. Nenhum 403, nenhum retry.
