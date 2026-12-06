# Triagem de 2026-12-06 03:00

Coleta de `2026-12-06T03:06:40Z` a `2026-12-06T03:09:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 61`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** - `compare/b541c74f...master` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `b541c74f` (`2026-12-06T00:49:30Z`), `pushed_at` do repo ainda `2026-12-06T00:49:38Z` | 0 acima do cursor `#819` (0 no total) | **0** depois de `2026-12-06T00:49:30Z` - a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T02:30:51Z`, abaixo do `last_run`, e a mais recente com `merged_at` é a `#829` em `2026-12-06T00:49:30Z`, exatamente o cursor | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** - `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` - a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `ivall/xcl` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO - `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `DexNom/VIctory` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `uiliannn/VItoriaBr` | NAO VERIFICADO - `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO - `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `fxceless/victory-fork` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `brcly/TuxBox` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO - `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO - `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | - | fora |

## Sinais

- **Soma de `ahead_by` mensurável: 0 commits.** Merges na janela: **0**. PRs abertas novas acima dos
  cursores: **0**. Os dois repositórios acessíveis devolvem `identical`, e o `pushed_at` dos dois não
  se moveu desde a execução de 02:00 - o `SixNG` continua em `00:49:38Z` e o `xbox-emulator` em
  `2025-11-25T13:47:56Z`.
- **Ruído de atividade sem código no `SixNG`:** o `updated_at` do repositório mudou para
  `2026-12-06T03:00:03Z` sem commit nem PR. O endpoint de eventos mostra que o evento dessa hora é um
  `WatchEvent` do usuário `me9rez` em `2026-12-06T03:00:03Z` (favoritar o repositório), não um push:
  o último evento de código é o `PullRequestEvent` de `00:49:30Z` (`#829`) e o último `PushEvent`
  listado é de `2026-12-04T03:50:56Z`. `compare` e `pushed_at` confirmam que nada foi escrito.
- **Issues novas na janela:** no `xbox-emulator`, `#399` (`2026-12-03T18:44:50Z`) e `#400`
  (`2026-12-05T09:56:56Z`), ambas "xbox-emulator: Install failed (see the log)". Título e data vêm da
  API; se são relatos automáticos ou humanos **NAO VERIFICADO**. Não são PR e não entram em deep dive.
  No `SixNG` a única issue na janela é a `#825` ("Glitch Bake Textures?", `2026-12-05T22:29:32Z`), já
  respondida pelo mantenedor em `2026-12-06T00:50:57Z` (fora da janela de código).
- **Critério 1** (hash de defeito do catálogo): sem objeto - não há SHA na janela para cruzar com
  `catalogo/defeitos.csv`. O hash de correção mais recente do catálogo do `SixNG` continua sendo
  `b7fbe3a` (D-01), fora da janela.
- **Critério 2** (correção/regressão/reversão): sem objeto - nenhum commit novo, nenhum merge novo. A
  `#829` (`b541c74f`) documentada na hora 01:00 é exatamente o `last_run` gravado e não volta a contar.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** - a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe em nenhum arquivo do acervo (vigésima
  sexta execução). O `SixNG` não tem PR aberta; as duas do `xbox-emulator` são as mesmas de
  `2026-12-03T00:55Z`, já conferidas pelo diff contra o catálogo em horas anteriores (`#397` põe
  `IID_FACTORY_X_GDK2504` no `factory_qi` de `xcrdapi`; `#398` repete `CreateCommandList` com o IID da
  lista do PC quando a primeira chamada devolve `E_NOINTERFACE`) e nenhuma casa com `D-01`/`D-13`/
  `D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou - maior atraso **0**.

**Deep dive nesta execução:** nenhum (0 de 4 slots). Os dois cursores ficam parados; o próximo ciclo
decide.
