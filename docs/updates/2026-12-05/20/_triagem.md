# Triagem — 2026-12-05 20:00

Coleta de `2026-12-05T20:07:24Z` a `2026-12-05T20:08:12Z` (UTC real, header `Date` do GitHub em
`20:08:12Z`; `[DateTime]::UtcNow` em `20:07:19Z`, coerente — o relógio local segue em UTC-3 e
`Get-Date` com `Z` literal mente). Estado lido: `baselined: true`, `runs: 54`, **2 entradas** em
`repos`, 13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | 0 (`identical`, head `8d110da6`, de `2026-12-05T14:33:42Z`) | 0 | 0 desde `2026-12-05T14:33:43Z` (o último merge é `#824`, exatamente no cursor) | NÃO — sem delta na janela | fila (cursor parado) |
| `omonkeyz/xbox-emulator` | 0 (`identical`, head `a618736d`, de `2025-11-25T13:19:29Z`) | 2 acima do cursor `#395` (`#397`, `#398`, parados em `2026-12-03T00:55Z`; 27 abertas no total) | 0 desde `2026-11-26T04:15:00Z` | NÃO — sem delta; crit. 3 não avaliável | fila (cursor parado) |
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
  `last_commit` nulo (sem baseline) e nenhum `compare` `diverged`: os dois vêm `identical`
  (`ahead_by = 0`, `behind_by = 0`, `total_commits = 0`). `repos` com **2** entradas no início e
  **2** no fim: a regra de aborto por redução não foi acionada.
- **`SixNG` sem delta.** O head continua em `8d110da6` (`#824`, `2026-12-05T14:33:42Z`), o mesmo
  documentado na hora 18:00; `pushed_at` do repositório ainda é `2026-12-05T14:33:48Z`, nenhum push
  desde então. `compare/8d110da6...master` devolve `identical`, 0 à frente e 0 atrás. A lista de PRs
  abertas volta vazia (0). A consulta REST de fechadas
  (`pulls?state=closed&sort=updated&direction=desc&per_page=100`) tem `#824` como merge mais
  recente, com `merged_at = 2026-12-05T14:33:43Z` — igual, não posterior, ao `last_run` gravado:
  **zero merges na janela**.
- **`xbox-emulator` sem delta.** Head `a618736d` (commit de `2025-11-25T13:19:29Z`, `pushed_at`
  `2025-11-25T13:47:56Z`), `compare` `identical`. A primeira página de 100 fechadas por `updated`
  descendente tem `updated_at` mais antigo em `2026-11-25T13:08:42Z`, isto é, abaixo do `last_run`
  `2026-11-26T04:15:00Z` — a janela inteira foi coberta e **não há PR mesclada depois do cursor**. As
  27 abertas são as mesmas; acima do cursor `#395` seguem só `#397` (`xcrd: accept the GDK 2504
  DirectStorage factory IID`, criada em `2026-12-03T00:55:24Z`) e `#398` (`d3d12_xs: map the GDK 2504
  graphical command list IID to the PC list`, criada em `2026-12-03T00:55:27Z`), ambas com
  `updated_at` igual ao `createdAt` (nenhuma atividade nova).
- **Critérios.** 1 (hash do catálogo) não acionou: não há commit nem PR na janela, logo nenhum SHA a
  cruzar com as 270 linhas de `catalogo/defeitos.csv`. 2 (correção/regressão/reversão) não acionou:
  nenhum commit novo. 3 (PR aberto em área da tabela de pistas) segue **não avaliável** — a "tabela
  de pistas" citada em `docs/automacao/ANALISE_HORARIA.md:232` continua sem existir em nenhum arquivo
  do acervo (décima nona execução); além disso as duas PRs abertas do `xbox-emulator` já foram
  triadas e são as mesmas de 2026-12-03, e o `SixNG` não tem PR aberta. 4 (atraso > 200) não
  acionou: maior atraso é 0.
- **Deep dive.** **Nenhum** dos 4 slots usado: não há repositório com sinal nem atraso. Nada a
  escrever em `_falhas.md` — não houve falha de coleta por repositório.
- **`gone`.** As 13 entradas foram reconferidas por HTTP: nove `451` e quatro `404`, exatamente o que
  o estado grava. Nenhum repositório voltou; `checked_at` atualizado para `2026-12-05T20:08:00Z`.
- **Rate limit.** Só a via autenticada do `gh`: 5.000 de 5.000 no início e 4.980 no fim da coleta.
  Nenhum `403`, nenhum retry em laço.
- **Escopo.** O pedido cita "triagem dos 14"; o acervo opera com **2 repositórios acessíveis** desde
  a segunda leva DMCA de 2026-12-03. Os 13 restantes estão em `gone` e só podem ser reportados como
  NAO VERIFICADO.
