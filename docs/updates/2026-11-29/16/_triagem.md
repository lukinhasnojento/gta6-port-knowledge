# Triagem de 2026-11-29 16:00

Coleta de `2026-11-29T16:07Z` a `16:15Z` (UTC real; 13:07–13:15 local, UTC−3). Estado lido de
`state/watch.json`: `runs: 34`, `updated: 2026-11-29T15:33:10Z`, **15 entradas em `repos`** — as mesmas 15 do fim
da execução anterior. Nenhum repositório removido nem acrescentado antes ou depois da escrita.

`default_branch` reconferido nos 15: **treze responderam com a branch já gravada** (inclusive `master` em
`holdmysocks/SixNG`), nenhuma divergiu, então nada foi corrigido antes do delta. **Dois continuam em HTTP 404** em
`repos/` — `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`, **décima sétima hora** consecutiva.
Nenhum `last_commit` nulo: **não houve baseline** nesta execução. Nenhum `compare` devolveu `diverged`.

| repo | commits atras | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `ivall/xcl` | **64** no `compare` (64 devolvidos; **34** sem documento) | 6 acima de `#3422` (`#3426`–`#3434`) | **2** (`15:29Z`–`15:37Z`) | SIM (crit. 2: **13 commits** com termo de conserto/regressão, entre eles `ef0cb29e` "fix null device allocation info null-deref", `cb7fe9bd` "guard 32-bit raw-buffer OOB wraparound") | **1 — documentado** |
| `R0Y00/Xbox2Windows` | **302** (`ahead`), com **250** no JSON; **126** sem documento na janela de 250 | 3 acima de `#3464` (`#3465`–`#3467`) | **1** (`#3319`, `15:33Z`, que é o head) | SIM (crit. 2: **11 commits** com termo — `9a414d17`, `d10`, `fa46de00`, `3ec83c1f`; crit. 4: 302 > 200) | **1 — documentado** |
| `brcly/TuxBox` | **50** (50 devolvidos; **35** sem documento) | 5 acima de `#483` (`#485`–`#492`) | **3** (`#484`, `#486`, `#488`; `15:49Z`–`16:02Z`) | SIM (crit. 2: `c204da6e` "do not copy a structure whose build was refused", `3ac0fcce`/`f4bf6c91` recusa de tabela paginada, `15ff9f1b` falha de leitura em destino não comprometido) | **1 — documentado** |
| `holdmysocks/SixNG` | **62** (62 devolvidos; **61** sem documento) | 1 acima de `#566` (`#632`) | **62** (`03:34Z`–`15:55Z`) | SIM (crit. 2: 5 commits e **6 merges** com termo — `#568` SIX-239, `#571`/`#593`/`#594`/`#601` SIX-211, `#619` "fix body-shape preset resolution") | **1 — documentado** |
| `trustno1-coder/VIctory-NVIDIA` | **1.247** (`ahead`), com **250** no JSON; **167** sem documento | 25 acima de `#2636` (`#2638`–`#2690`) | 0 | SIM (crit. 2 **residual**: `3de2396d`, `cb696070` e o `Revert` `a1fe8350`, todos anteriores ao `last_run` de 08:17Z e já contados às 15:00; crit. 4: 1.247 > 200) | **2 — não coube no teto** |
| `Marvisak/VIctory` | 0 (`identical`) | 43 acima de `#3787` (`#3788`–`#3848`) | 0 | SIM fraco (crit. 3, áreas do catálogo: `#3843` `fix/d16-format-load-bfi`, `#3841` create-derived-pipeline-state, `#3837` root signature flags) | 3 — sem deep dive |
| `DexNom/VIctory` | 0 (`identical`) | 24 acima de `#201` (`#202`–`#228`) | 0 | SIM fraco (crit. 2/3: `#227` `fix/lds-past-the-allocation`, `#226` `fix/branch-to-fallthrough`, `#224` `fix/helper-lane-reads-own-first-lane`) | 3 — sem deep dive |
| `fxceless/victory-fork` | 0 (`identical`) | 3 acima de `#1519` (`#1522`–`#1525`) | 0 | SIM fraco (crit. 2: `#1522` "Fix crash … fix shader cache key") | 3 — sem deep dive |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 2 acima de `#134` (`#135`, `#136`) | 0 | SIM fraco (crit. 2: `#135` `fix/shader-panic`) | 3 — sem deep dive |
| `stellarr-studio/kelvaroq` | 4 (os **mesmos** 4 de 03:00, head `6fdf85a5` = cursor + 4) | 0 | 2 (`#39`, `#40`) | NAO (só README e convite do Fluxer, já lidos às 03:00; 0 sem documento) | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 (abertas `#60`, `#66`; cursor 66) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 (25 abertas, máximo `#395` = cursor) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Medição

- **`ivall/xcl`** — cursor `0ecec4dc`, head `bc2cbb72`, `ahead 64` com 64 no JSON; **34 sem documento**, todos
  descritos. A faixa é contínua em data mas começa em **2026-11-24T01:52Z**, não em 15:04Z: o cursor não é
  ancestral limpo de tudo o que já foi documentado, então a coleta pulou por hash, nunca por data. 19 dos 34 são
  de 24–25/11 (a dívida antiga de 449 commits registrada no estado); os outros 15 vão de 25/11 a 29/11 15:37Z.
- **`R0Y00/Xbox2Windows`** — cursor `938fa72a`, head `cf0c30af`, `ahead 302` com **250** no JSON (teto da API);
  126 sem documento no recorte de 250. 40 documentados, de `9a414d17` (28/11T17:58Z) a `08cf44c842`
  (29/11T09:05Z). O head **é** o merge da `#3319`.
- **`brcly/TuxBox`** — cursor `f2524d16`, head `d7cb8400`, `ahead 50`, 50 no JSON, 35 sem documento, todos
  descritos. Head andou durante a coleta (estava `fa1b9cf6` às 15:21Z no ciclo anterior).
- **`holdmysocks/SixNG`** — cursor `41816ab5`, head `95facb59`, `ahead 62`, 62 no JSON, 61 sem documento; 40
  documentados (teto) até `c8488c16c4` (09:30Z), **21 ficam** e as 22 PRs `#607`–`#631` também.
- **`trustno1-coder/VIctory-NVIDIA`** — cursor `c7ad22ab`, head `829188e9`, `ahead 1247` (250 no JSON). Nenhum
  commit novo desde o `last_run` de 08:17Z: o commit mais recente do recorte é `08:26:13Z` e já estava documentado.
  Fica com 499 commits de fila herdada.
- **Sem delta de commits** (`identical`): `Marvisak/VIctory`, `californiaAlmonds/OpenScarlett`, `DexNom/VIctory`,
  `uiliannn/VItoriaBr`, `fxceless/victory-fork`, `omonkeyz/xbox-emulator`, `walkthestars/GTA6-Asset-Info`. Todos
  com PR aberta acima do cursor estão marcados na tabela.

## Critérios

**Critério 1 — defeito do catálogo: não acionou.** Os 262 hashes das colunas `introduzido`/`corrigido` de
`catalogo/defeitos.csv` foram conferidos contra os **680 hashes de commit** das faixas medidas
(`NVIDIA` 250, `Xbox2Windows` 250, `xcl` 64, `SixNG` 62, `TuxBox` 50, `kelvaroq` 4) **e** contra os **68
`merge_commit_sha`** da janela (`SixNG` 62, `TuxBox` 3, `xcl` 2, `Xbox2Windows` 1): **zero interseção**,
inclusive por prefixo de 7 caracteres. `trustno1-coder/VIctory-NVIDIA` também não tem linha no catálogo.

**Critério 2 — correção, reversão ou regressão: acionou em cinco.** `xcl` (13 commits com termo), `Xbox2Windows`
(11), `SixNG` (5 commits e 6 merges com termo no título), `TuxBox` (`c204da6e`, `3ac0fcce`, `f4bf6c91`,
`42d74c6f`, `15ff9f1b`), `NVIDIA` (2 commits com "fix" e o `Revert` `a1fe8350`, **todos anteriores ao `last_run`**).

**Critério 3 — PR aberto em área da tabela de pistas: não aplicável.** A tabela de pistas continua
**inexistente** em `docs/automacao/ANALISE_HORARIA.md` (só a menção da linha 233); as áreas foram tomadas das
seções D do catálogo, como nas horas anteriores. Por essa leitura, `Marvisak`, `DexNom`, `victory-fork` e
`VItoriaBr` têm sinal fraco — nenhum commit novo, só PR aberta.

**Critério 4 — atraso maior que 200 commits: acionou em dois.** `NVIDIA` (1.247) e `Xbox2Windows` (302).

## Deep dive escolhido (4)

| Repositório | Critério | Documento |
|---|---|---|
| `ivall/xcl` | 2 | `xcl.md` — 34 commits, 2 merges, 6 PRs abertas |
| `R0Y00/Xbox2Windows` | 2 e 4 | `Xbox2Windows.md` — 40 commits, 1 merge, 3 PRs abertas |
| `brcly/TuxBox` | 2 | `TuxBox.md` — 35 commits, 3 merges, 5 PRs abertas |
| `holdmysocks/SixNG` | 2 | `SixNG.md` — 40 commits, 62 merges, 1 PR aberta |

**Desempate entre os cinco com sinal de conserto (critério 2):** o teto é 4 e havia cinco candidatos. Os quatro
escolhidos têm **trabalho novo na janela** (commits/código com data posterior ao `last_run` do próprio
repositório): `SixNG` 61, `Xbox2Windows` 2 no recorte filtrado, `TuxBox` 5, `xcl` 4. O `NVIDIA` não tem nenhum —
os três commits com termo de conserto que ele oferece são de 02:59Z e 08:13Z, anteriores ao `last_run` de 08:17Z,
portanto já contados como justificativa do deep dive das 15:00; o sinal dele nesta hora é **só** o critério 4, que
é o último da ordem. Fica com o cursor parado e 499 commits de fila.

Fora do teto, com cursor parado e atraso medido para o próximo ciclo: `NVIDIA` (499), `Marvisak` (0, 43 abertas),
`DexNom` (0, 24), `victory-fork` (0, 3), `VItoriaBr` (0, 2).

## Janela de commits

**1.729 commits** à frente dos cursores nos seis repositórios com delta (`NVIDIA` 1.247, `Xbox2Windows` 302,
`xcl` 64, `SixNG` 62, `TuxBox` 50, `kelvaroq` 4), dos quais **423 sem documento** (`NVIDIA` 167 e `Xbox2Windows`
126, ambos medidos dentro do recorte de 250 que a API devolve, `SixNG` 61, `xcl` 34, `TuxBox` 35). **149 commits
documentados um a um** (40 + 40 + 35 + 34, dentro do teto de 40 por repositório) e **68 linhas de PR mesclada**
(`SixNG` 62, `TuxBox` 3, `xcl` 2, `Xbox2Windows` 1) mais **15 PRs abertas** lidas por API (`xcl` 6, `TuxBox` 5,
`Xbox2Windows` 3, `SixNG` 1).
