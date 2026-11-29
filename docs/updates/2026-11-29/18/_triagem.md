# Triagem de 2026-11-29 18:00

Coleta de `2026-11-29T18:07Z` a `18:15Z` (UTC real; 15:07–15:15 local, UTC−3). Estado lido de
`state/watch.json`: `runs: 36`, `updated: 2026-11-29T17:22:00Z`, **15 entradas em `repos`** — as mesmas
15 do fim da execução anterior. Nenhum repositório removido nem acrescentado antes ou depois da escrita.

`default_branch` reconferido nos 15: **treze responderam com a branch já gravada** (inclusive `master`
em `holdmysocks/SixNG`), nenhuma divergiu, então nada foi corrigido antes do delta. **Dois continuam em
HTTP 404** em `repos/` — `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`, **décima nona
hora** consecutiva. Nenhum `last_commit` nulo: **não houve baseline** nesta execução. Nenhum `compare`
devolveu `diverged`. Rate limit no início da coleta: 4.424 de 5.000; nenhum 403 em toda a execução.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **50** (50 devolvidos; **48** sem documento) | 13 acima de `#492` (`#494`–`#508`) | **4** (`#489`, `#492`, `#493`, `#497`, todos `18:04:32Z`–`18:04:33Z`) | SIM (crit. 2: os quatro merges são de ramo `perf/`/`xshader` e `#468` do dia é `fix/`; 13 PRs abertas, 5 delas `fix/`) | **1 — documentado** |
| `R0Y00/Xbox2Windows` | **291** (`ahead`), com **250** no JSON; **98** sem documento na janela | 17 acima de `#3476` (`#3480`–`#3497`) | **4** (`#3366` `17:18Z`, `#3384` `17:42Z`, `#3121` `17:48Z`, `#3401` `17:52Z`) | SIM (crit. 2: `1b8e2fee` "report compute dispatch refusals", `0ff17e2c` "bounded frame-slot pointers", `77d63db8` "pixel compare masks … VCC") | **1 — documentado (40 de 98)** |
| `holdmysocks/SixNG` | **2** (2 devolvidos; 2 sem documento) | 0 | **2** (`#635` `17:19Z`, `#636` `17:39Z`) | SIM (crit. 2: `aa518e3f` "fix ultrawide GPU spill loop, terrain roof flashes …") | **2 — documentado** |
| `Marvisak/VIctory` | 0 (`identical`) | **46** acima de `#3787` (`#3788`–`#3853`) | 0 | SIM (crit. 2: oito PRs em ramo `fix/`, entre elas `#3843` d16 Bfi, `#3834` 16-bit vertex inputs, `#3835` divide-by-zero, `#3837` root flags) | **2 — documentado (PRs)** |
| `trustno1-coder/VIctory-NVIDIA` | **1.248** (`ahead`), com **250** no JSON; **0 novos** (head `55d06914`, o mesmo de `16:17Z`) | 32 acima de `#2773` (`#2776`–`#2851`) | 0 | SIM só por crit. 4 (1.248 > 200); nenhum commit novo | 4 — não coube no teto |
| `ivall/xcl` | 0 (`identical`) | **7** acima de `#3437` (`#3438`–`#3446`) | 0 | SIM fraco (crit. 2: `#3443` `fix/superseded-declared-table-ranges`) | 3 — sem deep dive |
| `DexNom/VIctory` | 0 (`identical`) | **25** acima de `#201` (`#202`–`#229`) | 0 | SIM fraco (crit. 2: 20 ramos `fix/` com porta do upstream) | 3 — sem deep dive |
| `fxceless/victory-fork` | 0 (`identical`) | **5** acima de `#1519` (`#1522`, `#1523`, `#1525`, `#1531`, `#1532`) | 0 | SIM fraco (crit. 2: `#1522` "Fix crash … fix shader cache key") | 3 — sem deep dive |
| `uiliannn/VItoriaBr` | 0 (`identical`) | **2** acima de `#134` (`#135` `fix/shader-panic`, `#136`) | 0 | SIM fraco (crit. 2: `#135` recusa destino inválido e captura pânico) | 3 — sem deep dive |
| `stellarr-studio/kelvaroq` | 4 (os **mesmos** 4 de README de `03:00`, head `6fdf85a5` = cursor + 4) | 0 | 2 (`#39`, `#40`) | NAO (só README e convite do Fluxer, já lidos; 0 sem documento) | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 (abertas `#60`, `#66`; cursor 66) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 (25 abertas, máximo `#395` = cursor) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Medição

- **`brcly/TuxBox`** — cursor `d7cb8400`, head `ad551d44` (o último commit da faixa foi escrito às
  `18:07:35Z`, durante a coleta), `ahead 50`, 50 no JSON, 86 arquivos alterados. **48 sem documento**:
  dois da faixa, `7d68f82f` (merge `#468`) e `fd636d0915` (merge `#491`), já estavam no documento de
  `16:00`. O teto de 40 foi aplicado aos **primeiros 40 na ordem do `compare`**, de `aa05fcd6` a
  `4dc7b6aaa5`; **8 seguem sem documento** (`8177c793`, `6038c40a`, `8123feb7`, `c45b7224`, `e0540c64`,
  `56ebdc81`, `eed2b43b`, `ad551d44`). Os quatro merges da janela (`#489`→`3649245837`,
  `#492`→`66a2977da8`, `#493`→`8123feb7`, `#497`→`1ead130100`) entraram entre `18:04:32Z` e `18:04:33Z`;
  **três deles são posteriores ao 40º commit documentado** e só aparecem na tabela de PRs.
- **`R0Y00/Xbox2Windows`** — cursor `214ebfa6`, head `77d63db8` (17:52Z), `ahead 291` com **250** no
  JSON. O `compare` devolve commits que já estavam documentados (histórico paralelo: `4598d597`,
  `3d93cffa`, `31417719` e `414874b6` estão em `docs/updates/2026-11-29/17/Xbox2Windows.md`), então a
  seleção foi
  feita **por hash**: 98 hashes da janela não aparecem em nenhum documento de `docs/updates/`; os 40
  primeiros dessa fila foram descritos, de `d578e06e` a `46689ac3`. **58 seguem sem documento**, mais os
  41 commits que o teto de 250 da API não devolve.
- **`holdmysocks/SixNG`** — cursor `c931221e`, head `4e8ac780`, `ahead 2`, 2 no JSON, 5 arquivos. Os
  dois estão descritos; o cursor passa a ser o head.
- **`Marvisak/VIctory`** — zero commits desde `63bcca43`; a fila é de PRs. 46 abertas acima do cursor
  `#3787`; 15 tiveram corpo, tamanho e arquivos lidos por API, as outras 31 entram só por metadados.
  Nenhum merge desde `last_run`.
- **`trustno1-coder/VIctory-NVIDIA`** — head igual ao `head_at_run` da hora anterior (`55d06914`, 16:17Z):
  **zero commits novos**. O atraso de 1.248 continua sendo o mesmo, com ~998 fora do alcance do
  `compare`. Entrou na fila só por critério 4 e não coube no teto de 4.
- **`stellarr-studio/kelvaroq`** — os 4 commits de README (`d5b8eac8`, `71aac6f7`, `8a4a9d77`,
  `6fdf85a5`) e os 2 merges (`#39`, `#40`) são exatamente os lidos às `03:00`; nada novo.

## Observações

- **Critério 1 (catálogo) não acionou.** Os **306 commits** devolvidos pelas janelas de `compare`
  (250 de `Xbox2Windows`, 50 de `TuxBox`, 2 de `SixNG`, 4 de `kelvaroq`) e os **707 merge shas** das
  páginas de PRs fechadas (que alcançam muito antes do `last_run`) foram conferidos contra os **381
  tokens** de hash de `catalogo/defeitos.csv`, inclusive por prefixo nos dois sentidos: **zero
  interseção**. Os únicos representantes do catálogo que aparecem nessas páginas são merges anteriores ao
  `last_run` de cada repositório: `edf64e2` (D-01 de `VIctory`) em `Marvisak/VIctory`, `438fdb0`/`76adeff`/
  `5d3809b` (D-17, D-01, D-21) em `OpenScarlett`, `448416c`/`75aa531`/`bfa5f49`/`d1da85a` (D-14, D-15,
  D-03, D-18) em `VItoriaBr` e `f5c03f3` (D-11) em `victory-fork`; nenhum deles entrou na janela desta
  hora (zero merges nesses quatro repositórios).
- **A tabela de pistas citada pelo procedimento continua inexistente.** `grep -n "pistas"`
  em `docs/automacao/ANALISE_HORARIA.md` só encontra a própria linha 233 (a menção ao critério 3); não há
  tabela de áreas. O critério 3 foi tratado como não avaliável e os candidatos só por PR foram julgados
  pelo critério 2 (termo de conserto no título ou no nome do ramo).
