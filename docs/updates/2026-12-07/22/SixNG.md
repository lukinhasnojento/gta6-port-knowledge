# holdmysocks/SixNG — atualização de 2026-12-07 22:00

## Resumo

Cinco commits e cinco PRs mescladas desde o cursor `ba3b9baa` (14:20:17Z): o `--rig clean` entrou no
`outfit.rs`, na GUI do Model Viewer e no script `blender_simplify_armature.py` (`#864`, `#862`); um
script novo de constraints de Blender foi adicionado (`#862`) e depois reescrito para detectar o eixo de
torção e orbitar em torno do centro da junta (`#867`); a `#865` trocou o bake de tecido com recorte por
um tile direto em `TEXCOORD_1` e priorizou triângulos mapeados em UV1 sobre a faixa de cintura não
dividida. Uma PR segue aberta (`#868`, `BM_*_Trapezius` no `--rig helpers`). O head mudou **durante a
coleta**: `803e63cf` (`19:32:48Z`) era o topo ao começar; a `#867` foi mesclada às `22:11:38Z` e o head
passou a `76d90bf7` (`22:11:37Z`), que é o cursor gravado.

## Commits novos (5)

`compare/ba3b9baa...master` = `ahead` (`ahead_by` 5, `behind_by` 0, `total_commits` 5). Todos os cinco
são squash de PR, pai único, e batem 1:1 com os `merge_commit_sha` das cinco PRs.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `5c25d01c` | holdmysocks | Expand --rig helpers bend-joint GM volume helpers and add --rig clean mode (#864) — `2026-12-07T18:37:49Z`, **+358/-31** em 3 arquivos | `outfit.rs` (+329/-21): `is_gm_joint_volume_bone` deixa de ser `GM_*` com `_Elbow`/`_Knee` e passa a aceitar nove tokens (`_Elbow`, `_Knee`, `_Thigh01`, `_ThighButt`, `_Pelvis`, `_Delt`, `_Armpit`, `_Trap`, `_UpperArm01`) e a recusar qualquer `GM_CULL_*`; entra `RigMode::Clean` com aliases `clean`/`raw-clean`/`raw_clean`/`native-clean`/`native_clean` e `as_str() == "clean"`; `is_clean_native_bone` mantém `SKEL_`/`BM_`/`GM_`/`MH_`/`RB_`/`FB_`/`SEC_`/`EarRig_`/`EarJaw_`/`FACIAL_`; `clean_rig()` monta `skinned[old_n]` varrendo `p.joints`/`p.weights` (com peso default `[255,0,0,0]` quando `weights` é `None`) e `joints1`/`weights1`, marca `keep` para osso nativo **ou** esquiado, fecha a cadeia de ancestrais, remapeia índices em `JOINTS_0`/`JOINTS_1` com `old_to_new[..].unwrap_or(0)` e grava `bind`/`pose` intactos — nenhuma posição, normal ou morph é tocado; retorna `SimpleRigReport { baked_body_shape: false, baked_head_skin_*: None, baked_skin_by_hash_rage: vazio }`. `simplify_rig_with` desvia para `clean_rig` antes de qualquer bake, e o caminho de exportação de outfit passa a incluir `Clean`. GUI (+20/-3): quarta entrada `Clean (no clutter)` no combo `Rig:`, largura 118→126 px, hover próprio e `--rig clean` encaminhado em `outfit_export` **e** `build_clip_export_for_loaded`. CLI (+9/-7): texto de ajuda do `--rig`. Testes: `baked_helpers_keeps_active_thigh_pelvis_shoulder_gm_and_excludes_gm_cull` (11 ossos mantidos, `GM_CULL_*` e duplicata `.5` fora) e `clean_rig_prunes_unskinned_gameplay_clutter_without_baking_geometry_or_morph_bones` (12→9 ossos, `PH_`/`OH_`/`HH_` descartados, `Watch_Root` mantido só como ancestral, posições/morphs/pesos idênticos, `BM_Head` com `pose` preservado); 1 teste de GUI confere `--rig clean`. |
| `f0d590d0` | holdmysocks | Expand Blender --mode helpers, add --mode clean, and add native helper constraints script (Plane SIX-259, Fixes #858) (#862) — `19:22:31Z`, **+1296/-69** em 5 arquivos | Cria `scripts/blender_helper_constraints.py` (715 linhas): planejador puro-Python (`ConstraintSpec`, `plan_helper_constraints`) que gera `COPY_ROTATION` para `RB_*` (punho 0.75/0.50/0.25 do `SKEL_*_Hand`; ombro 0.75/0.50/0.25 invertido do `SKEL_*_UpperArm`; quadril/`Thigh01` 0.75, `Thigh02` 0.50, `ThighRoll` 0.35, `Thigh03` 0.25 invertidos; `RB_Neck_1` 0.50 do `SKEL_Head`) e para `MH_*`/`GM_*` (cotovelo/joelho 0.50, deltoide 0.50, axila 0.35, trapézio→clavícula 0.50, quadril/glúteo 0.40, pelve central 0.25 escolhendo lado por sufixo, dedos, dedão do pé); escolhe `bend_counter` (espaço `CUSTOM`, `BEFORE`, invertido) para helper descendente do driver e `bend_follow` (`LOCAL_OWNER_ORIENT`→`LOCAL`) para proximal; recusa `GM_CULL_*`, alvos inexistentes e ciclos (`_is_ancestor` nos dois sentidos); aplica/limpa constraints com prefixo `SixNG_`, registra painel `SixNG → Helper Constraints` e aceita `--clear`/`--no-roll`/`--no-bend`/`--save`. `blender_simplify_armature.py` (+232/-59): `--mode clean`, aliases, `CLEAN_KEEP_PREFIXES`, `is_clean_deform_bone`, `default_max_influences` (8 em `helpers`/`clean`), `build_collapse_map` com modo `clean`, sufixo de duplicata `Clean` e o combo esconde `max_influences` no modo `clean`. Testes: arquivo novo de 225 linhas (pesos exatos, proximal×distal, `WristVolumeTop`→`bend_swing_yz`, ciclo proibido) e ampliação do teste do simplify (novos `GM_*`, `BM_*_Trapezius`, `SEC_`/`EarRig_`/`EarJaw_`, `PH_AccessoryParent` como ancestral de `Watch_*`). README +4/-2. |
| `aac98f52` | holdmysocks | Fix overlapping UV0 cutout fringe bakes and body skin seam bleed (#762) (#865) — `19:26:37Z`, **+742/-74** em 4 arquivos | `fabric.rs` (+424): `CutoutTile` e `transform_tile_uv` (`uv*scale` girado por `(sin,cos)`); `has_conflicting_uv0_overlap` rasteriza os triângulos numa grade 256×256 e considera conflito quando ≥16 células têm `UV1*scale` divergente (>0.15 em U ou V, módulo 1) e isso alcança ≥10 % das células cobertas; `Fabric::bake_cutout_tile` só age quando todos os triângulos são `cutout`, de um único sub (`sub & 7` igual, sem `mixed_sub`), o sub tem `stops` e `cover` com algum alfa <128, a escala é finita e >1e-4, há conflito de UV0 e a cobertura é >0; ainda exige que o `id_map` bata ≥95 % no sub e que o `speculartex.A` não fure >1 % das células, e então gera o tile RGBA8 com gradiente/pattern/layers + `hard_alpha` e um `metallicRoughnessTexture` 4×4 uniforme. `export.rs` (+55/-6): `bake_fabric` passa a devolver também `Vec<(sub, scale, rot)>`; quando o tile sai, grava `fabric_<preset>_<key>_tileuv1.png` (+`_mr`), aponta `base` para ele com `base_uv = 1`, registra `tiled_cutout_uv1: true`, e — no laço das peças — aplica `transform_tile_uv` em `p.uvs[1]` de cada prim cujo material foi assado, para que cartões empilhados amostrem o próprio recorte. `peddeco.rs` (+80/-23): `BAKE_RULE` 18→19 e `uv_layout_to` passa a rasterizar em duas passadas, primeiro a faixa de cintura não dividida (`Space::BodyUpper`, `k == 2`, `|u1-u0| < 0.025` em todos os cantos e algum canto com erro >0.025 para `u0/2` e `0.5+u0/2`), depois os triângulos mapeados em UV1 dividido, que vencem a sobreposição. `skinoverlay.rs` (+183/-45): `BAKE_VERSION` 4→5 e a mesma prioridade em duas passadas via `has_distinct_uv`/`is_unsplit` (tolerância 0.025) com o sinalizador `from_unsplit`; o gutter de dilatação sai de 4 px para 16 px (32 em 4K/8K) e a fronteira passa a ser semeada só nas bordas da ilha. 4 testes novos (tile de recorte, spec que fura, transformação de UV, prioridade do antebraço no `peddeco` e no `skinoverlay`, gutter de 16 px). |
| `803e63cf` | holdmysocks | chore: bump version to 0.43.0 (#866) — `19:32:48Z`, **+4/-4** em 2 arquivos | `Cargo.toml` 0.42.0 → 0.43.0 (+1/-1) e as três linhas correspondentes do `Cargo.lock` (+3/-3). Nada de código. |
| `76d90bf7` | holdmysocks | Keep BM_Trapezius in Blender --mode helpers and fix helper constraints for re-oriented rigs and joint orbits (Plane SIX-259, Fixes #858) (#867) — `22:11:37Z`, **+934/-259** em 5 arquivos | `blender_helper_constraints.py` (+731/-188): `detect_twist_axis` projeta `(head_filho - head_osso)` nas colunas de `matrix_local` e devolve eixo (`X`/`Y`/`Z`) e sinal, com `twist_euler_order` `XZY`/`YXZ`/`ZYX`; `resolve_limb_direction` monta a direção anatômica a partir dos heads (punho = `Hand - Forearm`, braço = `Forearm - UpperArm`, perna = `Calf - Thigh`, cabeça = `Head - Neck0`); `plan_helper_rig` separa constraints diretas de **pivôs de órbita** por junta (`SixNG_PIVOT_{L,R}_{Elbow,Knee,Shoulder}` parentados em `RB_*_Shoulder03`/`RB_*_Thigh03` quando existem e em `SKEL_*_Clavicle`/`SKEL_*_Thigh` como fallback), com alvo oculto `SixNG_TGT_*` (nome truncado a ≤63 bytes UTF-8) que carrega cada helper de superfície por `COPY_TRANSFORMS (REPLACE, WORLD→WORLD)`; cria os pivôs como ossos `use_deform = False` numa coleção `SixNG_Mechanisms`; mantém o twist fracionário nos `RB_*`, mas com eixo/sinal lidos do rig (`use_owner_orient` quando os eixos do driver e do dono divergem); `MH_*_Toe` passa a seguir `SKEL_*_Toe0` com influência **1.0**, e pelve/quadril/trapézio/axila de superfície distante deixam de receber rotação no lugar; `clear` apaga constraints `SixNG_*`, ossos `SixNG_PIVOT_*`/`SixNG_TGT_*` e a coleção. `blender_simplify_armature.py` (+19/-7): `is_bm_trapezius_bone` (só `BM_*` com `_Trapezius`) e retenção em `helpers` **somente se esquiado**, reparentando `BM_L/R_Trapezius` para `SKEL_L/R_Clavicle` quando o `BM_*_Clavicle` colapsa. Testes: `test_blender_helper_constraints.py` +160/-60 (eixo em rigs +X/+Y/-Y/+Z, rig misto, pivôs por junta, toe 1.0, lista de pulados, ciclo) e `test_blender_simplify_armature.py` +22/-2. README +2/-2. |

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#868` | outfit: retain actively skinned BM_*_Trapezius bones in --rig helpers — `created_at` `2026-12-07T22:05:14Z`, head `bec27c96`, base `master`, **+69/-1** em 1 arquivo, `Refs #858`, `mergeable_state` `blocked` | Pelo diff: acrescenta `is_bm_joint_volume_bone` (`BM_*` com `_Trapezius`) e, em `simplify_rig_with`/`RigMode::BakedHelpers`, mantém o osso só quando `skinned_joints[i]` é verdadeiro, ao lado da regra já existente de `GM_*`; com isso o trapézio deixa de ser colapsado no `BM_*_Clavicle` e é reparentado em `SKEL_*_Clavicle` pelo mesmo caminho de colapso. Um teste novo (`baked_helpers_keeps_active_bm_trapezius_and_drops_unskinned`) cobre retenção, reparent, bake de posição (`1.52 + (1.60-1.50)*1.05 = 1.625`), `pose = None` e exclusão de `BM_R_Trapezius` não esquiado e de `BM_L_Trap`. O corpo da PR alega `cargo test --workspace` com 910 passando — **NAO VERIFICADO**. | Não casa com nenhuma linha `D-xx` do `SixNG` no catálogo; é continuação da issue `#858` (fechada junto com a `#867`) e par do lado Rust do que a `#867` faz no Blender. |

## Pull requests mescladas (5)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#864` | Expand --rig helpers bend-joint GM volume helpers and add --rig clean mode | `5c25d01c`, `merged_at` `2026-12-07T18:37:50Z`, squash de 1 commit | O commit descrito acima: `RigMode::Clean` não-destrutivo (poda só o que não tem peso e o que não é nativo, com fecho de ancestrais) e o allowlist de `GM_*` de junta expandido para nove tokens. O título da PR aberta (`+358/-31`) bate com o do squash mesclado. |
| `#862` | Expand Blender --mode helpers, add --mode clean, and add native helper constraints script (Plane SIX-259, Fixes #858) | `f0d590d0`, `19:22:31Z`, squash de 1 commit | O commit descrito acima. A PR estava aberta às 18:00 com head `9ccf82e6` e **+1296/-69 em 5 arquivos**, exatamente o que o squash tem; o conteúdo é o script de constraints na primeira versão (rotação no lugar, sem detecção de eixo) + `--mode clean` no simplify. |
| `#865` | Fix overlapping UV0 cutout fringe bakes and body skin seam bleed (#762) | `aac98f52`, `19:26:38Z`, squash de 1 commit | O commit descrito acima. A issue `#762` foi fechada às `19:26:40Z`, 2 s depois do merge. O título do squash carrega `(#762)` **e** `(#865)`, padrão dos squash deste repositório quando a PR resolve issue. |
| `#866` | chore: bump version to 0.43.0 | `803e63cf`, `19:32:48Z`, squash de 1 commit | Só o bump `0.42.0` → `0.43.0`. |
| `#867` | Keep BM_Trapezius in Blender --mode helpers and fix helper constraints for re-oriented rigs and joint orbits (Plane SIX-259, Fixes #858) | `76d90bf7`, `22:11:38Z`, squash de 1 commit | O commit descrito acima. Estava **aberta** na leitura de triagem das `22:08Z` (head `45f0f794`, `+934/-259`, `mergeable_state` `blocked`) e foi mesclada às `22:11:38Z`, no meio da coleta; a issue `#858` fechou 1 s depois. O squash mantém `+934/-259` e os mesmos 5 arquivos da PR. |

## Cruzamento com o catálogo

- **Corrige `D-xx`?** Não. `grep` dos cinco SHA (`5c25d01c`, `f0d590d0`, `aac98f52`, `803e63cf`,
  `76d90bf7`) e do head anterior `ba3b9baa` em `catalogo/defeitos.csv` devolve **0 linhas**; `grep` de
  `Trapezius`, `cutout` e `UV0` também devolve 0. As 24 linhas do `SixNG` são de decode (RPF/TOC,
  BC1/BC6H/BCPack, ordem de eixo, material, meshlet, UV de ground): nenhuma trata de rig de exportação,
  `--rig clean`, recorte de tecido (cutout) ou gutter de costura de pele.
- **Abre defeito novo?** Nenhum confirmado. Três observações de diff, sem reprodução:
  (1) `clean_rig` mantém **todo** `GM_*` porque `is_clean_native_bone` aceita o prefixo, inclusive
  `GM_CULL_*`, enquanto o modo `helpers` os exclui explicitamente — o modo "sem clutter" preserva os
  cull volumes; (2) no `clean_rig`, índice de junta podada em slot de peso zero vira `0` via
  `unwrap_or(0)`, ou seja, aponta para o primeiro osso mantido (inócuo com peso 0, mas não é o
  comportamento de um remap que preserve o "sem junta"); (3) `is_unsplit_waist` do `peddeco.rs` compara
  só U (`b[0] - a[0]`), sem checar V, então um triângulo de cintura com V remapeado ainda é classificado
  como faixa não dividida.

## Observações de diff

- `has_conflicting_uv0_overlap` conta no máximo **um** conflito por célula (`conflict[k]` bloqueia as
  comparações seguintes), então o limiar de 16 células é conservador: com muitos cartões na mesma
  célula o detector para no primeiro par divergente.
- `bake_cutout_tile` usa `tris[0].sub & 7` e exige uniformidade; um prim com dois subs cai no caminho
  antigo sem aviso.
- `tw`/`th` do tile usam `max(dimensões do cover, dimensões do tile do sub)`; se o tile do sub for
  maior, o `cover` é amostrado em nível 0 e ampliado, não reamostrado por média.
- A prioridade de duas passadas no `skinoverlay` depende de `has_distinct_uv` global: numa malha em que
  **todas** as UVs coincidem (`uv0 == uv2`), todo triângulo é "não dividido" e a primeira passada
  desenha tudo, como antes — o caso coberto pelos testes é o de malha mista.
- O novo gutter de 16 px (32 em 4K/8K) pode invadir ilhas vizinhas mais próximas que isso; o teste novo
  cobre 8 px de distância e um ponto a 22 px que deve ficar intocado.

## Confiança

**Verificado nesta execução:** (a) `cargo test -p sixng-core --lib` na árvore do head `803e63cf`
(baixada por `codeload`, 4.356.991 bytes, `target/` reaproveitado da verificação das 18:00) =
**731 passed / 0 failed / 7 ignored**, `cargo` exit 0, 2,46 s — 6 testes a mais que os 725 da hora
18:00, exatamente os 6 testes de `#[test]` novos em `outfit.rs` (2), `fabric.rs` (1), `peddeco.rs` (1) e
`skinoverlay.rs` (2); (b) `python -B -m unittest discover -s scripts/tests` na árvore do head
`76d90bf7` (4.364.184 bytes) = **54 testes, OK**, 0 falhas, coerente com os 52 de `803e63cf` mais os 2
novos de `#867`; (c) os cinco diffs de commit foram baixados inteiros por
`Accept: application/vnd.github.v3.diff` (28.594 + 71.185 + 47.007 + 1.019 + 76.430 bytes) e lidos; as
estatísticas por arquivo vêm de `repos/holdmysocks/SixNG/commits/<sha>`.

**Não verificado:** `cargo test --workspace` (a alegação de 910 testes em `#868` é do corpo da PR);
`cargo test -p sixng-cli` e `-p sixng-gui`; os testes de Blender de verdade (os testes Python são puros,
sem `bpy`); a execução de `blender_helper_constraints.py` em Blender 5.3 headless e as medições de
estiramento de malha que a `#867` alega (`p99 1.76x → 1.48x` no cotovelo etc.); o E2E com `packs.rpf`
real; e a renderização em GPU/Blender das correções de UV/cutout.

**Divergência registrada, não arredondada:** a soma das estatísticas por commit dá **+2400/-178**, mas o
`compare/ba3b9baa...master` devolve **+3071/-174** (14 arquivos). A diferença de **+671/-4** está
concentrada em `scripts/blender_helper_constraints.py` (+1258 no `compare` contra +715 no commit) e nos
dois testes (+325/+140 contra +225/+120) e no simplify (+240/-55 contra +232/-59), embora a árvore do
head tenha **715** linhas no script, exatamente o que o commit `f0d590d0` diz ter adicionado. Ou seja:
o `compare` infla os `additions` por arquivo para essas três/quatro entradas; a árvore do head e as
estatísticas por commit concordam entre si. O motivo do cálculo do `compare` **não foi identificado**.

**Mudança de head durante a coleta:** a leitura inicial (22:07-22:09Z) viu `head = 803e63cf` e
`ahead_by = 4`, com `#868` e `#867` abertas; a `#867` foi mesclada às `22:11:38Z`. A coleta de commits
foi refeita sobre `76d90bf7` e o documento cobre os cinco. O `pushed_at` (`22:05:12Z`) continua sendo o
envio do branch da `#868`; o `updated_at` (`21:22:26Z`) é anterior à janela e não foi atribuído.
