# Falhas e limites — 2026-11-30 00:00

## 1. Dois repositórios inacessíveis (vigésima quinta hora)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem **HTTP 404** em
`gh api repos/<owner>/<repo>` desde a execução de 2026-11-28 23:00. Sem `default_branch`, sem head, sem
`compare`, sem PRs. Cursores parados (`4eb6cfdf` e `014d52de`), triagem **NÃO VERIFICADO**. Nenhuma
tentativa de contorno: o procedimento proíbe escrita nos monitorados e não há outro caminho de leitura.

## 2. Tabela de pistas do critério 3 continua inexistente (sétima execução)

`docs/automacao/ANALISE_HORARIA.md` cita "áreas da tabela de pistas do procedimento" no critério 3 e não
tem tabela alguma. Nesta hora a lacuna não muda a seleção (só o `NVIDIA` acionou critério, pelo 4), mas
`xcl` (10 PRs novas), `TuxBox` (6) e `Xbox2Windows` (3) ficaram na fila em parte por isso: as PRs tocam
recompilador, shaders e D3D12, que seriam áreas plausíveis de pista.

## 3. `VIctory-NVIDIA`: a fila cai de 258 para 218, não fecha

O `compare/c7ad22ab...41adb551` devolve `ahead_by: 1.286` e apenas **250 posições** no JSON. A lista
paginada de commits (`commits?sha=main&per_page=100&page=N`) mostra **538 commits na linha principal**
entre o cursor e o head, dos quais **258 sem documento** antes desta execução. Os 40 mais antigos foram
documentados (`34cc4fc8`–`ae92a8cc`) e o cursor avança para `ae92a8cc`; restam **218**. Os 1.286 do
`compare` incluem commits de ramos laterais trazidos pelos merges, que não estão na linha principal.

## 4. `xcl`: dívida antiga de 449 commits

A dívida registrada em 2026-11-29 03:00 (449 commits de `2026-11-23T18:55Z` a `2026-11-28T19:48Z`) segue
fora do alcance do `compare`, porque o cursor atual é ancestral dela. Nada nesta hora a moveu — o
repositório está `identical` desde `53e85fb1`.

## 5. Coleta de PRs mescladas: REST, não `gh pr list --search`

O procedimento escrito manda `gh pr list --state merged --search "merged:>=<last_run>"`. A coleta desta
hora usou `GET /repos/<o>/<r>/pulls?state=closed&sort=updated&direction=desc&per_page=50`, paginando até o
`updated_at` mais antigo cair abaixo do `last_run`, e filtrando `merged_at > last_run` — a mesma correção
já registrada no estado desde 2026-11-29, porque a busca `merged:>=` perde merges. Resultado da hora:
**zero** merges em treze repositórios. Desvio registrado aqui porque o texto do procedimento não foi
atualizado.

## 6. `kelvaroq`: `last_run` parado em 27/11 faz o mesmo delta reaparecer

Os quatro commits de README de 29/11 (`d5b8eac8`, `71aac6f7`, `8a4a9d77`, `6fdf85a5`) e os merges `#39`/
`#40` voltam a aparecer em toda triagem porque o cursor daquele repositório nunca avançou. Continuam sem
sinal e **já foram lidos**; não são documentados de novo. O cursor fica parado de propósito, como manda o
procedimento para repositório não escolhido.

## 7. Contagem de PRs abertas: busca por repositório e um caso de transferência

Os totais abertos vieram de `search/issues?q=repo:<o>/<r>+is:pr+is:open`. `ivall/xcl` devolve **HTTP 422**
nessa busca porque o índice usa o nome novo, `xcl-dev/xcl` (1.698 abertas); a listagem de PRs continua
respondendo em `ivall/xcl`. Os totais de `Marvisak` (1.840), `victory-fork` (925) e `NVIDIA` (663) são
maiores que qualquer página lida — as listas usadas para catalogar são as 100 mais novas por criação.

## 8. `NVIDIA`: 6 PRs abertas com conteúdo já integrado

`#385`, `#815`, `#1114`, `#1633`, `#1776` e `#1780` aparecem nos 40 commits como ramos `pr/NNNN` já
mesclados localmente em `wave-1..6`, mas continuam `open` na API. Contar "PR mesclada" por `merged_at` ou
por número não reproduz a faixa de commits deste repositório; o vínculo é o assunto do merge commit.
