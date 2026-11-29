# Triagem de 2026-11-28 20:00

Coleta de 2026-11-28T20:07Z a 20:14Z (UTC real; 17:07–17:14 local, UTC−3). Cursores lidos de
`state/watch.json` (`runs: 31`, `updated: 2026-11-28T19:22:00Z`), **15 entradas em `repos`** — as mesmas
15 do fim da execução anterior. Nenhum repositório foi removido nem acrescentado.

`default_branch` reconferido nos 15: treze responderam com a branch já gravada (inclusive `master` em
`holdmysocks/SixNG`); nenhuma divergiu, então nada foi corrigido antes do delta. **Dois continuam em
HTTP 404** em `repos/` — `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`, décima quarta
hora. Nenhum `last_commit` nulo: não houve baseline nesta execução.

| repo | commits atras | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `ivall/xcl` | **508** no `compare` (250 devolvidos) | 5 (máx. #3208) | **14** às 19:22–19:48Z | SIM (crit. 2: 6 reversões na faixa e 3 merges de conserto; crit. 4: 508 > 200) | 2 / 4 |
| `trustno1-coder/VIctory-NVIDIA` | **188** | 16 (máx. #1444) | **70** às 19:39:38–39Z | SIM (crit. 2: 7 commits `fix(...)` e 8 merges de conserto/regressão) | 2 |
| `R0Y00/Xbox2Windows` | 23 | 2 (#3396, #3397) | **7** às 19:19–19:54Z | SIM (crit. 2: `#3345` "test remaining GDK export regressions", `#3337` guards, `#3315` pino do índice) | 2 |
| `Marvisak/VIctory` | 0 (`identical`) | 4 (#3784–#3787) | 0 | SIM (crit. 3: `#3784` apresentação packed-float, `#3787` loader/tile fill, `#3785` present) | 3 |
| `brcly/TuxBox` | 0 | 2 (#408, #409) | 0 | SIM fraco (crit. 3: `#408` EXEC em leitura tipada, `#409` retirada de estrutura de título na submissão) | 3 |
| `DexNom/VIctory` | 0 | 1 (#202) | 0 | SIM fraco (crit. 3: migração de save legado) | 3 |
| `californiaAlmonds/OpenScarlett` | 0 | 0 (abertos #60, #66; cursor 66) | 0 | NAO | — |
| `uiliannn/VItoriaBr` | 0 | 0 (máx. #134 = cursor) | 0 | NAO | — |
| `fxceless/victory-fork` | 0 | 0 (máx. #1519 = cursor) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 (máx. #395 = cursor) | 0 | NAO | — |
| `holdmysocks/SixNG` | 0 | 0 | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | — |
| `stellarr-studio/kelvaroq` | 0 | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Medição

- **`ivall/xcl`** — cursor `10d27297`, head `765b2c5b` (merge `#3203`, 19:48:20Z). `compare` devolve
  `ahead 508`, `behind 0`, `status=ahead`; a listagem satura em 250 commits, então a distância real
  (508) é maior que a janela lida. Abertos acima do cursor: `#3202`, `#3205`, `#3206`, `#3207`,
  `#3208` (todos *draft*; os quatro últimos criados entre 19:56Z e 20:06Z). Mesclados: 4 entre 19:22:24Z
  e 19:23:13Z (`#3195`–`#3198`) e 10 no mesmo segundo de 19:48:22Z–23Z (`#541`, `#1329`, `#1803`,
  `#1887`, `#2542`, `#2572`, `#2636`, `#2790`, `#1911`, `#3203`).
- **`trustno1-coder/VIctory-NVIDIA`** — cursor `32ecacfa`, head `923e38cc`; `ahead 188`. Abertos acima
  do cursor: 16 (`#1411`–`#1444`). Mesclados: **70 PRs em dois segundos** (`19:39:38Z` e `19:39:39Z`):
  `#145` a `#1400`, incluindo `#669`, `#1074`, `#1179`, `#1197`, `#1264`, `#1299`, `#1400`.
- **`R0Y00/Xbox2Windows`** — cursor `eeb52277`, head `8ecd30fe`; `ahead 23`, `behind 0`. Abertos acima do
  cursor: `#3396`, `#3397`. Mesclados: `#3367` (19:19:07Z), `#3371` (19:27:49Z), `#3339` (19:30:04Z),
  `#3387` (19:34:10Z), `#3315` (19:44:10Z), `#3337` (19:49:09Z), `#3345` (19:54:16Z).
- **`Marvisak/VIctory`** — `compare` `identical`; a `main` não se moveu desde `63bcca43`. Quatro PRs
  abertos acima do cursor `3783`, todos de 19:17Z–19:55Z.
- **`brcly/TuxBox`** — head `b8355fa2` = cursor. `#408` (18:49Z) e `#409` (19:48Z) acima do cursor `407`.
- **`DexNom/VIctory`** — cursor `201`; `#202` (19:29Z) acima.
- Os oito restantes com cursor: `identical`, zero aberto acima do cursor, zero mesclado na janela.

## Critérios

**Critério 1 não acionou.** Os 270 tokens hexadecimais de `catalogo/defeitos.csv` foram conferidos
contra **475 hashes**: os 461 commits das três janelas com commit (`xcl` 250 devolvidos,
`Xbox2Windows` 23, `NVIDIA` 188) mais os 14 hashes de merge do `xcl` que não cabem nos 250 devolvidos
(no `Xbox2Windows` os merges já estão entre os 23). **Zero interseções**, inclusive por prefixo de 7
caracteres. Os 70 merges do `NVIDIA` **não** entraram nessa varredura — foram lidos por título e por
área.

**Critério 2 acionou em `xcl`, `NVIDIA` e `Xbox2Windows`.** Em `xcl` a faixa carrega seis reversões
(`76576864`, `81c0cff2`, `2cbdd4d4`, `7686758f`, `3cc5f9be` e a de `#2578`) e três merges cujo ramo se
chama `fix-*` (`6e8bb25c`, `e33081bc`, `71a33358`); em `NVIDIA` sete commits `fix(...)`/`Fix ...` e oito
merges de conserto (`#999`, `#669`, `#521`, `#243`, `#1264`, `#1179`, `#280`, `#257`); em
`Xbox2Windows` sete merges, dois deles declarando conserto ou regressão no título (`#3337`, `#3345`).

**Critério 3** acionou em `Marvisak`, `TuxBox` e `DexNom`; a "tabela de pistas" continua inexistente em
`docs/automacao/ANALISE_HORARIA.md` (a única menção é a linha 233, que a referencia), então as áreas
foram tomadas das seções D do catálogo e do corpo dos PRs. **Critério 4** acionou em `xcl` (508 > 200).

## Deep dive escolhido (4)

1. `ivall/xcl` — critério 2 e 4: maior atraso da hora, 14 merges e seis reversões na faixa.
2. `trustno1-coder/VIctory-NVIDIA` — critério 2: 70 PRs parados mesclados em dois segundos, sete
   consertos nomeados.
3. `R0Y00/Xbox2Windows` — critério 2: a fila inteira (23 commits) e sete merges.
4. `Marvisak/VIctory` — critério 3: quatro PRs abertos, dois deles com sintoma medido pelo autor.

Ficam com cursor parado, registrados para o próximo ciclo: `TuxBox` (#408, #409), `DexNom` (#202) e os
dois repositórios em 404.
