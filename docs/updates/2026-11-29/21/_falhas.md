# Falhas e limites — 2026-11-29 21:00

## Repositórios inacessíveis

| Repositório | Erro | Hora | Consequência |
|---|---|---|---|
| `Belobug/VIctory-Belobug-AMD` | `gh api repos/Belobug/VIctory-Belobug-AMD` → HTTP 404 `Not Found` | `21:09Z` | Cursores parados (`last_commit` `4eb6cfdf`, `last_pr_number` 456, `last_run` `27/11T16:52:39Z`), triagem NAO VERIFICADO. **Vigésima segunda hora consecutiva.** |
| `avatarmanz/VIctory-7900XTX` | `gh api repos/avatarmanz/VIctory-7900XTX` → HTTP 404 `Not Found` | `21:09Z` | Cursores parados (`last_commit` `014d52de`, `last_pr_number` 419, `last_run` `26/11T08:17:50Z`), triagem NAO VERIFICADO. **Vigésima segunda hora consecutiva.** |

Nenhum 403 de rate limit nesta execução: `rate_limit.core` marcava 4.942 de 5.000 no início e nenhuma
chamada falhou por limite. Nenhum `compare` devolveu `diverged`. Nenhum `last_commit` nulo.

## Limites do procedimento

1. **A "tabela de pistas" do critério 3 não existe.** `docs/automacao/ANALISE_HORARIA.md` menciona
   "arquivo de área listada na tabela de pistas" na linha 233 e não traz a tabela em nenhuma seção.
   Quarta execução seguida com o critério tratado como não avaliável. Nada foi inferido no lugar dela.
2. **A fila do `VIctory-NVIDIA` não fecha.** O `compare` de `c7ad22ab...main` devolve `ahead_by` 1.260,
   mas o JSON traz 250 posições; 163 delas (lote de combinação de *waves* de `02:48Z` a `05:29Z`) seguem
   sem documento e ~998 não aparecem na resposta. O cursor de commits ficou **parado**; só o commit
   posterior a `f889bb07` foi documentado.
3. **A dívida do `ivall/xcl` continua fora do alcance.** 449 commits de `23/11T18:55Z` a `28/11T19:48Z`
   não são devolvidos pelo `compare` a partir do cursor `0fe06eb0`. Registrada desde a execução de 03:00.
4. **O `last_run` do `stellarr-studio/kelvaroq` continua em `27/11T16:52:39Z`.** Por isso a janela de
   mesclados devolve os mesmos dois merges (`#39`, `#40`) e o `compare` os mesmos quatro commits de
   README já lidos na execução de 03:00. Não é erro de coleta; é cursor parado de propósito, porque a
   mudança é só de README e não há defeito a cruzar.

## O que ficou fora do deep dive

- `R0Y00/Xbox2Windows` tem **11 commits** numa única faixa (`compute/d16-sample-srv-manifest`, `#3427`
   mesclado como `ff9dcef0` às `20:13:06Z`) e 2 PRs abertas (`#3515`, `#3516`). O sinal é fraco pelo
   critério 2 — há correção de revisão e diagnóstico de falha no diff, sem reversão nem casamento de
   catálogo — e o critério 4 não se aplica (11 < 200). Ficou como primeiro da fila.
- `DexNom/VIctory` (2 PRs, `#230`/`#231`), `Marvisak/VIctory` (`#3858`) e `uiliannn/VItoriaBr`
  (`#137`–`#139`) têm sinal apenas por mensagem de PR. O procedimento manda decidir pelo diff, e o teto
  de 4 já estava preenchido.

## Observações de coleta

- **O head do `brcly/TuxBox` mudou durante a coleta**: `409ffd3f` às `21:05:19Z` e `39463ea5` às
  `21:07:48Z`, entre duas leituras do mesmo minuto. A medição final usa `39463ea5` e os dois commits
  estão documentados — um na tabela de commits, outro na de PRs mesclados.
- **A numeração de PR do `TuxBox` pula o `#533`**: não existe entre `#532` e `#534` na lista de abertas
  nem em nenhuma página de fechadas consultada. Registrado, não corrigido.
- **Os shas de merge não foram cruzados contra o catálogo.** O procedimento pede o cruzamento de commits
  e de PRs mesclados com `catalogo/defeitos.csv`; os tokens do catálogo são hashes de commit, então o
  cruzamento por hash foi feito nos 326 commits devolvidos pelos `compare`, e os 14 shas de merge desta
  hora (`xcl` 7, `TuxBox` 7) ficaram fora desse teste por não terem contraparte no catálogo.
- **Nenhuma escrita nos 15 repositórios monitorados.** Todas as chamadas foram `GET` pela API; a única
  escrita foi em `G:\gta6-port-knowledge`.
