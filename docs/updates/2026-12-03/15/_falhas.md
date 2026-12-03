# Falhas e limites — 2026-12-03 15:00

## 1. O relógio do sistema estava 3 h adiantado

A execução anterior (rotulada **17:00**) rodou com o relógio do sistema adiantado em exatamente 3 h.
Provas, todas verificáveis no repositório:

- o commit `e09cd62` (`docs(updates): 2026-12-03 17:00`) tem data `Thu Dec 3 15:07:28 2026 -0300`, ou
  seja `18:07:28Z` — mas o `state/watch.json` e os documentos desse run foram gravados com `mtime`
  `2026-12-03 12:07:50` local, isto é `15:07:50Z` real;
- a hora local voltou a bater com `-03:00` no meio desta execução: `Get-Date` passou de
  `15:07 -00:00` para `12:08 -03:00` e `[DateTime]::UtcNow` de `18:07Z` para `15:08Z`.

Consequências e o que foi feito:

- `last_run` dos quatro repositórios que aquela execução avançou estava gravado como `17:52Z`, **3 h no
  futuro**. Foi recuado para `2026-12-03T15:06:00Z` — o instante real do fim da coleta anterior
  (`updated: 18:06:12Z` menos 3 h, conferido pelo `mtime`). Sem isso, merges das próximas 3 h seriam
  suprimidos pelo filtro `merged_at > last_run`.
- `TuxBox` também tinha `last_run` em `17:52Z` e não entrou em deep dive; foi corrigido para `15:06Z`
  pelo mesmo motivo (correção de valor, não avanço de cursor).
- A pasta `docs/updates/2026-12-03/17/` mantém o rótulo com que foi publicada; esta execução usa
  `15/`, que é a hora UTC real. O `INDEX.md` fica com a linha de 17:00 acima da de 15:00 — a ordem
  cronológica do arquivo passa a não bater com a ordem das linhas, e isso é deliberado: reescrever o
  documento publicado seria pior.

## 2. `ahead_by` não reconcilia entre cursores

Para o mesmo head e o mesmo par de commits, o `ahead_by` medido hoje a partir do cursor antigo não é
igual ao medido a partir do cursor novo mais os 40 documentados:

| repo | cursor antigo | do cursor antigo | do cursor novo | esperado |
|---|---|---|---|---|
| `ivall/xcl` | `9335bc0d` | 292 | **342** | 252 |
| `R0Y00/Xbox2Windows` | `47c30feb` | 658 | **339** | 618 |
| `californiaAlmonds/OpenScarlett` | `48a98fcd` | 277 | **210** | 237 |

Os seis números foram reproduzidos hoje pela API (não são valores antigos do documento). Os cursores
**estão** corretos: o 40º commit de cada faixa antiga é exatamente o cursor gravado, conferido por hash
contra o documento de 17:00. A não aditividade fica registrada como divergência aberta; nada foi
ajustado à mão, e os documentos usam o número medido do cursor atual.

## 3. `compare` entrega 250 commits e não pagina

| repo | `ahead_by` | devolvidos | não lidos |
|---|---|---|---|
| `ivall/xcl` | 342 | 250 | **92** |
| `R0Y00/Xbox2Windows` | 339 | 250 | **89** |
| `californiaAlmonds/OpenScarlett` | 210 | 210 | 0 |
| `brcly/TuxBox` | 169 | 169 | 0 |
| `holdmysocks/SixNG` | 123 | 123 | 0 |

Tentar `?per_page=100&page=N` nesse endpoint devolve HTTP 404 (já registrado em execuções anteriores).
Os não lidos são sempre os **mais antigos** da faixa.

## 4. Tabela de pistas do critério 3 continua inexistente (11ª execução)

O passo 3 do procedimento manda priorizar "PR aberto que toca arquivo de área listada na tabela de
pistas". A tabela não existe em `docs/automacao/ANALISE_HORARIA.md` nem em nenhum outro arquivo do
acervo — a única ocorrência da expressão é a própria linha do critério. O critério 3 **não foi
avaliado**; os três deep dives saíram pelos critérios 2 e 4.

## 5. `xcl`: cursor de PRs parado e 212 PRs não catalogadas

O repositório tem **300 PRs abertas** (três páginas de 100 cheias — o número real é ≥ 300) e **224
acima do cursor `#3487`**. Só as 12 mais recentes foram lidas nesta execução; as 212 anteriores
(`#3488`–`#3781`) foram contadas, não lidas. O `last_pr_number` fica em **3487** para não perdê-las.

## 6. Fila: quatro repositórios não entraram no deep dive

- **`brcly/TuxBox`** — 169 commits atrás, nenhum commit ou PR novo desde `15:06Z`. Sem sinal pelos
  critérios 1–3 e abaixo de 200 no critério 4: não é elegível.
- **`holdmysocks/SixNG`** — 123 commits atrás. As 123 PRs mescladas que a API devolve são a janela
  antiga desde `2026-11-29T23:18Z` (o cursor nunca avança), já lida em 29/11. Nada novo nesta hora.
- **`omonkeyz/xbox-emulator`** — 0 commits (`identical`), 2 PRs abertas acima do cursor (`#397`,
  `#398`, de `2026-12-03T00:55Z`, mapeando IIDs do GDK 2504). Sinal fraco.
- **`stellarr-studio/kelvaroq`** — 6 commits e 3 merges de README, janela de 27/11 já lida. Sem sinal.

Os quatro mantêm o cursor parado de propósito; a triagem registra o atraso e o próximo ciclo decide.

## 7. Nada foi executado

Nenhum `cargo test`, nenhum `ctest`, nenhuma GPU, nenhum título — nem nos repositórios monitorados
(somente leitura) nem no acervo. Todos os números de medição citados nos três documentos são os que os
autores puseram nos diffs, testes ou corpos de PR.

## 8. Oito repositórios não foram consultados

`Belobug/VIctory-Belobug-AMD`, `avatarmanz/VIctory-7900XTX`, `DexNom/VIctory`, `fxceless/victory-fork`,
`Marvisak/VIctory`, `trustno1-coder/VIctory-NVIDIA`, `uiliannn/VItoriaBr` e
`walkthestars/GTA6-Asset-Info` estão em `gone` com `status_http` 404/451 desde o take-down de
2026-12-01. A lista de `repos` (7) não foi reduzida nem ampliada.

## Rate limit

`gh api rate_limit` no início da coleta: **4.999/5.000** (contador recém-resetado). Nenhum HTTP 403 e
nenhum retry em laço. O detalhamento do consumo está em `state/last-run.md`.
