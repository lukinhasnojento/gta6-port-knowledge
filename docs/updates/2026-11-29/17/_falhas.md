# Falhas e desvios — 2026-11-29 17:00

## 1. Dois repositórios seguem em 404 (décima oitava hora)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem `Not Found` em
`repos/<owner>/<repo>` desde a execução de 2026-11-28 23:00. O token tem escopo `repo` e os outros treze
respondem normalmente no mesmo minuto, então não é rate limit nem credencial: os repositórios não estão
visíveis para esta conta (removidos, renomeados ou tornados privados). Nada foi inventado para eles: a
triagem marca `NAO VERIFICADO` nas três colunas e os cursores ficam onde estavam.

Ação sugerida ao operador: confirmar os nomes atuais ou remover as duas entradas do estado — **não** removi,
porque reduzir `repos` é justamente a falha que a rotina já cometeu.

## 2. A "tabela de pistas" citada pelo procedimento continua inexistente

`docs/automacao/ANALISE_HORARIA.md` linha 233 manda usar "PR aberto que toca arquivo de área listada na
tabela de pistas", e nenhuma seção do arquivo define essa tabela. Na ausência dela, as áreas foram tomadas
das seções D de `catalogo/defeitos.md` (tradutor DXIL/`gfx2hlsl`, bind de descritor e heap, memória e XMem,
textura e tiling, present e save) — o mesmo critério das execuções anteriores. O critério 3 fica, na
prática, subjetivo, e o relatório registra isso em vez de fingir que a tabela existe.

## 3. `VIctory-NVIDIA`: 1.248 commits de atraso, 998 deles inalcançáveis pelo `compare`

`repos/trustno1-coder/VIctory-NVIDIA/compare/c7ad22ab...55d06914` devolve `ahead_by: 1248` e apenas **250**
commits no JSON — os mais recentes. Os ~998 commits entre o cursor e o começo dessa janela não vêm na
resposta, e a listagem `commits?sha=main` ordena por data e não permite recortar pelo cursor. Consequência:
o cursor **não** pode avançar sem pular centenas de commits sem documento. Ele ficou parado em `c7ad22ab`,
o atraso real continua 1.248, e o único commit novo desde o `last_run` (`55d06914`) foi documentado.

Isto é regressão de cobertura em relação ao desenho ("a fila para de crescer"): a fila do NVIDIA cresce ou
fica, nunca diminui, enquanto a API truncar o `compare` em 250. Para pagar essa dívida é preciso outro
mecanismo (página de commits com `until`, ou janela por data), que este procedimento não define.

## 4. `brcly/TuxBox` ficou fora do teto de quatro deep dives

6 commits (`d7cb8400` → `fd636d09`), sendo um deles o merge `7d68f82f` do ramo
`fix/narrowed-check-readback`, e 7 PRs abertas acima de `#492`. Perdeu a vaga para sinais mais fortes
(`SixNG` 25 commits, `xcl` 4 merges, `Xbox2Windows` 197 commits, `VIctory-NVIDIA` 1.248 de atraso). O
cursor ficou em `d7cb8400`; o atraso está medido na triagem.

## 5. Nada de rate limit

Rate limit no início: 4.999 de 5.000 (`core`). Nenhum 403 em toda a execução, nenhum retry em laço. A
coleta usou a API REST de pulls fechados (não o `search merged:>=`) e o `compare` para commits, como o
estado manda.
