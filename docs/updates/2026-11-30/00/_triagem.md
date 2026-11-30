# Triagem de 2026-11-30 00:00

Coleta de `2026-11-30T00:07Z` a `00:16Z` (UTC real; 29/11 21:07–21:16 local, UTC-3). Diretório:
`docs/updates/2026-11-30/00/`. Estado lido: `baselined: true`, `runs: 42`, **15 entradas** em `repos` no
início e no fim (nenhuma removida nem acrescentada).

`default_branch` reconferida nos 15: treze responderam com a branch já gravada (inclusive `master` no
`holdmysocks/SixNG`); nenhuma divergiu, nada precisou ser corrigido antes do delta. Nenhum `last_commit`
nulo, portanto **não houve baseline**. **Nenhum `compare` devolveu `diverged`** nesta hora. Nenhum 403 de
rate limit (core 4.546/5.000 no início). Dois repositórios seguem em HTTP 404 em `repos/`.

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `trustno1-coder/VIctory-NVIDIA` | **1.286** (`ahead` de `c7ad22ab`; **538** na linha principal; **258 sem documento**) | **24 novas** acima de `#3417` (`#3426`–`#3500`); 663 abertas no total | 0 | **SIM** (crit. 4: 1.286 > 200, e 258 commits de dívida) | **1 — deep dive** |
| `ivall/xcl` | 0 (`identical`) | **10 novas** acima de `#3471` (`#3472`–`#3481`, criadas `23:15Z`–`00:01Z`); 1.698 abertas no total | 0 | SIM fraco (crit. 2 só por título; crit. 3 não avaliável) | fila |
| `brcly/TuxBox` | 0 (`identical`) | **6 novas** acima de `#555` (`#557`–`#562`); 30 abertas | 0 | SIM fraco (`#560` "Fix python tests"; `#558`/`#559` consertos de shader) | fila |
| `R0Y00/Xbox2Windows` | 0 (`identical`) | **8** acima de `#3521`, **3 novas** (`#3528`–`#3530`); 124 abertas | 0 | SIM fraco (crit. 2 só por título; crit. 3 não avaliável) | fila |
| `Marvisak/VIctory` | 0 (`identical`) | **7** acima de `#3856` (`#3858`, `#3860`–`#3865`), **0 novas**; 1.840 abertas | 0 | SIM fraco (títulos `fix(gpu)` e `Fix/rtx3060`) | fila |
| `DexNom/VIctory` | 0 (`identical`) | **8** acima de `#229` (`#230`–`#237`), 0 novas; 217 abertas | 0 | SIM fraco (crit. 2 só por título) | fila |
| `uiliannn/VItoriaBr` | 0 (`identical`) | **3** acima de `#136` (`#137`–`#139`), 0 novas; 82 abertas | 0 | SIM fraco (crit. 2 só por título) | fila |
| `stellarr-studio/kelvaroq` | **4** (`92606ea7`→`6fdf85a5`; os mesmos dois READMEs de 29/11, já lidos) | 0 | 2 (`#39`, `#40` — já lidos; `last_run` parado em `27/11`) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima de `#66` (2 abertas, ambas ≤ `#66`) | 0 | NÃO | — |
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima de `#1532` (925 abertas, a máxima é `#1532`) | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima de `#395` (25 abertas, a máxima é `#395`) | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `holdmysocks/SixNG` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | **NÃO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | **NÃO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |

## Leitura da hora

**Hora vazia de código.** Doze dos treze repositórios acessíveis respondem `identical` ao `compare` do
cursor: nenhum commit novo em `xcl`, `TuxBox`, `Xbox2Windows`, `Marvisak`, `DexNom`, `VItoriaBr`,
`victory-fork`, `xbox-emulator`, `SixNG`, `GTA6-Asset-Info`, `OpenScarlett`. **Zero PR mesclada na janela**
em todos os treze — a coleta REST de `pulls?state=closed` paginou até `updated_at` cair abaixo do
`last_run` de cada um e não achou nenhum `merged_at` posterior. A única exceção de commits é o
`kelvaroq`, com os mesmos quatro commits de README de 29/11 (`d5b8eac8`, `71aac6f7`, `8a4a9d77`,
`6fdf85a5` — dois deles merges de `#39`/`#40`) que já estavam lidos e reaparecem porque o `last_run`
daquele repositório segue em 27/11.

**A hora é da dívida do `NVIDIA`.** O único sinal que aciona critério é o atraso: `compare` de `c7ad22ab`
devolve `ahead_by: 1.286`, e a lista paginada de commits mostra **538 commits na linha principal** entre o
cursor e o head, dos quais **258 sem documento** (o número saiu da comparação de hash contra os documentos
anteriores do repositório). O deep dive desta hora documenta os **40 mais antigos** dessa dívida e move o
cursor para `ae92a8cc`, reduzindo a fila de 258 para 218.

**Quatro lotes de PR nova, nenhum com merge:** `xcl` abriu 10 PRs entre `23:15Z` e `00:01Z` (recompilador e
D3D12.X), `TuxBox` 6 (`#557`–`#562`), `Xbox2Windows` 3 (`#3528`–`#3530`) e `NVIDIA` 24 acima do cursor.
Todas ficam catalogadas na triagem e nos seus documentos; nenhuma foi mesclada, então não há commit de
merge para cruzar.

**Critério 1 não acionou:** os 40 hashes documentados no deep dive foram conferidos contra os **262 tokens**
de `introduzido`/`corrigido` de `catalogo/defeitos.csv`, zero interseção, inclusive por prefixo de 7. O
catálogo cobre 13 rótulos (`AvatarManz`, `Belobug-AMD`, `DexNom`, `GTA6-Asset-Info`, `OpenScarlett`,
`SixNG`, `TuxBox`, `VIctory`, `victory-fork`, `VItoriaBr`, `Xbox2Windows`, `xbox-emulator`, `XCL`) e **não
tem nenhuma entrada para `trustno1-coder/VIctory-NVIDIA`**.

**Critério 3 continua não avaliável:** a "tabela de pistas" que o procedimento cita não existe em
`docs/automacao/ANALISE_HORARIA.md` (sétima execução seguida). As PRs abertas novas de `xcl`, `TuxBox` e
`Xbox2Windows` tocam recompilador, shaders e D3D12 — áreas plausíveis de pista —, mas sem a tabela isso não
é critério, é impressão; ficam na fila com o atraso de commits em zero.

Commits na janela: **4** (`kelvaroq`, já lidos). Commits documentados: **40** (dívida do `NVIDIA`, autores
de `02:22:02Z` a `02:28:50Z` de 29/11). Merges na janela: **0**. PRs abertas **novas** acima dos cursores:
**43** (`NVIDIA` 24, `xcl` 10, `TuxBox` 6, `Xbox2Windows` 3), todas catalogadas; as 24 do `NVIDIA` tiveram
o corpo lido no deep dive.
