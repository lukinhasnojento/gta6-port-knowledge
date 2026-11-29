# Triagem de 2026-11-29 15:00

Coleta de `2026-11-29T15:19Z` a `15:22Z` (UTC real; 12:19–12:22 local, UTC−3). Estado lido de
`state/watch.json`: `runs: 33`, `updated: 2026-11-29T03:16:54Z`, **15 entradas em `repos`** — as mesmas 15 do
fim da execução anterior. Nenhum repositório removido nem acrescentado, nem antes nem depois da escrita.

`default_branch` reconferido nos 15: **treze responderam com a branch já gravada** (inclusive `master` em
`holdmysocks/SixNG`), nenhuma divergiu, então nada foi corrigido antes do delta. **Dois continuam em HTTP 404**
em `repos/` — `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`, **décima sexta hora** consecutiva.
Nenhum `last_commit` nulo: **não houve baseline** nesta execução. Nenhum `compare` devolveu `diverged`.

| repo | commits atras | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `trustno1-coder/VIctory-NVIDIA` | **1.435** no `compare` (250 devolvidos; **539** sem documento desde o cursor de `last_run`) | ≥50 acima de `#1923` (janela `#2532`–`#2636`) | **275** (`08:16:53Z`–`08:17:00Z`) | SIM (crit. 2: 101 dos 275 merges com termo de conserto/reversão — `a1fe8350` é `Revert "Merge ... pr/479"` na faixa; crit. 4: 1.435 > 200) | 1 |
| `R0Y00/Xbox2Windows` | **280** (250 devolvidos; **224** sem documento na janela) | 11 acima de `#3397` (`#3401`–`#3464`) | **81** (`21:57Z`–`14:39Z`) | SIM (crit. 2: 6 merges de ramo `fix/*`, entre eles `#3388` "Clean replacement for #2853" e `#3380` "fix/black-screen-investigation"; crit. 4: 280 > 200) | 1 |
| `brcly/TuxBox` | **217** (217 devolvidos; **121** sem documento) | 6 acima de `#436` (`#441`–`#483`) | **38** (`08:56Z`–`15:13Z`) | SIM (crit. 2: 30 commits com termo de conserto e 13 merges de ramo `fix/*` — `#461`, `#463`, `#464`, `#465`, `#477`, `#481`) | 1 |
| `ivall/xcl` | **126** (126 devolvidos; **70** sem documento desde o cursor de `last_run`) | ≥50 acima de `#3270` (janela `#3332`–`#3422`) | **62** (`07:59Z`–`15:04Z`) | SIM (crit. 2: 28 commits com termo de conserto e 26 merges de ramo `fix/*` ou de conserto — `#2102`, `#2128`, `#2147`, `#2419`, `#3237`, `#3288`) | 1 |
| `holdmysocks/SixNG` | **57** (57 devolvidos; todos sem documento) | 0 | **57** (`03:34Z`–`15:17Z`) | SIM (crit. 2: 5 merges de conserto com sintoma — `#597` `SIX-46`/`SIX-109`, `#619` `SIX-265`, `#625` e `#626` `SIX-211`) | 2 — não coube no teto de 4 |
| `Marvisak/VIctory` | 0 (`identical`) | 41 acima de `#3787` (`#3788`–`#3845`) | 0 | SIM fraco (crit. 3, pelas áreas do catálogo) | 3 — sem deep dive |
| `DexNom/VIctory` | 0 (`identical`) | 23 acima de `#201` (`#202`–`#227`) | 0 | SIM fraco (crit. 3) | 3 — sem deep dive |
| `fxceless/victory-fork` | 0 (`identical`) | 3 acima de `#1519` (`#1522`–`#1525`) | 0 | SIM fraco (crit. 2/3) | 3 — sem deep dive |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 2 acima de `#134` (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | 3 — sem deep dive |
| `stellarr-studio/kelvaroq` | 4 (os **mesmos** 4 de 03:00, head `6fdf85a5` = cursor + 4) | 0 | 2 (`#39`, `#40`) | NAO (só README e convite do Fluxer, já lidos às 03:00) | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 (abertos `#60`, `#66`; cursor 66) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 (25 abertos, máximo `#395` = cursor) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Medição

- **`trustno1-coder/VIctory-NVIDIA`** — cursor `0b8b6a19`, head `829188e9`. `compare` devolve `ahead 1435` com
  250 commits; a listagem paginada de `main` (26 páginas, 2.500 commits) mostra **539 sem documento** com data
  posterior a `02:13:36Z`. 40 documentados (teto) até `c7ad22ab`; os 40 são merges de ramo `pr/N` entre
  `02:19:38Z` e `02:22:00Z`. **499 ficam.**
- **`R0Y00/Xbox2Windows`** — cursor `8ecd30fe`, head `5de0b114`, `ahead 280` com 250 no JSON; **224 sem
  documento** na janela. 40 documentados até `938fa72a` (`02:49:37Z`); **184 ficam**, mais 30 posições que o
  `compare` não devolve.
- **`brcly/TuxBox`** — cursor `e1e21c1a`, head `ec1254ff`, `ahead 217`, 217 no JSON, nenhum já documentado.
  40 documentados até `f2524d16` (`06:37:58Z`); **81 ficam**. O head andou durante a coleta: a listagem já via
  `fa1b9cf6` (`15:21:46Z`).
- **`ivall/xcl`** — cursor `fa204595`, head `24d21a41`, `ahead 126`, 126 no JSON; **70 com data posterior ao
  `last_run`**. 40 documentados até `0ecec4dc` (`13:31:32Z`); **30 da janela ficam**. A dívida antiga
  registrada no estado (**449 commits de `2026-11-23T18:55Z` a `2026-11-28T19:48Z`**, anteriores ao cursor e
  não descendentes dele) continua intacta: esta hora filtrou por data e não a tocou.
- **`holdmysocks/SixNG`** — cursor `41816ab5`, head `28117f85`, `ahead 57`, 57 no JSON, nenhum documentado;
  57 merges na janela. Fica para o próximo ciclo (teto).
- **Sem delta de commits** (`identical`): `Marvisak/VIctory`, `californiaAlmonds/OpenScarlett`,
  `DexNom/VIctory`, `uiliannn/VItoriaBr`, `fxceless/victory-fork`, `omonkeyz/xbox-emulator`,
  `walkthestars/GTA6-Asset-Info`. Todos com PR aberto acima do cursor estão marcados na tabela.

## Critérios

**Critério 1 — defeito do catálogo: não acionou.** Os 262 hashes das colunas `introduzido`/`corrigido` de
`catalogo/defeitos.csv` foram conferidos contra os **1.061 hashes de commit** candidatos lidos por API
(`NVIDIA` 539, `Xbox2Windows` 224, `TuxBox` 121, `xcl` 70, `SixNG` 57, `kelvaroq` 4, os demais com delta
zero) **e** contra os **456 `merge_commit_sha`** da janela (`NVIDIA` 275, `Xbox2Windows` 81, `xcl` 62,
`TuxBox` 38): **zero interseção**, inclusive por prefixo de 7 caracteres. O catálogo também não tem linha para
`trustno1-coder/VIctory-NVIDIA`, então o critério é inaplicável ali por construção.

**Critério 2 — correção, reversão ou regressão: acionou em cinco.** `NVIDIA` (101 merges com termo e um
`Revert` explícito na faixa), `TuxBox` (30 commits e 13 merges de ramo `fix/*`), `xcl` (28 commits e 26
merges), `Xbox2Windows` (6 merges de `fix/*`), `SixNG` (5 merges com sintoma declarado no título).

**Critério 3 — PR aberto em área da tabela de pistas: não aplicável.** A tabela de pistas continua
**inexistente** em `docs/automacao/ANALISE_HORARIA.md` (só a menção da linha 233); as áreas foram tomadas das
seções D do catálogo, como nas horas anteriores. Por essa leitura, `Marvisak`, `DexNom`, `VItoriaBr` e
`victory-fork` têm sinal fraco.

**Critério 4 — atraso maior que 200 commits: acionou em três.** `NVIDIA` (1.435), `Xbox2Windows` (280),
`TuxBox` (217).

## Deep dive escolhido (4)

| Repositório | Critério | Documento |
|---|---|---|
| `trustno1-coder/VIctory-NVIDIA` | 2 e 4 | `VIctory-NVIDIA.md` — 40 commits, 275 merges, 50 PRs abertos |
| `R0Y00/Xbox2Windows` | 2 e 4 | `Xbox2Windows.md` — 40 commits, 81 merges, 11 PRs abertos |
| `brcly/TuxBox` | 2 e 4 | `TuxBox.md` — 40 commits, 38 merges, 6 PRs abertos |
| `ivall/xcl` | 2 | `xcl.md` — 40 commits, 62 merges, 50 PRs abertos |

**Desempate entre os cinco com sinal de conserto (critério 2):** o teto é 4 e havia cinco candidatos.
`SixNG` (57 commits, 57 merges) ficou de fora porque a fila dele é a menor das cinco e é a única que já foi
documentada por inteiro nas duas últimas execuções em que apareceu (03:00 e 18:00 de 28/11); a ordem aplicada
foi tamanho da fila medida nesta hora — `NVIDIA` 539, `Xbox2Windows` 224, `TuxBox` 121, `xcl` 70, `SixNG` 57.
O critério 4 reforça os três primeiros.

Fora do teto, com cursor parado e atraso medido para o próximo ciclo: `SixNG` (57 commits, 57 merges),
`Marvisak` (0, 41 abertos), `DexNom` (0, 23), `victory-fork` (0, 3), `VItoriaBr` (0, 2).

## Janela de commits

**2.119 commits** à frente dos cursores nos seis repositórios com delta (`NVIDIA` 1.435, `Xbox2Windows` 280,
`TuxBox` 217, `xcl` 126, `SixNG` 57, `kelvaroq` 4), dos quais **1.011 sem documento** com data posterior ao
`last_run` (`NVIDIA` 539, `Xbox2Windows` 224, `TuxBox` 121, `xcl` 70, `SixNG` 57). **160 commits documentados
um a um** (40 por repositório, o teto) e **456 linhas de PR mesclado** (`NVIDIA` 275, `Xbox2Windows` 81, `xcl`
62, `TuxBox` 38) mais **117 PRs abertos** lidos por API (`xcl` 50, `NVIDIA` 50, `Xbox2Windows` 11, `TuxBox` 6).
