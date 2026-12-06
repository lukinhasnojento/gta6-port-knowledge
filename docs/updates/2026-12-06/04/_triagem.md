# Triagem de 2026-12-06 04:00

Coleta de `2026-12-06T04:07:11Z` a `2026-12-06T04:12:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 62`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** - `compare/b541c74f...master` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `b541c74f` (`2026-12-06T00:49:30Z`), `pushed_at` do repo ainda `2026-12-06T00:49:38Z` e `updated_at` ainda `2026-12-06T03:00:03Z` (o mesmo `WatchEvent` da hora anterior, nada novo) | 0 acima do cursor `#819` (0 no total) | **0** depois de `2026-12-06T00:49:30Z` - a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T02:30:51Z`, abaixo do `last_run`, e a mais recente com `merged_at` é a `#829` em `2026-12-06T00:49:30Z`, exatamente o cursor | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** - `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` `2026-12-06T01:06:02Z`, sem evento de código correspondente na amostra pública (último evento listado: `WatchEvent` de `vocalmfrancis-alt` em `2026-12-06T00:34:55Z`) | 2 acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` - a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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
  cursores: **0**. Os dois repositórios acessíveis devolvem `identical`. É a terceira hora vazia em
  quatro (a de 01:00 teve 2 commits) e a terceira seguida depois dela, como as de 02:00 e 03:00.
- **Nenhum metadado novo no `SixNG`:** `pushed_at` (`00:49:38Z`) e `updated_at` (`03:00:03Z`) são os
  mesmos valores que a execução de 03:00 leu. O `WatchEvent` de `me9rez` já foi atribuído naquela hora;
  não há evento novo na amostra pública.
- **Ruído de metadado no `xbox-emulator`:** o `updated_at` do repositório está em
  `2026-12-06T01:06:02Z`, sem commit (head e `pushed_at` intactos desde `2025-11-25`) e sem evento de
  código correspondente - o último evento listado é um `WatchEvent` de `vocalmfrancis-alt` em
  `00:34:55Z`. Se o `01:06:02Z` é outro `WatchEvent` fora da amostra ou evento de outra natureza
  **NAO VERIFICADO**; o que está verificado é que não houve escrita: `compare` `identical` e
  `pushed_at` parado.
- **Issues:** nenhuma nova desde a hora anterior. No `xbox-emulator` continuam as mesmas `#399`
  (`2026-12-03T18:44:50Z`) e `#400` (`2026-12-05T09:56:56Z`), ambas "xbox-emulator: Install failed (see
  the log)", mais `#396` ("Git still active?", `2026-11-30T14:43:02Z`) e `#5` (`2026-11-21T16:52:44Z`).
  Nenhuma tem PR associada; se são relatos automáticos **NAO VERIFICADO**.
- **Critério 1** (hash de defeito do catálogo): sem objeto - não há SHA na janela para cruzar com
  `catalogo/defeitos.csv`. O hash de correção mais recente do catálogo do `SixNG` continua sendo
  `b7fbe3a` (D-01), fora da janela.
- **Critério 2** (correção/regressão/reversão): sem objeto - nenhum commit novo, nenhum merge novo. A
  `#829` (`b541c74f`), documentada na hora 01:00, é exatamente o `last_run` gravado e não volta a contar.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** - a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe em nenhum arquivo do acervo (vigésima
  sétima execução). O `SixNG` não tem PR aberta; as duas do `xbox-emulator` são as mesmas de
  `2026-12-03T00:55Z`, já conferidas pelo diff contra o catálogo em horas anteriores (`#397` põe
  `IID_FACTORY_X_GDK2504` no `factory_qi` de `xcrdapi`; `#398` repete `CreateCommandList` com o IID da
  lista do PC quando a primeira chamada devolve `E_NOINTERFACE`) e nenhuma casa com `D-01`/`D-13`/
  `D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou - maior atraso **0**.

**Deep dive nesta execução:** nenhum (0 de 4 slots). Os dois cursores ficam parados; o próximo ciclo
decide.
