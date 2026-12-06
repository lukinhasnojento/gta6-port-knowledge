# Triagem de 2026-12-06 00:00

Coleta de `2026-12-06T00:07:10Z` a `2026-12-06T00:09:25Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 58`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** — `compare/5b3f259c...master` = `ahead` (`ahead_by` 1, `behind_by` 0): `04e806c0` (`2026-12-05T23:56:26Z`); head saiu de `5b3f259c` (`2026-12-05T23:03:25Z`) e `pushed_at` do repo foi a `2026-12-05T23:56:28Z` | 0 acima do cursor `#819` (0 no total) | **1** depois de `2026-12-05T23:03:26Z` — `#827`, `merged_at` `2026-12-05T23:56:26Z`, `merge_commit_sha` `04e806c0` (squash: `commits: 1`); o merge seguinte na página de fechadas é `#826`, exatamente no `last_run` | **SIM** (critério 2) | deep dive 1 |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`2026-12-03T00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, cobrindo a janela; nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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
  cursores: **0**. A contagem de PRs mescladas bate com a de commits (1 = 1, squash) e o
  `merge_commit_sha` de `#827` é o próprio head.
- **Critério 1** (hash de defeito do catálogo): não acionou. O único SHA da janela é `04e806c0`, que
  não aparece nas 24 linhas do `SixNG` em `catalogo/defeitos.csv`; o commit toca
  `crates/sixng-core/src/{fabric,export,skinoverlay}.rs` e os dois frontends, e nenhum dos 24 defeitos
  catalogados trata de stitch de tecido (`ped_stitches_d`/UDIM), de blend pós-LUT de chromophore
  (Modo 4/5) ou de albedo sRGB de peça de guarda-roupa.
- **Critério 2** (correção/regressão/reversão): **acionou**. Pelo diff, `04e806c0` é correção em três
  frentes: tira o `clamp` de `U` do `StitchAtlas::sample` e passa a usar `rem_euclid` (o comentário
  novo afirma que os samplers retail `0x52`/`0x4b` são `WRAP` e que a coluna direita de
  `ped_stitches_d` é debrum opaco, não padding vazio); separa Modo 4 e Modo 5 em duas passadas e
  acrescenta o blend pós-LUT com `v69`, que antes não existia (aplicava `lut(cur)/lut(base)` a 100 %);
  e restringe o albedo de peça preset ao próprio `skins[0]` quando ele é sRGB > 8×8. Os dois caches
  que dependem dessas contas foram invalidados (`v6:` → `v7:` no bake de tecido, `#fabric2_` →
  `#fabric3_` na GUI, `BAKE_VERSION` 3 no fingerprint do skin overlay).
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe em nenhum arquivo do acervo
  (vigésima terceira execução). O `SixNG` não tem PR aberta e as duas do `xbox-emulator` já foram
  triadas pelo diff em horas anteriores.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **1**.

**Deep dive nesta execução:** `holdmysocks/SixNG` (1 de 4 slots). `omonkeyz/xbox-emulator` fica com o
cursor parado; o próximo ciclo decide.
