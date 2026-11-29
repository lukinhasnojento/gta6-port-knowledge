# Falhas e limites — 2026-11-29 22:00

## Repositórios inacessíveis

| Repositório | Erro | Hora | Consequência |
|---|---|---|---|
| `Belobug/VIctory-Belobug-AMD` | `gh api repos/Belobug/VIctory-Belobug-AMD` → HTTP 404 `Not Found` | `22:16Z` | Cursores parados (`last_commit` `4eb6cfdf`, `last_pr_number` 456, `last_run` `27/11T16:52:39Z`), triagem NAO VERIFICADO. **Vigésima terceira hora consecutiva.** |
| `avatarmanz/VIctory-7900XTX` | `gh api repos/avatarmanz/VIctory-7900XTX` → HTTP 404 `Not Found` | `22:16Z` | Cursores parados (`last_commit` `014d52de`, `last_pr_number` 419, `last_run` `26/11T08:17:50Z`), triagem NAO VERIFICADO. **Vigésima terceira hora consecutiva.** |

Nenhum 403 de rate limit: `rate_limit.core` marcava 4.807 de 5.000 no início e 4.832 no fim; nenhuma
chamada falhou por limite. Nenhum `last_commit` nulo. **Um `compare` devolveu `diverged`** — o primeiro em
várias execuções — e está tratado abaixo.

## Histórico reescrito no `brcly/TuxBox` (o achado da hora)

O `compare/39463ea5...97f21fad` devolveu `status: "diverged"`, `ahead_by: 24`, `behind_by: 37`. Aplicada a
regra 3 do procedimento: o head novo (`97f21fad`, `committer.date` `21:54:01Z`) foi gravado como cursor e
os 24 commits da cadeia nova foram documentados, com uma linha dizendo que o histórico foi reescrito.

O que isso custa ao acervo:

1. **37 hashes documentados deixaram de existir no repositório.** São os commits de `edf498f0`
   (`13:24:21Z`) a `39463ea5` (`21:07:48Z`), inclusive o cursor anterior e os merges `409ffd3f` (`#530`) e
   `39463ea5` (`#512`). Os documentos de 13:00 a 21:00 deste repositório citam hashes que não são mais
   alcançáveis do head.
2. **Os `merge_commit_sha` devolvidos pela API para as 16 PRs da janela também não estão no head**
   (`compare/97f21fad...59aea881` → `diverged`, 85 à frente, 24 atrás). A documentação aponta o squash que
   de fato entrou, coluna "entrou como".
3. **PRs abertas ficaram com diff inflado.** `#549`, criada `21:31:40Z` sobre a `main` antiga, devolve 73
   arquivos e 38 commits à frente/24 atrás — o diff inclui a cadeia velha inteira, não o trabalho dela. O
   diff real dessa PR **não é legível** até o ramo ser rebasado. O mesmo deve valer para `#546`, `#548`,
   `#550` e `#551` se estiverem sobre a `main` anterior; só a `#549` foi medida.

Nada foi corrigido à força: não há como "restaurar" hashes apagados por force-push, e reescrever os
documentos anteriores para os novos SHAs seria inventar correspondência commit a commit que a API não
oferece.

## Limites do procedimento

1. **A "tabela de pistas" do critério 3 não existe.** `docs/automacao/ANALISE_HORARIA.md` cita "arquivo de
   área listada na tabela de pistas" e não traz a tabela. **Quinta execução seguida** com o critério
   tratado como não avaliável. Nada foi inferido no lugar dela.
2. **A fila do `VIctory-NVIDIA` não fecha.** `compare` devolve `ahead_by` 1.263 e 250 posições; 166
   commits (163 herdados + 3 desta hora) seguem sem documento e ~998 não aparecem na resposta. Cursor de
   commits parado em `c7ad22ab`.
3. **A dívida do `ivall/xcl` continua fora do alcance.** 449 commits de `23/11T18:55Z` a `28/11T19:48Z`
   não são devolvidos pelo `compare` a partir do cursor. Registrada desde a execução de 03:00.
4. **O `last_run` do `stellarr-studio/kelvaroq` continua em `27/11T16:52:39Z`.** A janela de mesclados
   devolve os mesmos `#39`/`#40` e o `compare` os mesmos quatro README já lidos. Cursor parado de
   propósito: mudança de README não cruza com defeito.
5. **Teto de 100 na lista de PRs abertas.** `VIctory-NVIDIA`, `Xbox2Windows`, `Marvisak`, `DexNom` e
   `fxceless` devolveram exatamente 100. Como a ordenação é por criação decrescente, todas as PRs acima do
   cursor estão visíveis (as mínimas devolvidas ficam entre `#129` e `#2940`), mas o total real de abertas
   é **≥ 100** nesses cinco, não 100.

## O que ficou fora do deep dive

- `R0Y00/Xbox2Windows` **entrou** no deep dive: era o primeiro da fila e tinha 11 commits pendentes mais 4
  novos, incluindo um merge de `#3300` dentro da coleta.
- `ivall/xcl` tem 2 commits (`22d04549`, `b94adbe4`, ambos README/status) e nenhuma PR acima de `#3462`:
  sem sinal pelo critério 2 e atraso 2, muito abaixo do critério 4. Cursor parado, os dois commits ficam
  registrados na triagem.
- `Marvisak/VIctory` (`#3858`, `#3860`, `#3861`), `DexNom/VIctory` (`#230`–`#232`) e `uiliannn/VItoriaBr`
  (`#137`–`#139`) têm sinal apenas por **título** de PR. O procedimento manda decidir pelo diff e o teto
  de 4 já estava preenchido; ficam na fila. Em `Marvisak`, `#3860` (descriptor budget em heap limitado) e
  `#3861` (modos Series S 720p) são as duas PRs novas da hora.

## Observações de coleta

- **Merges de `upstream` que não são trabalho novo.** No `Xbox2Windows`, 4 dos 15 commits são merges de
  `upstream/main` cujos segundos pais são **ancestrais do cursor** (`e3f9a64f` 77 atrás, `8a30428a` 52,
  `5de0b114` 34, `d3e306a7` 7 — todos `status: "behind"`). O diff deles soma 23 mil linhas, mas é o ramo
  alcançando conteúdo que o acervo já tinha; o que é novo é só a resolução de conflito, descrita no
  documento.
- **Contagem de commits ≠ contagem de merges no `SixNG`** (1 contra 0): o `merged_at` de `#647` é
  `21:12:40Z`, anterior ao `last_run` de `21:25:00Z`, enquanto o commit só apareceu no head depois disso.
  A execução de 21:00 leu a PR como aberta — era um empate de relógio, não erro de coleta.
- **`fbe3dc20` (NVIDIA) tem `committer.date` `21:13:18Z`**, anterior ao `last_run` de 21:25Z, e ainda
  assim é novo: nasceu depois da leitura de head da execução anterior (`21:07Z`). Confirmado por
  `compare/f72cec77...716a0c99` → 3 commits. A janela de commits é medida contra o **head lido**, não
  contra o relógio.
- **O head do `TuxBox` mudou durante a coleta** (`97f21fad` às `21:54:01Z`, antes da leitura) e o do
  `Xbox2Windows` também (`2ff74a6a` às `22:06:33Z`, um minuto antes da leitura das `22:07Z`).
