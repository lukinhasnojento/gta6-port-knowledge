# holdmysocks/SixNG — atualização de 2026-12-08 21:00

## Resumo

Sete commits e sete PRs mescladas entre `2026-12-08T01:54:29Z` (cursor anterior) e
`2026-12-08T18:16:22Z`, todos squash de cadeia linear sobre `0c216c3d`, somando **+1777/-238** em 12
arquivos. A janela é de correção declarada em cinco dos sete commits: musculatura corretiva e
`SWING_TWIST` no script de Blender (#873 fecha #870, #877 fecha #858), desdobramento de UDIM de 2 tiles
e ranking de LOD0 em content pack (#874 fecha #762), pesos de helper parentado no `rig_character` (#879,
`Refs #833`) e variância de normal Toksvig na rugosidade do tecido (#881, `Fixes #833`). Os outros dois
são bumps de versão (`0.44.1`, `0.44.2`). Cursor avançou: `last_commit` `0c216c3d` → `0af362f1`,
`last_run` → `2026-12-08T18:16:22Z`.

## Commits novos (7)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `76e1e33bda67321c93fa4033a244f515fb200dea` | Brandon Villar | Add mirrored, axis-adaptive corrective muscle TRANSFORM constraints (Plane SIX-261, Fixes #870) (#873) | `+774/-63` em `README.md`, `scripts/blender_helper_constraints.py` (+679/-59) e `scripts/tests/test_blender_helper_constraints.py` (+94/-3). Cria `CorrectiveTransformSpec` (bone, target, `map_to` ROTATION/LOCATION/SCALE, `from_axis`, faixa em radianos, `outputs` de 1-3 canais) e `_CorrectiveRecipe` com semântica anatômica (`along`/`flex`/`back`, `w_out`/`w_back`/`w_up`, `uniform`), mais a tabela `CORRECTIVE_MUSCLE_RECIPES` com as 17 receitas L/R (deltoides, peitoral, escápula, trapézio, tríceps, armpit, latíssimo, bíceps, tríceps inferior, quadril frente/lado, panturrilha, dobra do joelho, joelho). `mirror_sagittal_vec` (X→-X) e `mirror_sagittal_rot_axis` (X→X, Y→-Y, Z→-Z) espelham o lado R; `compute_driver_anatomical_frame` deriva `along` do vetor junta→junta (agora também para `SKEL_*_Clavicle`, `Forearm` e `Calf` em `resolve_limb_direction`), `back` = +Y mundano ortogonalizado e `flex` = `back × along`; `detect_twist_axis` remapeia eixo e sinal por osso em `BLENDER`/`TEMPERANCE`/`FORTUNE`. `_plan_corrective_muscles` emite um `TRANSFORM` por receita, com `map_from ROTATION`, `from_rotation_mode QUATERNION`, `target_space`/`owner_space LOCAL`, `mix_mode ADD` e `mix_mode_scale MULTIPLY` (preserva as escalas nativas de `Body_Shapes`), e `_create_corrective_transform` roteia os três canais de saída a partir de `from_axis`. `_CORRECTIVE_SUPERSEDED_ORBITS` (`MH_*_Knee`, `MH_*_KneeCrease`) impede que o orbit pivot antigo sobreviva como `SixNG_TGT_*` órfão. CLI ganha `--no-correctives`/`--correctives` e o painel N ganha o checkbox `Corrective Muscles (TRANSFORM)` e o contador `corrective_constraints` no relatório. Um teste novo verifica >25 constraints, `from_min_rad <= from_max_rad`, piso de escala 0,35, espelhamento exato de `MH_L_HipSide` (-180..0) para `MH_R_HipSide` (0..+180) e o remapeamento sob `TEMPERANCE` (`Z_bl` → `+X` no driver, saída em `Y` com sinal invertido). |
| `1f52a5528342df31e0a4e9d1b129a30f833e77fc` | Brandon Villar | Unfold 2-tile UDIM fabric bakes and rank content-pack LOD0 copies (#874) | `+451/-47` em `export.rs` (+66/-8), `fabric.rs` (+262/-22), `packparts.rs` (+109/-15) e `outfit.rs` (+14/-2). Em `fabric.rs`: `Baked.udim2_base`, `unfold_udim2_u(u, base) = (u - base) * 0.5`, `tile_rgba_2x_wide` (repete cada linha de pixel) e `detect_udim2_u_base`, que classifica cada triângulo pelo `floor` do centroide U (−1, 0, 1), exige span `[-1,1]` ou `[0,2]` com margem 0,05, descarta triângulo com área nula ou `mixed_sub` com span > 0,25 (> 0,30 nos dois eixos quando há mais de 16 triângulos) e só desdobra quando há colisão real de `UV1` entre os dois tiles: rasteriza os dois tiles num grid 128×128 em UV0 e conta células com `UV1` a mais de 0,005 — precisa de **>= 8** conflitos. `bake_with_normal_udim` (o `bake_with_normal` antigo passou a chamá-la com `None`) bakeia num canvas `2W×H`: `bake_wide_target_dims` respeita `--bake-res`, amostragem usa `tx = x % tile_w` para repetir `speculartex`/`speculartex2`/`materialid`/`bumptex`, os gutters BFS ficam isolados por tile via `step_x` com `rem_euclid(tile_w)` e o normal de base é redimensionado ao tile e depois duplicado 2×. Em `export.rs`, `bake_fabric` devolve `udim2_unfolded` e a chave de cache sobe para `v10`, com tag `u{-1,0}`; as `UV0` das peças do material desdobrado são remapeadas antes de `bake_decorations`; os `uv0` dos `StitchTri` são remapeados; quando não há normal assado, o `bumptex` cru é duplicado 2× em `<stem>_udim2.png` e vira `st.normal`; `rec["udim2_unfolded"] = true`. Em `packparts.rs`, `PackParts` passa a guardar `copies: Vec<Vec<Entry>>` com `copies_of`, agrupa por nome em `BTreeMap` e escolhe o LOD0 primário por `outfit::rank_entries_lods` quando há mais de uma cópia e o arquivo existe, com fallback `max_by_key((usize, Reverse(off)))`; as cópias recebem `KEY_BIT`. Em `outfit.rs`, `part_lod_chain` usa `copies_of` para entradas de content pack e o caminho de exportação sempre chama `part_lod_chain` quando há índice (antes excluía `is_pack_key`). Dois testes novos em Rust (UDIM negativo/positivo e LOD0 menor em `usize` vencendo cópia mid de 2 LODs). |
| `7010e8840e202ca7aef1c199a819ac41ac6d9cef` | Brandon Villar | chore: bump version to 0.44.1 (#876) | `+4/-4` em `Cargo.toml` (`workspace.package.version` 0.44.0 → 0.44.1) e `Cargo.lock` (sixng-cli, sixng-core, sixng-gui). Nada além do bump. |
| `ae3eeea482e64acd689e2b0577d50565948dce05` | Brandon Villar | Upgrade RB_* roll constraints to SWING_TWIST and make GM_* garment orbits opt-in (Fixes #858) (#877) | `+165/-53` em `README.md`, `scripts/blender_helper_constraints.py` (+114/-46) e no teste (+50/-6). As constraints `RB_*` de roll deixam de ser `COPY_ROTATION` com `euler_order`/`invert_x/y/z` e passam a `TRANSFORM` com `from_rotation_mode = SWING_TWIST_{X,Y,Z}`, `map_from/map_to ROTATION`, `to_euler_order = twist_euler_order(own_axis)` e `mix_mode_rot AFTER`, com saída `±π × influence` no eixo do osso dono (o `invert` troca os extremos) — o `influence` deixa de ser o campo da constraint e vira fator da faixa de saída. `ConstraintSpec` ganha `driver_axis`, `_resolve_twist_axis_for_pair` devolve `(owner_axis, driver_axis, flip, use_owner_orient)`, e `_match_orbit_joint` ganha `include_gm`, de modo que `GM_*` (elbow/knee/delt de roupa) só recebe orbit com `--gm-orbits`/`enable_gm_orbits`, desligado por padrão; com isso não se cria `SixNG_PIVOT_*` sem órbita (teste com hierarquia só de `GM_U01_L_Elbow_CF` devolve `pivots == ()` e `orbits == ()`, e um pivô só com `--gm-orbits`). Testes cobrem `driver_axis == Y` em rig reorientado, `axis X/driver Y/use_owner_orient` em rig misto e o flip do sinal quando o dono está em `-X`. |
| `096010a6ceb04d3a219df8600f9197eb913538ea` | Brandon Villar | gui: preserve parented garment/accessory helper weights in rig_character (Plane: SIX-253) (#879) | `+124/-49` em `crates/sixng-gui/src/model_view.rs`. Em `rig_character`, os contadores `own`/`on_face` são substituídos por `orphan_own`, que só acumula peso quando `ji >= n && to_shared(ji) == 0 && !face(ji)` — `face(j)` sobe até 64 ancestrais na lista de juntas do part e procura nome `FB_*`/`FACIAL_*`. O fallback de "copiar pesos do vértice de pele mais próximo" (grid de células de 30 mm, busca em anéis de 1 a 5 com parada antecipada, `CELL` e `in_skin` preservados) passa a disparar com `orphan_own * 2 >= tot` em vez de `own * 2 >= tot && on_face * 2 < own`, e o grid só é construído quando a lista `helper` não está vazia. Um teste novo monta corpo (juntas 20 e 30), três helpers de part (400→cabeça 50, 401→pelve 1, 402→raiz) e confirma 50, 1 e 30 respectivamente. |
| `6c8800cdd8381aa0b85564c51e38a57b44f96330` | Brandon Villar | Fold Toksvig weave normal variance into fabric roughness and align live viewport bake (#881) | `+255/-18` em `crates/sixng-core/src/fabric.rs` (+171/-4), `crates/sixng-gui/src/fabric.rs` (+80/-10), `crates/sixng-gui/src/shader.wgsl` (+3/-3) e `crates/sixng-core/src/export.rs` (+1/-1). `NormalTex` ganha `mip_var: Vec<f32>` calculado por mip como `1 - |E[N]|²` (média dos vetores unitários reconstruídos de R/G). `lost_variance(foot, baked_normal)` devolve a variância perdida no LOD da pegada (`log2(foot × dimensão)`, interpolação linear entre mips, saturação no último mip) ou a variância do mip 0 quando o `tilenormalmap` não foi assado. `surface_mr` ganha o parâmetro `baked_normal` e, se `detail_normal_blend > 1e-4`, aplica `r = (r⁴ + 2·var_lost)^(1/4)` com `var_lost = min(var_lost × b², 0,5)` e `b` limitado a 0..2 — Toksvig/LEADR. Os chamadores passam `false` no caminho de preenchimento e `want_nrm` no bake; o cache de tecido sobe para `v11`. Na GUI, `fabrics::bake` passa a usar `detect_udim2_u_base` + `bake_with_normal_udim` com normal de base vindo do material ou do arquivo da imagem, remapeia os `uv0` dos `StitchTri`, mantém o normal assado quando `had_tile_nrm` e, no desdobramento UDIM, remapeia `uv0` de toda mesh com `uv_sets >= 2` do material, gravando a imagem em `#fabric4_{preset:08x}#nrm`. No shader, `env_tab(ndv, ...)`, `environment(r_env, ...)` e `model_rt_env(..., rough)` passam a receber `rough_spec` (a rugosidade alargada pela variância especular) em vez de `rough`, dentro de `mesh_colour`. Teste novo cobre twill com variância > 0,15 subindo de ~0,47 para >= 0,68, zíper metálico plano ficando em ~0,17/0,90, normal 1:1 sem dupla contagem (~0,47) e `detail_normal_blend = 0` sem acréscimo. |
| `0af362f14a980db8da5429aaf277f75ff81629c2` | Brandon Villar | chore: bump version to 0.44.2 (#882) | `+4/-4` em `Cargo.toml` (0.44.1 → 0.44.2) e `Cargo.lock`. Nada além do bump. |

## Pull requests abertos (0)

`pulls?state=open&per_page=100` devolve lista vazia. `open_issues_count` é 6, todos issues:
`#883` "actual hair density on export" (17:57:22Z), `#880` "broken ui windows" (16:53:14Z), `#878`
"Export custom vehicles" (16:37:12Z), `#875` "Clothings store" (14:10:27Z), `#833` "general visual
issues with some npc's" (reaberta/atualizada em 18:51:18Z) e `#806` "Request/wishlist for various QOL
general improvements" (16:33:31Z). As quatro primeiras são novas nesta janela.

## Pull requests mescladas (7)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#873` | Add mirrored, axis-adaptive corrective muscle TRANSFORM constraints | `76e1e33b`, `merged_at` `2026-12-08T13:48:19Z`, pai único `0c216c3d` | +774/-63 em 3 arquivos, os mesmos números que o commit. O corpo promete portar as 17 receitas de `luukholly` de #870 como Python legível e "sem blobs b85 nem chamadas de rede"; o diff entrega isso (nenhum blob, nenhum `urllib`) e as 17 receitas, mas mantém constantes anatômicas numéricas (0,20 m, 99,2°, 134,8°) apesar do texto "no hardcoded retail floats". `Fixes #870` fechou a issue no mesmo segundo (`closed_at` `13:48:21Z`). A PR também prometia um teste de simetria L/R: entrou um, com três asserções de espelhamento e uma de remapeamento `TEMPERANCE`. |
| `#874` | Unfold 2-tile UDIM fabric bakes and rank content-pack LOD0 copies | `1f52a552`, `15:08:03Z`, pai único `76e1e33b` | +451/-47 em 4 arquivos. O corpo lista três itens de #762: (1) desdobramento UDIM de 2 tiles e remapeamento de `TEXCOORD_0`, (2) ranking de LOD0 em content pack com `copies_of`, (3) cadeia LOD completa em `--lod all`. Os três estão no diff; a chave de cache prometida como `v10` aparece em `bake_fabric`. O corpo alega `cargo test --workspace` com 917 passed — NAO VERIFICADO nesta execução (ver Confiança). |
| `#876` | chore: bump version to 0.44.1 | `7010e884`, `15:33:03Z`, pai único `1f52a552` | +4/-4, exatamente o bump; o corpo é uma linha. |
| `#877` | Upgrade RB_* roll constraints to SWING_TWIST and make GM_* garment orbits opt-in | `ae3eeea4`, `16:59:46Z`, pai único `7010e884` | +165/-53 em 3 arquivos. Reescreve o roll `RB_*` em `TRANSFORM`/`SWING_TWIST` e torna as órbitas `GM_*` opcionais (desligadas), como o corpo descreve; adiciona `--gm-orbits`/`--no-gm-orbits`, o campo `driver_axis` e testes de rig misto/reorientado. `Fixes #858` fechou a issue em `16:59:47Z`. A PR também prometia "nenhum pivô não usado": entrou um teste que exige `pivots == ()` para hierarquia só de `GM_*` com a opção desligada. |
| `#879` | gui: preserve parented garment/accessory helper weights in rig_character | `096010a6`, `17:14:07Z`, pai único `ae3eeea4` | +124/-49 em 1 arquivo. O corpo afirma trocar o fallback incondicional por `ji >= n && to_shared(ji) == 0 && !face(ji)`; é literalmente a condição do diff (`orphan_own`). `Refs #833`, sem fechar issue. |
| `#881` | Fold Toksvig weave normal variance into fabric roughness and align live viewport bake | `6c8800cd`, `17:31:33Z`, pai único `096010a6` | +255/-18 em 4 arquivos. O corpo promete Toksvig/LEADR na rugosidade e alinhamento do bake do viewport; entrou `mip_var`/`lost_variance`/`r⁴+2var`, o cache `v11`, o uso de `bake_with_normal_udim` na GUI e a troca de `rough` por `rough_spec` no shader. `Fixes #833` — a issue **não** fechou (segue aberta, atualizada em 18:51:18Z), então o "Fixes" cobre só o item 2 do corpo. |
| `#882` | chore: bump version to 0.44.2 | `0af362f1`, `18:16:22Z`, pai único `6c8800cd` | +4/-4, exatamente o bump. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. `grep` dos sete SHA de commit e dos sete `merge_commit_sha` em
  `catalogo/defeitos.csv` devolve zero linhas. Nenhuma das 24 linhas `D-01..D-24` do `SixNG` descreve
  tecido/UDIM, Toksvig, constraints nativas de Blender ou peso de helper: `D-03` (normal map em frame
  tangente errado) e `D-22` (contagem de mips subcontada) são vizinhas de assunto e **não** são tocadas
  por `#881`/`#874` — o primeiro mexe em variância de normal para rugosidade, o segundo em desdobramento
  de UV0, nenhum no frame tangente ou no descritor de mips.
- **Abre defeito novo?** Nenhum defeito confirmado; quatro pontos de atenção saíram do diff, todos sem
  reprodução:
  - `76e1e33b` (`scripts/blender_helper_constraints.py`, `CORRECTIVE_MUSCLE_RECIPES`): `BM_L_DeltoidBack`
    e `BM_R_DeltoidBack` recebem **três** receitas de `ROTATION`/`flex` no mesmo eixo com faixas
    sobrepostas (`-180..0` mapeando `-160..0`, `0..180` mapeando `0..99,2` e `-180..180` mapeando
    `-90..90`). As três constraints se somam (`mix_mode ADD`), então a faixa intermediária é aplicada
    duas vezes.
  - `1f52a552` (`crates/sixng-core/src/fabric.rs`, `detect_udim2_u_base`): um único triângulo cujo
    centroide U saia de −1..1 faz a função devolver `None` para o shader inteiro (`_ => return None`),
    matando o desdobramento das outras peças; e o limiar de 8 células de um grid 128×128 é fixo,
    independente da resolução do bake.
  - `096010a6` (`crates/sixng-gui/src/model_view.rs`, `rig_character`): vértice de parte cujo osso é
    `FB_*`/`FACIAL_*` mas cujo `to_shared` resolve para a raiz (`0`) fica **fora** do fallback, porque
    `face(ji)` o exclui de `orphan_own` — o teste novo não cobre esse caso.
  - `6c8800cd` (`crates/sixng-gui/src/shader.wgsl`, `mesh_colour`): a troca de `rough` por `rough_spec`
    atinge `env_tab`, `environment` e `model_rt_env` de **todo** material que carregue variância
    especular, não só tecido; o teto de `var_lost` é 0,5 e `b²` cresce para `b > 1` (o `matlib` aceita
    até 2,0), então `detail_normal_blend > 1` amplia a variância em vez de atenuar.

## Confiança

**Verificado pelo diff:** os sete diffs completos foram baixados pela API (`application/vnd.github.diff`)
e lidos — 54.235 bytes (`76e1e33b`), 37.380 (`1f52a552`), 28.591 (`ae3eeea4`), 19.336 (`6c8800cd`),
11.794 (`096010a6`) e os dois bumps conferidos linha a linha. A soma por arquivo de cada commit bate com
`additions`/`deletions` de `pulls/<n>`, e os sete `merge_commit_sha` são exatamente os sete SHA de
`compare/0c216c3d...master`. A árvore do head `0af362f1` foi baixada por `codeload`
(`%TEMP%\sixng-0821`, tarball de 4.391.704 bytes, somente leitura) e conferida nela: `Cargo.toml` com
`version = "0.44.2"`, `fabric.rs` com `mip_var`, `lost_variance`, `detect_udim2_u_base` e
`bake_with_normal_udim`, `blender_helper_constraints.py` com `CORRECTIVE_MUSCLE_RECIPES`,
`SWING_TWIST_*` e `enable_gm_orbits`, `export.rs` com `bake_wide_target_dims` (:387) e
`model_view.rs` com a closure `face` (:11829) usada na condição do #879.

**Executado nesta execução:** `python -m unittest scripts.tests.test_blender_helper_constraints` na
árvore do head — **8 testes OK**, incluindo
`test_corrective_muscles_mirror_symmetry_axis_remap_and_no_orphans`,
`test_orbit_pivots_and_direct_bend_filters` e
`test_roll_and_wrist_swing_adapt_to_reoriented_and_mixed_rigs` (Python 3.15.2). `cargo test -p
sixng-core --lib` na mesma árvore — **739 passed / 0 failed / 7 ignored**, exit 0, com os três testes
novos do `sixng-core` passando: `fabric::tests::udim2_unfolds_negative_and_positive_u_tiles_without_uv1_collision`,
`packparts::tests::pack_parts_picks_smaller_usize_high_lod0_over_larger_two_lod_mid_copy` e
`fabric::tests::toksvig_normal_variance_raises_minified_twill_and_preserves_flat_metal` (34 passed no
filtro por nome, 712 filtrados).

**NAO VERIFICADO:** `cargo test --workspace` completo (o `crates/sixng-gui` **não** foi compilado, logo o
teste novo `rig_character_preserves_parented_helpers_and_falls_back_only_for_root_orphans` do #879 não
rodou); os números que as PRs alegam (`cargo test --workspace` com 917 passed na #874,
`check_metal_rust_pin.py`); o E2E de exportação com `packs.rpf` real e os mapas `4096×1024` que a #874
descreve; a verificação visual em GPU que a #881 alega; e os checks de CI das sete PRs (não consultados
nesta coleta).
