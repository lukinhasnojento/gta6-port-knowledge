# Triagem — 2026-12-05 00:00 (UTC)

Coleta de `2026-12-05T00:07Z` a `2026-12-05T00:10Z`, hora conferida no header `Date` do GitHub
(`Sat, 05 Dec 2026 00:10:05 GMT`).
Estado lido com **2 entradas** em `repos` e 13 em `gone`, `runs: 48`.

O estado continua reduzido a dois repositórios ativos: os treze restantes estão declarados em `gone`
com `status_http` e motivo (oito da leva DMCA de 2026-12-01, cinco da leva de 2026-12-03). Os treze
foram reconferidos nesta execução e responderam o mesmo que o estado grava — nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **98** (`dca17106`→`8f8114d4`, `ahead`, `behind_by=0`) | 0 (cursor `#819`; nenhuma aberta) | **98** desde `2026-11-30T16:37:55Z` (`#693`–`#819`) | **SIM** — crit. 2 pelo diff (`0cbcda88`, `e3cd99de`, `1b934cab`, `18656f16`, dentre outros) e 98 commits | **1** (deep dive) |
| `omonkeyz/xbox-emulator` | 0 (`identical`, head `a618736d` de 2025-11-25) | **2** acima do cursor `#395` (`#397`, `#398`, ambas de `2026-12-03T00:55Z`; 27 abertas no total) | 0 | SIM fraco — as duas mapeiam IIDs do GDK 2504; crit. 3 não avaliável | 2 (fila) |
| `DexNom/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `fxceless/victory-fork` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `Marvisak/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `ivall/xcl` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `brcly/TuxBox` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |
| `uiliannn/VItoriaBr` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO (404) | NAO VERIFICADO (404) | NAO VERIFICADO (404) | — | fora (gone) |

Soma de `ahead_by` mensurável: **98 commits**, e a API devolveu os 98 (o `compare` corta em 250, não
aqui). Merges dentro da janela de `last_run`: **98 em `SixNG`, 0 em `xbox-emulator`**. A razão 1:1
entre commits e PRs se mantém porque todo commit da `master` é squash de PR.

## Sanidade do estado (passo 1)

- `gh api repos/<o>/<r> --jq .default_branch` respondeu em **dois**: `master` em `SixNG` e `main` em
  `xbox-emulator`, ambos iguais ao gravado. Nada a corrigir antes de calcular o delta.
- Nos treze de `gone` a mesma chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o
  estado grava. Nenhum voltou; `gone` não foi tocado além do `checked_at`.
- Nenhum `last_commit` nulo: **não houve baseline** nesta execução.
- Nenhum `compare` devolveu `diverged`: `SixNG` vem `ahead` com `behind_by = 0`, `xbox-emulator` vem
  `identical`.
- Nenhum 403 de rate limit na coleta autenticada (`gh`, 4.9 mil de 5.000 restantes). **Desvio
  registrado:** a primeira sondagem foi feita por HTTP sem token e esgotou o balde anônimo de 60/h
  do IP (12 respostas 403 no meio da checagem dos `gone`); a coleta foi refeita pelo `gh` autenticado,
  que tem balde próprio, e todos os números deste documento vêm da via autenticada.
- `repos` tem 2 entradas: não houve redução nesta execução, então a regra de aborto não foi acionada.

## Sinais que decidiram o deep dive

**Critério 1 (hash do catálogo): não acionou.** Os 98 hashes de commit de `SixNG` — e os 40
`merge_commit_sha` que os repetem — foram conferidos contra os **270 tokens** de
`introduzido`/`corrigido` de `catalogo/defeitos.csv`, prefixo de 7 nos dois sentidos: zero interseção.

**Critério 2 (correção/regressão/reversão), pelo diff — `SixNG`:** dos 98, os 40 primeiros da faixa
trazem pelo menos cinco consertos de mecanismo, não de recurso:

- `0cbcda88` — o leitor de PSO passa a resolver o campo pelo hash/nome com fallback `"enable"`; numa
  instalação sem o dicionário de nomes de campo **toda** referência de textura era lida como desligada
  e voltava hash `0`. O mesmo commit dilata as gutters de UV do bake de decoração.
- `e3cd99de` — os rigs de cull-volume (`CullCollar*`, `Cull*_Dress`, `GarmentSurface*Cull*`) passam a
  rodar nos garments `_cull_NN`, e não só os de `generated@source`.
- `1b934cab` — desinverte os papéis dos três slots de parallax de interior (`interiordiffusemap`,
  `interiorlayerdiffusemap`, `interiordiffusemaskmap` estavam trocados entre si).
- `9f2016a2` — o bake de decoração para de escrever só difuso e passa a assar `SV_Target1` (normal),
  `SV_Target2` (spec/MR) e `SV_Target4` (spec2), com `VERSION` 8→9 e `BAKE_RULE` 17→18.
- `18656f16` — o cabelo exportado passa a levar a matriz de skinning da junta (`world_posed ×
  inverseBind`) no nó, em vez de nascer na pose neutra e desalinhar em personagem com body-shape.

**Critério 3 continua não avaliável** (tabela de pistas inexistente; `docs/automacao/` só tem
`ANALISE_HORARIA.md` — décima terceira execução). **Critério 4** não acionou: o maior atraso é 98,
abaixo de 200.

## Por que só um deep dive

`SixNG` é o único repositório com delta de commits e com sinal do critério 2. `omonkeyz/xbox-emulator`
responde `identical` ao `compare`: zero commits e zero merges desde `2026-11-26T04:15Z`, e as duas
PRs abertas acima do cursor já foram descritas nas execuções de 23:00 e 15:00 sem mudança de conteúdo
(`updated_at` de 2026-12-03T00:55Z). Sem delta e sem o critério 3, não há o que documentar; o cursor
dele fica parado e o próximo ciclo decide.
