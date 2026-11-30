# Triagem de 2026-11-30 01:00

Coleta de `2026-11-30T01:07Z` a `01:20Z` (UTC real; 29/11 22:07–22:20 local, UTC-3). Diretório:
`docs/updates/2026-11-30/01/`. Estado lido: `baselined: true`, `runs: 43`, **15 entradas** em `repos` no
início e no fim (nenhuma removida nem acrescentada).

`default_branch` reconferida nos 15: treze responderam com a branch já gravada (inclusive `master` no
`holdmysocks/SixNG`); nenhuma divergiu, nada precisou ser corrigido antes do delta. Nenhum `last_commit`
nulo, portanto **não houve baseline**. **Nenhum `compare` devolveu `diverged`.** Nenhum 403 de rate limit
(core 4.862/5.000 no início). Dois repositórios seguem em HTTP 404 em `repos/`.

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `R0Y00/Xbox2Windows` | **1** (`2ff74a6a`→`47c30feb`) | 8 acima de `#3521`, 0 novas na hora | **1** (`#3376`, merge `47c30feb`, `00:41:42Z`) | **SIM** (crit. 2: único commit da hora, conserta a capacidade do compositor de planos) | **1 — deep dive** |
| `DexNom/VIctory` | 0 (`identical`) | 9 acima de `#229` (`#230`–`#238`), **1 nova** (`#238`) | 0 | **SIM** (crit. 1: `#183` restaura `274f698`, o hash de correção de D-12; `#238` restaura parte de `77053a0`, removido por `570a941`) | **2 — deep dive** |
| `Marvisak/VIctory` | 0 (`identical`) | 7 acima de `#3856` (`#3858`, `#3860`–`#3865`), 0 novas | 0 | **SIM** (crit. 1: `#3858` nomeia o teto de 1.000.000 do view heap, o mecanismo de D-02; `#3860` mexe no orçamento de descritores dinâmicos em heap limitado) | **3 — deep dive** |
| `trustno1-coder/VIctory-NVIDIA` | **1.281** no `compare` (`ahead` de `ae92a8cc`); **57** na linha principal | **20** acima de `#3500`, **15 novas** (`#3501`–`#3565`) | 0 | **SIM** (crit. 4: 1.281 > 200, e 17 commits de linha principal sem documento) | **4 — deep dive** |
| `ivall/xcl` | 0 (`identical`) | **13** acima de `#3471` (`#3472`–`#3484`), **3 novas** (`#3482`–`#3484`) | 0 | SIM (crit. 2: `#3482` conserta bug de `main` na comparação de páginas remapeadas; `#3484` conserta teste que falha em `main`) | fila (5º) — teto de 4 |
| `brcly/TuxBox` | 0 (`identical`) | 7 acima de `#555` (`#557`–`#563`), **1 nova** (`#563`) | 0 | SIM (crit. 2: `#563` fecha lacuna do bitmap de escrita de heap do `#462`; `#557` dá espaço a contextos SHAPE em heap não-cacheado) | fila (6º) |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 3 acima de `#136` (`#137`–`#139`), 0 novas | 0 | SIM fraco (crit. 2 só por título: `#137` "watchdog that no longer ends the title") | fila |
| `stellarr-studio/kelvaroq` | **4** (`92606ea7`→`6fdf85a5`; os mesmos READMEs de 29/11, já lidos) | 0 | 2 (`#39`, `#40` — já lidos; `last_run` parado em `27/11`) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima de `#66` (2 abertas, ambas ≤ `#66`) | 0 | NÃO | — |
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima de `#1532` (a máxima é `#1532`) | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima de `#395` (25 abertas, todas antigas) | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `holdmysocks/SixNG` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | **NÃO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | **NÃO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |

## Leitura da hora

**A hora tem um commit, e ele é uma mesclagem.** `R0Y00/Xbox2Windows` é o único repositório com delta de
código: `#3376` foi mesclada às `00:41:42Z` e o `compare` de `2ff74a6a` devolve exatamente um commit,
`47c30feb`, que é o próprio merge. O diff (`git show` sobre o commit, 8 arquivos, +129/−37) está descrito
em `Xbox2Windows.md`. Os outros doze acessíveis respondem `identical` ao `compare` do cursor.

**Zero merges na janela fora essa.** A coleta REST de `pulls?state=closed` paginou até `updated_at` cair
abaixo do `last_run` de cada repositório e não achou outro `merged_at` posterior. O `kelvaroq` continua
devolvendo os dois merges de README de 28–29/11 (`#39`, `#40`) porque o `last_run` dele segue em `27/11`;
já estavam lidos.

**A fila de PRs cresceu 20.** `VIctory-NVIDIA` abriu 15 acima de `#3500` entre `00:08Z` e `01:08Z`;
`xcl` abriu 3 (`#3482`–`#3484`); `DexNom` e `TuxBox` abriram 1 cada (`#238`, `#563`).

**Critério 1 acionou pela primeira vez em três horas**, e por PR, não por commit: `DexNom #183` é um
`cherry-pick -x` de `274f698`, que é o hash que o catálogo registra como correção de **D-12**
(`clwb_loop`, overflow de u64); `Marvisak #3858` descreve no corpo o mesmo teto de 1.000.000 descritores
do view heap que o catálogo registra em **D-02**. **Critério 3 continua não avaliável**: a tabela de pistas
não existe em `docs/automacao/ANALISE_HORARIA.md` (oitava execução). **Critério 4** acionou no `NVIDIA`
(1.281 no `compare`).

## Deep dives desta hora (4)

1. `Xbox2Windows` — crit. 2 (único commit e única mesclagem da hora).
2. `DexNom/VIctory` — crit. 1 (`#183` ↔ D-12).
3. `Marvisak/VIctory` — crit. 1 (`#3858` ↔ D-02).
4. `VIctory-NVIDIA` — crit. 4 (1.281 no `compare`).

`xcl` e `TuxBox` ficam na fila com o atraso e as PRs registrados; os cursores deles não avançam, como o
procedimento manda, e o próximo ciclo decide.
