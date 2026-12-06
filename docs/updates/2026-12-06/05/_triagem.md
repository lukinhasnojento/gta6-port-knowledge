# Triagem de 2026-12-06 05:00

Coleta de `2026-12-06T05:07:05Z` a `2026-12-06T05:14:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 63`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/b541c74f...master` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `b541c74f` (`2026-12-06T00:49:30Z`), `pushed_at` do repo ainda `2026-12-06T00:49:38Z` e `updated_at` ainda `2026-12-06T03:00:03Z` (o mesmo `WatchEvent` de `me9rez` das horas 03:00 e 04:00, nada novo) | 0 acima do cursor `#819` (0 no total) | **0** depois de `2026-12-06T00:49:30Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T02:30:51Z`, abaixo do `last_run`, e a mais recente com `merged_at` é a `#829` em `2026-12-06T00:49:30Z`, exatamente o cursor (100 de 100 com `merged_at` na página) | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` `2026-12-06T01:06:02Z`, sem evento de código correspondente na amostra pública (último evento listado: `WatchEvent` de `vocalmfrancis-alt` em `2026-12-06T00:34:55Z`) | 2 acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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
  cursores: **0**. Os dois repositórios acessíveis devolvem `identical`. É a **quarta hora vazia
  seguida** (02:00, 03:00, 04:00 e 05:00), depois da de 01:00, que teve 2 commits.
- **`SixNG` sem metadado novo.** `pushed_at` (`2026-12-06T00:49:38Z`) e `updated_at`
  (`2026-12-06T03:00:03Z`) continuam exatamente os valores que as horas 03:00 e 04:00 leram. A amostra
  pública de eventos não tem nada novo: segue o `WatchEvent` de `me9rez` em `03:00:03Z` (já atribuído
  na hora 03:00) e o último `PushEvent` listado é de `2026-12-04T03:50:56Z`.
- **Ruído de metadado no `xbox-emulator`.** O `updated_at` do repositório está em
  `2026-12-06T01:06:02Z`, sem commit (head e `pushed_at` intactos desde `2025-11-25`) e sem evento de
  código correspondente — a amostra pública de eventos termina no `WatchEvent` de `vocalmfrancis-alt`
  em `00:34:55Z`, igual à leitura da hora 04:00. Se o `01:06:02Z` é outro `WatchEvent` fora da amostra
  ou evento de outra natureza **NAO VERIFICADO**; o que está verificado é que não houve escrita:
  `compare` `identical` e `pushed_at` parado.
- **Issues.** Nenhuma nova: a mais recente do `xbox-emulator` continua sendo a `#400`
  (`2026-12-05T09:56:56Z`), anterior à execução de 04:00. Seguem abertas **31 issues**, entre elas
  `#400` e `#399` ("xbox-emulator: Install failed (see the log)"), `#396` ("Git still active?",
  `2026-11-30T14:43:02Z`), `#386` (`2026-11-25T17:34:07Z`, sobre `omod`/`f32` denormal e `fres()` em
  `MODE 0xf0` em RDNA2) e `#5` ("wldp.dll: 3 remaining exports", `2026-11-21T16:52:44Z`). Nenhuma tem
  PR associada; se as `#399`/`#400` são relatos automáticos **NAO VERIFICADO**. Total de 58
  issues+PRs abertas no repo, consistente com **27 PRs + 31 issues**. O `SixNG` não tem issue aberta.
- **Critério 1** (hash de defeito do catálogo): sem objeto — não há SHA na janela para cruzar com
  `catalogo/defeitos.csv`. O hash de correção mais recente do catálogo do `SixNG` continua sendo
  `b7fbe3a` (D-01), fora da janela.
- **Critério 2** (correção/regressão/reversão): sem objeto — nenhum commit novo, nenhum merge novo. A
  `#829` (`b541c74f`), documentada na hora 01:00, é exatamente o `last_run` gravado e não volta a contar.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe como tabela em nenhum arquivo do
  acervo (vigésima oitava execução). O `SixNG` não tem PR aberta; as duas do `xbox-emulator` são as
  mesmas de `2026-12-03T00:55Z`, já conferidas pelo diff contra o catálogo em horas anteriores (`#397`
  põe `IID_FACTORY_X_GDK2504` no `factory_qi` de `xcrdapi`; `#398` repete `CreateCommandList` com o IID
  da lista do PC quando a primeira chamada devolve `E_NOINTERFACE`) e nenhuma casa com
  `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum (0 de 4 slots). Os dois cursores ficam parados; o próximo ciclo
decide.
