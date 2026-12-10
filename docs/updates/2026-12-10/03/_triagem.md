# Triagem de 2026-12-10 03:00

Coleta iniciada em `2026-12-10T03:04:45Z` (UTC real pelo header `Date` do GitHub, que marcava
`Thu, 10 Dec 2026 03:04:45 GMT` no primeiro pedido HTTP) e encerrada em `2026-12-10T03:11:05Z`
(`Thu, 10 Dec 2026 03:11:05 GMT` na conferência final do rate limit). Estado lido: `baselined: true`,
`runs: 87`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada é a de 2026-12-08
23:00 (`updated` `2026-12-08T23:09:16Z`): **27 h 55 min de intervalo** — não é janela de uma hora, é
buraco de agendamento (as horas 00:00 a 02:00 de 2026-12-09 e todo o dia 2026-12-09 não rodaram). A
janela de commits, porém, é medida contra o cursor `last_run` do `SixNG`, `2026-12-08T18:16:22Z`, ou
seja **32 h 48 min** de histórico recuperados pelo `compare`.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da hora 23:00 de 2026-12-08, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **15** — `compare/0af362f14a980db8da5429aaf277f75ff81629c2...0bfaefb7924dff4c2676ccef46741d4d8988bb54` = `ahead` (`ahead_by` 15, `behind_by` 0, `total_commits` 15); head `0bfaefb7924dff4c2676ccef46741d4d8988bb54` confirmado por `git ls-remote` em `refs/heads/master`; cadeia **linear** (cada um dos 15 commits tem **um** pai, e o pai do primeiro é `0af362f1`, o cursor); `pushed_at` `2026-12-10T03:04:10Z` e `updated_at` `2026-12-09T19:28:04Z` (o `updated_at` está **atrás** do push, assimetria de metadado já vista nas horas anteriores) | **0** — `pulls?state=open&per_page=100` devolve lista vazia; `open_issues_count` **1** = issue `#875` (`Clothings store`, `created_at` `2026-12-08T14:10:27Z`, `updated_at` `14:34:33Z`, ambas anteriores ao cursor) | **15** desde `2026-12-08T18:16:22Z` — `#885` (`9630698b`, `10:52:45Z` de 12-09), `#886` (`22159952`, `11:43:27Z`), `#887` (`818313b1`, `12:11:50Z`), `#884` (`7cb87e51`, `17:11:35Z`), `#888` (`d4a6fe79`, `17:39:43Z`), `#890` (`43b34d79`, `18:31:44Z`), `#891` (`5f64e45f`, `19:45:52Z`), `#892` (`4e558d93`, `20:45:09Z`), `#893` (`a7d76ded`, `21:29:50Z`), `#894` (`85bc3787`, `23:13:15Z`), `#895` (`7388fcb2`, `23:58:03Z`), `#896` (`b75088b4`, `2026-12-10T00:30:25Z`), `#897` (`c685712d`, `01:03:11Z`), `#898` (`2e5d5815`, `02:11:29Z`), `#899` (`0bfaefb7`, `03:04:08Z`); a página de 100 fechadas por `updated` desc termina em `2026-12-02T18:05:47Z`, abaixo do cursor, logo a janela inteira foi coberta | **SIM** | **deep dive** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`; `updated_at` `2026-12-09T23:49:44Z` (mudou de `2026-12-08T19:12:19Z` **sem escrita**: `compare` `identical` e `pushed_at` parado — atribuição **NAO VERIFICADO**) | **0 novas** — 27 abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`, head `5796a049`) e `#398` (`00:55:27Z`, head `58006613`) estão acima do cursor `#395`, ambas com `updated_at` igual ao `created_at`; já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | **NÃO** | fila |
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

- **Soma de `ahead_by` mensurável: 15 commits**, todos no `SixNG`. Nenhum `diverged`, nenhum histórico
  reescrito. A janela é a maior desde 2026-12-08 21:00 (7 commits) e a primeira com profundidade
  suficiente para encher quase metade dos slots.
- **Os 15 commits são 15 squash de PR**: cada `merge_commit_sha` da listagem de `pulls?state=closed` é
  exatamente o SHA do commit correspondente no `compare` (conferido um a um), e todos os `merged_at`
  estão a ≤ 1 s do `author.date` do commit. 15 merges = 15 commits: a contagem reconcilia.
- **Três bumps de versão no meio da fila**: `0.44.3` (`#887`), `0.45.0` (`#893`) e `0.46.0` (`#897`),
  cada um `+4/-4` em `Cargo.toml`/`Cargo.lock`. O `Cargo.toml` do head ainda diz **`0.46.0`** — o corpo
  da `#899` anuncia "v0.47.0 PR 2/3" mas o bump **não** entrou nesta janela.
- **Cinco dos quinze carregam sinal explícito de correção** (`fix(...)` em `#884`/`#885`/`#886`,
  `recover` no corpo da `#884`, `core:` com "cross-seam normal rebuild" e "lossless weld" na `#894`) e
  **outros seis são features grandes** de veículo (`#888`, `#892`, `#898`), export de ped (`#890`,
  `#891`, `#895`), malha (`#894`), bake (`#896`) e catálogo de lojas (`#899`).
- **Critério 1** (hash de defeito do catálogo): não acionou por hash — `grep` dos 15 SHA de commit em
  `catalogo/defeitos.csv` (306 linhas, 24 delas citando `SixNG`) devolve **0**. Mas **`D-22`** ("contagem
  de mips subcontada pelo descritor, ~44,9 mil texturas embaralhadas", corrigida em `6b68f75`) é
  **vizinha direta** da `#884`: o commit mexe exatamente em `ttpf::fix_mip_counts`, a função que nasceu
  daquele defeito, e estende a correção para a classe de texturas com *mip tail* Gfx10 — outro caso de
  subcontagem no mesmo descritor. É a única linha do catálogo com parentesco funcional real nesta janela.
- **Critério 2** (correção/regressão/reversão): **acionou** — `#884` (`fix`), `#885` (`fix`), `#886`
  (corrige quatro regressões de layout nomeadas no corpo), `#894` (troca o flip por triângulo que
  "deixava clusters invertidos"), `#896` (corrige o upscale bilinear do `--bake-res`), `#898` ("recover
  modshop wraps", "filter 4x4 placeholders").
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em
  nenhum arquivo do acervo (quinquagésima execução; a de 2026-12-08 23:00 registrou a quadragésima
  nona). Nesta hora **não há PR aberta** no `SixNG`
  (`pulls?state=open` vazio) e as duas do `xbox-emulator` acima do cursor já foram conferidas pelo diff
  em 2026-12-05 22:00 (`#397` põe `IID_FACTORY_X_GDK2504` no `factory_qi` do `xcrdapi`; `#398` repete
  `CreateCommandList` com o IID do PC quando a primeira chamada devolve `E_NOINTERFACE`), sem casar com
  `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **15**.

**Deep dive nesta execução:** `holdmysocks/SixNG` — **1 de 4 slots**. Os 15 commits cabem inteiros no
teto de 40 por repositório, então o cursor avança até o head e **não** há `commit_cursor`/`head_at_run`
novos. O `xbox-emulator` fica com o cursor parado; a triagem registra o atraso (zero) e o próximo ciclo
decide.

**Falhas:** nenhuma de coleta nesta hora. Nenhum 403, nenhum retry, nenhum `_falhas.md`.
