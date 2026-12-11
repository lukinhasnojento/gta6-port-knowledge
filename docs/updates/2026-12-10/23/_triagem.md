# Triagem de 2026-12-10 23:00

Coleta iniciada em `2026-12-10T23:58:33Z` (UTC real pelo header `Date` do GitHub, que marcava
`Thu, 10 Dec 2026 23:58:33 GMT` no primeiro pedido HTTP) e encerrada já em `2026-12-11T00:00:36Z`
(`Fri, 11 Dec 2026 00:00:36 GMT` na conferência do rate limit). A coleta **atravessou a virada do dia
UTC**: o rótulo desta execução é o slot de 23:00 de 2026-12-10, o mesmo critério usado na hora 03:00
(que também começou às `03:04:45Z` e ficou rotulada 03:00). Estado lido: `baselined: true`, `runs: 88`,
**2 entradas** em `repos` e 13 em `gone`. A execução anterior publicada é a de 2026-12-10 03:00
(`updated` `2026-12-10T03:14:12Z`): **20 h 44 min de intervalo** — de novo maior que uma hora, mas
desta vez contínuo: não há slot intermediário no diretório (`docs/updates/2026-12-10/` tem só `03/`) e
`runs` está em 88, logo as horas 04:00 a 22:00 de 2026-12-10 **não rodaram**. É buraco de agendamento,
não de coleta: o cursor recuperou a janela inteira pelo `compare` (`ahead_by` 11, `behind_by` 0).

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da hora 03:00, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **11** — `compare/0bfaefb7924dff4c2676ccef46741d4d8988bb54...master` = `ahead` (`ahead_by` 11, `behind_by` 0, `total_commits` 11); head `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-10T22:33:29Z`, `updated_at` `2026-12-10T19:32:34Z` (o `updated_at` está **atrás** do push, assimetria de metadado já registrada nas horas anteriores), `open_issues_count` **0** (era 1 na hora 03:00) | **0** — `pulls?state=open&per_page=100` devolve lista vazia | **11** desde `2026-12-10T03:04:08Z` — `#900` (`4a45f186ae`, `03:45:29Z`), `#901` (`5746a55a1f`, `04:10:53Z`), `#904` (`d8ef33004b`, `14:12:17Z`), `#905` (`03003126ef`, `15:11:29Z`), `#906` (`38472e2b83`, `15:33:33Z`), `#907` (`9256ad68a9`, `17:53:30Z`), `#908` (`95c6869874`, `19:03:53Z`), `#909` (`78ec93e036`, `20:03:23Z`), `#910` (`a8ec877469`, `20:55:54Z`), `#911` (`bd0fe000e9`, `22:03:19Z`), `#912` (`2d2b4f78e7`, `22:33:24Z`); cada `merge_commit_sha` é exatamente o SHA do commit correspondente no `compare` (conferido um a um) e cada `merged_at` está a ≤ 1 s do `author.date`; a página de 100 fechadas por `updated` desc termina em `2026-12-03T00:30:36Z`, abaixo do cursor, logo a janela inteira foi coberta | **SIM** | **deep dive** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`; `updated_at` `2026-12-10T22:09:12Z` (subiu de `2026-12-09T23:49:44Z` **sem escrita**: `compare` `identical` e `pushed_at` parado — atribuição **NAO VERIFICADO**) | **0 novas** — 27 abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`) e `#398` (`00:55:27Z`) estão acima do cursor `#395`, ambas com `updated_at` igual ao `created_at` e já conferidas pelo diff em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | **NÃO** | fila |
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

- **Soma de `ahead_by` mensurável: 11 commits**, todos no `SixNG` (`+3.805/−498` lidos por commit).
  Nenhum `diverged`, nenhum histórico reescrito.
- **11 commits = 11 squash**: os 11 `merge_commit_sha` de `pulls?state=closed` são exatamente os 11 SHA
  do `compare`, na mesma ordem cronológica. 11 merges = 11 commits: a contagem reconcilia, sem
  divergência a registrar.
- **Três bumps de versão** (`0.47.0` em `#901`, `0.47.1` em `#906`, `0.48.0` em `#912`), cada um
  `+4/−4`, e **três releases publicadas** na janela: `v0.47.0` `04:11:19Z`, `v0.47.1` `15:34:03Z`,
  `v0.48.0` `22:33:52Z` (28 s depois do merge de `#912`).
- **Seis dos onze são `fix(...)`** (`#904`, `#907`, `#908`, `#909`, `#910`, `#911`), **um é
  `feat(gui)` grande** (`#900`, +1.108, que também corrige o casamento de asset do updater), **três são
  bump de versão** (`#901`, `#906`, `#912`) e **um é feature de bake** (`#905`). O padrão da janela é correção de GUI/catálogo em cima da
  feature de lojas que entrou na hora 03:00 (`#899`).
- **Três issues fecharam por PR desta janela**: `#875` (`Clothings store`, `closed_at`
  `03:45:30Z`, pelo `#900`), `#806` (`Request/wishlist for various QOL general improvements`,
  `20:03:25Z`, pelo `#909`, que traz `Fixes #806`) e `#833` (`general visual issues with some npc's`,
  `20:55:55Z`, pelo `#910`, que traz só `Refs #833`). `open_issues_count` caiu de **1 para 0**.
- **Critério 1** (hash de defeito do catálogo): **não acionou por hash** — busca dos 11 SHA curtos em
  `catalogo/defeitos.csv` (305 linhas, 24 delas citando `SixNG`) devolve **0**. Mas `#909` é **vizinha
  funcional** de `D-04` ("modelo antigo exibido sob o nome novo — corrida de carregamento assíncrono",
  `corrigido` vazio no catálogo): o commit cria `AsyncGenSlot`, um slot de resultado assíncrono com
  token de geração que **descarta a conclusão de um pedido antigo quando um modelo novo já foi pedido**.
  É o mesmo modo de falha do `D-04`. Tratado no documento como candidata, **não** como correção
  confirmada — o commit fecha `#806`, não `D-04`.
- **Critério 2** (correção/regressão/reversão): **acionou com folga** — `fix(hair)` em `#904`,
  `fix(text,cli)` em `#907`, `fix(shops,pedlook,export)` em `#908`, `fix(gui)` em `#909` e `#910`,
  `fix(rig,blender)` em `#911`; `#900` ainda corrige o casamento de asset do updater (case-insensitive).
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir como tabela em nenhum
  arquivo do acervo (quinquagésima primeira execução). Além disso **não há PR aberta** no `SixNG`
  (`pulls?state=open` vazio) e as duas do `xbox-emulator` acima do cursor já foram lidas pelo diff.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **11**.

**Deep dive nesta execução:** `holdmysocks/SixNG` — **1 de 4 slots**. Os 11 commits cabem inteiros no
teto de 40 por repositório, então o cursor avança até o head e **não** há `commit_cursor`/`head_at_run`
novos. O `xbox-emulator` fica com o cursor parado; a triagem registra o atraso (zero) e o próximo ciclo
decide.

**Falhas:** nenhuma de coleta nesta hora. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
`4.960/5.000` (`used` 40) às `2026-12-11T00:00:36Z`.
