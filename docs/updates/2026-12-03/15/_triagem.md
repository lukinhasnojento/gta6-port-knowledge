# Triagem — 2026-12-03 15:00 (UTC)

Coleta de `2026-12-03T15:10Z` a `2026-12-03T15:30Z` (UTC real). Estado lido com 7 entradas em `repos`
e 8 em `gone`; nenhuma entrada removida ou acrescentada.

**Correção de relógio nesta execução.** O relógio do sistema estava **3 h adiantado** durante a
execução de 17:00 (que na verdade coletou de `14:52Z` a `15:06Z`): o commit `e09cd62` tem data
`18:07:28Z -0300` e os arquivos foram gravados às `15:07Z` reais. Antes de calcular o delta, o
`last_run` dos quatro repositórios avançados foi recuado de `17:52Z` para `15:06Z` — o instante real
do fim da coleta anterior — para não perder 3 h de merges. Detalhe em `_falhas.md`, item 1.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `ivall/xcl` | **342** (`86e96d09`→`a815de93`) | **224** acima do cursor `#3487` (total aberto: 300) | 0 | **SIM** — crit. 2 (correções no lote) e crit. 4 | **1** (deep dive) |
| `R0Y00/Xbox2Windows` | **339** (`4257a909`→`4b2c8343`) | 0 (cursor `#3940` = maior número) | 0 | **SIM** — crit. 2 (três correções novas no head) e crit. 4 | **1** (deep dive) |
| `californiaAlmonds/OpenScarlett` | **210** (`abe37fe8`→`4029856e`) | 0 (cursor `#66`) | 0 | **SIM** — crit. 4 (>200) e crit. 2 no lote | **2** (deep dive) |
| `brcly/TuxBox` | **169** (`d773bc1d`→`106120ca`) | 0 (cursor `#675`) | 0 | NÃO — nenhum commit ou PR novo desde `15:06Z` | 4 (fila) |
| `holdmysocks/SixNG` | **123** (`372403f6`→`02277793`) | 0 (cursor `#647`) | **123** (janela antiga, desde `11-29T23:18Z`) | SIM (crit. 2), janela já lida em 11-29 | 3 (fila) |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | **2** (`#397`, `#398`) | 0 | SIM fraco — PRs mapeiam IIDs do GDK 2504 | 3 (fila) |
| `stellarr-studio/kelvaroq` | 6 (`92606ea7`→`dfc39e1a`) | 0 (`last_pr_number` nulo) | 3 (`#39`, `#40`, `#41` — janela de 11-27, só README) | NÃO | 5 (sem sinal) |

Soma de `ahead_by` na janela: **1.189 commits**. Devolvidos pela API: 859 (teto de 250 por `compare`;
`xcl` e `Xbox2Windows` ficaram com 250 cada). Merges de PR na janela real (`15:06Z`→`15:30Z`): **0 em
todos os sete** — os 126 que aparecem em `SixNG` e `kelvaroq` são a janela antiga dos cursores parados
desses dois, já documentada.

## Sinais que decidiram o deep dive

**Critério 1 (hash do catálogo): não acionou.** Os 120 hashes do lote escolhido e os 859 devolvidos
pelos `compare` foram conferidos contra os 270 tokens de `catalogo/defeitos.csv`, inclusive por
prefixo de 7: zero interseção.

**Critério 2 (correção/regressão/reversão), pelo diff:**

- `Xbox2Windows` — `938d01de` corrige os bits de wave-base `[11:6]` do `TG_SIZE_EN` e o arredondamento
  da contagem de ondas; `816ab821` passa a traduzir `v_and_or_b32`/`v_cvt_f16_f32` no frontend de mesh
  (357 e 331 requisições recusadas, medidas pelo próprio commit); `9962639e` faz as duas palavras da
  lógica SALU de 64 bits valerem em pares numéricos em vez de ler o bit de máscara.
- `xcl` — `8ccca2a417` faz `abs`/`neg` do VOP3 agirem no bit de sinal em `v_lshl_add_u32`/
  `v_add_lshl_u32`; `730fccd165` indexa por lane o V# com `ADD_TID_ENABLE` sem `IDXEN`;
  `b2fd5f36f7` converte entradas inteiras de PS em `v_interp_p2_*`; `9ad265a6ff` remove do caminho
  per-lane o desvio que ainda impedia os conversores/produtos f16 de `#1426`.
- `OpenScarlett` — `d400676b` tira o retrato dos page tokens no `Submit` (o título reusa o array e a
  escrita em página nova sobrescrevia memória alheia; `auto_v32` morreu numa vtable zerada);
  `2fc56f51` passa a ignorar `MEM_RESET` do título (o Windows devolvia página zerada sob pressão de
  RAM); `7d1573a7`/`20eb708b` fazem o readback do `TitleVAMirror` respeitar a ordem da GPU e mesclar em
  três vias para não perder escrita de CPU na mesma página.

**Critério 3 continua não avaliável** — a "tabela de pistas" citada no procedimento não existe em
nenhum arquivo do acervo (décima primeira execução; ver `_falhas.md`, item 4).

## Números de conferência que não fecham

O `ahead_by` medido hoje a partir dos cursores atuais não reconcilia com o medido a partir dos cursores
anteriores, para o mesmo head e o mesmo par de commits (a diferença não é o lote de 40 documentado):

| repo | do cursor antigo | do cursor novo | esperado (antigo − 40) |
|---|---|---|---|
| `ivall/xcl` | 292 | **342** | 252 |
| `R0Y00/Xbox2Windows` | 658 | **339** | 618 |
| `californiaAlmonds/OpenScarlett` | 277 | **210** | 237 |

Os dois números foram reproduzidos hoje pela API, e a posição dos cursores está confirmada por hash
(o 40º commit de cada faixa antiga é exatamente o cursor gravado). A não aditividade fica registrada
como divergência aberta; nenhum dos dois números foi "ajustado" à mão.
