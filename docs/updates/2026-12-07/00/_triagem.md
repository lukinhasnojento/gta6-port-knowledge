# Triagem de 2026-12-07 00:00

Coleta iniciada em `2026-12-07T00:07:08Z` (UTC real pelo header `Date` do GitHub; o relógio local está
em UTC-3 e marcava `2026-12-06 21:07` quando o header marcava `00:07Z` do dia 07). Estado lido:
`baselined: true`, `runs: 71`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 2026-12-06 23:00 (`updated` `2026-12-06T23:11:14Z`): **56 min de intervalo**, cadência horária
respeitada.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** — `compare/c2f586be...master` = `ahead` (`ahead_by` 1, `behind_by` 0); head `1b4f6eb48692bc58737cb60416aa03efbd9e0fa5` (`2026-12-06T23:20:34Z`); `pushed_at` `2026-12-06T23:59:41Z` e `updated_at` ainda `2026-12-06T15:08:40Z` | **1** acima do cursor `#849`: `#850` ("shaders: fix MUV cloth_skins hijack, specularfresnel F0, sRGB 3-row tint, and UDIM hat decals", `2026-12-06T23:59:43Z`, head `0d4bef61`, base `1b4f6eb4`, **+548/-69** em 11 arquivos, `mergeable_state` `blocked` com 3 checks — `ubuntu-latest` `success`, `macos-latest` e `windows-latest` `in_progress`; `Refs #833`) | **1** desde `2026-12-06T21:43:07Z`: `#849` (`merged_at` `2026-12-06T23:20:35Z`, squash, `merge_commit_sha` = `1b4f6eb4`). A página de 100 fechadas por `updated` desc termina em `2026-12-01T04:08:50Z`, abaixo do `last_run`, logo a janela inteira foi coberta | **SIM** (critério 2: o commit mesclado conserta o gate que escondia `Rig:`/`+Cloth`/`+Hair .abc`, e a `#850` é ela própria um `fix` de shader/exportação — hijack de `cloth_skins`, F0 de `specularfresnel`, linha de 3 tintas em sRGB e decal UDIM) | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` segue `2026-12-06T16:25:43Z` (sem escrita) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 abertas no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 (o endpoint antigo responde 301 e o redirecionado 451) | NAO VERIFICADO | NAO VERIFICADO | — | fora |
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
  commit novo (`1b4f6eb4`, `23:20:34Z`) é o `merge_commit_sha` da `#849` (`merged_at` `23:20:35Z`,
  squash). Nenhum `diverged`.
- **O commit mesclado é idêntico ao que a PR prometia.** O diff do commit (`compare/c2f586be...1b4f6eb4`)
  e o diff da `#849` (`pulls/849` com `Accept: application/vnd.github.v3.diff`) têm o **mesmo SHA-256**
  (`389a362d9080cb90d9e3e841deffbed44468d85074f46bd4733420fd49c3afe6`, 16.878 bytes), ou seja, o squash
  não reescreveu nada em relação ao head `61878499` documentado na hora 23:00.
- **Issue fechada pelo merge:** a `#806` foi reaberta às `22:20:58Z` e **fechada às `23:20:36Z`** pelo
  próprio merge da `#849` — a hora 23:00 a registrou como aberta (correto no instante da coleta dela), e
  agora o `SixNG` tem 2 issues abertas (`#833` de `2026-12-06T12:31:37Z` e `#811` de
  `2026-12-04T16:58:56Z`).
- **O `pushed_at` `23:59:41Z` é o envio do branch da `#850`**, criada `23:59:43Z` com head `0d4bef61`
  (commit `23:59:40Z`); o `master` não se moveu depois de `1b4f6eb4`.
- **Critério 1** (hash de defeito do catálogo): não acionou — `grep` de `1b4f6eb4` e `0d4bef61` em
  `catalogo/defeitos.csv` = **0 linhas**; nenhuma das 24 linhas `D-xx` do `SixNG` trata de MUV,
  `cloth_skins`, `specularfresnel`, tint de 3 linhas ou decal UDIM (grep dos termos `cloth_skins`,
  `specular`, `UDIM`, `decal`, `MUV`, `sRGB` no catálogo = 0 cada). Os hashes de correção do repositório
  seguem `b7fbe3a` (D-01) e `839e852` (D-03).
- **Critério 2** (correção/regressão/reversão): **acionou** — o commit `1b4f6eb4` troca o gate dos
  controles de personagem para `Loaded::is_outfit()`; a `#850` se declara `fix` no título e, pelo diff,
  corrige quatro coisas concretas: o fallback de `cloth_skins` de peça isolada sobrescrevendo o estilo do
  outfit, o `muv_pbr_spec` emitido quando o `speculartex` é a própria curvatura MUV do drawable, a
  ausência de `KHR_materials_specular.specularFactor` no `F0` de tecido, e a leitura de máscara de tint
  sRGB sem decodificar sRGB antes da paleta.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e não existe como tabela em nenhum arquivo do acervo
  (trigésima sexta execução). A `#850` foi lida pelo diff de qualquer forma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **1**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2 (commit mesclado com
correção + PR aberta de correção). `omonkeyz/xbox-emulator` fica com o cursor parado (sem delta e sem
sinal).
