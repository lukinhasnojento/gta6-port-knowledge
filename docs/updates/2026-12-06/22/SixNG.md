# holdmysocks/SixNG — atualização de 2026-12-06 22:00

## Resumo

Três commits e três PRs mescladas por squash entre `20:34Z` e `21:43Z`, mais um bump de versão: o
seletor `Tex:` de formato de textura substitui a caixa `+DDS` nos três lugares de exportação, o Model
Viewer ganha prévia das variações de guarda-roupa de uma peça solta (textura, preset, tint, cor, decal,
remap), e a versão vai a `0.40.0`. Nada no catálogo: nenhum dos três SHAs aparece em
`catalogo/defeitos.csv`.

## Commits novos (3)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `1152eeae` | Brandon Villar | `gui: replace +DDS checkbox with Tex: PNG / PNG + DDS / DDS combo (#846)` | Em `crates/sixng-gui/src/model_view.rs` (hunk `@@ -1670,6`), cria `enum TexExportFormat { Png, Both, Dds }` com `ALL`, `from_flags(png, dds)` — `(true,true)`→`Both`, `(false,true)`→`Dds`, `(true,false)` e `(false,false)`→`Png` — e o inverso `to_flags()` (`Dds`→`(false,true)`), mais `label()` e `hover()`. A função `tex_format_combo_ui(ui, id_salt, png: &mut bool, dds: &mut bool)` desenha `Tex:` + `ComboBox` de largura 86 com os três rótulos e só escreve em `*png`/`*dds` quando um item foi clicado (`picked`), não no render passivo. Em `library.rs`, as três linhas de exportação (personagens, veículos, modelos/interiores) trocam `ui.checkbox(&mut mv.export_tex_dds, "+ DDS")` pela chamada ao combo, com `id_salt` distinto (`lib_char_export_tex_fmt`, `lib_veh_export_tex_fmt`, `lib_model_export_tex_fmt`). Em `main.rs`, acrescenta `self.tex_png = self.model.export_tex_png;` depois do painel da Library e depois do Model Viewer, e dá `on_hover_text` às caixas `PNG`/`DDS` da aba Archives. Dois testes: round-trip `TexExportFormat`↔flags com render headless dos três itens, e um caso que exige que renderizar o combo com `(false, false)` não reescreva o par. |
| `6ded2e7d` | Brandon Villar | `feat(people,gui): preview ped/outfit texture & preset variations on standalone clothing items (#847)` | Em `crates/sixng-core/src/pedlook.rs` (hunk `@@ -1811,6`, 336 linhas novas), cria `DrawableVariantUser { ped, display, named, outfits }`, `DrawableVariant { part: LookPart, users, summary, label }` e `DrawableVariantSet { variants, scanned_resources, total_resources }`; `drawable_stem` tira o sufixo `_full` e o `_cull_NN` só quando a cauda é toda dígito, e `same_or_cull_twin_name` compara os dois nomes normalizados por esse stem. `VariantSig` congela as seis vias de estilo (`skins`, `decorations` ordenados e deduplicados, `tint` como `(palette, rows)`, `preset`, `preset_colours`, `colour`, `colour_tag`, `tex_remap` ordenado); `variant_has_styling` descarta peça sem nenhuma delas, então peça neutra não vira variação. `variant_summary` monta o rótulo curto (`colour_tag` ou `#rrggbb`, `tint <spec>`, `preset <h>`, `skin <8 hex>…`, `N decals`, `N tex remaps`, ou `default material`, unidos por ` · `) e `compact_outfit_labels` colapsa `Outfit N` em faixas (`outfits 1–3,5`). `collect_drawable_variants_from` agrupa por assinatura, funde os usuários (peds ordenados com nomeados primeiro) e ordena as variantes por ped nomeado, número de usuários e rótulo. `drawable_variants` cacheia num `OnceLock<Mutex<HashMap>>` pelo nome normalizado; parte de `peds_using_drawable`, agrupa por offset do wardrobe `0x7a`, ordena por ped nomeado e por contagem, corta em `MAX_VARIANT_RESOURCES = 48`, e em `rayon::into_par_iter` roda `look()` no ped representativo (nomeado, senão o primeiro), casando `p.drawable` por `same_or_cull_twin_name` com `!p.strands` em cada outfit (`Outfit i`) e em cada variação (`Var i`). Em `crates/sixng-gui/src/model_view.rs`, `ModelView` ganha `drawable_variants_key/_variants/_slot`, `drawable_variant_pick` e `standalone_fx`; a descoberta roda em thread e devolve `DrawableVariantSet`; `standalone_variant_stepper_ui` desenha `Variation` + `<` + dropdown (`Default (standalone drawable)` e `#i · rótulo`) + `>` + `Reset`, com wrap em `total_slots = n + 1` e aviso `Showing n unique variations from top X of Y wardrobes` quando houve corte. `apply_standalone_variant` reexporta com `keep_cam_once = true`, chamando `load_query_with_standalone_fx` → `export_load_shaped` com `NEUTRAL_BODY`, seguido de `colour_part` e, se houver decal, `bake_garment_decorations`, e grava `standalone_variant` no `info` do GLB. `split_variant` lê `#variant=<N>` (1-based, só `N >= 1`), `part_fx_from_look_part` converte `LookPart` em `PartFx` (tint descartado quando `rows[0] == 255`), e `variant_cache_key` faz FNV-1a de 64 bits sobre `skins`, `decorations`+`skin_tone`, `tex_remap` e `ped_tint`, devolvendo `None` quando tudo é neutro, o que mantém o cache base para o modelo sem estilo; o diretório resultante é `cache/variant_<hash16>`. Duas mudanças de correção no mesmo commit: `HEAD_SKIN_SEEN` passa a ser escrito só quando `head` é verdadeiro (antes o widget "Head skin" aparecia para roupa/acessório) e o `force` do `export_load_shaped` deixa de ser acionado por `skins`/`decorations`/`tex_remap`/`ped_tint` quando existe `variant_dir`. Dois testes novos (`drawable_variants_deduplicates_across_peds_and_formats_labels`, `variant_cache_key_distinguishes_styling_channels`) e um terceiro headless (`split_variant_and_stepper_ui_render_headlessly`). |
| `c2f586be` | Brandon Villar | `chore: bump version to 0.40.0 (#848)` | `Cargo.toml` (`workspace.package.version`) e `Cargo.lock` (`sixng-cli`, `sixng-core`, `sixng-gui`) de `0.39.0` para `0.40.0`. Nenhum código. |

A janela anterior fechou em `2026-12-06T20:10:23Z` (`merged_at` da `#845`), então os três commits são
desta janela: `1152eeae` (`20:34:40Z`), `6ded2e7d` (`21:37:34Z`) e `c2f586be` (`21:43:07Z`).

## Pull requests abertos (0)

`repos/holdmysocks/SixNG/pulls?state=open` devolve lista vazia. A `#846`, que a execução de 20:00
documentou aberta com head `8efa8469`, foi mesclada nesta janela: o commit de squash é `1152eeae` e o
`+113/-10` em 3 arquivos bate com o que a PR anunciava. O `pushed_at` do repositório (`21:43:26Z`) é
posterior ao `updated_at` (`15:08:40Z`, o mesmo desde as 16:00), porque o push é o do branch da `#847`.

## Pull requests mescladas (3)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#846` | gui: replace +DDS checkbox with Tex: PNG / PNG + DDS / DDS combo | `merged_at` `2026-12-06T20:34:41Z`, `merge_commit_sha` `1152eeae`, +113/-10, 3 arquivos | O commit `1152eeae` acima. Confere com o corpo da PR (combo `Tex:` nos três pontos, sincronização bidirecional com as caixas da aba Archives, tooltip obsoleto removido). |
| `#847` | feat(people,gui): preview ped/outfit texture & preset variations on standalone clothing items | `21:37:35Z`, `6ded2e7d`, +815/-16, 2 arquivos (`pedlook.rs` +396/-0, `model_view.rs` +419/-16) | O commit `6ded2e7d` acima. A PR diz `Fixes #806`; a `#806` não está mais na lista de issues abertas, coerente com o fechamento. |
| `#848` | chore: bump version to 0.40.0 | `21:43:07Z`, `c2f586be`, +4/-4, 2 arquivos | O bump, exatamente `Cargo.toml` +1/-1 e `Cargo.lock` +3/-3. |

**Reconciliação:** 3 commits no `compare` = 3 merges na página de 100 fechadas por `updated`
descendente, um por squash, com `merge_commit_sha` igual ao SHA do commit no head (`c2f586be` é o head
atual e é o merge da `#848`). Sem divergência. A página de 100 termina em `2026-12-01T04:08:50Z`, abaixo
do `last_run` anterior, logo a janela inteira foi coberta.

## Cruzamento com o catálogo

- **Cobre defeito conhecido?** Não. `grep` de `1152eeae`, `6ded2e7d` e `c2f586be` em
  `catalogo/defeitos.csv` devolve 0 linhas. As 24 linhas `D-xx` do `SixNG` também não têm nenhuma
  entrada sobre seletor de formato de textura, prévia de variação de guarda-roupa ou cache de variação
  (grep por `variant|preview|tex_format|export_tex|pedlook|model_view` acerta uma única linha, e ela é
  de `VItoriaBr`, `D-16`/`MIMG`). Os hashes de correção registrados para o `SixNG` seguem `b7fbe3a`
  (D-01) e `839e852` (D-03), fora desta janela.
- **Abre defeito novo?** Não há entrada para criar, mas duas observações de diff ficam registradas
  abaixo; a primeira é de consequência prática.

## Confiança

**Verificado pelo diff:** os três commits foram baixados da API de commits com
`Accept: application/vnd.github.diff` e lidos por inteiro; os números de `additions`/`deletions` e a
lista de arquivos de cada PR vieram de `repos/{o}/{r}/pulls/{n}` e `/files` e batem com os patches. O
`compare` `32441a00...master` devolve `ahead` com `ahead_by` 3 e `behind_by` 0. Os três `merge_commit_sha`
coincidem com os SHAs dos commits. O `default_branch` foi reconferido como `master`.

**NAO VERIFICADO:** `cargo test --workspace` (a `#846` alega passar; a `#847` alega `sixng-core` 708,
`sixng-gui` 167, `sixng-cli` 9, todas verdes, e `python scripts/check_metal_rust_pin.py` OK), a
verificação visual em GPU que a `#847` alega (4 variações de um distintivo de polícia), o E2E com
`packs.rpf`/`anim.rpf` reais, e o comportamento do combo dentro da janela egui. Nada disso foi rodado
aqui.

**Observações de diff (não são achados de catálogo, são leitura do código):**

1. `variant_cache_key` não inclui `preset`, `preset_colours`, `colour` nem `colour_tag`, que estão em
   `VariantSig` (`pedlook.rs`, hunk `@@ -1811,6`). Duas variações que só difiram em preset ou cor caem
   no mesmo diretório `cache/variant_<hash16>` e a segunda tende a reusar o GLB da primeira, porque o
   `force` do `export_load_shaped` foi desligado justamente quando `variant_dir` existe. O teste
   `variant_cache_key_distinguishes_styling_channels` cobre só `skins`, `decorations`, `tex_remap` e
   `ped_tint` — os quatro que entram na chave.
2. `TexExportFormat::from_flags` colapsa `(false, false)` em `Png`, então o combo exibe `PNG` mesmo
   quando a aba Archives está com as duas caixas desligadas (estado que a rotina passou a preservar por
   teste). O combo também não tem item para `(false, false)`: qualquer clique o converte num dos três
   estados.
3. `drawable_variants` cacheia num `static` `OnceLock<Mutex<HashMap>>` que nunca é invalidado — trocar de
   jogo/workspace mantém o conjunto de variações da instalação anterior para o mesmo nome de drawable.
4. `part_fx_from_look_part` descarta o tint quando `rows[0] == 255`, mas `variant_has_styling` e
   `VariantSig` continuam contando esse tint: a variação aparece na lista como distinta e é renderizada
   igual à neutra.
5. `MAX_VARIANT_RESOURCES = 48` corta as variações dos wardrobes menos usados, e o aviso do corte só
   aparece quando o índice ativo é `Default`; com uma variação escolhida o usuário não vê que a lista
   está truncada.

## Estado após a execução

`last_commit` `32441a00` → **`c2f586be35bccbaba17faddefe1971296085ccf0`**; `last_run`
`2026-12-06T20:10:23Z` → **`2026-12-06T21:43:07Z`** (`merged_at` da `#848`, último merge documentado);
`last_pr_number` fica em `846` (nenhuma PR aberta acima do cursor — a lista de abertas está vazia, e o
cursor nunca desce). 3 de 3 commits documentados: o teto de 40 não cortou.
