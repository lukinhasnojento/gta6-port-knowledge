# Falhas e desvios — 2026-11-29 03:00

## Falhas de coleta

**Dois repositórios inacessíveis, décima quinta hora.** `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/<owner>/<repo>` (e em `users/<owner>`, conferido nas
horas anteriores). Nenhum commit, PR ou branch foi lido deles; os cursores ficaram parados, os dois
continuam em `repos` no estado e a triagem os marca como **NAO VERIFICADO**. Nada foi removido da lista.

**Nenhum 403 de rate limit.** A cota no início da execução era 4.999 de 5.000; não houve retry em laço.

## Desvios registrados

**1. `xcl`: 449 commits antigos sem documento.** O `compare f0409021...fa204595` devolve `ahead 836`, mas
**811 dessas posições já estavam documentadas** em horas anteriores e só 25 não estavam. Investigando por
que, a listagem paginada de `repos/ivall/xcl/commits?sha=main` (900 commits) mostra que existem **449
commits entre `2026-11-23T18:55Z` e `2026-11-28T19:48Z`** que não aparecem em `docs/updates` **nem** em
`docs/analises` — são commits que chegaram por merges de ramos laterais e nunca foram documentados, e o
cursor atual não é ancestral deles. Não foram documentados nesta hora (não cabem no teto e não são a janela
da hora); a dívida ficou registrada em `state/watch.json` com data de início, data de fim e contagem. O
cursor avança para o `head` `fa204595` porque a janela da hora foi coberta por inteiro.

**2. `TuxBox`: 26 commits de merge fora do teto.** Os 26 PRs mesclados do lote das `01:16Z`–`01:45Z` têm o
`merge_commit_sha` dentro da faixa de 93 commits, mas nas posições 41–93, que o teto de 40 commits por
repositório deixou para o próximo ciclo. Para `#430`, `#432`, `#434` e `#435` isso significa que **o conteúdo
não foi lido**: a tabela do documento repete o que o PR declara e o tamanho que a API devolve.

**3. `NVIDIA`: 259 commits não lidos.** Dos 404 commits à frente do cursor, 145 não tinham documento dentro
da janela que o `compare` devolve (250 posições) e 154 estão nas posições 251–404, que a API não devolve
nesse endpoint. Foram documentados 40 (teto). O cursor avança até `0b8b6a19`, não até o `head`.

**4. `Xbox2Windows` ficou fora do deep dive.** Tem 7 commits, 4 merges e 30 PRs abertos acima do cursor, com
sinal fraco de critério 2. Como o teto é 4 deep dives e havia três repositórios com critério 4 (atraso > 200)
e um com reversão explícita, ele não entrou. Cursor parado; os 4 merges e os 30 PRs abertos ficam medidos na
triagem para o próximo ciclo.

**5. A "tabela de pistas" continua inexistente.** `docs/automacao/ANALISE_HORARIA.md` cita a tabela na linha
233 ("PR aberto que toca arquivo de área listada na tabela de pistas") e não a define em nenhum ponto do
arquivo. O critério 3 foi aplicado pelas áreas das seções D de `catalogo/defeitos.csv`, como nas horas
anteriores. Isso é limite do procedimento, não da execução.

**6. Nenhum subagente disponível.** O procedimento manda usar subagente "se a ferramenta estiver
disponível"; não há ferramenta de subagente neste ambiente. Os quatro repositórios foram processados em
sequência.

**7. PR `#1894` do `NVIDIA` tem corpo vazio.** +6.613/−171 em 89 arquivos e nenhuma descrição; a linha do
documento diz isso em vez de inventar proposta.

## Escrita

Somente em `G:\gta6-port-knowledge`. Os 15 repositórios monitorados foram **só leitura** por API do GitHub
(`gh api`); nenhum `git clone`, `git fetch` ou escrita neles.
