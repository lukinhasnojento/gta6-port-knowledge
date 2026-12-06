# Triagem de 2026-12-06 22:00

Coleta de `2026-12-06T22:12:30Z` a `2026-12-06T22:14:35Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `19:12` quando o header marcava `22:12Z`). Estado lido:
`baselined: true`, `runs: 69`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 20:00 (`updated` `2026-12-06T20:40:00Z`): **92 min de intervalo**, ou seja o slot das 22:00 é o
primeiro depois do de 20:00 — o slot das 21:00 não rodou. Nenhuma janela foi perdida: o cursor
`32441a00` do `SixNG` cobre os três commits do intervalo pelo `compare`.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **3** — `compare/32441a00...master` = `ahead` (`ahead_by` 3, `behind_by` 0); head novo `c2f586be` (`2026-12-06T21:43:07Z`), `pushed_at` `2026-12-06T21:43:26Z`, `updated_at` ainda `2026-12-06T15:08:40Z` | **0** (a lista `state=open` devolve 0; o cursor era `#846`, que foi mesclada nesta janela) | **3** desde `2026-12-06T20:10:23Z`: `#846` (`merged_at` `20:34:41Z`, merge `1152eeae`, +113/-10 em 3 arquivos), `#847` (`21:37:35Z`, merge `6ded2e7d`, +815/-16 em 2 arquivos) e `#848` (`21:43:07Z`, merge `c2f586be`, +4/-4) — a página de 100 fechadas por `updated` descendente termina em `2026-12-01T04:08:50Z`, abaixo do `last_run` | **SIM** (critério 2: `#846` corrige a dessincronização de `export_tex_png` entre `App` e `ModelView` e remove tooltip obsoleto) | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` segue `2026-12-06T16:25:43Z` (sem escrita) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 (via redirect `xcl-dev/xcl`) | NAO VERIFICADO | NAO VERIFICADO | — | fora |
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

- **Soma de `ahead_by` mensurável: 3 commits.** Merges na janela: **3** — `#846` (`1152eeae`), `#847`
  (`6ded2e7d`) e `#848` (`c2f586be`), os três por squash, com `merge_commit_sha` igual ao SHA do commit
  no head. A contagem reconcilia 3 commits do `compare` contra 3 merges na página de fechadas.
- **Issues abertas no `SixNG`: 0.** A `#806` (standalone clothing variations) e a `#843` (packed/baked
  textures) foram fechadas pelas `#847` e `#846`; `issues?state=open` devolve lista vazia.
- **Critério 1** (hash de defeito do catálogo): não acionou — nem `1152eeae`, nem `6ded2e7d`, nem
  `c2f586be` aparecem em `catalogo/defeitos.csv` (grep = 0 linhas); os 24 `D-xx` do `SixNG` seguem sem
  nenhuma linha sobre seletor de formato de textura, prévia de variação de guarda-roupa ou cache de
  variação.
- **Critério 2** (correção/regressão/reversão): **acionou** — `#846` acrescenta em `main.rs` o retorno
  `self.tex_png = self.model.export_tex_png;` depois de desenhar a Library e depois de desenhar o Model
  Viewer. Antes só o `tex_dds` era sincronizado de volta no ramo da Library, então alternar o PNG na
  Library deixava o `App.tex_png` com o valor velho. O mesmo commit remove o tooltip "untick PNG in the
  Browser bar for DDS-only", que sobreviveu ao rename da aba para Archives.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe como tabela em nenhum arquivo do acervo
  (trigésima quarta execução). A busca por "pistas" em `docs/**/*.md` devolve só o próprio procedimento e
  as linhas do `INDEX.md` que registram a ausência.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **3**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2. `omonkeyz/xbox-emulator`
fica com o cursor parado.
