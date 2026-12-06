# Triagem de 2026-12-06 20:00

Coleta de `2026-12-06T20:33:07Z` a `2026-12-06T20:37:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `17:33` quando o header marcava `20:33Z`). Estado lido:
`baselined: true`, `runs: 68`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 19:00 (`updated` `2026-12-06T19:09:00Z`): **88 min de intervalo**, ou seja o slot das 20:00
rodou com ~33 min de atraso. Nenhuma janela foi perdida — o cursor `b861d665` do `SixNG` e o
`a618736d` do `xbox-emulator` foram consultados por `compare` e cobrem todo o intervalo.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** — `compare/b861d665...master` = `ahead` (`ahead_by` 2, `behind_by` 0); head novo `32441a00` (`2026-12-06T20:10:22Z`), `pushed_at` `2026-12-06T20:22:22Z`, `updated_at` ainda `2026-12-06T15:08:40Z` | **1** acima do cursor `#840`: `#846` (`2026-12-06T20:22:24Z`, `gui: add Tex: PNG / PNG + DDS / DDS export format selector`, head `8efa8469`, +113/-10 em 3 arquivos); 1 issue aberta (`#806`) | **2** desde `2026-12-06T17:55:35Z`: `#844` (`merged_at` `19:57:41Z`, merge `d6951117`, +1746/-0) e `#845` (`20:10:23Z`, merge `32441a00`, +170/-46) — a página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:26:51Z`, abaixo do `last_run` | **SIM** (critério 2: `#845` fecha lacunas de exportação abertas na issue `#843`, e `#844` é a ferramenta que consome a nova saída) | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` segue `2026-12-06T16:25:43Z` (sem escrita nesta hora) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 2 commits.** Merges na janela: **2** — `#844` (`d6951117`) e `#845`
  (`32441a00`), os dois por squash, com `merge_commit_sha` igual ao SHA do commit. A contagem reconcilia
  2 commits do `compare` contra 2 merges na página de fechadas.
- **A janela anterior fechou em `17:55:35Z`** (`mergedAt` da `#842`), então os dois commits de hoje são
  desta hora: `d6951117` (`19:57:40Z`) e `32441a00` (`20:10:22Z`).
- **Issue nova na janela, já fechada:** `#843` (`2026-12-06T19:20:43Z`, "packed/baked rma textures not
  exporting") foi aberta e fechada por `holdmysocks`; `#844` cita `Refs #843` e `#845` diz fechar as
  quatro lacunas de `Asset.Material`. A issue não casa com linha do catálogo (o catálogo do `SixNG` não
  tem nenhuma linha sobre `metallicRoughness`/`Asset.Material`; conferido por grep em
  `catalogo/defeitos.csv`).
- **PR aberta agora:** `#846` (`8efa8469`, `2026-12-06T20:22:24Z`, base `master`, 3 arquivos:
  `crates/sixng-gui/src/{library,main,model_view}.rs`). É a terceira peça do mesmo fluxo de textura
  (`Fixes #843`); o diff cria `TexExportFormat` e `tex_format_combo_ui`, não toca exportação de núcleo.
- **Critério 1** (hash de defeito do catálogo): não acionou — nem `d6951117` nem `32441a00` aparecem em
  `catalogo/defeitos.csv` (grep = 0 linhas); os hashes de correção do `SixNG` seguem `b7fbe3a` (D-01) e
  `839e852` (D-03), fora da janela.
- **Critério 2** (correção/regressão/reversão): **acionou** — `#845` muda exportação existente para
  cobrir o que não saía (`--tex dds` sem `--tex png`, `--raw-textures` sem o mapa `muv_pbr_spec`,
  `materials.json` sem `metallic_roughness`, `extract` standalone sem o fallback pintado), e `#844` é o
  consumidor dessa saída no Blender.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe como tabela em nenhum arquivo do acervo
  (trigésima terceira execução). A `#846` existe e foi lida pelo diff, mas não há tabela contra a qual
  cruzar "área".
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **2**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2 (e reforçado pela PR
aberta `#846` no mesmo fluxo). `omonkeyz/xbox-emulator` fica com o cursor parado.
