# Triagem de 2026-11-29 20:00

Coleta de `2026-11-29T20:07Z` a `20:14Z` (UTC real; 17:07–17:14 local, UTC−3). Diretório:
`docs/updates/2026-11-29/20/`. Estado lido: `baselined: true`, `runs: 38`, **15 entradas** em `repos`
no início e no fim (nenhuma removida nem acrescentada). `default_branch` reconferida nos 15: treze
responderam com a branch já gravada (inclusive `master` no `holdmysocks/SixNG`); nenhuma divergiu,
nada foi corrigido antes do delta. Nenhum `last_commit` nulo, portanto **não houve baseline**. Nenhum
`compare` devolveu `diverged`.

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `R0Y00/Xbox2Windows` | **73** (`ahead` de `d396c1e1`; 6 sem documento) | 3 (`#3510`–`#3512`) | 0 na janela (o `#3333` mesclou `19:12:16Z`, antes do `last_run` gravado) | SIM (crit. 2) | **1 — deep dive** |
| `trustno1-coder/VIctory-NVIDIA` | **1.259** (`ahead` de `c7ad22ab`; 2 novos desde `f889bb07`) | 54 (`#2982`–`#3129`) | 0 | SIM (crit. 2 e 4) | **2 — deep dive** |
| `brcly/TuxBox` | 0 (`identical`) | **10** (`#521`–`#530`, todos de `19:27:15Z` a `20:10:54Z`) | 0 | SIM fraco (crit. 2 por PR) | **3 — deep dive** |
| `ivall/xcl` | 0 (`identical`) | 5 (`#3454`–`#3458`, uma `fix/`) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `holdmysocks/SixNG` | 0 (`identical`) | 4 (`#642`–`#645`, três citam SIX-211) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 3 (`#137`–`#139`) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `Marvisak/VIctory` | 0 (`identical`) | 1 (`#3858`, `fix/issue-3851-overflow-warning`) | 0 | SIM fraco (crit. 2 por PR) | fila |
| `DexNom/VIctory` | 0 (`identical`) | 0 acima do cursor (100 abertas, todas ≤ `#229`) | 0 | NAO | fila |
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima do cursor (100 abertas, todas ≤ `#1532`) | 0 | NAO | fila |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00, já lidos) | 0 | 2 (`#39`, `#40` — os mesmos já lidos) | NAO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima do cursor (2 abertas, ≤ `#66`) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima do cursor (25 abertas, ≤ `#395`) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Como o sinal foi decidido

- **Critério 1 (defeito do catálogo):** não acionou. Os **73** hashes da janela do `Xbox2Windows` e os
  **12** shas de merge da mesma faixa (`5b86df1d`, `d3e306a7`, `6f748bfd`, `c3385469`, `6a323db9`,
  `c252ff04`, `8a30428a`, `5de0b114`, `cf0c30af`, `c4b8a41b`, `26df1826`, `0ed385dc`) foram
  confrontados com os **29** hashes de `corrigido` dos 30 defeitos de `catalogo/defeitos.csv` do
  repositório (`repo = Xbox2Windows`): zero interseção, inclusive por prefixo nos dois sentidos. O
  `VIctory-NVIDIA` **não tem seção no catálogo** (as 306 linhas cobrem 13 dos 15 monitorados), então
  não há hash de correção a comparar. `TuxBox` está zerado de commits.
- **Critério 2 (correção/regressão/reversão):** acionou em três. No `VIctory-NVIDIA` o sinal é
  explícito no diff e **contra a hora anterior**: `05d1c564` reintroduz o *folding* wave64 como último
  recurso depois de `5c262d7b` (documentado às 19:00) tê-lo desligado por padrão — é a correção da
  própria correção, com sintoma declarado (folhagem piscando a partir de cache vazio, três programas
  de compute sem tradução). No `Xbox2Windows` os 6 commits sem documento são todos do ramo de memória
  global do `#3333`, e três deles (`8a22edcf`, `cde473e4`, `4727e830`) são a mesma correção de teste
  em três passos: a guarda de *wrap* do store `x4` passava porque o padrão casava com o `add` de
  endereço e não com o `cmp` que precisa existir. No `TuxBox` não há commit, só
  10 PRs abertos na janela, dos quais 6 têm ramo/título de correção (`fix/`, ou `## What` descrevendo
  bug medido); o sinal é **fraco** e por mensagem, não por diff — registrado como tal no documento.
- **Critério 3 (PR aberto em área da tabela de pistas):** **não avaliável** — a tabela continua
  inexistente em `docs/automacao/ANALISE_HORARIA.md` (só a menção da linha 233). Registrado em
  `_falhas.md`.
- **Critério 4 (atraso > 200 commits):** só o `VIctory-NVIDIA` (1.259). O `Xbox2Windows` está em 73.

## Por que três deep dives e não quatro

Os critérios 1, 2 e 4 só apontam dois repositórios com commit: `Xbox2Windows` e `VIctory-NVIDIA`. O
terceiro lugar foi gasto no `TuxBox` porque é o único repositório com **dez PRs abertos dentro da
janela** (nenhum commit) e o único com atividade de ABI nesta hora; o documento dele é explícito que
as dez PRs foram catalogadas por título, corpo e tamanho da API, **sem ler patch**. O quarto lugar
ficou vago de propósito: `xcl` (5 PRs), `SixNG` (4), `VItoriaBr` (3) e `Marvisak` (1) têm sinal apenas
por mensagem, e o procedimento manda decidir pelo diff — inventar um deep dive de patch não lido
seria pior do que registrar a fila.

## Observações de coleta

- **O `last_run` do `Xbox2Windows` está 18 minutos à frente da coleta anterior.** O estado gravado às
  19:00 diz `last_run: 2026-11-29T19:30:00Z`, mas a coleta daquela hora terminou às `19:22Z`; o merge
  `#3333` entrou às `19:12:16Z`, **antes** do cursor. Por isso ele não aparece na lista de mesclados
  desta hora (`merged_at > last_run` = zero) e foi documentado pela via dos commits, que estão na
  faixa do `compare`. Não é divergência de dados: é o cursor de merges andando à frente do relógio.
- **`TuxBox` ganhou 3 PRs durante a coleta.** A primeira leitura (`20:07Z`) devolveu `#521`–`#527`; a
  segunda (`20:12Z`), usada no documento, devolveu `#521`–`#530` (`#528` às `20:09:53Z`, `#529` às
  `20:10:36Z`, `#530` às `20:10:54Z`). O cursor avança para `#530`; a diferença está registrada.
- **`VIctory-NVIDIA`**: `compare` de `c7ad22ab` devolve **1.259** posições, mas o JSON traz só as
  **250** mais recentes (limite da API). Das 250, **163 não têm documento** — o lote de combinação de
  *waves* de `02:48Z` a `05:29Z` (merges `pr/N` em `wave-1..6` e os consertos de conflito que os
  acompanham). O cursor **não** avança: saltar para a ponta pularia essas 163 mais as ~998 que nem
  vêm no JSON. Documentados os 2 posteriores a `f889bb07`.
- **`Xbox2Windows`**: dos 73 commits da faixa, 40 estão em `2026-11-29/19/Xbox2Windows.md`, 27 em
  documentos anteriores (15:00, 18:00 e 17:00) e **6 não estavam em lugar nenhum** — conferido por
  busca de prefixo em `docs/updates/**`. A conferência é por hash, como o estado manda.
- `kelvaroq`: os 2 merges (`#39`, `#40`) e os 4 commits de README são exatamente os já lidos às 03:00;
  reaparecem porque o `last_run` do repositório está em 27/11. Nada novo, cursor parado de propósito.
