# holdmysocks/SixNG — atualização de 2026-12-07 01:00

## Resumo

Um commit e um merge nesta janela: `9328b03b`, o squash da `#850` (`merged_at`
`2026-12-07T00:22:58Z`), cujo diff é **byte-idêntico** ao da PR que a hora 00:00 já documentou aberta
(mesmo SHA-256) — o squash não reescreveu nada. Nasce uma PR aberta, a `#851` (`8af71d9f`, `+361/-70`
em 6 arquivos, `Refs #833`), que ataca quatro regressões de clipping de acessório de personagem:
deformação Layer-2 de cinto/coldre, herança do rig de `GarmentSurface` da peça Layer-1 para acessórios
sem `PROP_RIGSETS` (crachás, gravatas), detecção de canais escalares type-3 de `bone_in`, e isolamento
do preset de rig do estado ativo na cadeia de guarda-roupa. Nada no catálogo.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `9328b03b4146d3f827c998d42cadee5a8504ae60` | holdmysocks | `shaders: fix MUV cloth_skins hijack, specularfresnel F0, sRGB 3-row tint, and UDIM hat decals (#850)` (`2026-12-07T00:22:57Z`, +548/-69 em 11 arquivos: `sixng-core/{export,fabric,matlib,peddeco,pedtint}.rs`, `sixng-gui/{fabric,glb,gpu_rt,model_view,render3d}.rs` e `shader.wgsl`) | É exatamente o patch da `#850` que a hora 00:00 leu pelo diff: closure `spec_is_drawable_muv_curvature` impede gravar `muv_pbr_spec` quando o `speculartex` é a curvatura MUV não-placeholder do próprio drawable; `has_outfit_style` (presets/colours/flat/ped_tints) desliga o fallback standalone de `cloth_skins`; `ShaderTextures.muv_specular_factor` emite `KHR_materials_specular.specularFactor` de `fabric::specular_factor = clamp(1 + specularfresnel, 0, 2)` e `tilesheen`; `bake_tint_3row_srgb` + `is_neutral_greyscale_mask` (95 % dos texels opacos em ±18, média de G 16–245) decodifica sRGB antes da paleta; `has_negative_u_udim`/`unfold_udim_u`/`tile_image_2x_wide` dobram o `uv0` UDIM em canvas `2W` e tileiam base/normal/MR; `model_rt_env` troca `rough >= 0.5` por `smoothstep(0.25, 0.55, rough)`. A descrição linha a linha está em `docs/updates/2026-12-07/00/SixNG.md` |

**O commit é o mesmo conteúdo que a PR prometia.** O diff de `compare/1b4f6eb4...9328b03b` e o diff de
`pulls/850` (`Accept: application/vnd.github.v3.diff`) dão o mesmo SHA-256
`ccf26eecf0c1c1933d86fcf734107117499db471c398018c47dc3591e50013b9` (60.673 bytes). O head da PR na hora
00:00 era `0d4bef61`; o squash preservou o patch inteiro. Os 11 arquivos e `+548/-69` batem entre commit,
PR e `/files`.

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#851` | Fix accessory garment-rig deformation and active-state preset isolation | head `8af71d9f7067a4f25bb96069af775a519608f61a` (commit `2026-12-07T01:03:13Z`), `created_at` `2026-12-07T01:03:33Z`, `updated_at` `01:04:07Z`, base `9328b03b`, não draft, **+361/-70 em 6 arquivos**, `mergeable_state` `blocked`, os 3 checks (`ubuntu-latest`, `macos-latest`, `windows-latest`) **`in_progress`**, 1 commit, corpo diz `SIX-253` e `Refs #833` | Não — `8af71d9f` não está em `catalogo/defeitos.csv`; nenhuma `D-xx` do repositório trata de rig de acessório, `GarmentSurface`/`BaseDeformation` ou preset de estado de guarda-roupa |

Pelo diff (não pela mensagem):

- **`sixng-core/src/bodyshape.rs:1744-1748`** — o filtro que descartava todo rig `*BaseDeformation*` do
  grupo `deformation*` ganha uma exceção: `layer2_surface_base = e.rig.contains("Garment_BaseDeformation")
  && (e.rig.contains("Upper02") || e.rig.contains("Lower02"))`. Os demais `BaseDeformation` (poses e
  attachments de runtime, ex. `GunAttach_Holsters_*`) continuam descartados. **`:1762`** inclui
  `layer2_surface_base` na condição de `picks`, então o `0x24`/`0x25` de
  `RegularUpper02Waist_CullVolumes_Garment_BaseDeformation_*` entra na cadeia e propaga o `GM_U01_*`
  posado para `GM_U02_*` antes dos `Accessory_Shapes` de coldre/cinto Layer-2.
- **`bodyshape.rs:1853-1900`** — nova `garment_rigs_for_skeleton_with_fallback(game_root, drawable_name,
  own_bones, upper_source, lower_source)`: chama `garment_rigs_for_skeleton` e **sai cedo** se ele já
  devolveu algo ou se `own_bones` está vazio; escolhe `upper_source` quando o esqueleto tem algum
  `GM_U01_*`, senão `lower_source` quando tem `GM_L01_*`; recusa fonte vazia ou igual (case-insensitive)
  ao próprio nome; resolve os hashes por `garment_rig_hashes` (que já funde o `_full` gêmeo do `_cull_NN`),
  passa por `select_garment_rig_paths`, **filtra fora qualquer caminho que contenha `"Cull"`** (`:1884`),
  prepende a superfície genérica por `ensure_lower_surface_source` e devolve `(path, &Rig)` por
  `get_rig_by_path`.
- **`bodyshape.rs:1904-1921`** — `outfit_layer_rig_sources(parts: &[(&str, &str)])` devolve
  `(upper, lower)`: `upper` = primeira peça de slot `top` válida, senão a primeira `full`; `lower` =
  primeira `bottom` válida, senão a primeira `full`. `valid` recusa nome vazio, que contenha `_nude_` ou
  que comece em `head_`. É o que liga um crachá/gravata sem rigset próprio ao rig da camisa/calça vestida.
- **`bodyshape.rs:1924-1927`** — `rig_uses_inputs(rig, inputs)` = alguma chave de `rig.inputs` presente
  **ou** algum canal de `bone_in` com `t == 3` (escalar) cujo `hash` esteja em `inputs`.
- **`bodyshape.rs` (`outfit_accessory_controls`, hunk `-2098,7 +2192,7` e `+2201,5`)** — o filtro de
  caminhos passa a aceitar `Accessory_BaseDeformation` além de `Accessory_Shapes`, e os hashes de canais
  `bone_in` type-3 que não são de body-shape (`!body_hashes.contains`) entram em `allowed`.
  **`:2229`** `drawable_uses_extra_controls` passa a usar `rig_uses_inputs`.
- **`sixng-core/src/export.rs:574-590`** — `PartLayer` ganha `rig_source_upper`/`rig_source_lower`
  (`Option<String>`, `serde(default, skip_serializing_if = "Option::is_none")`).
  **`:4895-4905`** — `ped_skin` busca a camada por `dname.to_ascii_lowercase()`, repassa as duas fontes a
  `garment_rigs_for_skeleton_with_fallback` e calcula `garment_uses_inputs` com `rig_uses_inputs`.
- **`sixng-core/src/wardrobe.rs:545-604`** — o bloco de herança de estado é extraído para
  `chain_state_rigs(chain, want_state)`: **passada 1** varre a cadeia inteira atrás de
  `StateName == want_state` (só se `want_state != 0`) e coleta `PROP_RIG_PRESETS` (`0x3297_830d`,
  chave `0x179c8d5c`) e GUIDs de deform (`b70a22c1`, chave `0x46e1a048`, campo `AssetName`); **passada 2**
  só roda se as **duas** listas ficaram vazias e então coleta o estado base (`st.first()`) de cada item da
  cadeia. Antes, a escolha era `find(state)` ou `st.first()` **por item**, com herança do base sempre que
  aquele item estivesse vazio — era assim que o estado padrão do template pai (ex. "tucked-under") vazava
  o preset para o estado ativo do filho (ex. "over-collar").
- **`sixng-cli/src/main.rs:2726`** — a montagem de `PartLayer` dos fatos de camada passa a usar
  `..Default::default()`. **`:2927-2942`** — bloco novo (só em `!animal`): monta `(slot, nome)` de `sel`
  por `pedlook::slot_of`, chama `outfit_layer_rig_sources` e, se houver fonte, grava
  `rig_source_upper/lower` em `layers` para **todas** as peças selecionadas.
- **`sixng-gui/src/model_view.rs:10048-10057`** — `load_parts` calcula as fontes uma vez a partir de
  `parts` e as repassa às duas chamadas de `export_load_shaped` (`:10068` e `:10108`); `load_query_sel`
  (`:13411`) e `export_load_skin` (`:10135`) passam `(None, None)`. **`:15334`** — `export_load_shaped`
  ganha o 11º parâmetro `layer_rig_sources`; **`:15455-15472`** cria a entrada de `part_layers` daquela peça
  com `rig_source_upper/lower` e o resto em `Default`.
- **Testes novos:** 3 em `bodyshape.rs` (`select_garment_rig_paths_keeps_layer2_upper02_base_deformation_only`,
  `outfit_layer_rig_sources_picks_layer1_top_and_bottom`, `rig_uses_inputs_detects_type3_scalar_bone_in_channel`)
  e 1 em `wardrobe.rs` (`active_state_deform_asset_does_not_leak_parent_default_state_preset`); 2 fixtures de
  `outfit.rs` foram atualizadas com `..Default::default()`.

O primeiro teste é o que fixa a mudança de seleção: com um rigset sintético que tem
`AbdomenFront_Upper_GarmentSurface`, `RegularUpper02Waist_CullVolumes_Garment_BaseDeformation`,
`Test_Holsters_Accessory_Shapes`, `GunAttach_Holsters_Accessory_BaseDeformation` e
`Test_Holsters_Accessory_PoseDeformation`, `select_garment_rig_paths` devolve exatamente os três primeiros
— o `GunAttach_*_BaseDeformation` e o `PoseDeformation` seguem fora.

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#850` | shaders: fix MUV cloth_skins hijack, specularfresnel F0, sRGB 3-row tint, and UDIM hat decals | `merged_at` `2026-12-07T00:22:58Z` (`closed_at` `00:22:58Z`), squash, `merge_commit_sha` = `9328b03b4146d3f827c998d42cadee5a8504ae60` | Exatamente o patch da PR: `muv_pbr_spec` bloqueado quando o specular é a curvatura MUV do drawable, `has_outfit_style` desligando o fallback standalone de `cloth_skins`, `KHR_materials_specular.specularFactor` do `F0` de tecido, tint sRGB de 3 linhas com gate de máscara neutra, e `uv0` UDIM dobrado em canvas 2W nos dois caminhos de decal. Verificado por SHA-256 do diff (igual ao da PR) e por `+548/-69`/11 arquivos |

O merge **não** fechou issue: `#833` continua aberta (é a que a `#851` referencia) e `#811` também.
Nenhuma issue nova na janela; a `#851` é a terceira PR/issue aberta do repositório.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. `grep` de `9328b03b` e `8af71d9f` em `catalogo/defeitos.csv` = **0 linhas**. As 24
  linhas `D-xx` do `SixNG` não têm entrada sobre rig de acessório, `Garment_BaseDeformation`, herança de
  `GM_U01_*`/`GM_L01_*` ou preset de estado de guarda-roupa. A única linha que casa a palavra "preset" é
  `D-08` (tabela de preset BCPack/BC6H — textura), assunto alheio. Vizinhas por assunto: `D-04` (modelo
  antigo exibido sob o nome novo, corrida de carregamento) e `D-01` (recurso RAGE dividido em duas
  entradas de índice) — nenhuma tocada. Os hashes de correção registrados seguem `b7fbe3a` (D-01) e
  `839e852` (D-03).
- **Abre defeito novo?** Não há entrada para criar. As leituras de diff que poderiam virar entrada estão
  na seção Confiança.

## Confiança

**Verificado pelo diff, pela árvore do head e pelos metadados.** `compare/1b4f6eb4...master` = `ahead_by`
1; commit e PR lidos de `repos/.../commits/9328b03b`, `repos/.../pulls/850` e `repos/.../pulls/851`
(+`/files`, `/commits`, `/check-runs`); os dois diffs da `#850` (compare e `pulls/850`) foram baixados e
comparados por SHA-256 (iguais); o diff da `#851` foi baixado inteiro (34.748 bytes, 626 linhas) e lido; a
árvore do head `8af71d9f` foi baixada por `codeload` (tarball de 4.303.432 bytes, somente leitura) e as
linhas citadas foram conferidas nela (`bodyshape.rs:1744`, `:1746`, `:1762`, `:1853`, `:1884`, `:1904`,
`:1924`; `export.rs:574`, `:4895-4905`; `wardrobe.rs:545`, `:589`, `:597`; `model_view.rs:10048`, `:15334`,
`:15461`; `main.rs:2726`, `:2927`; `outfit.rs:1293-1404`).

**Testes executados nesta execução:** na árvore do head `8af71d9f` (a da `#851`), `cargo test -p
sixng-core --lib` deu **714 passed / 0 failed / 7 ignored** (721 no total, exit 0), e os quatro testes
novos passam isolados (`select_garment_rig_paths_keeps_layer2_upper02_base_deformation_only`,
`outfit_layer_rig_sources_picks_layer1_top_and_bottom`, `rig_uses_inputs_detects_type3_scalar_bone_in_channel`,
`active_state_deform_asset_does_not_leak_parent_default_state_preset` — 1 passed cada, 720 filtrados).
O corpo da PR diz "sixng-core: 721 passed"; a medição é 714 passed **+ 7 ignored** = 721, ou seja o corpo
conta os ignorados como passes.

**NAO VERIFICADO:** `cargo test --workspace` (só o `--lib` de `sixng-core` foi rodado; `sixng-gui` e
`sixng-cli` não), `check_metal_rust_pin.py`, o E2E com `packs.rpf` real
(cinto sobre calça cargo, crachá sobre camisa, gravata sobre camisa social, corrente sobre gola alta), a
verificação visual em GPU que o corpo da PR alega, e os checks de `windows-latest`/`macos-latest` da
`#851` (seguiam `in_progress` às `01:0xZ`).

**Observações de diff (leitura de código, não achados de catálogo):**

1. `garment_rigs_for_skeleton_with_fallback` filtra `!p.contains("Cull")` (`bodyshape.rs:1884`). O rig que a
   mudança 1 autoriza se chama justamente `..._CullVolumes_Garment_BaseDeformation_...`, então essa classe
   nunca entra na cadeia herdada por acessório sem rigset: as duas metades da PR se excluem para ela.
2. `outfit_layer_rig_sources` pega a **primeira** peça `top` e a **primeira** `bottom` na ordem em que as
   peças aparecem em `sel`/`parts` — sem olhar camada, prioridade ou `hides`. Com jaqueta e camisa ambas de
   slot `top`, qual rig é herdado depende da ordem de seleção (o teste só cobre uma peça por slot).
3. Um outfit `full` vira ao mesmo tempo `upper` e `lower`; a mesma cadeia é herdada duas vezes, sem
   distinção entre metade de cima e de baixo.
4. `has_u01` tem prioridade sobre `has_l01`: esqueleto de acessório com os dois grupos de helper bones só
   herda a cadeia de cima, nunca a de baixo (sem teste desse caso).
5. `chain_state_rigs` roda a passada 2 só quando **as duas** listas saíram vazias. Antes, cada item da
   cadeia que estivesse com o estado ativo vazio contribuía com o próprio estado base. Agora, se um item
   qualquer fornecer um preset no estado ativo, os GUIDs de deform que só existem no estado base dos
   **outros** itens deixam de ser coletados — mudança além do "não vazar preset do pai" que o título
   descreve, e o teste novo não cobre esse caso (ele cobre "filho com GUID próprio + pai com preset" e
   "estado vazio").
6. `chain_state_rigs` só faz a passada exata quando `want_state != 0`; com `want_state == 0` o código pula
   direto para os estados base. Só muda algo se existir um estado nomeado `0`, o que não foi verificado.
7. No CLI, os fatos de camada são gravados sob a chave do **gêmeo** cull
   (`twins.get(&p.drawable).unwrap_or(&p.drawable)`, `main.rs:2726`), enquanto as fontes de rig entram sob
   o **nome cru da entrada** (`dname.to_ascii_lowercase()`, `:2937`). Para uma peça `_cull_NN` passam a
   existir duas `PartLayer` para o mesmo drawable: a completa, sob a chave do gêmeo, e a de rig, sob o nome
   cru. Hoje só `ped_skin` lê `rig_source_*` e ele busca pelo nome cru, então o split é inócuo — mas quem
   ler `layer`/`garment`/`hides` pela chave crua recebe os defaults.
8. No caminho da GUI, `export_load_shaped` cria entrada de `part_layers` para **toda** peça do outfit com
   tudo em `Default` menos as fontes de rig. Isso não mexe em `cull_footwear_masks` (exige `garment` e
   `feet_masks` não vazio) nem em `hide_inserts` (exige `insert`), verificado em `outfit.rs:1293-1404` —
   mas a entrada passa a existir onde antes não havia nenhuma.
9. A recusa de fonte compara só com o nome exato (`!s.eq_ignore_ascii_case(drawable_name)`): o gêmeo cull do
   próprio drawable não é recusado, então um acessório pode herdar a cadeia de si mesmo na variante `_full`.
10. `garment_rigs_for_skeleton_with_fallback` devolve `Ok(own_rigs)` quando `own_bones.is_empty()`; chamador
    que não passe esqueleto nunca recebe a cadeia herdada.

## Estado após a execução

`last_commit` avança de `1b4f6eb4` para **`9328b03b4146d3f827c998d42cadee5a8504ae60`** (1 de 1 commit
documentado; o teto de 40 não cortou, então não há `commit_cursor`/`head_at_run`). `last_run` avança para
**`2026-12-07T00:22:58Z`** (`mergedAt` da `#850`, o único merge da janela; a página de 100 fechadas por
`updated` desc termina em `2026-12-01T16:18:56Z`, abaixo do cursor anterior, e 1 merge = 1 commit).
`last_pr_number` avança de `850` para **`851`**, a PR aberta documentada.
