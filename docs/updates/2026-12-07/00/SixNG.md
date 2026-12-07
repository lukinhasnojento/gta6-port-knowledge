# holdmysocks/SixNG — atualização de 2026-12-07 00:00

## Resumo

Um commit e um merge nesta janela: `1b4f6eb4`, o squash da `#849` (`merged_at`
`2026-12-06T23:20:35Z`), que devolve à barra de exportação do Model Viewer os controles `Rig:`,
`+Cloth` e `+Hair .abc` e os espelha na Library. O diff do commit é **byte-idêntico** ao diff da PR
documentada na hora 23:00 (mesmo SHA-256), logo o squash não reescreveu nada. Nasce uma PR aberta, a
`#850` (`0d4bef61`, `+548/-69` em 11 arquivos, `Refs #833`), que ataca quatro defeitos de shader e
exportação — hijack do `cloth_skins` de peça isolada, `muv_pbr_spec` apontando para a curvatura MUV do
próprio drawable, `F0` de `specularfresnel` de tecido ausente no glTF e máscara de tint sRGB lida sem
decodificar sRGB. A issue `#806` fechou no merge. Nada no catálogo.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `1b4f6eb48692bc58737cb60416aa03efbd9e0fa5` | holdmysocks | `gui: show Rig, +Cloth, and +Hair .abc on the Model Viewer export bar (#849)` (`2026-12-06T23:20:34Z`, +164/-85: `crates/sixng-gui/src/library.rs` +7/-1 e `crates/sixng-gui/src/model_view.rs` +157/-84) | Cria `impl Loaded { fn is_outfit() }` = `look.is_some() \|\| base.contains("#outfit:") \|\| source.contains("#outfit:")` e troca o gate `source.contains("#outfit:")` por ele nos controles de personagem — o gate antigo nunca casava, porque outfit carregado formata `source` como `"<prefixo> (outfit, N parts)"` e guarda `"<arquivo>#outfit:<prefixo>[#look=N]"` em `base`. Extrai `outfit_export_options_ui(ui, id_prefix, rig_mode, cloth, hair_abc)` e o chama na barra do Model Viewer e na linha de personagem da Library (que passa a ter `+Cloth`/`+Hair .abc`). Tira o `ui.horizontal` interno de `rig_mode_combo_ui` e `tex_format_combo_ui`. Move Export/Assembled/+OBJ/+Raw tex/Tex:/bloco de personagem do `ui.horizontal` da navegação (`model_view.rs:7918-7973` do pai) para um `ui.horizontal_wrapped` próprio (`:8017` no head, com `can_export` em `:8023-8027` por `is_outfit()`). `loaded_drawable_name` recusa também `source.contains("(outfit,")`; `drawable_ped_users_ui` sai cedo em `is_outfit()`. 1 teste novo (`loaded_is_outfit_matches_formatted_outfit_source_and_base`), 1 ampliado e o teste headless que desenhava `rig_mode_combo_ui` passa a desenhar `outfit_export_options_ui` dentro de `horizontal_wrapped` |

**O commit é o mesmo conteúdo que a PR prometia.** O diff de `compare/c2f586be...1b4f6eb4` e o diff de
`pulls/849` (mesmo `Accept: application/vnd.github.v3.diff`) dão o mesmo SHA-256
`389a362d9080cb90d9e3e841deffbed44468d85074f46bd4733420fd49c3afe6` (16.878 bytes). O head da PR na hora
23:00 era `61878499`; o squash preservou o patch inteiro.

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#850` | shaders: fix MUV cloth_skins hijack, specularfresnel F0, sRGB 3-row tint, and UDIM hat decals | head `0d4bef61ca568c58c54c73909886ea7d2d87ddba` (commit `2026-12-06T23:59:40Z`), `created_at` `2026-12-06T23:59:43Z`, `updated_at` `2026-12-07T00:00:20Z`, base `1b4f6eb4`, não draft, **+548/-69 em 11 arquivos**, `mergeable_state` `blocked`, 3 checks (`build (ubuntu-latest)` `success`; `macos-latest` e `windows-latest` `in_progress`), 0 revisões, corpo diz `Refs #833` e "Plane SIX-253, 0.40.1 PR 2/4" | Não — `0d4bef61` não está em `catalogo/defeitos.csv`; nenhuma `D-xx` do repositório trata de MUV, `cloth_skins`, `specularfresnel`, tint de 3 linhas ou UDIM |

Pelo diff (não pela mensagem; o corpo da PR vem truncado — ver Confiança):

- **`export.rs:707`** — `ShaderTextures` ganha `muv_specular_factor: Option<f32>`; **`:3212-3216`**
  emite `KHR_materials_specular.specularFactor` **só quando** `g["extensions"]["KHR_materials_specular"]`
  ainda é nulo, depois de `material::apply_pbr_extensions`.
- **`export.rs` (hunk `-4335,8 +4420,18`)** — fecha o furo do `muv_pbr_spec`: uma closure
  `spec_is_drawable_muv_curvature(h)` procura shader MUV do próprio drawable cujo `SLOT_SPEC` (não
  placeholder) tenha `hash64 == h`; se casar, `rec["muv_pbr_spec"]` **não** é gravado. Aplicado nos dois
  pontos que emitiam o campo (bloco `spec` e fallback de `clothskins`).
- **`export.rs:4531-4541`** — `has_outfit_style` = presença de `part_presets`, `part_colours`,
  `part_flat_colours` ou `ped_tints` (nome exato e minúsculo); com ela, o fallback **standalone** de
  `cloth_skins` deixa de rodar para peça que o outfit já estiliza (`!is_head && !has_outfit_style && …`).
  É o "hijack" do título: o catálogo de `cloth_skins` sobrescrevia o denim/preset da peça.
- **`export.rs:3059-3062`** — `part_preset.filter(|&p| p != 0 && o.png)`: preset `0` deixa de disparar
  `bake_fabric` (antes `filter(|_| o.png)` aceitava 0).
- **`export.rs:3089-3102` (chamador) e `bake_decorations`** — a função passa a devolver `Vec<usize>` com
  os shaders em que houve **UDIM unfold**; o chamador remapeia `uv[0]` de cada prim cujo material está
  nessa lista com `peddeco::unfold_udim_u`. Dentro de `bake_decorations`: `garment_tris` cacheado por set,
  `udim_unfold = !second && any_garment && qualquer triângulo com U UDIM negativo`, sufixo `_udim2` no
  nome das texturas, e canvas dobrado com `tile_image_2x_wide` na base, no normal e no MR; gravadores de
  normal/MR passam a rodar mesmo sem camada de decal (`… || (udim_unfold && !nrm_synthesized)`), para os
  mapas 2× continuarem alinhados; `rec["udim_unfolded"] = true`.
- **`export.rs:3471-3527` e `:3596-3680`** — `bake_fabric` ganha o `F0`: no caminho MR-only, só entra se
  `st.ped_tint.is_none()` (peça com tint cinza é bakeada ao vivo por `colour_part`), e grava
  `muv_specular_factor` a partir de `fab.specular_factor(0)`; no caminho principal, `main_sub` guarda o
  sub-material devolvido pelo bake e `fab.specular_factor(main_sub.unwrap_or(0))` vira
  `st.muv_specular_factor` **e** `rec["specular_factor"]`. Emissão só quando `(sf - 1.0).abs() > 0.01`.
- **`export.rs:2040-2115`** — `bake_ped_3row_diffuse_png` deixa de recusar todo `_SRGB`: aceita sRGB só
  se `pedtint::is_neutral_greyscale_mask` (95 % dos texels opacos com `max-min <= 18` e média de G em
  `16..=245`), exclui a paleta `0xa7c8d8e0`, marca o arquivo como `tint_3row_srgb` e chama
  `bake_tint_3row_srgb`; `keep_alpha` passa a incluir `alpha_range[0] < 250`.
- **`fabric.rs:528-536` / `matlib.rs:169-171`** — `specular_factor(s) = clamp(1 + specular_fresnel, 0, 2)`
  e `tile_sheen(s)`; `SubSurface`/`Sub` ganham `specular_fresnel` (`27b9b2fa`, clamp `-1..1`) e
  `tile_sheen` (`71c79bb7`, clamp `0..1`); teste cobre precedência preset > base > tile.
- **`peddeco.rs:1818-1870`** — `has_negative_u_udim` (exige triângulos só negativos **e** só positivos,
  nenhum cruzando `u=0`, e todos com `|u| <= 1.05`), `unfold_udim_u(u) = (u + 1.0) * 0.5` e
  `tile_image_2x_wide` (duplica cada linha de bytes): `[-1,0)` → `[0,0.5)` e `[0,1]` → `[0.5,1]` num
  canvas `2W × H`; 1 teste novo.
- **`pedtint.rs:157`, `:255-330`** — `sample_direct` vira invólucro de `sample_direct_f(row, u)`; novo
  `bake_tint_3row_srgb` com LUT de 256 entradas por linha sobre `srgb_to_linear(G)`, lerp por
  `srgb_to_linear(R)` e `srgb_to_linear(B)` e saída sRGB (é o `PS_DeferredPedTextured_AlphaClipNC_Tint`
  do comentário); `is_neutral_greyscale_mask` implementa o gate de 95 %/±18; 1 teste novo com paleta de
  64×1 (cadeia metálica em G=235 cai em dourado `[212,170,50]`, não na cauda cinza).
- **`model_view.rs:954-1160`** — `bake_garment_decorations` ganha o mesmo unfold: `raw_maps` guarda os
  triângulos crus, `udim_unfold` decide `bw = 2w` (`:1040-1041`), o `UvMap` é montado no canvas dobrado,
  base/normal/MR são tileados (`:1071`, `:1093`, `:1117`), `uv0[0]` de todos os vértices dos materiais
  afetados é remapeado (`:1135-1141`) e a chave da imagem ganha `#udim2` (`:1136`).
- **`model_view.rs:9982-9985`** — novo `fx_export_preset(f)` = `f.preset.or_else(|| (algum sub ou
  colour).then_some(0))`, usado nas quatro chamadas de `export_load_shaped` (partes, standalone,
  `load_query_sel`); `:15439-15442` grava esse valor em `ExportOptions::part_presets` com o nome da peça
  em minúsculas, que é o que faz `has_outfit_style` enxergar o estilo do outfit. `stale_cloth` invalida o
  cache quando `part_preset.is_some()` e o `model.json` antigo tem `"cloth_skins`, ou quando há
  `ped_tint` sem `"palette"`/`shade_source`.
- **`model_view.rs:11076` (`colour_part`), `:11328-11370`** — `srgb_grey`: materiais não-`ped_shade`,
  não-MUV, não-pele, não-olho, sem chave `_tint_`/`_atint_`, cujo mip 0 é máscara neutra em greyscale; se
  `!generic && f.colour.is_none() && pal.is_some()`, cada mip é passado por `bake_tint_3row_srgb` e a chave
  ganha `#srgb_tint_<tint>`.
- **`render3d.rs:3418-3427`** — `retail_pbr_params` mapeia `ext.specular_factor` em
  `pbr2[2] = clamp(0.04 * sf, 0.001, 0.20)`, **só se `pbr2[2] == 0.0`**; teste novo com `sf = 0.579`
  (`specularfresnel = -0.421`) esperando `0.02316`.
- **`glb.rs:368-380`, `:438-447`** — `MaterialPbrExt.specular_factor` (entra em `is_empty`) e leitura de
  `KHR_materials_specular.specularFactor` com clamp `0..2`.
- **`shader.wgsl:1876-1879` e `gpu_rt.rs`** — `model_rt_env` troca o corte duro `rough >= 0.5` por
  `occ_w = smoothstep(0.25, 0.55, rough)` aplicado dentro do `mix` (`reflection_blocked(...) * occ_w`),
  nas duas cópias do shader (a WGSL e o patch de RT).

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#849` | gui: restore Rig, +Cloth, and +Hair .abc on the Model Viewer export bar | `merged_at` `2026-12-06T23:20:35Z`, squash, `merge_commit_sha` = `1b4f6eb48692bc58737cb60416aa03efbd9e0fa5` | Exactamente o patch da PR: `Loaded::is_outfit()`, `outfit_export_options_ui`, remoção do `ui.horizontal` interno dos dois combos, barra de exportação em `horizontal_wrapped` própria, `+Cloth`/`+Hair .abc` na Library, `loaded_drawable_name` recusando `"(outfit,"`, `drawable_ped_users_ui` saindo cedo, 1 teste novo e 2 ampliados. Verificado por SHA-256 do diff (igual ao da PR) |

O merge fechou a issue `#806` às `23:20:36Z` (`state_reason` `completed`) — a mesma que havia sido
reaberta às `22:20:58Z`. A `#833` segue aberta (e é a que a `#850` referencia).

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. `grep` de `1b4f6eb4` e `0d4bef61` em `catalogo/defeitos.csv` = 0 linhas; grep de
  `cloth_skins`, `specular`, `UDIM`, `decal`, `MUV` e `sRGB` no catálogo = 0 linhas cada. As 24 linhas
  `D-xx` do `SixNG` não têm entrada sobre tint MUV/tecido, `F0`, decal UDIM ou a barra de exportação. As
  vizinhas por assunto: `D-24` (cor de configuração tratada como linear quando é valor de display — é
  pintura de veículo, e o commit faz o oposto: decodifica sRGB **antes** da paleta) e `D-13` (tint de prop
  em shader de veículo); nenhuma é tocada. Os hashes de correção registrados seguem `b7fbe3a` (D-01) e
  `839e852` (D-03).
- **Abre defeito novo?** Não há entrada para criar. As leituras de diff que poderiam virar entrada estão
  na seção Confiança.

## Confiança

**Verificado pelo diff, pela árvore do head e pelos testes.** `compare/c2f586be...master` = `ahead_by` 1;
os metadados do commit e da PR vieram de `repos/.../commits/1b4f6eb4` e `repos/.../pulls/850` (+`/files`,
`/commits`, `/check-runs`); os dois diffs (`compare` do commit e `pulls/849`) foram baixados e comparados
por SHA-256 (iguais); o diff da `#850` foi baixado inteiro (63.048 bytes, 11 arquivos, os mesmos 11 de
`/files`) e lido; a árvore do head `0d4bef61` foi baixada por `codeload` (tarball de 4.299.469 bytes, somente leitura)
e as linhas citadas foram conferidas nela (`export.rs:707`, `:3212`, `:3526`, `:3676`, `:4423`, `:4531`,
`:4610`; `pedtint.rs:157`, `:255`, `:300`; `peddeco.rs:1818`, `:1846`, `:1853`; `fabric.rs:528`;
`matlib.rs:169`, `:171`; `model_view.rs:954`, `:1040`, `:1135`, `:8017`, `:9982`, `:11076`, `:11328`,
`:15439`; `render3d.rs:3421`; `shader.wgsl:1876`). Os eventos da `#806` (reabertura `22:20:58Z`, fechamento `23:20:36Z`) e da `#833`
(reabertura `22:20:57Z`) foram lidos de `issues/.../events`.

**Testes executados nesta execução:** na árvore do head `0d4bef61` (a da `#850`), `cargo test -p
sixng-core --lib` deu **710 passed / 0 failed / 7 ignored** (exit 0), com os três testes novos/estendidos
desta PR passando: `pedtint::tests::bake_tint_3row_srgb_decodes_srgb_before_palette_lookup_and_detects_greyscale`,
`peddeco::tests::negative_u_udim_unfolds_left_and_right_halves_without_mirroring` e
`matlib::tests::sub_surface_and_layer_mr_resolve_defaults_and_flags`.

**NAO VERIFICADO:** `cargo test --workspace` (só o `--lib` de `sixng-core` foi rodado; `sixng-gui` e
`sixng-cli` não), os checks de `macos-latest` e `windows-latest` da `#850` (seguiam `in_progress` às
`00:0xZ`), o E2E com `packs.rpf` real (denim mate, `cs_hitman#look=1`), o visual em RTX 4080 e o
comportamento do `KHR_materials_specular` em visualizadores de terceiros. O corpo da `#850` está
**truncado no próprio GitHub**: os 1.194 bytes terminam em "(baked MUV fabrics (" — os itens 3 e 4 do
resumo não são legíveis, então nada deles foi usado como fato. Também NAO VERIFICADO se a `#850` é de
fato a "PR 2/4" da `0.40.1` (só o texto do corpo diz).

**Observações de diff (leitura de código, não achados de catálogo):**

1. `specular_factor` devolve `clamp(1 + f, 0, 2)` e o valor vai **cru** para
   `KHR_materials_specular.specularFactor` (`export.rs:3214`). O schema do `KHR_materials_specular`
   declara `specularFactor` em `0..1`; com `specularfresnel = 1` o arquivo sai com `2.0`, fora da faixa.
   O visualizador interno contorna (`0.04 * sf` clampado em `0.001..0.20`), mas o GLB exportado não.
2. `render3d.rs:3421` só aplica o `specular_factor` quando `pbr2[2] == 0.0`: material que já tenha um
   `F0` definido por outro caminho ignora o valor do tecido em silêncio (sem log, sem teste desse caso).
3. `export.rs:3213` só grava a extensão **se ela ainda não existir**: se `apply_pbr_extensions` já criou
   `KHR_materials_specular` (por outro motivo), o `F0` do tecido é descartado.
4. `fx_export_preset` usa **`Some(0)` como sentinela** de "tem estilo de outfit", e esse `0` viaja em
   `ExportOptions::part_presets`. Hoje os dois consumidores se entendem (`build_drawable` filtra
   `p != 0`, `has_outfit_style` só checa presença), mas qualquer consumidor futuro do mapa lê `0` como
   preset real.
5. `has_negative_u_udim` devolve `false` se **qualquer** triângulo cruzar `u = 0` ou se algum vértice sair
   de `|u| <= 1.05` — nesse caso o mesh mantém as metades sobrepostas sob `REPEAT` e o defeito que a PR
   corrige continua, sem aviso no `model.json`.
6. `tile_image_2x_wide` duplica a base verbatim nas duas metades; um decal que devesse continuar pela
   costura `u = 0.5` do canvas novo não continua — cada metade recebe a própria cópia.
7. `keep_alpha` em `bake_ped_3row_diffuse_png` passou a incluir `alpha_range[0] < 250` **também** no
   caminho linear (`_tint_3row_…`), então máscaras lineares com alfa parcial mudam de nome de arquivo e de
   conteúdo nesta PR — mudança além do escopo "sRGB" do título.
8. `spec_is_drawable_muv_curvature` é uma closure de 8 linhas duplicada literalmente em duas funções
   (`export.rs:4423` e `:4600`).
9. `colour_part` só considera `srgb_grey` quando `!generic && f.colour.is_none() && pal.is_some()`; peça
   com cor plana ou genérica mantém a cadeia metálica cinza (o caso que a PR descreve é `f.colour` nulo).
10. `bake_tint_3row_srgb` com `rows[1] == rows[0]` não monta a segunda LUT (evita aplicar duas vezes a
    mesma linha); `rows[0] == 255` devolve a máscara intacta — coerente com `bake_tint_3row`.

## Estado após a execução

`last_commit` avança de `c2f586be` para **`1b4f6eb48692bc58737cb60416aa03efbd9e0fa5`** (1 de 1 commit
documentado; o teto de 40 não cortou, então não há `commit_cursor`/`head_at_run`). `last_run` avança para
**`2026-12-06T23:20:35Z`** (`mergedAt` da `#849`, o único merge da janela; a página de 100 fechadas por
`updated` desc termina em `2026-12-01T04:08:50Z`, abaixo do cursor anterior, e 1 merge = 1 commit).
`last_pr_number` avança de `849` para **`850`**, a PR aberta documentada.
