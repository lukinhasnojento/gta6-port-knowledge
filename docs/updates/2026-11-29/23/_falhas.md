# Falhas e limites — 2026-11-29 23:00

## 1. Dois repositórios inacessíveis (vigésima quarta hora)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem **HTTP 404** em
`gh api repos/<owner>/<repo>` desde a execução de 2026-11-28 23:00. Sem `default_branch`, sem head, sem
`compare`, sem PRs. Cursores parados (`4eb6cfdf` e `014d52de`), triagem **NÃO VERIFICADO**. Nenhuma
tentativa de contorno: o procedimento proíbe escrita nos monitorados e não há outro caminho de leitura.

## 2. Tabela de pistas do critério 3 continua inexistente (sexta execução)

`docs/automacao/ANALISE_HORARIA.md` cita "áreas da tabela de pistas do procedimento" no critério 3 e não
tem tabela alguma. O critério não é avaliável; nesta hora ele não teria mudado a seleção (os quatro
escolhidos acionaram critérios 1/2/4), mas três repositórios com PRs abertas novas (`DexNom` 8,
`Marvisak` 7, `Xbox2Windows` 5) ficaram sem deep dive em parte por isso.

## 3. `VIctory-NVIDIA`: a fila não fecha

`compare/c7ad22ab...41adb551` devolve `ahead_by: 1.286` e apenas **250 posições** no JSON. Dos 1.286
commits à frente do cursor, ~998 nunca foram lidos por esta rotina (limite da API de `compare`), e 166
seguem sem documento (163 herdados + 3 desta hora). O cursor de commits fica **parado** em `c7ad22ab` e o
`head_at_run` (`41adb551`) registra onde a leitura chegou. Não há como paginar `compare`; a alternativa
seria listar commits por página e montar ancestralidade à mão, o que não foi feito nesta hora.

## 4. `xcl`: dívida antiga de 449 commits

A dívida registrada em 2026-11-29 03:00 (449 commits de `2026-11-23T18:55Z` a `2026-11-28T19:48Z`) segue
fora do alcance do `compare`, porque o cursor atual (`1bd9cee1`) é ancestral dela. Nada nesta hora a
reduziu. Os 40 commits documentados são só a faixa nova.

## 5. `TuxBox`: quatro PRs fechadas sem merge e `merge_commit_sha` que não existe no head

`#501`, `#550`, `#539` e `#540` estão `closed` com `merged: false`, `merged_at` vazio, e a API devolve
`merge_commit_sha` (`d5110b59`, `b065d730`, `4488b45a`, `43626677`) que **não está no head**. O conteúdo
entrou como squash direto (`22e529cb`, `038c478d`, `beed153e`, `6bab5478`, `22:03:22Z`–`22:03:38Z`), com
assunto e autor iguais. Consequência para a rotina: contar PR mesclada por `mergedAt` perde essas quatro
(o contador da hora registra 1 merge, não 5) e os `merge_commit_sha` não servem como prova de conteúdo.
O documento do repositório registra as quatro explicitamente.

## 6. Limites de paginação da API

- Lista de PRs abertas: `xcl` e `fxceless/victory-fork` devolveram **300** (teto de 3 páginas de 100 usado
  nesta coleta) e `NVIDIA` também 300. Quando o total devolvido é igual ao teto, o real é ≥ isso.
- `compare` do `NVIDIA`: 250 de 1.286 (item 3).
- PR mescladas: a coleta paginou `pulls?state=closed&sort=updated` até `updated_at` cair abaixo do
  `last_run`; no `NVIDIA` a janela de um segundo com 10 merges foi coberta por uma página.

## 7. `#3261` do `xcl` entrou por rebase

O `merge_commit_sha` de `#3261` é `16f2f5c1`, um commit com **um pai** que também aparece como commit de
ramo na faixa. A PR foi mesclada (`merged_at` `22:50:34Z`), mas não há merge commit. A contagem "19 PRs
mescladas" e "18 merge commits + 22 commits de ramo = 40" fecha por esse motivo; quem contar merges por
número de pais vai encontrar 18.
