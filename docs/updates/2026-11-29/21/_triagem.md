# Triagem de 2026-11-29 21:00

Coleta de `2026-11-29T21:07Z` a `21:24Z` (UTC real; 18:07–18:24 local, UTC−3). Diretório:
`docs/updates/2026-11-29/21/`. Estado lido: `baselined: true`, `runs: 39`, **15 entradas** em `repos` no
início e no fim (nenhuma removida nem acrescentada).

`default_branch` reconferida nos 15: treze responderam com a branch já gravada (inclusive `master` no
`holdmysocks/SixNG` e `a-publier` no `Belobug`, este último sem resposta); nenhuma divergiu, nada foi
corrigido antes do delta. Nenhum `last_commit` nulo, portanto **não houve baseline**. Nenhum `compare`
devolveu `diverged`. Nenhum 403 de rate limit (core 4.942/5.000 no início).

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **42** (`ahead` de `2d6dc338`; head `39463ea5`) | **14** (`#531`–`#545`, sem `#533`) | **7** (`#505`, `#520`, `#526`, `#527`, `#530`, `#512`, `#476`) | **SIM** (crit. 2) | **1 — deep dive** |
| `ivall/xcl` | **14** (`ahead` de `0fe06eb0`; head `1bd9cee1`) | **9** (`#3454`–`#3462`) | **7** (`#3445`–`#3450`, `#3453`) | **SIM** (crit. 2) | **2 — deep dive** |
| `holdmysocks/SixNG` | **5** (`ahead` de `6cbc102b`; head `2ed8781d`) | **1** (`#647`) | **5** (`#642`–`#646`) | **SIM** (crit. 2) | **3 — deep dive** |
| `trustno1-coder/VIctory-NVIDIA` | **1.260** (`ahead` de `c7ad22ab`; 250 posições no JSON; **1 novo** desde `20:15Z`) | **19** (`#3131`–`#3263`) | 0 | **SIM** (crit. 2 e 4) | **4 — deep dive** |
| `R0Y00/Xbox2Windows` | **11** (`ahead` de `5b86df1d`; head `ff9dcef0`) | **2** (`#3515`, `#3516`) | 0 | SIM fraco (crit. 2) | 5 — fila |
| `DexNom/VIctory` | 0 (`identical`) | **2** (`#230`, `#231`) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `Marvisak/VIctory` | 0 (`identical`) | 1 (`#3858`) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 3 (`#137`–`#139`) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00, já lidos) | 0 | 2 (`#39`, `#40` — já lidos) | NAO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima do cursor (2 abertas, ≤ `#66`) | 0 | NAO | — |
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima do cursor (50 abertas, ≤ `#1532`) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima do cursor (25 abertas, ≤ `#395`) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Como o sinal foi decidido

- **Critério 1 (defeito do catálogo):** não acionou. Os **326 hashes de commit** devolvidos pelos seis
  `compare` com delta (`xcl` 14, `Xbox2Windows` 11, `TuxBox` 42, `SixNG` 5, `kelvaroq` 4,
  `VIctory-NVIDIA` 250) foram conferidos por prefixo de 7 contra os tokens de `corrigido`/`introduzido`
  da seção de cada repositório no `catalogo/defeitos.csv` (xcl 40, TuxBox 32, SixNG 24, Xbox2Windows 47,
  kelvaroq 0, NVIDIA 0): zero interseção. Os sete shas de merge do `TuxBox` e os sete do `xcl` não foram
  cruzados contra o catálogo por hash de merge — os tokens do catálogo são hashes de commit.
- **Critério 2 (correção, regressão, reversão):** decidido pelo diff, não pela mensagem, nos quatro
  escolhidos. O `TuxBox` traz `xg`/`xg-layout` corrigindo resultados de layout contra a biblioteca do
  console (oráculo novo em `tools/xg-layout-oracle`) e `acphal` seguindo as regras de heap do 26100. O
  `xcl` traz uma série de cache preparado que falha fechado e migra recibos só depois de validar no
  dispositivo de runtime. O `SixNG` traz três correções de sintoma do Map 3D (`SIX-211`) mais a CLI
  `raw-decode` sem pasta de jogo (`#641`). O `VIctory-NVIDIA` traz um `revert` explícito na faixa
  (`a1fe8350`) e o commit novo `f72cec77`.
- **Critério 3 (PR aberto em área da tabela de pistas):** não avaliável. A tabela de pistas continua
  inexistente em `docs/automacao/ANALISE_HORARIA.md` — só a menção da linha 233. Quarta execução seguida.
- **Critério 4 (atraso maior que 200 commits):** `VIctory-NVIDIA`, 1.260 à frente do cursor.

## Fora do deep dive

`R0Y00/Xbox2Windows` é o primeiro da fila: 11 commits de um único ramo (`compute/d16-sample-srv-manifest`,
`#3427` mesclado às `20:13:06Z` como `ff9dcef0`), com correção de revisão e diagnóstico de falha no diff,
mas sem reversão nem casamento de catálogo. Os outros três candidatos têm sinal apenas por mensagem de PR
(`DexNom`, `Marvisak`, `VItoriaBr`): a triagem registra e o próximo ciclo decide.
