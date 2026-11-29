# Triagem de 2026-11-29 17:00

Coleta de `2026-11-29T17:07Z` a `17:34Z` (UTC real; 14:07–14:34 local, UTC−3). Estado lido de
`state/watch.json`: `runs: 35`, `updated: 2026-11-29T16:24:00Z`, **15 entradas em `repos`** — as mesmas 15
do fim da execução anterior. Nenhum repositório removido nem acrescentado antes ou depois da escrita.

`default_branch` reconferido nos 15: **treze responderam com a branch já gravada** (inclusive `master` em
`holdmysocks/SixNG`), nenhuma divergiu, então nada foi corrigido antes do delta. **Dois continuam em HTTP
404** em `repos/` — `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`, **décima oitava hora**
consecutiva. Nenhum `last_commit` nulo: **não houve baseline** nesta execução. Nenhum `compare` devolveu
`diverged`. Rate limit no início da coleta: 4.999 de 5.000; nenhum 403 em toda a execução.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **25** (25 devolvidos; **0** sem documento na faixa) | 1 acima de `#632` (`#635`) | **2** (`#633` `16:55Z`, `#634` `17:07Z`) | SIM (crit. 2: `f6eb507c` "fix BodyShapePreset/anim.rpf fallback", `cb4eb6fa` "fix ambient bounce wash", `28117f85` "fix cell startup race", `33f06f35` "unlinked bucket hole fix"; `#635` é ramo de conserto) | **1 — documentado** |
| `R0Y00/Xbox2Windows` | **197** (197 devolvidos, sem teto de API) | 6 acima de `#3467` (`#3469`–`#3476`) | **1** (`#3311`, `16:28Z`, que é o head) | SIM (crit. 2: `fa46de00`, `fc0c4c3f`, `4c05b25e`, `2ade9e93`, `469b8e4a`, `5d8ae927`, `c04e0dd6`, `c4b8a41b`) | **1 — documentado** |
| `ivall/xcl` | **8** (8 devolvidos; 8 = 4 merges + 4 commits de ramo) | 2 acima de `#3434` (`#3436`, `#3437`) | **4** (`#3278` `16:17Z`, `#3221` `16:18Z`, `#2940` `16:19Z`, `#3308` `16:24Z`) | SIM (crit. 2: os quatro merges são conserto — `0fe06eb0` tira os botões de escalonamento da chave de cache, `81bfbf0d` evita criar duas vezes o pipeline de blob obsoleto) | **2 — documentado** |
| `trustno1-coder/VIctory-NVIDIA` | **1.248** (`ahead`), com **250** no JSON; **1 novo** desde o `last_run` de `08:17Z` | 50 acima de `#2636` (`#2655`–`#2773`; a página de 50 é o teto, o real é ≥ 50) | 0 | SIM (crit. 4: 1.248 > 200; crit. 2 residual só em `55d06914` "remove posts" — nenhum termo de conserto novo) | **2 — documentado** |
| `brcly/TuxBox` | **6** (6 devolvidos; **6** sem documento) | 7 acima de `#492` (`#493`–`#499`) | 0 na janela (`#468` entrou `16:09Z`, antes do `last_run` de `16:12Z`) | SIM (crit. 2: `7d68f82f` é o merge do ramo `fix/narrowed-check-readback`; 7 PRs abertas, 4 delas em ramo `fix/`) | **2 — não coube no teto** |
| `Marvisak/VIctory` | 0 (`identical`) | **45** acima de `#3787` (`#3788`–`#3852`) | 0 | SIM fraco (crit. 3, áreas do catálogo: `#3843` d16 buffer format, `#3841` CreateDerivedPipelineStateX, `#3837` root signature flags) | 3 — sem deep dive |
| `DexNom/VIctory` | 0 (`identical`) | **25** acima de `#201` (`#202`–`#229`) | 0 | SIM fraco (crit. 2/3: `#227` LDS além da alocação, `#226` ramo condicional, `#224` `v_readfirstlane_b32` de lane helper) | 3 — sem deep dive |
| `fxceless/victory-fork` | 0 (`identical`) | **5** acima de `#1519` (`#1522`, `#1523`, `#1525`, `#1531`, `#1532`) | 0 | SIM fraco (crit. 2: `#1522` "Fix crash … fix shader cache key") | 3 — sem deep dive |
| `uiliannn/VItoriaBr` | 0 (`identical`) | **2** acima de `#134` (`#135`, `#136`) | 0 | SIM fraco (crit. 2: `#135` recusa destino inválido e captura pânico do tradutor) | 3 — sem deep dive |
| `stellarr-studio/kelvaroq` | 4 (os **mesmos** 4 de README de 03:00, head `6fdf85a5` = cursor + 4) | 0 | 2 (`#39`, `#40`) | NAO (só README e convite do Fluxer, já lidos às 03:00; 0 sem documento) | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 (abertas `#60`, `#66`; cursor 66) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 (25 abertas, máximo `#395` = cursor) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Medição

- **`holdmysocks/SixNG`** — cursor `c8488c16` (09:30Z), head `c931221e`, `ahead 25`, 25 no JSON, **todos
  os 25 descritos** no deep dive. São 25 merges em sequência (`#609`–`#634`): a faixa de commits cobre
  09:30Z–17:07Z, enquanto a janela de PR mesclada (pós-`last_run` 16:12Z) só tem `#633` e `#634`. A
  divergência é de recorte, não de contagem: os outros 23 merges da faixa têm `merged_at` anterior a 16:12Z
  e já estavam na lista de merges da hora anterior.
- **`R0Y00/Xbox2Windows`** — cursor `08cf44c8`, head `c4b8a41b`, `ahead 197` com **197** no JSON (cabe
  numa página: `ahead_by` = 197). 40 documentados, de `b82ba196` (28/11T02:48Z) a `214ebfa6`
  (28/11T21:29Z); 157 seguem sem documento. O head é o merge da `#3311`.
- **`ivall/xcl`** — cursor `bc2cbb72`, head `0fe06eb0`, `ahead 8`: quatro merges (`cef7a549`, `53896108`,
  `81bfbf0d`, `0fe06eb0`) e os quatro commits de ramo que eles trazem (`51ca7b0d`, `2c003dd6`,
  `d04a172e`, `ef599bcb`). Filas antigas continuam: a dívida de 449 commits registrada no estado não é
  alcançável por este `compare`.
- **`trustno1-coder/VIctory-NVIDIA`** — cursor `c7ad22ab`, head `55d06914`, `ahead 1.248` mas o
  `compare` devolve só **250** (os mais recentes). Desses, apenas **2** têm data depois do `last_run` de
  08:17Z (`829188e9`, já documentado às 16:00, e `55d06914`, novo). O vão entre o cursor e o começo dos 250
  não é devolvido pela API: o cursor fica parado e o atraso real continua 1.248.
- **`brcly/TuxBox`** — cursor `d7cb8400`, head `fd636d09`, `ahead 6`, 6 no JSON, nenhum descrito: o teto
  de quatro deep dives foi consumido por sinais mais fortes (inclusive um de 1.248 commits). O atraso
  continua medido e o próximo ciclo decide.
- **`stellarr-studio/kelvaroq`** — head `6fdf85a5` = cursor + 4 READMEs (os mesmos de 03:00), e os dois
  merges `#39`/`#40` são os mesmos já lidos. O cursor não anda porque não houve deep dive; não há nada novo.

## Critérios

**Critério 1 — defeito do catálogo: não acionou.** Os 262 tokens de hash de `catalogo/defeitos.csv` foram
conferidos contra os **241 hashes de commit** das seis faixas com delta (197 + 25 + 8 + 6 + 4 + 1) e contra
os **9 hashes de merge** da janela (`0fe06eb0`, `81bfbf0d`, `53896108`, `cef7a549`, `2b66f0cf`, `c931221e`,
`c4b8a41b`, `6fdf85a5`, `71aac6f7`), por prefixo de 7 — **zero interseção**. Nenhum título de PR aberta nos
cinco repositórios com PRs acima do cursor cita `D-xx`.

**Critério 2 — correção/regressão/reversão: acionou em cinco.** `SixNG`, `Xbox2Windows`, `xcl`, `TuxBox` e
`VIctory-NVIDIA` (residual). O teto de 4 foi resolvido por trabalho novo na janela: `TuxBox` tem 6 commits
e 7 PRs abertas, mas nenhum merge novo desde as 16:12Z e nenhum dos 6 commits é posterior a esse instante
(o mais novo, `7d68f82f`, é de 16:09:41Z); `VIctory-NVIDIA` tem 50 PRs abertas e 1.248 commits de atraso,
o que o mantém à frente pelo critério 4.

**Critério 3 — PR aberto em área da tabela de pistas: não aplicável.** A tabela de pistas continua
inexistente em `docs/automacao/ANALISE_HORARIA.md` (linha 233 cita, nenhuma seção define). Na ausência
dela, as áreas foram tomadas das seções D de `catalogo/defeitos.md` — tradutor DXIL/`gfx2hlsl`, bind de
descritor e heap, memória e XMem, textura e tiling, present e save. Desvio registrado em `_falhas.md`.

**Critério 4 — atraso maior que 200 commits: acionou em `VIctory-NVIDIA` (1.248).** `Xbox2Windows` tem 197,
abaixo do corte, e entrou pelo critério 2.

## Deep dives escolhidos (4)

1. `holdmysocks/SixNG` — critério 2, 25 commits, todos descritos.
2. `R0Y00/Xbox2Windows` — critério 2, 40 de 197 commits descritos (teto).
3. `ivall/xcl` — critério 2, 8 commits (4 merges + 4 de ramo), todos descritos.
4. `trustno1-coder/VIctory-NVIDIA` — critério 4, 1 commit novo descrito e 50 PRs abertas lidas.

Fora do teto: `brcly/TuxBox` (6 commits, cursor parado). Os repositórios com sinal fraco (`Marvisak`,
`DexNom`, `victory-fork`, `VItoriaBr`) mantêm o cursor parado, com o atraso medido acima.
