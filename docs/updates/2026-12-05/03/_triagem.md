# Triagem — 2026-12-05 03:00

Coleta de `2026-12-05T03:07Z` a `2026-12-05T03:10Z` (UTC real, `[DateTime]::UtcNow`; o relógio local
está em UTC-3 e `Get-Date` com `Z` literal mente). Estado lido: `baselined: true`, `runs: 51`,
**2 entradas** em `repos`, 13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | 0 (`identical`, head `8f8114d4` parado desde `2026-12-04T22:48:46Z`) | 0 | 0 novos desde `2026-12-04T22:48:46Z` (só `#819`, já documentada na hora 02) | NÃO — sem delta | fila (cursor parado) |
| `omonkeyz/xbox-emulator` | 0 (`identical`, head `a618736d`, de 2025-11-25) | 2 (`#397`, `#398`, parados em `2026-12-03T00:55Z`; 27 abertas no total) | 0 desde `2026-11-26T04:15:00Z` | NÃO — sem delta; crit. 3 não avaliável | fila (cursor parado) |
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
  nenhum `compare` `diverged` — os dois devolvem `identical`, `ahead_by = 0`, `behind_by = 0`.
  `repos` com 2 entradas no início e 2 no fim: a regra de aborto por redução não foi acionada.
- **Hora sem delta.** Pela primeira vez desde a execução de 2026-12-04 23:00, nenhum dos dois ativos
  recebeu commit ou merge. O head do `SixNG` não se move desde `2026-12-04T22:48:46Z` (commit de
  `#819`, "Bump version to 0.35.0"); o do `xbox-emulator` está parado desde 2025-11-25.
- **Fronteira do `last_run` do `SixNG`.** A consulta de mesclados devolve exatamente uma PR com
  `merged_at > last_run`: `#819`, `merged_at = 2026-12-04T22:48:47Z`, `merge_commit_sha = 8f8114d4`
  (= head). Ela já foi documentada na hora 02; o `last_run` gravado (`22:48:46Z`) veio da data do
  commit de merge e ficou **1 segundo** antes do `merged_at`. Não é merge novo. O cursor foi corrigido
  para `22:48:47Z` nesta execução, sem documentar nada de novo.
- **Sinal.** Critério 1 não acionou: zero commits e zero merges novos, nada a cruzar com
  `catalogo/defeitos.csv`. Critério 2 não acionou: não há assunto de commit na janela. Critério 3
  continua **não avaliável** — a "tabela de pistas" citada no procedimento não existe em
  `docs/automacao/ANALISE_HORARIA.md` nem em nenhum arquivo do acervo (décima sexta execução). Ainda
  assim, as 2 PRs abertas do `xbox-emulator` não são novas e não citam IID algum do catálogo: `#397`
  (`xcrd: accept the GDK 2504 DirectStorage factory IID`) e `#398` (`d3d12_xs: map the GDK 2504
  graphical command list IID to the PC list`), ambas de `2026-12-03T00:55Z`. Critério 4 não acionou:
  maior atraso 0.
- **Deep dive.** Nenhum dos quatro critérios acionou → **0 deep dives**, 0 de 4 usado. Os dois
  cursores ficam parados por decisão do desenho (não há delta a documentar).
- **`gone`.** As 13 entradas foram reconferidas por HTTP: nove `451` e quatro `404`, exatamente o
  que o estado grava. Nenhum repositório voltou; `checked_at` atualizado para `2026-12-05T03:09:00Z`.
- **Rate limit.** Só a via autenticada do `gh`; 4.975 de 5.000 restantes no meio da coleta. Nenhum
  403, nenhum retry em laço.
