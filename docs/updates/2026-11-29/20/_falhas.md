# Falhas e limites — execução de 2026-11-29 20:00

## Repositórios inacessíveis (404)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`: `gh api repos/<o>/<r>` devolve
`Not Found (HTTP 404)` pela **vigésima primeira hora consecutiva**. Nenhuma medição foi feita e nenhum
número foi inventado para eles; cursores parados, como manda o procedimento.

## Procedimento incompleto

1. **A "tabela de pistas" do passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md`. O texto cita
   "tabela de pistas" na linha 233 e a tabela de repositórios (linhas 126–142) não tem coluna de áreas.
   O critério 3 (PR aberto em área da tabela de pistas) foi tratado como **não avaliável** nas duas
   execuções anteriores e nesta.
2. **Fila herdada do `VIctory-NVIDIA` continua inalcançável.** O `compare` de `c7ad22ab` devolve
   `ahead_by = 1.259`, mas o JSON só traz as 250 posições mais recentes; **163 delas não têm
   documento** (lote de combinação de *waves* de `02:48Z` a `05:29Z`) e cerca de **998** nem vêm na
   resposta. O cursor ficou parado e esta hora documentou só os 2 commits posteriores a `f889bb07`.

## Divergências de coleta

3. **O cursor de merges do `Xbox2Windows` estava à frente do relógio.** O estado gravado pela execução
   das 19:00 tem `last_run: 2026-11-29T19:30:00Z`, mas a coleta daquela hora terminou às `19:22Z`; o
   merge `#3333` entrou às `19:12:16Z`, **antes** do cursor, e por isso não aparece na lista
   `merged_at > last_run` desta hora (que devolveu zero). Ele foi documentado pela via dos commits,
   que estão na faixa do `compare`, e o fato está registrado em `Xbox2Windows.md`. Não é dado perdido:
   é cursor de merges escrito com 18 minutos de folga.
4. **`TuxBox`: a contagem de PRs abertas mudou durante a coleta.** `20:07Z` devolveu `#521`–`#527`;
   `20:12Z` devolveu `#521`–`#530`. A tabela de `_triagem.md` diz 10 e o documento usa 10; a leitura
   anterior (7) está descartada e o cursor avança para `#530`.
5. **`Xbox2Windows`: dois números de atraso diferentes com cursores diferentes.** A execução das 19:00
   mediu 129 a partir de `c4e5785a`; esta mede 73 a partir de `d396c1e1`. Os números não são
   comparáveis e nenhum dos dois está errado.

## Trabalho que ficou fora

6. **Doze repositórios não entraram no deep dive.** Onze por não terem commit novo nem sinal por
   diff — `xcl` (5 PRs), `SixNG` (4), `VItoriaBr` (3), `Marvisak` (1), `DexNom` (0 acima do cursor),
   `victory-fork` (0), `kelvaroq` (4 commits já lidos e 2 merges já lidos), `OpenScarlett`,
   `xbox-emulator` e `GTA6-Asset-Info` (todos `identical`) — e dois por 404. O critério de desempate do
   procedimento é o tamanho do atraso; nenhum deles passa de 4 commits de atraso real, exceto o
   `kelvaroq`, cujos 4 já estão documentados.
7. **O quarto lugar do teto ficou vago** de propósito: os candidatos restantes (`xcl`, `SixNG`,
   `VItoriaBr`, `Marvisak`) só têm sinal por mensagem de PR, e o procedimento manda decidir pelo diff.
   Inventar um deep dive de patch não lido seria pior do que registrar a fila.

## Coisas que não falharam

8. Nenhum **403 de rate limit**: a coleta começou com `remaining` alto e não houve recusa. Nenhum
   `compare` devolveu `diverged`. Nenhuma escrita foi feita nos 15 repositórios monitorados — só
   leitura por `gh api` e `gh pr list`.
