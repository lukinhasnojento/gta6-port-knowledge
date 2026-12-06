# Triagem de 2026-12-06 19:00

Coleta de `2026-12-06T19:07:02Z` a `2026-12-06T19:10:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `16:07` quando o header marcava `19:07Z`). Estado lido:
`baselined: true`, `runs: 67`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 18:00 (`updated` `2026-12-06T18:32:00Z`): **35 min de intervalo** desde o último commit de
fechamento daquela hora e 58 min desde a coleta dela — cadência horária respeitada, sem janela perdida
(o cursor `b861d665` do `SixNG` e o `a618736d` do `xbox-emulator` foram consultados por `compare`).

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/b861d665...master` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `b861d665` (`2026-12-06T17:55:34Z`), `pushed_at` ainda `2026-12-06T17:55:59Z` e `updated_at` ainda `2026-12-06T15:08:40Z` (nenhum metadado novo nesta hora) | **0** acima do cursor `#840` (0 no total; a lista `state=open` devolve vazio; 0 issues+PRs abertas no repositório) | **0** depois de `2026-12-06T17:55:35Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:18:52Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` acima do cursor; o merge mais recente segue sendo a `#842` em `17:55:35Z`, exatamente o `last_run` | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` segue `2026-12-06T16:25:43Z` (o mesmo valor das horas 16:00, 17:00 e 18:00, sem escrita) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `DexNom/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `uiliannn/VItoriaBr` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `fxceless/victory-fork` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `brcly/TuxBox` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |

## Sinais

- **Soma de `ahead_by` mensurável: 0 commits.** Merges na janela: **0**. PRs abertas novas acima dos
  cursores: **0**. Os dois repositórios acessíveis devolvem `identical`. É a **primeira hora vazia**
  depois de três com delta (16:00, 17:00 e 18:00).
- **`SixNG` sem metadado novo.** `pushed_at` (`2026-12-06T17:55:59Z`) e `updated_at`
  (`2026-12-06T15:08:40Z`) são exatamente os valores que a hora 18:00 leu; `updated_at` continua quatro
  horas atrás do último push.
- **`xbox-emulator` sem metadado novo.** `pushed_at` (`2025-11-25T13:47:56Z`) e `updated_at`
  (`2026-12-06T16:25:43Z`) são os mesmos das horas 16:00 a 18:00. Qualquer que tenha sido o evento que
  moveu `updated_at` às `16:25:43Z`, ele **não** foi escrita: `compare` `identical` e `pushed_at` parado
  desde 2025-11-25. A atribuição do evento continua NAO VERIFICADO.
- **Issues.** Nenhuma nova: a mais recente do `xbox-emulator` segue sendo a `#400`
  (`2026-12-05T09:56:56Z`), e a listagem `issues?state=open&per_page=30` devolveu exatamente 30 itens,
  logo o total real é >= 30 (consistente com 27 PRs + issues). O `SixNG` tem **0** issues+PRs abertas.
- **Critério 1** (hash de defeito do catálogo): sem objeto — não há SHA na janela para cruzar com
  `catalogo/defeitos.csv`. Os hashes de correção do catálogo do `SixNG` seguem `b7fbe3a` (D-01) e
  `839e852` (D-03), ambos fora da janela.
- **Critério 2** (correção/regressão/reversão): sem objeto — nenhum commit novo e nenhum merge novo.
  A `#842` (`b861d665`), documentada na hora 18:00, é exatamente o `last_run` gravado e não volta a contar.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe como tabela em nenhum arquivo do acervo
  (trigésima segunda execução). Além disso, o `SixNG` não tem PR aberta; as duas do `xbox-emulator` são
  as mesmas de `2026-12-03T00:55Z`, já conferidas pelo diff contra o catálogo em horas anteriores
  (`#397` põe `IID_FACTORY_X_GDK2504` no `factory_qi` de `xcrdapi`; `#398` repete `CreateCommandList`
  com o IID da lista do PC quando a primeira chamada devolve `E_NOINTERFACE`), e nenhuma casa com
  `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum (0 de 4 slots). Os dois cursores ficam parados; o próximo ciclo
decide.
