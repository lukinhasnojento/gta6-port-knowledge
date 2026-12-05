# Triagem de 2026-12-05 23:00

Coleta de `2026-12-05T23:07:08Z` a `2026-12-05T23:12:40Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 57`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** — `compare/8d110da6...master` = `ahead` (`ahead_by` 1, `behind_by` 0): `5b3f259c` (`2026-12-05T23:03:25Z`); head saiu de `8d110da6` (`2026-12-05T14:33:42Z`) e `pushed_at` do repo foi a `23:03:27Z` | 0 acima do cursor `#819` (0 no total) | **1** depois de `2026-12-05T14:33:43Z` — `#826`, `merged_at` `2026-12-05T23:03:26Z`, `merge_commit_sha` `5b3f259c` (squash: `commits: 1`); o merge seguinte na página de fechadas é `#824`, exatamente no `last_run` | **SIM** (critério 2) | deep dive 1 |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (autor `2025-11-25T13:10:51Z`, committer `13:19:29Z`, `pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395`: `#397` e `#398`, ambas de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, cobrindo a janela | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 1 commit.** Merges na janela: **1**. PRs abertas novas acima dos
  cursores: **0**. Aqui a contagem de PRs mescladas bate com a de commits (1 = 1, squash).
- **Critério 1** (hash de defeito do catálogo): não acionou. O único SHA da janela é `5b3f259c`, que
  não aparece nas 24 linhas do `SixNG` em `catalogo/defeitos.csv`; o commit toca
  `crates/sixng-gui/src/glb.rs` e `crates/sixng-gui/src/model_view.rs`, e nenhum dos 24 defeitos
  catalogados trata de influências de skin (`JOINTS_1`/`WEIGHTS_1`), de rig de boneco ou de viewer.
- **Critério 2** (correção/regressão/reversão): **acionou**. Pelo diff, `5b3f259c` não é só recurso
  novo: ele troca a leitura de `WEIGHTS_0` de `u8x4` cru para `weights4` (norma `u16`/`f32`, não só
  `u8`) e troca a truncagem declarada em comentário ("the first four of a vertex's eight bone weights
  are used") por mesclagem das 8 influências com deduplicação de juntas e top-4. O corpo da PR
  descreve a causa como perda de até ~33–37 % do peso do vértice e o sintoma como distorção de busto
  e roupa atravessando a pele.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe em nenhum arquivo do acervo
  (vigésima segunda execução). O `SixNG` não tem PR aberta e as duas do `xbox-emulator` já foram
  triadas pelo diff em horas anteriores.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **1**.

**Deep dive nesta execução:** `holdmysocks/SixNG` (1 de 4 slots). `omonkeyz/xbox-emulator` fica com o
cursor parado; o próximo ciclo decide.
