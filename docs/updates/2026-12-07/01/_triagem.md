# Triagem de 2026-12-07 01:00

Coleta iniciada em `2026-12-07T01:07:49Z` (UTC real pelo header `Date` do GitHub; o relógio local está
em UTC-3 e marcava `2026-12-06 22:07` quando o header marcava `01:07Z` do dia 07). Estado lido:
`baselined: true`, `runs: 72`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 2026-12-07 00:00 (`updated` `2026-12-07T00:16:00Z`): **51 min de intervalo**, cadência horária
respeitada.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** — `compare/1b4f6eb4...master` = `ahead` (`ahead_by` 1, `behind_by` 0); head `9328b03b4146d3f827c998d42cadee5a8504ae60` (`2026-12-07T00:22:57Z`); `pushed_at` `2026-12-07T01:03:15Z` e `updated_at` ainda `2026-12-06T15:08:40Z` | **1** acima do cursor `#850`: `#851` ("Fix accessory garment-rig deformation and active-state preset isolation", `created_at` `2026-12-07T01:03:33Z`, head `8af71d9f`, base `9328b03b`, **+361/-70** em 6 arquivos, `mergeable_state` `blocked` com os 3 checks `in_progress`; `Refs #833`) | **1** desde `2026-12-06T23:20:35Z`: `#850` (`merged_at` `2026-12-07T00:22:58Z`, squash, `merge_commit_sha` = `9328b03b`). A página de 100 fechadas por `updated` desc termina em `2026-12-01T16:18:56Z`, abaixo do `last_run`, logo a janela inteira foi coberta | **SIM** (critério 2: o único commit da janela é o merge de um `fix` de shader/exportação já lido pelo diff na hora 00:00, e a `#851` é ela própria um `fix` de deformação de acessório e isolamento de preset de estado ativo) | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` segue `2026-12-06T16:25:43Z` (sem escrita) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 abertas no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 1 commit.** Merges na janela: **1**. O par reconcilia 1:1: o único
  commit novo (`9328b03b`, `00:22:57Z`) é o `merge_commit_sha` da `#850` (`merged_at` `00:22:58Z`,
  squash). Nenhum `diverged`.
- **O commit da janela é o merge da PR que a hora 00:00 documentou aberta.** O diff de
  `compare/1b4f6eb4...9328b03b` e o diff de `pulls/850` têm o **mesmo SHA-256**
  (`ccf26eecf0c1c1933d86fcf734107117499db471c398018c47dc3591e50013b9`, 60.673 bytes), ou seja, o squash
  não reescreveu nada em relação ao head `0d4bef61` já lido pelo diff há uma hora. Os 11 arquivos e
  `+548/-69` do commit e da PR batem.
- **O `pushed_at` `01:03:15Z` é o envio do branch da `#851`**, criada `01:03:33Z` com head `8af71d9f`
  (commit `01:03:13Z`); o `master` não se moveu depois de `9328b03b`.
- **Issues abertas do SixNG:** `#833` (`2026-12-06T12:31:37Z`) e `#811` (`2026-12-04T16:58:56Z`); a
  `#851` responde por `Refs #833` e não fecha nada. Nenhuma issue nova.
- **Critério 1** (hash de defeito do catálogo): não acionou — `grep` de `9328b03b` e `8af71d9f` em
  `catalogo/defeitos.csv` = **0 linhas**; nenhuma das 24 linhas `D-xx` do `SixNG` trata de rig de
  acessório, `GarmentSurface`, `GM_U01_*`/`GM_L01_*` ou preset de estado de guarda-roupa. A única linha
  que casa o termo "preset" é `D-08`, que é tabela de preset BCPack/BC6H (textura), assunto alheio. Os
  hashes de correção do repositório seguem `b7fbe3a` (D-01) e `839e852` (D-03).
- **Critério 2** (correção/regressão/reversão): **acionou** — o commit `9328b03b` é um `fix` (título
  "fix MUV cloth_skins hijack, specularfresnel F0, sRGB 3-row tint, and UDIM hat decals"), e a `#851` se
  declara correção de quatro regressões de clipping de acessório, com quatro testes sintéticos novos.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e não existe como tabela em nenhum arquivo do acervo
  (trigésima sétima execução). A `#851` foi lida pelo diff de qualquer forma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **1**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2 (merge de correção +
PR aberta de correção). `omonkeyz/xbox-emulator` fica com o cursor parado (sem delta e sem sinal).
