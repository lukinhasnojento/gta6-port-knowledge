# Triagem de 2026-12-05 22:00

Coleta de `2026-12-05T22:07:06Z` a `2026-12-05T22:09:40Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 56`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/8d110da6...master` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `8d110da6` (`2026-12-05T14:33:42Z`, `pushed_at` do repo ainda `14:33:48Z`) | 0 acima do cursor `#819` (0 no total) | **0** depois de `2026-12-05T14:33:43Z` — o merge mais recente é `#824`, exatamente no `last_run`; a primeira página de 100 fechadas por `updated` descendente termina em `2026-11-30T21:28:08Z`, abaixo do `last_run`, cobrindo a janela | NÃO | — |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`2025-11-25T13:19:29Z`, `pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395`: `#397` e `#398`, ambas de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, cobrindo a janela | NÃO | fila |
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
  cursores: **0**.
- **Critério 1** (hash de defeito do catálogo): sem objeto — nenhum SHA na janela.
- **Critério 2** (correção/regressão/reversão): sem objeto — nenhum commit na janela.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe em nenhum arquivo do acervo
  (vigésima primeira execução). O `SixNG` não tem PR aberta; as duas do `xbox-emulator` são as mesmas
  de `2026-12-03T00:55Z`, já triadas.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.
- **Conferência extra do sinal nas 2 PRs abertas do `xbox-emulator`**, pelo diff e não pela mensagem:
  `#397` acrescenta `IID_FACTORY_X_GDK2504` em `crates/compat/xcrdapi/src/abi.rs` e o inclui no
  `factory_qi` (`objects.rs`), com teste em `tests.rs` — resolve por `QueryInterface` de fábrica de
  DirectStorage, não é `D-01`/`D-13`/`D-22` do catálogo daquele repositório; `#398` faz
  `create_command_list_x` (`crates/compat/d3d12_xs/src/device_wrap.rs`) repetir a chamada com o IID da
  lista de comando do PC quando a primeira devolve `E_NOINTERFACE`, que é mapeamento de IID, não as
  flags de fila de `D-13` nem a remoção de device de `D-15`. Nenhuma das duas casa com defeito do
  catálogo.

**Nenhum deep dive nesta execução.** Os dois cursores ficam parados e o próximo ciclo decide.
