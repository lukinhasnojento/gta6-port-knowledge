# Falhas e desvios de 2026-11-29 15:00

## Falhas

- **Dois repositórios inacessíveis (HTTP 404 em `repos/`): `Belobug/VIctory-Belobug-AMD` e
  `avatarmanz/VIctory-7900XTX`, décima sexta hora consecutiva.** Cursores parados, triagem NAO VERIFICADO, nada
  documentado, nenhum dos dois removido de `repos`.
- **Nenhum 403 de rate limit.** `gh api rate_limit` no início da execução: 5.000 de 5.000; nenhum retry em
  laço em nenhum momento.
- **Nenhum `compare` devolveu `diverged`** nesta execução; não houve histórico reescrito a anotar.
- **Nenhuma branch default divergiu** do estado nos treze repositórios que responderam.

## Desvios

- **A coleta de PRs mesclados não usou `gh pr list --state merged --search "merged:>=..."`** — o comando que o
  procedimento da tarefa descreve. O próprio `state/watch.json` registra, desde 16:00 de 28/11, que esse
  filtro perde merges nos repositórios monitorados ("a numeração de PR não acompanha a ordem de merge"), e a
  medição de 2026-11-26 registrou 26 merges perdidos em uma hora. Foi usada a API REST
  `repos/{o}/{r}/pulls?state=closed&sort=updated&direction=desc&per_page=50`, paginando até o `updated_at` mais
  antigo cair abaixo do `last_run` e filtrando `merged_at > last_run`, como o estado manda. Se o procedimento
  escrito for a referência obrigatória, esta linha é o registro de que ela não foi seguida.
- **A "tabela de pistas" citada pelo procedimento continua inexistente** em `docs/automacao/ANALISE_HORARIA.md`
  (só a menção da linha 233). O critério 3 foi aplicado pelas áreas das seções D do catálogo, como nas horas
  anteriores.
- **`compare` não entrega a faixa inteira em dois repositórios.** `NVIDIA` tem 1.435 commits à frente do cursor
  e o `compare` devolve 250; a janela só foi medida por completo paginando `commits?sha=main` (26 páginas,
  2.500 commits). `Xbox2Windows` tem 280 à frente e o `compare` devolve 250 — as **30 posições restantes não
  foram lidas**.
- **Cursor não é ancestral de tudo o que já foi documentado em `xcl`.** O `compare` a partir de `fa204595`
  devolve 126 commits com o mais antigo em `2026-11-24T01:52:22Z`; por isso a janela foi filtrada por data
  (`> last_run`) e por hash contra `docs/updates`, nunca por posição. A dívida de **449 commits de
  `2026-11-23T18:55Z` a `2026-11-28T19:48Z`** que o estado já registrava **continua sem documento**.
- **O head de `TuxBox` andou durante a coleta.** `ec1254ff` era o topo às `15:13:33Z` (gravado como
  `head_at_run`); a listagem paginada já via `fa1b9cf6` (`15:21:46Z`), que não está no cursor nem no documento.
- **Quatro commits de merge sem diff na API.** `ffdcd331` (`xcl`, #1599) e `66fbf262` (`NVIDIA`, `pr/705`)
  devolvem `0` arquivos (`+0/−0`); `3b5679f7` e `594b2626` são merges de branch cujo conteúdo é idêntico ao de
  um commit direto já descrito. Os dois primeiros estão marcados **NAO VERIFICADO no diff** nos documentos.
- **Deduplicação obrigatória de commits na faixa.** Em `xcl` e `Xbox2Windows` o mesmo trabalho aparece duas
  vezes (commit direto na `main` + merge do PR que o publicou); os documentos marcam os pares em vez de contar
  duas vezes o mesmo conteúdo.
- **Nenhum subagente disponível** neste ambiente; os quatro repositórios foram processados em sequência, um a
  um, e os documentos escritos antes do próximo.
- **Escrita:** somente em `G:\gta6-port-knowledge`. Os 15 monitorados foram apenas leitura de API.
