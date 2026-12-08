# Triagem de 2026-12-08 07:00

Coleta iniciada em `2026-12-08T07:07:09Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 07:07:09 GMT` no primeiro pedido HTTP). Estado lido: `baselined: true`, `runs: 83`,
**2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada é a de 2026-12-08 06:00
(`updated` `2026-12-08T06:10:00Z`): **57 min de intervalo**, sem slot perdido — o cursor de commits
(`0c216c3d`) e o de merges (`2026-12-08T01:54:29Z`) cobrem todo o intervalo.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP (agora com `gh api -i`, porque o `curl` sem token devolveu 403 de cota anônima nos treze e não
serviria de medição): **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da hora 06:00, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/0c216c3d...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `0c216c3d01ec34795eec510426857b91c6914c2b`, confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-08T01:54:34Z` e `updated_at` `2026-12-08T05:15:35Z`, os mesmos da hora 06:00 (nenhum metadado novo nesta hora) | **0** — `pulls?state=open` devolve lista vazia; `open_issues_count` 1, que é só a issue `#870` (`created_at` `2026-12-08T00:26:51Z`, `updated_at` `00:41:19Z`, anterior ao `last_run`) | **0** desde `2026-12-08T01:54:29Z` — a PR mais recente da página de 100 fechadas por `updated` desc é a `#872` (`merged_at` `2026-12-08T01:54:29Z`, `updated_at` `01:54:31Z`), que é **exatamente o cursor** e já foi documentada na hora 02:00; a página termina em `2026-12-01T21:43:06Z`, abaixo do cursor, então a janela está coberta | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5`, confirmado por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z` e `updated_at` `2026-12-07T23:11:13Z`, os mesmos das horas 00:00 a 06:00 | **0 novas** — **27** abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`, head `5796a049`) e `#398` (`00:55:27Z`, head `58006613`) estão acima do cursor `#395`, ambas com `updated_at` igual ao `created_at` | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido (a mais recente é a `#277`, fechada sem merge em `2026-11-27T11:42:43Z`) | NÃO | fila |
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
  com o cursor gravado nos dois casos (`0c216c3d01ec34795eec510426857b91c6914c2b` em `refs/heads/master`
  e `a618736df799d21d9a565d08893355fc3c96fdf5` em `refs/heads/main`).
- **`SixNG` sem nenhum metadado novo nesta hora.** `pushed_at` (`2026-12-08T01:54:34Z`) e `updated_at`
  (`2026-12-08T05:15:35Z`) estão idênticos aos lidos às 06:00; a amostra de 15 eventos do repositório
  não traz nada posterior ao `WatchEvent` de `abarrios24` (`2026-12-08T05:15:34Z`) — o mais recente
  listado continua sendo o `IssueCommentEvent` de `holdmysocks` em `01:54:52Z`.
- **A PR mais recente devolvida pela coleta é o próprio cursor**: a `#872` (`merged_at`
  `2026-12-08T01:54:29Z`) é exatamente o `last_run` do `SixNG`. Contá-la de novo inflaria a janela; como
  a página de 100 fechadas termina em `2026-12-01T21:43:06Z`, nada acima do cursor ficou fora da amostra.
- **Nenhuma PR nova foi aberta em nenhum dos dois**: a lista de fechadas do `SixNG` começa na `#872`,
  logo não existe PR de número maior; no `xbox-emulator` as duas acima do cursor `#395` mantêm os heads
  `5796a049` (`#397`) e `58006613` (`#398`), com `updated_at` igual ao `created_at`.
- **Issues**: no `SixNG` só a `#870` (`updated_at` `2026-12-08T00:41:19Z`), sem novidade. No
  `xbox-emulator` a mais recente segue a `#400` (`created_at` `2026-12-05T09:56:56Z`); `31` issues + `27`
  PRs = `58`, o `open_issues_count` lido.
- **Critério 1** (hash de defeito do catálogo): sem objeto — nenhum commit e nenhum merge na janela,
  logo nenhum hash novo para confrontar com `catalogo/defeitos.csv`.
- **Critério 2** (correção/regressão/reversão): sem objeto — nenhum commit ou merge novo.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em nenhum arquivo
  do acervo (quadragésima sexta execução; a busca por "pistas" em `docs/` devolve só essa própria linha).
  Além disso, nesta hora não há PR aberta no `SixNG` e as duas do `xbox-emulator` acima do cursor `#395`
  já foram conferidas pelo diff em 2026-12-05 22:00.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum — **0 de 4 slots** usados. Nenhum dos quatro critérios acionou, e o
procedimento proíbe documentação vazia (`docs/automacao/ANALISE_HORARIA.md`, seção "O que cada execução
faz", item 3). `holdmysocks/SixNG` e `omonkeyz/xbox-emulator` mantêm o cursor parado; o próximo ciclo
decide.

**Falhas:** nenhuma de coleta. O `curl` sem token devolveu 403 de cota anônima nos 13 `gone`; a medição
foi refeita com `gh api -i` e é a registrada acima. Nenhum 403 autenticado, nenhum retry.
