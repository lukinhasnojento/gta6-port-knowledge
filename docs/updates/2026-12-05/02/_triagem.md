# Triagem — 2026-12-05 02:00

Coleta de `2026-12-05T02:07Z` a `2026-12-05T02:20Z` (UTC real, header `Date` do GitHub:
`Sat, 05 Dec 2026 02:07:13 GMT`). Estado lido: `baselined: true`, `runs: 50`, **2 entradas** em
`repos`, 13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **18** (`a3ba76c4`→`8f8114d4`) | 0 | **18** desde `2026-12-03T07:33:02Z` | **SIM** — crit. 2 (`82d89ea3`, "Fix 3-row ped clothing tinting…", `Fixes #811`) | **1** (deep dive) |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 2 (`#397`, `#398`, parados em `2026-12-03T00:55Z`) | 0 desde `2026-11-26T04:15:00Z` | NÃO — sem delta; crit. 3 não avaliável | fila (cursor parado) |
| `DexNom/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `fxceless/victory-fork` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `Marvisak/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `ivall/xcl` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `brcly/TuxBox` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `uiliannn/VItoriaBr` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (`gone`) |

## Notas da coleta

- **Sanidade.** `default_branch` reconferido: `SixNG` = `master`, `xbox-emulator` = `main`, ambos
  iguais ao gravado; nada a corrigir antes do delta. Nenhum `last_commit` nulo (sem baseline) e
  nenhum `compare` `diverged`. `repos` com 2 entradas no início e 2 no fim — a regra de aborto por
  redução não foi acionada.
- **Fila do `SixNG`.** O head `8f8114d4` não se move desde `2026-12-04T22:48:46Z`; os 18 commits
  pendentes da execução de 01:00 (`#796`–`#819`) são exatamente os que esta hora documenta. Todos
  são squashes de PR, um commit por PR, e a contagem de merges na janela bate 1:1 com a de commits
  (18 × 18).
- **`xbox-emulator`.** `compare` devolve `identical` (head `a618736d`, de 2025-11-25); nenhuma PR
  mesclada desde `2026-11-26T04:15:00Z`. As duas PRs abertas acima do cursor `#395` são as mesmas
  de `2026-12-03`: `#397` (`xcrd: accept the GDK 2504 DirectStorage factory IID`) e `#398`
  (`d3d12_xs: map the GDK 2504 graphical command list IID to the PC list`), sem `updated_at` novo.
- **Sinal do `SixNG`.** Um commit declara correção no assunto e foi confirmado no diff:
  `82d89ea3` (`Fixes #811`) corrige o tint de roupa de 3 linhas e as texturas de clothskin MUV
  autônomas. Critério 2 acionado → deep dive. Critério 1 (hash de catálogo) não acionou: os 18
  hashes de commit e os 18 `merge_commit_sha` foram conferidos contra os tokens hexadecimais de
  `catalogo/defeitos.csv` (382 tokens, inclusive por prefixo de 7), zero interseção. Critério 3
  segue não avaliável (tabela de pistas inexistente, décima quinta execução). Critério 4 não
  acionou (maior atraso: 18).
- **Limite de deep dive.** 1 de 4 usado. `xbox-emulator` fica na fila com o cursor parado.
- **`gone`.** As 13 entradas foram reconferidas por HTTP: nove `451` e quatro `404`, exatamente o
  que o estado grava. Nenhum repositório voltou; `checked_at` atualizado para `2026-12-05T02:12:00Z`.
