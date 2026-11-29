# Triagem de 2026-11-29 23:00

Coleta de `2026-11-29T23:07Z` a `23:18Z` (UTC real; 20:07–20:18 local, UTC-3). Diretório:
`docs/updates/2026-11-29/23/`. Estado lido: `baselined: true`, `runs: 41`, **15 entradas** em `repos` no
início e no fim (nenhuma removida nem acrescentada).

`default_branch` reconferida nos 15: treze responderam com a branch já gravada (inclusive `master` no
`holdmysocks/SixNG`); nenhuma divergiu, nada precisou ser corrigido antes do delta. Nenhum `last_commit`
nulo, portanto **não houve baseline**. **Nenhum `compare` devolveu `diverged`** nesta hora. Nenhum 403 de
rate limit (core 4.825/5.000 no início). Dois repositórios seguem em HTTP 404 em `repos/`.

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `ivall/xcl` | **40** (`ahead` de `1bd9cee1`; head `53e85fb1`) | **6** (`#3464`, `#3466`, `#3467`, `#3468`, `#3470`, `#3471`) | **19** | **SIM** (crit. 2: 12 commits de conserto e 19 merges, vários de correção) | **1 — deep dive** |
| `brcly/TuxBox` | **12** (`ahead` de `97f21fad`; head `f482572a`) | **3** (`#552`, `#553`, `#555`) | **1** (`#513`) | **SIM** (crit. 2: `#501`/`#550`/`#539`/`#540` fechadas sem merge e o conteúdo entrou como squash direto) | **2 — deep dive** |
| `trustno1-coder/VIctory-NVIDIA` | **1.286** (`ahead` de `c7ad22ab`; 250 posições no JSON; **23 novos** desde `716a0c99`) | **31** (`#3347`–`#3417`) | **10** | **SIM** (crit. 2 e crit. 4: 1.286 > 200) | **3 — deep dive** |
| `holdmysocks/SixNG` | **1** (`372403f6`, squash de `#649`) | 0 | **1** (`#649`, `22:23:29Z`) | **SIM** (crit. 2: `fix(gui,core)`) | **4 — deep dive** |
| `Marvisak/VIctory` | 0 (`identical`) | **7** acima de `#3856` (`#3858`, `#3860`–`#3865`) | 0 | SIM fraco (crit. 2 só por título de PR) | fila |
| `DexNom/VIctory` | 0 (`identical`) | **8** acima de `#229` (`#230`–`#237`) | 0 | SIM fraco (crit. 2 por título) | fila |
| `R0Y00/Xbox2Windows` | 0 (`identical`) | **5** acima de `#3521` (`#3522`–`#3524`, `#3526`, `#3527`) | 0 | SIM fraco (PRs novas; crit. 3 não avaliável) | fila |
| `uiliannn/VItoriaBr` | 0 (`identical`) | **3** acima de `#136` (`#137`–`#139`) | 0 | SIM fraco (crit. 2 por título) | fila |
| `stellarr-studio/kelvaroq` | **4** (os mesmos README de `28/11`, já lidos) | 0 | 2 (`#39`, `#40` — já lidos; `last_run` parado em `27/11`) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima de `#66` | 0 | NÃO | — |
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima de `#1532` (100 devolvidas, máxima `#1532`) | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima de `#395` (25 abertas, máxima `#395`) | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | **NÃO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | **NÃO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |

## Leitura da hora

**`xcl` é o achado.** O repositório parou de acumular e passou a drenar a fila de PRs: **19 merges** entre
`22:10:02Z` e `22:58:29Z`, quase todos de conserto de tradutor (`#2060` recusa `image_gather4h`,
`#2148` colapso de phi, `#2398` saturação de `valu16` com `CLAMP=1`, `#2369` corrida de stand-in,
`#1878` digest MD5 sem alocação por bloco), mais uma leva de recursos de runtime (`#3303` heartbeat
`XCL_GPU_AWAKE`, `#3304` teto `XCL_RAM_MB`, `#3287` barreiras enhanced, `#3290` twins de depth UAV por
padrão). Os 40 commits da janela são 22 commits de ramo + 18 merges (um dos PRs entrou por rebase com
`merge_commit_sha` igual ao próprio commit). Seis PRs abertas novas, três delas de conserto.

**`TuxBox` é a hora das PRs fechadas sem merge.** Quatro PRs (`#501` aliasing de private-views, `#550`
invalidação do run-cache de placement, `#539` contagem por formato do decodificador DXBC, `#540` corpus de
conformidade ISA) foram **fechadas sem merge** entre `22:13:28Z` e `22:13:42Z`, e o conteúdo delas já
estava na `main` como squash direto de `22:03:22Z`–`22:03:38Z` (`22e529cb`, `038c478d`, `beed153e`,
`6bab5478`). O único merge real da janela é `#513` (`f360038d`, `22:20:08Z`). Depois vêm seis commits
diretos de `brcly` em CI, evidência de commit testado, rota do DXC e `check --changed`.

**`VIctory-NVIDIA`** continua com o cursor de commits parado em `c7ad22ab`: 10 PRs mescladas em um único
segundo (`22:54:42Z`, oito delas) e três commits diretos (`32b38669` warm-up, `0ba02ea2` tamanho nativo,
`41adb551` build de diagnóstico). O `compare` devolve 250 de 1.286 posições.

**`SixNG`** tem um único commit, o squash de `#649`, que troca `OnceLock<Result<T,_>>` por um `WorkCache`
com geração e para de gravar no `settings.json` o caminho portátil padrão.

**Critério 1 não acionou:** os 76 hashes de commit documentados e os 31 `merge_commit_sha` das PRs
mescladas na janela foram conferidos contra os 262 tokens de `introduzido`/`corrigido` de
`catalogo/defeitos.csv`, zero interseção, inclusive por prefixo. **Critério 3 continua não avaliável:** a
"tabela de pistas" que o procedimento cita não existe em `docs/automacao/ANALISE_HORARIA.md` (sexta
execução seguida).

Commits medidos na janela: **80** (`xcl` 40, `NVIDIA` 23, `TuxBox` 12, `kelvaroq` 4 já lidos, `SixNG` 1).
Documentados um a um: **76** (os 4 do `kelvaroq` não, por não terem sinal e já estarem lidos). Merges na
janela: **31** (`xcl` 19, `NVIDIA` 10, `TuxBox` 1, `SixNG` 1). PRs abertas catalogadas: **63** acima dos
cursores — 40 com corpo lido no deep dive (`NVIDIA` 31, `xcl` 6, `TuxBox` 3) e 23 só na triagem
(`DexNom` 8, `Marvisak` 7, `Xbox2Windows` 5, `VItoriaBr` 3).

