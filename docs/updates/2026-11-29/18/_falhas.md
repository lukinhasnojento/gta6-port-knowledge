# Falhas e desvios — 2026-11-29 18:00

## 1. Dois repositórios seguem em 404 (décima nona hora)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem `Not Found` em `repos/<owner>/<repo>`
desde a execução de 2026-11-28 23:00. O token tem escopo `repo` e os outros treze respondem normalmente no
mesmo minuto, então não é rate limit nem credencial: os repositórios não estão visíveis para esta conta
(removidos, renomeados ou tornados privados). Nada foi inventado para eles: a triagem marca
`NAO VERIFICADO` nas três colunas e os cursores ficam onde estavam.

Ação sugerida ao operador: confirmar os nomes atuais ou remover as duas entradas do estado — **não** removi,
porque reduzir `repos` é justamente a falha que a rotina já cometeu.

## 2. A "tabela de pistas" citada pelo procedimento continua inexistente

`docs/automacao/ANALISE_HORARIA.md` linha 233 manda usar "PR aberto que toca arquivo de área listada na
tabela de pistas", e nenhuma seção do arquivo define essa tabela (`grep -n "pistas"` só encontra essa
linha). O critério 3 foi tratado como **não avaliável**: os candidatos que existiam apenas como PR aberto
foram julgados pelo critério 2 (termo de conserto no título ou no nome do ramo). Isso é o que pôs
`Marvisak/VIctory` na quarta vaga.

## 3. `VIctory-NVIDIA`: 1.248 commits de atraso, ~998 inalcançáveis pelo `compare`

`repos/trustno1-coder/VIctory-NVIDIA/compare/c7ad22ab...main` continua devolvendo `ahead_by: 1248` com
apenas **250** commits no JSON — os mais recentes. O head é o mesmo da hora anterior (`55d06914`, 16:17Z),
então **não houve commit novo**; os ~998 commits entre o cursor e o começo da janela não vêm na resposta e o
cursor não pode avançar sem pular centenas de commits sem documento. O repositório entrou na fila só pelo
critério 4 e não coube no teto de quatro.

## 4. `xcl`, `DexNom`, `victory-fork` e `VItoriaBr` ficaram fora do teto, com sinal fraco

Os quatro têm zero commits e sinal apenas por PR aberto com termo de conserto (`#3443` no `xcl`, vinte
ramos `fix/` no `DexNom`, `#1522` no `victory-fork`, `#135` no `VItoriaBr`). Perderam as vagas para três
repositórios com commits reais na faixa (TuxBox 50, Xbox2Windows 291, SixNG 2) e para o `Marvisak`, que
tem 46 PRs abertas e nenhum documento de PR desde 27/11. Os cursores ficaram parados; o atraso de cada um
está medido na triagem.

## 5. `TuxBox`: 8 commits posteriores ao teto de 40

A faixa tinha 48 commits sem documento; os 40 primeiros foram descritos e o cursor avançou para
`4dc7b6aaa5`. Ficaram de fora `8177c793`, `6038c40a`, `8123feb7` (merge `#493`), `c45b7224`, `e0540c64`,
`56ebdc81`, `eed2b43b` e `ad551d44` (head, escrito às `18:07:35Z`, durante a coleta). Os três merges da
janela que caem nessa parte da faixa (`#492`, `#493`, `#497`) foram documentados na tabela de PRs pelo
`merge_commit_sha`.

## 6. `Xbox2Windows`: 250 de 291 commits devolvidos, e 58 sem documento na janela

O `compare` trunca em 250 commits e devolve, além dos novos, commits já documentados em horas anteriores
(histórico paralelo: o cursor não é ancestral de tudo o que já foi escrito). A fila foi montada **por
hash**, descartando o que já aparece em `docs/updates/`: sobraram 98 sem documento, dos quais 40 foram
descritos. Restam 58 na janela devolvida, mais 41 commits da faixa que a API não devolve — esses 41 são,
pelo que a hora anterior registrou, os mais antigos e já documentados, mas isso **não** foi reverificado
um a um nesta execução.

## 7. Nada de rate limit

Rate limit no início: 4.424 de 5.000 (`core`), porque a hora anterior já tinha consumido 576. Nenhum 403 em
toda a execução, nenhum retry em laço. A coleta usou a API REST de pulls fechadas (não o
`search merged:>=`) e o `compare` para commits, como o estado manda. Observação de ferramenta: `gh --jq`
com aspas e barras escapadas quebra sob o PowerShell 5.1 deste ambiente, então os JSONs brutos foram
gravados por `gh api > arquivo` e processados por script Python.
