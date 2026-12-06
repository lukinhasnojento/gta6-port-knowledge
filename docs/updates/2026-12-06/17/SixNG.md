# holdmysocks/SixNG — atualização de 2026-12-06 17:00

## Resumo

Janela curta (11 min desde a execução das 16:00): **1 commit e 1 PR mesclada**, `#840` → `1b30a99b`, o
mesmo lote `fix(people)` que a hora anterior documentou como aberto. São cinco consertos de roupa,
rigging e textura de personagem (`dedupe_lod0`, íris de olho, cós de camisa `_tu_`, presets de acessório
entre camadas, cull de bota em calça de corte alternativo), com 5 testes novos. Zero PR aberta, zero hash
de catálogo.

## Commits novos (1)

`compare/fecdf487...master` = `ahead` (`ahead_by` 1, `behind_by` 0, `total_commits` 1). O teto de 40 não
foi alcançado.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `1b30a99b` | `Brandon Villar` | `fix(people): LOD0 dedupe, eye iris override, tucked waistband rig, Layer1 neckwear & boot cull clamp (#840)` | +797/−113 em 10 arquivos. **`sixng-core/src/outfit.rs`** (+72/−1): nova `dedupe_lod0(a: &ArchiveInfo, it)` — agrupa as entradas por nome e, quando um nome tem **mais de uma** cópia no arquivo, chama `rank_entries_lods(a, &copies)` e fica com a primeira colocada (LOD 0 real); nome de cópia única devolve a entrada sem I/O de arquivo. Quando o ranking volta vazio, cai em `max_by_key((e.usize, Reverse(e.off)))`. Nova `cull_footwear_masks(groups, layers)` — mede `footwear_top_z` como o **maior Z** (RAGE, Z para cima) de todas as posições dos grupos cujo `pedlook::slot_of(name) == "feet"` e, para cada grupo com `PartLayer.garment && !feet_masks.is_empty()`, monta um vetor `hide[256]` por `wardrobe::mask_has` e remove só o triângulo cujos **três** vértices estão mascarados **e** com `z <= footwear_top_z` (sem calçado medido, `is_none_or` libera o corte); devolve `(nome, triângulos escondidos)`. A chamada entra em `export_outfit_lod_complete_with_baked_skins` **antes** de `hide_inserts`, e o laço seguinte soma em `hidden_triangles` e recalcula `triangles`. **`sixng-core/src/bodyshape.rs`** (+386/−46): `Rig` ganha a fonte de controle `3`, que lê o mapa `floats` cru (`floats.get(&c.hash).unwrap_or(0.0)`); `preset_items_into` é refatorado numa closure `record_preset` e passa a aceitar também mapas PSO minúsculos `{"key": u32, "value": {"_struct": "890b5009"}}` e structs `890b5009` soltos identificados pelo próprio hash `f49f3525`, com `Type` lido por nome **ou** pelo campo hash; nova `rig_floats_for_presets(game_root, preset_hashes)` (último preset vence, valor não finito descartado, zero filtrado). `garment_chain_full(bones, rigs, inputs, own)` substitui o miolo de `garment_chain`: quando um rig escreve um osso do **esqueleto compartilhado** (`self.by_hash`), a escrita vai para `shared_locals` e, se `bones.len() == self.locals.len()` e todo osso tiver `bind_matrix`, o método remonta as matrizes modelo com recomposição por `parent`/`attached` e as devolve junto com as matrizes `own`; `FB_Earring_L_Root`/`FB_Earring_R_Root` são reparentados a `BM_Head` (offset derivado das binds) quando `BM_Head` vem antes e compartilha o pai. `garment_chain` vira um invólucro com `bones = &[]` e devolve só a segunda metade. `select_garment_rig_paths` passa a excluir do grupo `identity` e do ramo `acc_only` todo rig cujo caminho contenha `LOD1_`, `LOD2_` ou `LOD3_` (antes só `LOD2_` em `acc_only`). Novas `hips_waistband_rig_path(female)` e `ensure_lower_surface_source(paths, has_l01, female)`, que **prepend** `HipsWaistband_Lower_GarmentSurface_<Female\|Male>` quando o esqueleto próprio tem osso `GM_L01_*` e nenhum caminho já é `*_Lower_GarmentSurface_*` (ou termina em `/GarmentSurfaceMale\|Female`); `garment_rigs_for` continua com a assinatura antiga e delega para a nova `garment_rigs_for_skeleton(game_root, name, own_bones)`. Novas `outfit_accessory_controls_from` (função pura), `outfit_accessory_controls(game_root, names, state_presets, state_guids)` e `drawable_uses_extra_controls`: a primeira resolve presets em três níveis de precedência — `20e0f6ed` do nome do drawable (com troca `_cull_NN` ↔ `_full`), GUIDs de deform asset do estado **em ordem reversa** e `PropertyTags[PROP_RIG_PRESETS]` do estado por último — e só emite hashes que estejam em `allowed_inputs` e com valor finito diferente de zero; a segunda monta `allowed_inputs` a partir dos `inputs` dos rigs `Accessory_Shapes` dos drawables vestidos, **excluindo** os hashes de `CONTROLS` (sliders de corpo), e devolve vazio se o estado não trouxer preset nem GUID; a terceira responde se um drawable consome algum desses controles. **`sixng-core/src/export.rs`** (+55/−11): `PartLayer` ganha `feet_masks: Vec<String>` com `#[serde(default)]`; nova `should_apply_part_skin(drawable_name, shader_hash, has_albedo)` — `true` quando não há albedo, e também quando o nome do drawable contém `_eyes` **e** o shader é de olho (`skinspec::is_eye_shader`), o que deixa o `part_skins` do guarda-roupa sobrescrever a íris padrão sem tocar em córnea/menisco; `head_skin_shaders` passa a usar essa closure tanto para decidir se há o que assar quanto no laço que troca `ALBEDO_PARAMS`. `ped_skin` reescreve a decisão de rodar a cadeia de garment: `has_garment_helpers` = osso raiz do esqueleto da parte com `parent_hash`; os rigs de garment são carregados com `garment_rigs_for_skeleton` **só quando `!child`**; `run_garment_chain = !child && ((body_ran && (helpers || rigs.carregados)) \|\| garment_uses_inputs)`; quando roda com rigs, chama `garment_chain_full(&p.bones, …)`, injeta as matrizes compartilhadas nas poses das juntas e drena os caminhos para `out.garment_rigs`; sem rigs mas com helpers, mantém o fallback `get_garment`. **`sixng-core/src/pedlook.rs`** (+53/−17): `LookPart` ganha `rig_presets`/`rig_asset_guids` (hex, `skip_serializing_if` vazio) e nova `hidden_masks_for_lod_split(parts, i, lod)` devolve `(cross_other, cross_feet, self_masks)` separando as máscaras cruzadas pela `slot == "feet"` da parte que as oferece, tanto em `hides` quanto em `hides_sub`; `hidden_masks_for_lod` concatena de volta, preservando os chamadores antigos. **`sixng-core/src/wardrobe.rs`** (+72/−1): `Part` ganha os mesmos dois campos; `variations` coleta, por item da cadeia, `PropertyTags[0x179c8d5c]` (array de `{Key, Item[]}`, itens convertidos em hex de 8 dígitos e deduplicados) e `Asset.b70a22c1[0x46e1a048].AssetName` (hex, descartando GUID todo zero), escolhendo o estado `StateName == want_state` ou o primeiro, e **herdando do estado base** quando o escolhido não trouxe nada e tanto `PropertyTags` quanto `b70a22c1` estão vazios. **`sixng-cli/src/main.rs`** (+28/−6): as três chamadas de `outfit::dedupe` viram `dedupe_lod0(&a, …)`; `PartLayer` passa a ser construído com `feet_masks: Vec::new()`; novo bloco depois de `eo.part_layers` que, quando `!animal && !hide_parts.is_empty()`, junta `rig_presets`/`rig_asset_guids` das partes e chama `bodyshape::outfit_accessory_controls`, empurrando os controles para `eo.body_shape` sem sobrescrever chave existente; o laço de LOD limpa `feet_masks` de todas as partes a cada nível, chama `hidden_masks_for_lod_split` e, se a parte é garment e o calçado ofereceu máscara, guarda em `pl.feet_masks` em vez de somar em `own`. **`sixng-gui/src/model_view.rs`** (+65/−30): `PartFx` ganha `feet`, `rig_presets` e `rig_asset_guids`; `extra_controls` passa a ser `head_mouth_teeth_controls` + `outfit_accessory_controls` (o primeiro vence no choque de chave); o ramo de corpo neutro deixa de tratar só dentes e passa a reexportar qualquer parte que use os controles extras (`drawable_uses_extra_controls`), e aplica a pose também quando a malha é skinned, não só `f.skeletal`; `footwear_top_y` é o maior Y (viewer, Y para cima) das malhas de `feet`; a coleta de máscaras cruzadas separa `masks_feet` quando `!is_skin && f.feet` e o predicado de remoção de triângulo passa a exigir, para as máscaras de calçado, `v.pos[1] <= footwear_top_y`; `load_query_sel` usa `dedupe_lod0` nas duas buscas e casa a opção por `off` **ou** por nome (case-insensitive), atualizando `x.off`/`x.id` no acerto. **`sixng-core/src/hairexport.rs`** (+2), **`hairtone.rs`** (+2) e **`pedset.rs`** (+1/−1): só fixtures de teste ganhando `rig_presets: vec![]` e `rig_asset_guids: vec![]`. Cinco testes novos: `ensure_lower_surface_source_prepends_hips_waistband_only_when_needed`, `preset_items_into_parses_lowercase_map_and_type_field`, `outfit_accessory_controls_resolves_state_and_deform_asset_presets`, `should_apply_part_skin_overrides_eye_shader_only` e `cull_footwear_masks_clamps_above_boot_rim`. |

## Pull requests abertos (0)

Nenhuma. A lista `state=open` do repositório devolve 0 PRs; a única aberta na hora anterior (`#840`) foi
mesclada.

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#840` | `fix(people): LOD0 dedupe, eye iris override, tucked waistband rig, Layer1 neckwear & boot cull clamp` | `1b30a99b`, `merged_at` `2026-12-06T17:04:39Z` | Squash de 1 commit, `merge_commit_sha` igual ao SHA do head, base `master`, `+797/−113` em 10 arquivos — os mesmos números e a mesma lista de arquivos que a PR tinha às 16:00 (com `head` `6b90cf88`). Os cinco itens que o corpo promete aparecem no diff: (1) `dedupe_lod0` chamando `rank_entries_lods` só em nome com mais de uma cópia; (2) `should_apply_part_skin` deixando `part_skins` sobrescrever a íris em `ped_standard_eye*`; (3) `ensure_lower_surface_source` + `HipsWaistband_Lower_GarmentSurface_<F\|M>` para top `_tu_` com `GM_L01_*`; (4) leitura de `PROP_RIG_PRESETS`/`b70a22c1[0x46e1a048]`/PSO `890b5009` e aplicação do menor para o maior; (5) `hidden_masks_for_lod_split` + `cull_footwear_masks` prendendo a máscara de calçado à borda da bota. Os 5 testes anunciados existem no diff com esses nomes. **Diferenças entre o que o corpo diz e o que o diff faz:** o corpo afirma que `outfit::dedupe` escolhia a cópia errada pelo tamanho empacotado; o novo `dedupe_lod0` mantém exatamente esse critério (`max_by_key((usize, Reverse(off)))`) como *fallback* quando `rank_entries_lods` volta vazio, então o caso só está corrigido quando o ranking funciona. O corpo também diz que a filtragem de rigs `LOD1_/LOD2_/LOD3_` vale para “LOD 0 chains”, mas o diff a aplica em `select_garment_rig_paths`, que é a função de seleção usada por todos os chamadores. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash. `1b30a99b` não aparece nas 24 linhas do `SixNG` em
  `catalogo/defeitos.csv`; seguem `b7fbe3a` (D-01) e `839e852` (D-03) como hashes de correção.
- **Vizinho declarado: D-04** (“modelo antigo exibido sob o nome novo, corrida de carregamento
  assíncrono”). A `#840` mexe em **seleção de entrada de arquivo** (`dedupe_lod0`), não em carregamento
  assíncrono, e o diff não toca em cache, thread ou ordem de conclusão; a linha do D-04 continua sem
  correção registrada. É vizinhança de área (qual cópia de um drawable é exibida), não fechamento.
- **D-02** (TOC do RPF9 nunca lido) não é tocado: `dedupe_lod0` recebe `&ArchiveInfo` e ranqueia por
  geometria por LOD, sem ler TOC.
- **Abre defeito novo?** Nenhum fechado por inspeção. Observações de diff, sem juízo de gravidade:
  (a) `dedupe_lod0` reintroduz o critério de tamanho empacotado quando o ranking de LOD falha — é o
  próprio defeito que a PR diz corrigir, preservado como *fallback* e sem teste que o exercite;
  (b) `cull_footwear_masks` usa o **maior Z de todo calçado do outfit** como borda: numa combinação de
  bota alta com sapato baixo, as máscaras do sapato passam a valer até o cano da bota, ou seja, o cull
  fica mais frouxo do que o roubo específico daquele calçado;
  (c) as matrizes de esqueleto compartilhado de `garment_chain_full` só são produzidas quando
  `bones.len() == self.locals.len()` e todos os ossos têm `bind_matrix`; fora disso, a escrita num osso
  compartilhado (por exemplo `MH_Necklace_*`) fica em `locals` e não chega ao chamador — e
  `garment_chain`, que ainda é a API usada fora de `ped_skin`, passa `bones = &[]` e portanto nunca a vê;
  (d) o reparent de brinco (`FB_Earring_*` → `BM_Head`) grava `attached` e o laço usa
  `attached.get(&i).unwrap_or(shared_locals[i])`, de modo que a rotação que o rig escreveu naquele osso é
  **descartada** em favor do offset de bind quando o reparent acontece;
  (e) `outfit_accessory_controls_from` filtra `v != 0.0` **depois** de resolver precedência, então um
  preset de precedência maior que zera um input não desliga o valor do preset menor: o controle
  simplesmente não é emitido e o rig volta ao próprio default;
  (f) a herança de estado em `wardrobe.rs` só acontece quando `PropertyTags` **e** `b70a22c1` do estado
  escolhido estão vazios; um stub de override que carregue uma tag qualquer (fora de
  `PROP_RIG_PRESETS`) perde os presets do estado base;
  (g) a exclusão de `LOD1_/LOD2_/LOD3_` em `select_garment_rig_paths` é global, inclusive no grupo
  `identity`: um drawable cujo único rig de shaping tenha esse token no caminho perde o rig;
  (h) em `main.rs` o bloco de controls de acessório é gated por `!animal && !hide_parts.is_empty()` —
  ped animal e outfit sem `hide_parts` não recebem preset de acessório;
  (i) em `garment_chain_full` o `locals.insert(c.hash, shared_locals[bi])` aparece duplicado dentro do
  mesmo ramo (duas instruções idênticas, inofensivas).

## Confiança

Verificado pela API e pelo diff: `compare/fecdf487...master` = `ahead` (`ahead_by` 1, `behind_by` 0,
`total_commits` 1) com head `1b30a99bc8a8514eb23ffcb27d0623ff0aeb718b` (`commit.committer.date`
`2026-12-06T17:04:38Z`); `default_branch` = `master`; `pushed_at` `2026-12-06T17:04:40Z` e `updated_at`
`2026-12-06T15:08:40Z`; a PR `#840` (`merged_at` `2026-12-06T17:04:39Z`, `merge_commit_sha` igual ao SHA
do head, `+797/−113`, 10 arquivos, corpo integral, 1 commit); a lista de abertas (0) e a de issues
(só `#833`, de `2026-12-06T12:31:37Z`); e **todos os hunks** do commit, arquivo por arquivo
(`main.rs`, `bodyshape.rs`, `export.rs`, `hairexport.rs`, `hairtone.rs`, `outfit.rs`, `pedlook.rs`,
`pedset.rs`, `wardrobe.rs`, `model_view.rs`), mais os nomes dos 5 testes.

Não verificado: não rodei `cargo test`, `cargo build` nem `python scripts/check_metal_rust_pin.py`; as
contagens do corpo da PR (`sixng-core` 705, `sixng-gui` 165, `sixng-cli` 9 aprovados) e a verificação
visual em 8 capturas headless são **NAO VERIFICADO**. Não comparei byte a byte o diff do head da PR
(`6b90cf88`) com o diff do squash: a igualdade é de estatística e de lista de arquivos, não de conteúdo.
Não sei, por leitura de diff, se o reparent de brinco e o `garment_chain_full` produzem o resultado
visual que o corpo descreve — o caminho de dados foi lido, a saída renderizada não.

Reconciliação de contagem: **1 commit = 1 PR mesclada**, squash de um commit com `merge_commit_sha`
igual ao SHA do head; na janela desde `2026-12-06T15:02:15Z` a primeira página de 100 fechadas (que
termina em `2026-12-01T03:04:16Z`) devolveu exatamente `#840`, batendo com o `compare`. A tabela de
pistas do procedimento continua inexistente (critério 3 não avaliável, trigésima execução).
