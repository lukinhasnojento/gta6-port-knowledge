# Triagem — 2026-12-05 18:00

Coleta de `2026-12-05T18:39Z` a `2026-12-05T18:44Z` (UTC real, `[DateTime]::UtcNow` e header
`Date` do GitHub, ambos em `18:39:26Z`; o relógio local está em UTC-3 e `Get-Date` com `Z` literal
mente). Estado lido: `baselined: true`, `runs: 52`, **2 entradas** em `repos`, 13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **5** (`ahead`, `8f8114d4`→`8d110da6`) | 0 | **5** (`#820`–`#824`, `12:23:40Z`–`14:33:43Z`) | **SIM** — correção declarada e de mecanismo em `#820` (UV de garment); `#821` e `#823` são features; bumps `#822`/`#824` | **2** (correção/regressão/reversão) |
| `omonkeyz/xbox-emulator` | 0 (`identical`, head `a618736d`, de 2025-11-25) | 2 acima do cursor `#395` (`#397`, `#398`, parados em `2026-12-03T00:55Z`; 27 abertas no total) | 0 desde `2026-11-26T04:15:00Z` | NÃO — sem delta; crit. 3 não avaliável | fila (cursor parado) |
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

- **Sanidade.** `gh api repos/<o>/<r> --jq .default_branch` devolve `holdmysocks/SixNG` = `master` e
  `omonkeyz/xbox-emulator` = `main`, iguais ao gravado — nada a corrigir antes do delta. Nenhum
  `last_commit` nulo (sem baseline) e nenhum `compare` `diverged`: `SixNG` vem `ahead` (5 à frente,
  0 atrás) e `xbox-emulator` `identical`. `repos` com **2** entradas no início e **2** no fim: a
  regra de aborto por redução não foi acionada.
- **`SixNG` tem delta de 15 h.** A janela começa em `last_run = 2026-12-04T22:48:47Z`; os cinco
  commits são de hoje, `2026-12-05T12:23:39Z` a `14:33:42Z` — 15 horas depois da execução anterior
  (03:00), que viu o head parado em `8f8114d4`. O `compare` devolve exatamente 5 commits e a consulta
  REST de mesclados devolve exatamente 5 PRs com `merged_at > last_run`, **uma por commit**
  (`#820`→`ae90bcd2`, `#821`→`0abd2f1c`, `#822`→`4b53554e`, `#823`→`fc25898c`, `#824`→`8d110da6`).
  Contagem consistente; nada fora da janela.
- **`xbox-emulator` segue parado.** `compare` `identical` em `a618736d` (último commit de
  2025-11-25) e 0 merges desde `2026-11-26T04:15:00Z`. As duas PRs acima do cursor continuam as
  mesmas de `2026-12-03T00:55Z`, sem `updated_at` novo: `#397` (`xcrd: accept the GDK 2504
  DirectStorage factory IID`) e `#398` (`d3d12_xs: map the GDK 2504 graphical command list IID to
  the PC list`), 27 abertas no total.
- **Sinal do `SixNG`.** Critério 1 não acionou: os cinco SHAs (e os cinco shas de merge) contra as
  270 linhas de `catalogo/defeitos.csv`, zero interseção inclusive por prefixo. Critério 2 acionou
  pelo assunto e pelo diff de `#820` (`Deform garment fur with body shape and harden garment UV
  sampling`; o título da PR diz `fix garment UV sampling`) e pelo caráter de mecanismo de `#823`
  (atualizador com verificação SHA-256), mas a prioridade fica em **2**. Critério 3 continua **não
  avaliável** — a "tabela de pistas" citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe em
  nenhum arquivo do acervo (décima sétima execução). Critério 4 não acionou: maior atraso 5.
- **Deep dive.** 1 de 4 usado (`holdmysocks/SixNG`), documentado em `SixNG.md` a partir do diff dos
  cinco commits (4.749 linhas somadas, 162 removidas). `xbox-emulator` fica com o cursor parado.
- **`gone`.** As 13 entradas foram reconferidas por HTTP: nove `451` e quatro `404`, exatamente o
  que o estado grava. Nenhum repositório voltou; `checked_at` atualizado para
  `2026-12-05T18:44:00Z`.
- **Rate limit.** Só a via autenticada do `gh` (`5.000/5.000` no início; nenhuma chamada de busca).
  Nenhum `403`, nenhum retry em laço.
