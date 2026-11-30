# Falhas e limites — 2026-11-30 01:00

## 1. Dois repositórios inacessíveis (vigésima sexta hora)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem **HTTP 404** em
`gh api repos/<owner>/<repo>` desde a execução de 2026-11-28 23:00. Sem `default_branch`, sem head, sem
`compare`, sem PRs. Cursores parados (`4eb6cfdf` e `014d52de`), triagem **NÃO VERIFICADO**. Nenhuma
tentativa de contorno: o procedimento proíbe escrita nos monitorados e não há outro caminho de leitura.

## 2. Tabela de pistas do critério 3 continua inexistente (oitava execução)

`docs/automacao/ANALISE_HORARIA.md` cita "áreas da tabela de pistas do procedimento" no critério 3 e não
tem tabela alguma. Nesta hora a lacuna pesou na fila: `xcl` (3 PRs novas, `#3482`–`#3484`, em recompilador
e D3D12) e `TuxBox` (`#563`, em `d3d12`/`xshader`) ficaram de fora porque o teto de 4 foi ocupado por dois
critérios 1, um critério 2 e um critério 4 — mas o critério 3 não pôde ser avaliado para nenhum dos dois.

## 3. `VIctory-NVIDIA`: a contagem "218 sem documento" não se reproduz

A execução de `00:00` gravou no estado que o repositório tinha "538 commits na linha principal" e "218 sem
documento". Medido agora com clone local de `41adb551`:

```
git rev-list --first-parent ae92a8cc..41adb551            -> 57
git rev-list --count ae92a8cc..41adb551                   -> 1281
```

Ou seja: **57** commits na linha principal (não 538) e **1.281** no total, incluindo ramos laterais. Os
1.224 commits de ramo entraram por 6 merges de wave (`69c7746d` 216, `49cec75b` 174, `c777d871` 170,
`91475d45` 194, `04c0a9be` 193, `1d5e66a8` 303) e não foram documentados um a um — o que se documenta é o
que cada merge trouxe. Após os 40 desta execução restam **17** commits de linha principal, não 218.

## 4. `xcl`: dívida antiga de 449 commits

A dívida registrada em 2026-11-29 03:00 (449 commits de `2026-11-23T18:55Z` a `2026-11-28T19:48Z`) segue
fora do alcance do `compare`, porque o cursor atual é ancestral dela. Nada nesta hora a moveu — o
repositório está `identical` desde `53e85fb1`.

## 5. Coleta de PRs mescladas: REST, não `gh pr list --search`

O procedimento escrito manda `gh pr list --state merged --search "merged:>=<last_run>"`. A coleta desta
hora usou `GET /repos/<o>/<r>/pulls?state=closed&sort=updated&direction=desc&per_page=100`, paginando até o
`updated_at` mais antigo cair abaixo do `last_run`, filtrando `merged_at > last_run` — a mesma correção já
registrada no estado desde 2026-11-29. Resultado da hora: **um** merge (`Xbox2Windows #3376`). Desvio
registrado aqui porque o texto do procedimento não foi atualizado.

## 6. `kelvaroq`: `last_run` parado em 27/11 faz o mesmo delta reaparecer

Os quatro commits de README de 29/11 (`d5b8eac8`, `71aac6f7`, `8a4a9d77`, `6fdf85a5`) e os merges `#39`/
`#40` voltam a aparecer em toda triagem porque o cursor daquele repositório nunca avançou. Continuam sem
sinal e **já foram lidos**; não são documentados de novo. O cursor fica parado de propósito.

## 7. PRs criadas antes do corte da coleta anterior não entraram no documento de 00:00

`#3501`–`#3503`, `#3508` e `#3509` do `VIctory-NVIDIA` foram criadas entre `00:08:07Z` e `00:13:39Z`, dentro
da janela de coleta da execução anterior (`00:07Z`–`00:16Z`), e mesmo assim não aparecem no documento de
`00:00` — a página de 100 do `pulls?state=open` daquela hora parou em `#3500`. Ficam catalogadas nesta
execução, marcadas como pendência da hora anterior.

## 8. `NVIDIA`: 6 PRs abertas com conteúdo já integrado

`#385`, `#815`, `#1114`, `#1633`, `#1776` e `#1780` aparecem nos commits como ramos `pr/NNNN` já mesclados
localmente em `wave-1..6`, mas continuam `open` na API. Contar "PR mesclada" por `merged_at` ou por número
não reproduz a faixa de commits deste repositório; o vínculo é o assunto do merge commit.

## 9. `DexNom`: divergência de hash entre o catálogo e o corpo do `#183`

O catálogo, na linha de prosa de **D-12**, atribui a reintrodução do conserto a `17de445`
(`274f698` / `17de445`); o corpo do PR `#183` atribui a remoção ao publish `570a941`. As duas afirmações
não foram reconciliadas nesta execução. Fica registrado em `VIctory-DexNom.md`, seção Cruzamento.

## 10. Falha de ferramenta durante a coleta (sem perda de dado)

A primeira tentativa de coletar PRs por script PowerShell devolveu o JSON inteiro dos `pulls` no terminal
(`ConvertFrom-Json` aplicado a uma resposta que o PowerShell já havia quebrado em linhas) e estourou o
limite de saída. Nenhum dado foi gravado a partir dessa saída; a coleta foi refeita pela API do GitHub com
filtro no cliente e com `--jq`, e os números usados nos documentos vêm dessa segunda coleta. Nada foi
inventado para cobrir a lacuna.
