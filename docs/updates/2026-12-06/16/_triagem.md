# Triagem de 2026-12-06 16:00

Coleta de `2026-12-06T16:46:59Z` a `2026-12-06T16:52:35Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e confirmou `13:47` local = `16:47Z`). Estado lido: `baselined: true`,
`runs: 64`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada foi a de 05:00
(`updated` `2026-12-06T05:14:00Z`): **11 h 33 min sem execução** (05:14Z → 16:47Z).

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao estado) e
`omonkeyz/xbox-emulator` = `main` (igual ao estado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **7** — `compare/b541c74f...master` = `ahead` (`ahead_by` 7, `behind_by` 0); head **`fecdf487`** (`2026-12-06T15:02:14Z`), `pushed_at` `2026-12-06T16:38:17Z` e `updated_at` `2026-12-06T15:08:40Z` | **1** acima do cursor `#819`: `#840` (`2026-12-06T16:38:43Z`, head `6b90cf88`, `fix(people): LOD0 dedupe, eye iris override, tucked waistband rig, Layer1 neckwear & boot cull clamp`) | **7** depois de `2026-12-06T00:49:30Z` — `#831` (`08:42:58Z` → `de7d8809`), `#832` (`08:48:32Z` → `12fe9d9e`), `#834` (`13:11:03Z` → `8eaf3b2b`), `#835` (`13:51:22Z` → `47efd6fd`), `#836` (`13:57:09Z` → `fc396114`), `#838` (`14:51:34Z` → `e96a085c`), `#839` (`15:02:15Z` → `fecdf487`); a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:03:31Z`, abaixo do `last_run`, cobrindo a janela; 7 commits = 7 squash, todos com `merge_commit_sha` igual ao SHA do head | **SIM** — critério 2: `#835`/`47efd6fd` conserta conservação de largura de fio (fator `stored/drawn`) e orçamento de feno por segmento; `#838`/`e96a085c` conserta ponte de UV0 em LOD decimado e amostragem de skin overlay; `#834`/`8eaf3b2b` conserta AO zerado por mapa BC5 de 2 canais. Também há PR aberta (`#840`) que se declara correção de cinco problemas e cita `Fixes #825` / `Refs #833` | **1** (deep dive) |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`), `updated_at` avançou para `2026-12-06T16:25:43Z` sem escrita (ver Sinais) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 7 commits** (todos no `SixNG`). Merges na janela: **7**, todos do
  `SixNG`. PRs abertas novas acima dos cursores: **1** (`#840`). Depois de quatro horas vazias
  (02:00–05:00), a janela de 11 h trouxe o lote de release `v0.38.x` mais um começo de `v0.39.0`.
- **O relógio e a cadência.** A `updated` do estado estava em `05:14:00Z` e a coleta desta hora começou
  às `16:46:59Z`: são **11 h 33 min** de intervalo, o maior desde o de 32 h entre 03/12 15:30Z e 04/12
  23:47Z. Nada no estado indica falha da execução anterior; a de 05:00 terminou limpa. O buraco é de
  agendamento, não de coleta — os 7 commits foram todos localizados pelo `compare` a partir do cursor
  antigo, sem perda de janela.
- **`SixNG`: `updated_at` (`15:08:40Z`) menor que `pushed_at` (`16:38:17Z`).** O último commit é das
  `15:02:14Z` e o último merge das `15:02:15Z`; o push das `16:38:17Z` é anterior ao `created_at` da
  `#840` (`16:38:43Z`), o que é compatível com o envio do branch `people/six-251-253-lod0-eyes-tuck-boots-chain`
  para abrir a PR. Atribuição por horário, **NAO VERIFICADO** por evento; o que está verificado é que o
  head (`fecdf487`) não mudou desde as `15:02:14Z`.
- **Issues novas no `SixNG`.** A `#833` (`2026-12-06T12:31:37Z`, aberta, 1 comentário) está na janela:
  relata camisa `_tu_` (“tucked in”) pequena/ignorando o peso do personagem em
  `packs.rpf#outfit:ped_0x2c2b6db2 outfit 1`, vidro de óculos sem tint e o nome de `cs_hitman`. A `#825`
  (`2026-12-05T22:29:32Z`) é anterior ao cursor. A PR `#840` declara `Fixes #825` e `Refs #833`.
- **Ruído de metadado no `xbox-emulator`.** `updated_at` passou de `2026-12-06T01:06:02Z` para
  `2026-12-06T16:25:43Z` sem commit (`compare` `identical`, `pushed_at` intacto desde 2025-11-25). Se é
  `WatchEvent` ou edição de metadado **NAO VERIFICADO**; não houve escrita de código.
- **Critério 1** (hash de defeito do catálogo): não acionou. Nenhum dos 7 SHAs aparece nas 24 linhas do
  `SixNG` em `catalogo/defeitos.csv`; os hashes de correção registrados seguem sendo `b7fbe3a` (D-01) e
  `839e852` (D-03).
- **Critério 2** (correção/regressão/reversão): **acionou** — `#835`, `#838` e `#834` se apresentam e se
  comportam como correção pelo diff (ver `SixNG.md`).
- **Critério 3** (PR aberta em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md:232` e continua não existindo em nenhum arquivo do acervo
  (vigésima nona execução). A `#840` foi mesmo assim lida pelo diff.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **7**.

**Deep dive nesta execução:** `holdmysocks/SixNG` (1 de 4 slots). `omonkeyz/xbox-emulator` fica com o
cursor parado: a triagem registra 0 de atraso e o próximo ciclo decide.
