# Triagem de 2026-11-29 03:00

Coleta de `2026-11-29T03:05Z` a `03:2xZ` (UTC real; 00:05–00:2x local, UTC−3). Estado lido de
`state/watch.json`: `runs: 32`, `updated: 2026-11-29T02:10:00Z`, **15 entradas em `repos`** — as mesmas 15 do
fim da execução anterior. Nenhum repositório removido nem acrescentado, nem antes nem depois da escrita.

`default_branch` reconferido nos 15: **treze responderam com a branch já gravada** (inclusive `master` em
`holdmysocks/SixNG`), nenhuma divergiu, então nada foi corrigido antes do delta. **Dois continuam em HTTP 404**
em `repos/` — `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`, **décima quinta hora**
consecutiva. Nenhum `last_commit` nulo: **não houve baseline** nesta execução.

| repo | commits atras | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `ivall/xcl` | **836** no `compare` (250 devolvidos; **25** sem documento desde o cursor de `last_run`) | ≥50 acima de `#3208` (janela `#3210`–`#3270`) | **10** (`20:41`–`00:16Z`) | SIM (crit. 2: 5 merges `fix/*` ou de conserto — `#253`, `#612`, `#2476`, `#3243`, `#3244`; crit. 4: 836 > 200) | 1 |
| `trustno1-coder/VIctory-NVIDIA` | **404** (250 devolvidos; **145** sem documento) | ≥50 acima de `#1444` (janela `#1831`–`#1923`) | **36** (`00:24:47Z` 31, `02:13:36Z` 5) | SIM (crit. 2: `1f6fa783` volta a impedir que carga volátil saia do laço, `1788f111`/`c9c53541` são consertos declarados, 36 merges; crit. 4: 404 > 200) | 1 |
| `brcly/TuxBox` | **93** | 2 acima de `#407` (`#413` draft, `#436`) | **26** (`01:16`–`01:45Z`) | SIM (crit. 2: 19 commits e 26 merges de ramos `fix/*` — `xshader`, `d3d12`, `rdna2`) | 1 |
| `holdmysocks/SixNG` | **9** | 0 | **9** (`23:46`–`02:43Z`) | SIM (crit. 2: `41816ab5` é reversão explícita de `#565`) | 2 |
| `R0Y00/Xbox2Windows` | 7 | 30 acima de `#3397` (janela `#3398`–`#3431`) | 4 (`21:57`–`00:33Z`) | SIM fraco (crit. 2: 2 dos 4 merges são de ramo `shader/` e os PRs abertos são fechamento de recusa, sem hash de catálogo) | 3 — não coube no teto de 4 |
| `DexNom/VIctory` | 0 (`identical`) | 9 acima de `#201` (`#202`–`#212`) | 0 | SIM fraco (crit. 3: `#211`/`#209` são portes de conserto do upstream, `#202` migração de save) | 3 — sem deep dive |
| `Marvisak/VIctory` | 0 (`identical`) | 18 acima de `#3787` (`#3788`–`#3815`) | 0 | SIM fraco (crit. 3: arredondamento direcionado em f16, guarda de carga de BVH) | 3 — sem deep dive |
| `uiliannn/VItoriaBr` | 0 | 2 acima de `#134` (`#135`, `#136`) | 0 | SIM fraco (crit. 2: `#135` "refuse invalid destination codes … instead of crashing") | 3 — sem deep dive |
| `fxceless/victory-fork` | 0 | 2 acima de `#1519` (`#1522`, `#1523`) | 0 | SIM fraco (crit. 2: `#1522` "Fix crash … fix shader cache key (Issue #1504)") | 3 — sem deep dive |
| `californiaAlmonds/OpenScarlett` | 0 | 0 (abertos `#60`, `#66`; cursor 66) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 (25 abertos, máximo `#395` = cursor) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | — |
| `stellarr-studio/kelvaroq` | 4 | 0 | 2 (`#39`, `#40`, 20:44 e 01:52Z) | NAO (os 4 commits e os 2 merges são só README e convite do Fluxer) | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Medição

- **`ivall/xcl`** — cursor `f0409021`, head `fa204595`. `compare` devolve `status=ahead`, `behind 0`,
  `ahead 836`, com 250 commits no JSON; **225 desses 250 já tinham documento** e 25 não (janela real desde
  `2026-11-28T19:48Z`). Para achar os 25 foi preciso paginar `repos/ivall/xcl/commits?sha=main` (900 commits
  no ramo, 9 páginas) e filtrar por hash — o `compare` sozinho não separa o que já foi documentado, porque o
  cursor **não é ancestral** de tudo o que foi documentado. Sobram **449 commits** de
  `2026-11-23T18:55Z` a `2026-11-28T19:48Z` que não estão em `docs/updates` nem em `docs/analises`: dívida
  registrada no estado, não documentada nesta hora.
- **`trustno1-coder/VIctory-NVIDIA`** — cursor `ca983549`, head `568c5e5d`, `ahead 404` com 250 no JSON;
  **145 sem documento**, das quais 40 foram documentadas (teto) até `0b8b6a19`. 105 ficam dentro da janela
  lida e 154 nas posições 251–404, que o `compare` não devolve.
- **`brcly/TuxBox`** — cursor `b8355fa2`, head `28717263`, `ahead 93`, 93 no JSON, **nenhum** já documentado.
  40 documentados (teto) até `e1e21c1a`; 53 ficam, incluindo os 26 commits de merge do lote das `01:31`–`01:45Z`.
- **`holdmysocks/SixNG`** — cursor `cff3f31b`, head `41816ab5`, `ahead 9`, 9 no JSON, todos documentados.
- **`R0Y00/Xbox2Windows`** — cursor `8ecd30fe`, head `212d4b5f`, `ahead 7`: `6a7923c2` (MTBUF packed half
  stores), `af6045df`/`93582447` (samplers estáticos na rota de compute in-process e a doc do run),
  `6747721c` (#3396), `0614f68c` (#3329), e os merges `51472392` (#3353) e `212d4b5f` (#3154).
- **`stellarr-studio/kelvaroq`** — cursor `92606ea7`, head `6fdf85a5`, `ahead 4`: `d5b8eac8` e `8a4a9d77`
  (README, convite do Fluxer) e os merges `71aac6f7` (#39) e `6fdf85a5` (#40). Sem sinal.
- **Sem delta** (`identical`): `Marvisak/VIctory`, `californiaAlmonds/OpenScarlett`, `DexNom/VIctory`,
  `uiliannn/VItoriaBr`, `fxceless/victory-fork`, `omonkeyz/xbox-emulator`, `walkthestars/GTA6-Asset-Info`.
- **Nenhum `compare` devolveu `diverged`** nesta execução; não houve histórico reescrito a anotar.

## Critérios

**Critério 1 — defeito do catálogo: não acionou.** Os 262 hashes das colunas `introduzido`/`corrigido` de
`catalogo/defeitos.csv` foram conferidos contra **613 hashes de commit** lidos por API (os 250 do `xcl`, 250
do `NVIDIA`, 93 do `TuxBox`, 9 do `SixNG`, 7 do `Xbox2Windows`, 4 do `kelvaroq`) — as janelas do `TuxBox`,
`SixNG`, `Xbox2Windows` e `kelvaroq` já contêm todos os seus commits de merge — **e** contra os 36
`merge_commit_sha` do `NVIDIA` e os 10 do `xcl` que estão fora da janela de 250. **Zero interseção**,
inclusive por prefixo de 7 caracteres. O catálogo também não tem entrada para `VIctory-NVIDIA`, então o
critério é inaplicável ali por construção.

**Critério 2 — correção, reversão ou regressão: acionou em quatro.** `TuxBox` (19 commits com termo de
conserto, 26 merges de `fix/*`), `xcl` (5 merges de conserto), `NVIDIA` (reversão de comportamento em
`1f6fa783`, `fix(gpu)` em `1788f111`, "Fix green/black textures" em `c9c53541`) e `SixNG` (reversão explícita
`41816ab5` de `#565`).

**Critério 3 — PR aberto em área da tabela de pistas: não aplicável.** A tabela de pistas continua
**inexistente** em `docs/automacao/ANALISE_HORARIA.md` (só a menção da linha 233); as áreas foram tomadas das
seções D do catálogo, como nas horas anteriores. Por essa leitura, `Marvisak`, `DexNom`, `VItoriaBr` e
`victory-fork` têm sinal fraco.

**Critério 4 — atraso maior que 200 commits: acionou em dois.** `xcl` (836) e `NVIDIA` (404).

## Deep dive escolhido (4)

| Repositório | Critério | Documento |
|---|---|---|
| `ivall/xcl` | 2 e 4 | `xcl.md` — 25 commits, 10 merges, 50 PRs abertos |
| `trustno1-coder/VIctory-NVIDIA` | 2 e 4 | `VIctory-NVIDIA.md` — 40 commits, 36 merges, 50 PRs abertos |
| `brcly/TuxBox` | 2 | `TuxBox.md` — 40 de 93 commits, 26 merges, 2 PRs abertos |
| `holdmysocks/SixNG` | 2 | `SixNG.md` — 9 commits, 9 merges, 0 abertos |

Fora do teto, com cursor parado e atraso medido para o próximo ciclo: `Xbox2Windows` (7 commits, 4 merges, 30
abertos), `DexNom` (0 commits, 9 abertos), `Marvisak` (0, 18 abertos), `VItoriaBr` (0, 2 abertos),
`victory-fork` (0, 2 abertos).

## Janela de commits

**949 commits** à frente dos cursores nos cinco repositórios com delta (`xcl` 836, `TuxBox` 93, `SixNG` 9,
`Xbox2Windows` 7, `kelvaroq` 4). **87 PRs mesclados** na janela (`NVIDIA` 36, `TuxBox` 26, `xcl` 10, `SixNG`
9, `Xbox2Windows` 4, `kelvaroq` 2), dos quais **83 entraram em tabela** nos quatro documentos (`NVIDIA` 36,
`TuxBox` 26, `xcl` 10, `SixNG` 9) mais os 2 do `kelvaroq` descritos aqui; os 4 do `Xbox2Windows` ficaram sem
documento com o cursor parado. **114 commits documentados um a um** (`NVIDIA` 40, `TuxBox` 40, `xcl` 25,
`SixNG` 9) e **102 PRs abertos lidos** por API com corpo (`xcl` 50, `NVIDIA` 50, `TuxBox` 2).
