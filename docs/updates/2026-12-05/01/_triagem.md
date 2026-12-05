# Triagem — 2026-12-05 01:00 (UTC)

Coleta de `2026-12-05T01:07Z` a `2026-12-05T01:11Z`, hora conferida no header `Date` do GitHub
(`Sat, 05 Dec 2026 01:10:53 GMT`).
Estado lido com **2 entradas** em `repos` e 13 em `gone`, `runs: 49`.

`repos` continua reduzido a dois repositórios ativos: os treze restantes estão declarados em `gone`
com `status_http` e motivo (oito da leva DMCA de 2026-12-01, cinco da leva de 2026-12-03). Os treze
foram reconferidos nesta execução e responderam exatamente o que o estado grava — nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **58** (`2485d807`→`8f8114d4`, `ahead`, `behind_by=0`) | 0 (nenhuma aberta; cursor `#819`) | **58** desde `2026-12-01T21:08:47Z` (`#734`–`#819`) | **SIM** — crit. 2 por termo de correção/conserto na fila (`#742`, `#751`, `#763`, `#764`, `#766`, `#770`, `#776`, `#788`, `#795`) e pelo diff, lido nesta execução | **1** (deep dive) |
| `omonkeyz/xbox-emulator` | 0 (`identical`, head `a618736d` de 2025-11-25) | **2** acima do cursor `#395` (`#397`, `#398`, de `2026-12-03T00:55Z`; 27 abertas no total) | 0 desde `2026-11-26T04:15:00Z` | SIM fraco — as duas mapeiam IIDs do GDK 2504 em `xcrd`/`d3d12_xs`; crit. 3 não avaliável | 2 (fila) |
| `DexNom/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `fxceless/victory-fork` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `Marvisak/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `ivall/xcl` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `brcly/TuxBox` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |
| `uiliannn/VItoriaBr` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |

Soma de `ahead_by` mensurável: **58 commits**, todos devolvidos pelo `compare` (o endpoint corta em
250). Merges dentro da janela de `last_run`: **58 em `SixNG`**, 0 em `xbox-emulator`. A razão 1:1
entre commits e PRs se mantém porque todo commit da `master` é squash de PR.

## Sanidade do estado (passo 1)

- `gh api repos/<o>/<r> --jq .default_branch` respondeu em **dois**: `master` em `SixNG` e `main` em
  `xbox-emulator`, ambos iguais ao gravado. Nada a corrigir antes de calcular o delta.
- Nos treze de `gone` a mesma chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o
  estado grava. Nenhum voltou; `gone` só teve o `checked_at` atualizado.
- Nenhum `last_commit` nulo: **não houve baseline** nesta execução.
- Nenhum `compare` devolveu `diverged`: `SixNG` vem `ahead` com `behind_by = 0`, `xbox-emulator` vem
  `identical`.
- `repos` continua com 2 entradas — a regra de aborto por redução não foi acionada. Nenhum repositório
  foi adicionado ou removido da lista nesta execução.

## Critérios (passo 2)

- **Critério 1 (hash de catálogo): não acionou.** Os 58 hashes de commit e os 58 `merge_commit_sha`
  da janela foram conferidos contra os 24 tokens de `introduzido`/`corrigido` da seção `SixNG` de
  `catalogo/defeitos.csv` (`6b68f75`, `b7fbe3a`, `839e852`, `d7430ce`, `08e7457`, `8e8cb9b`,
  `3b50a33`, `4c2fe2a`, `2ef8b8c`, `2f67255`), inclusive por prefixo de 7 nos dois sentidos: zero
  interseção. `xbox-emulator` não tem commit na janela.
- **Critério 2 (correção/regressão/reversão): acionou em `SixNG`.** A fila de 58 tem nove títulos com
  termo de conserto (`fix`/`prevent`/`Fixes #`), e o deep dive confirmou correção real pelo diff em
  onze commits — a lista está no documento do repositório.
- **Critério 3: continua não avaliável.** A "tabela de pistas" citada pelo procedimento não existe em
  `docs/automacao/ANALISE_HORARIA.md` (décima quarta execução). Para `xbox-emulator` as duas PRs
  abertas foram lidas: mapeiam IIDs do GDK 2504 (DirectStorage e lista gráfica) em `xcrd`/`d3d12_xs`,
  área de D-01/D-13 do catálogo daquele repositório, mas sem enquadramento formal pelo critério 3.
- **Critério 4 (atraso > 200): não acionou.** O maior atraso é 58.

## Fila resultante

`SixNG` documenta 40 dos 58 (teto por deep dive) e fica com **18 pendentes** (`d7aec65c`→`8f8114d4`,
`#796`–`#819`); o cursor avança até `a3ba76c4` e `last_run` até `2026-12-03T07:33:02Z` (mergedAt de
`#795`), não até a hora da execução. `xbox-emulator` mantém o cursor parado: `identical`, 0 merges e
2 PRs abertas sem critério aplicável.

Rate limit: 4.999/5.000 no início da coleta, 4.886/5.000 no fim, sem 403.
