# Triagem de 2026-11-29 19:00

Coleta de `2026-11-29T19:07Z` a `19:22Z` (UTC real; 16:07–16:22 local, UTC−3). Estado lido:
`baselined: true`, `runs: 37`, **15 entradas** em `repos` no início e no fim (nenhuma removida nem
acrescentada). `default_branch` reconferida nos 15: treze responderam com a branch já gravada
(inclusive `master` no `holdmysocks/SixNG`); nenhuma divergiu, então nada foi corrigido antes do delta.
Nenhum `last_commit` nulo, portanto **não houve baseline**. Nenhum `compare` devolveu `diverged`.

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **35** (todos novos desde `4dc7b6aa`) | 11 (`#510`–`#520`) | **11** (#480, #490, #494, #495, #496, #498, #499, #500, #502, #506, #508) | SIM (crit. 2) | **1 — deep dive** |
| `R0Y00/Xbox2Windows` | **129** (`ahead`; 61 sem documento) | 11 (`#3498`–`#3509`) | **1** (#3411, merge `d3e306a7`) | SIM (crit. 2) | **2 — deep dive** |
| `holdmysocks/SixNG` | **4** (3 commits + merge de versão `6cbc102b`) | 0 (a #640 mesclou às `19:09:59Z`, durante a coleta) | **4** (#637, #638, #639, #640) | SIM (crit. 2) | **3 — deep dive** |
| `trustno1-coder/VIctory-NVIDIA` | **1.257** (`ahead` de `c7ad22ab`); **9 novos** desde o head anterior `55d06914` | 71 (`#2776`–`#2971`) | 0 | SIM (crit. 2 e 4) | **4 — deep dive** |
| `Marvisak/VIctory` | 0 (`identical`) | 3 (`#3854`–`#3856`, duas `fix/`) | 0 | SIM (crit. 2) | fila (teto de 4) |
| `ivall/xcl` | 0 (`identical`) | 13 (`#3438`–`#3453`, uma `fix/`) | 0 | SIM fraco (crit. 2) | fila |
| `DexNom/VIctory` | 0 (`identical`) | 25 (`#202`–`#229`, vinte `fix/`) | 0 | SIM fraco (crit. 2) | fila |
| `fxceless/victory-fork` | 0 (`identical`) | 5 (`#1522`–`#1532`) | 0 | SIM fraco (crit. 2) | fila |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 2 (`#135` `fix/shader-panic`, `#136` mods) | 0 | SIM fraco (crit. 2) | fila |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00, já lidos) | 0 | 2 (#39, #40 — os mesmos já lidos) | NAO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 (2 abertas, todas abaixo do cursor #66) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 (25 abertas, todas abaixo do cursor #395) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Como o sinal foi decidido

- **Critério 1 (defeito do catálogo):** não acionou. Os 4.282 caracteres de mensagem dos 129 commits
  devolvidos pelo `compare` do `Xbox2Windows`, os 35 do `TuxBox`, os 4 do `SixNG` e os 9 do `NVIDIA`
  foram confrontados com os 381 tokens de `catalogo/defeitos.csv` (ids `D-xx`, hashes de `corrigido`
  e palavras do título). Nenhum hash de `corrigido` casa com hash novo (ver a seção de cruzamento de
  cada documento).
- **Critério 2 (correção/regressão/reversão):** acionou em oito repositórios. No `NVIDIA` o sinal é
  explícito no diff: `b214e008` volta o alocador de slots ao *next-fit* anterior a #704, `4ffb47bb`
  desliga o aliasing de render targets por padrão, `5c262d7b` desliga o *wave64 folding* e
  `1b4b6cd4` restaura o *idle list trimming* removido pelo revert de #479. No `TuxBox`,
  `0ff12459` ("without losing the high half"), `cfe9193b` ("harden"), `5835d1f6` e `38894edc` são
  correções com diff próprio. No `Xbox2Windows`, `97fcd1eb`, `3a54f0bf` e `711f2227` mudam
  comportamento. No `SixNG`, os três commits trazem correção declarada e diff correspondente.
- **Critério 3 (PR em área da tabela de pistas):** não avaliável — a tabela continua inexistente em
  `docs/automacao/ANALISE_HORARIA.md` (só a menção da linha 233). Registrado em `_falhas.md`.
- **Critério 4 (atraso > 200 commits):** `NVIDIA` (1.257) e, por medição, `Xbox2Windows` não chega a
  200 (129). O teto de quatro foi gasto com os dois de maior atraso e os dois com correção explícita
  no diff desta hora (`TuxBox`, `SixNG`), não por ordem de chegada.

## Observações de coleta

- `Xbox2Windows`: o `compare` a partir do cursor `c4e5785a` devolve **129** commits agora, contra 291
  medidos às 18:07Z com o mesmo cursor. `77d63db8` (head anterior) está **14** commits atrás do head
  atual e `c4e5785a...77d63db8` devolve **122** — a conta fecha com 129 e não com 291, então o número
  de 18:00 estava inflado; a fila real de commits sem documento é de **61**, não 98. O motivo da
  diferença não foi estabelecido (NAO VERIFICADO) e não houve `diverged` em nenhum `compare`.
- `SixNG`: o head mudou durante a coleta. `23cb0ef2` (18:56:59Z) era o head no `compare`; a #640
  ("Version 0.19.0") mesclou às `19:09:59Z` em `6cbc102b`, lida e documentada nesta execução.
- `TuxBox`: os 11 merges têm `merged_at` de `18:28:36Z` a `18:28:37Z` (merge em lote), mas os commits
  de merge no histórico são de `18:13Z` — o lote foi enviado depois de os merges locais existirem.
- `kelvaroq`: os 2 merges (`#39`, `#40`) e os 4 commits de README são exatamente os já lidos às 03:00;
  reaparecem porque o `last_run` do repositório está em 27/11. Nada novo, sinal NAO, cursor parado.
