# holdmysocks/SixNG — atualização de 2026-12-12 21:00

## Resumo

Quatro commits em `master` desde o cursor, todos merges squash de PRs do mesmo dia anterior: o módulo
novo `sixng_core::clothsim` (solucionador XPBD de tecido, *binder* de gaiola e molas angulares `SEC_*`),
a barra de física opt-in do Animation Player na GUI, o *bump* para `0.49.0` e um `fix` da tabela de
estilos de groom que truncava dreadlocks em coil. Ficou uma PR aberta, `#919` (`Fixes #903`), que mexe
em composição de tatuagem de pele no `peddeco.rs`. Nenhum dos quatro SHAs casa com o catálogo.

## Commits novos (4)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `9b7c665dcfda1bd6b6a173dca9f32148f0be4da2` | Brandon Villar (2026-12-11T19:44:39Z) | `clothsim: add XPBD cloth solver, mesh cage binder, and SEC_* spring solver (Refs #913) (#914)` | **+2212/-0 em 2 arquivos** (`crates/sixng-core/src/clothsim.rs` novo com 2211 linhas, `lib.rs` +1 de `pub mod clothsim;`). Cria `ClothSim`/`ClothSimConfig` consumindo o `cloth::Set` já decodificado (`phVerletCloth`: partículas `[x,y,z,inv_mass]`, `Edge` de stretch/shear/bend não-padding, topologia quad/tri, canais `CHANNEL_DEFAULT`/`CHANNEL_LEGACY` e skinning de 8 ossos com `garment_bindings` preferido e `body_bindings` como fallback). Config padrão `gravity_z -9.8`, `damping_rate 2.5`, `substeps` preso em `1..=4` (default 2), iterações de projeção `1..=12` (default 4), compliance XPBD `1e-5` (stretch), `2e-4` (shear) e `2e-3` (bend), `max_pin_radius_m 0.22`. `step()` prende `dt` em `1/240..1/30`, calcula `substeps = ceil(dt*120)` preso entre o mínimo e 4, e por substep faz integração de Verlet com damping `(1 - dt*rate)`, projeção iterativa das arestas, *clamp* de tether pelo raio de pin por partícula e empurrão de colisores; massas inversas positivas são normalizadas pela mediana. Dorme (`sleeping`) quando não há entrada em movimento. Acrescenta `ClothCageBind` (`bind_yup`, `deform_bind_yup`, `deform_world_rage/yup`, `vertex_alpha`), `SecondaryBoneSim` (prefixo estrito `SEC_`, `MAX_SECONDARY_ANGLE_DEG = 25.0`, mola angular criticamente amortecida com `step` e `step_skin_only`), `OutfitClothSet`/`load_outfit_cloth_sets`/`outfit_collider_rig`, `compute_smooth_normals_into` e `yup_to_rage`. 6 testes novos, entre eles `cloth_sim_pins_rest_lengths_and_tether_clamp`, `cloth_sim_collider_push_out_and_nan_resilience`, `cloth_cage_bind_exact_identity_falloff_and_bind_space_roundtrip` e `live_retail_cloth_sim_smoke` |
| `260f813e6cdd82ee0d2326e992796c7e7d177728` | Brandon Villar (2026-12-11T20:24:10Z) | `feat(gui): add Animation Player real-time hair, Verlet cloth, and soft-body physics toggles (#915)` | **+965/-1 em 1 arquivo** (`crates/sixng-gui/src/model_view.rs`). `AnimPhysics` com `hair_on`/`cloth_on`/`soft_body_on` **todos `false`** por padrão, `reset_requested`, `cloth_slot: AsyncGenSlot<String, LoadedClothData>` (carregamento em thread só quando o *toggle* liga), `sec_sim: Option<SecondaryBoneSim>`, `sec_count`, `sec_inv_bind_yup`, `sec_world_out`/`sec_skin_out`. Helpers novos: `compute_bind_world_yup(joints)` com cache por osso, `cloth_target_meshes(model, garment, is_outfit)` casando nome em minúsculas e cortando o sufixo `_full`, `build_live_cloth_piece` montando `ClothSim::new` a partir dos conjuntos de tecido do outfit, `detect_clip_reset` (dispara reset quando o nome do clipe muda — ignorando o primeiro estado vazio — ou quando o *scrubber* salta mais de `0.08` sem ser *loop wrap* com `last_pos > 0.85` e `cur_pos < 0.15` em reprodução) e `anim_physics_bar_ui`. Ao desligar ou ao trocar de modelo, `sec_sim` é descartado e `reset_requested` volta a `true`, restaurando a pose de bind. 2 testes novos: `anim_physics_defaults_off_and_bar_renders_headlessly` e `anim_physics_cloth_and_secondary_restore_cleanly_on_reset_and_toggle_off` |
| `ec47169a0d38d965a54b5bd75f4b6c1cb56ee551` | Brandon Villar (2026-12-11T20:59:44Z) | `chore: bump version to 0.49.0 (#916)` | **+4/-4 em 2 arquivos**: `Cargo.toml` de `0.48.0` para `0.49.0` e três entradas equivalentes em `Cargo.lock`. Nada além disso |
| `e78164c64b51d4f181111f82b998549ff60f6aae` | Brandon Villar (2026-12-12T13:56:14Z) | `fix(groom,blender): read header style counts for coiled locks and add --physics Cloth Guides (#918)` | **+639/-30 em 3 arquivos** (`groom.rs` +128/-22, `scripts/blender_hair_curves.py` +456/-7, `scripts/tests/test_blender_hair_curves.py` +55/-1). Em `groom.rs::parse`, os estilos passam a ser lidos pelas dimensões gravadas no *system page* — `+0x130` `style_samples`, `+0x131` `style_count` — com `stride = 8 + 4*samples`, aceitos só se `st + stride*count <= end` e `samples >= 2`; qualquer `lo`/`hi` não finito limpa a lista e cai no caminho antigo, que continua existindo como fallback quando os bytes do header são ausentes/zero. O motivo está no próprio comentário novo: curvas de dreadlock/coil voltam para trás no `z` (fração de arco) de propósito, e o scanner monotônico cortava o primeiro registro perto da raiz, descartando as variantes seguintes. No Python, `--physics` / `Enable Hair Physics (Cloth Guides)`: `_build_sim_guide_mesh` cria um mesh de polilinhas `"<peça>_sim_guides"` na coleção `hair sim`, com atributo `rest_pos`, grupo de vértices `Pin` dado por `compute_pin_weights` (1.0 na raiz, 0.75 no CV1 com `k>=6` ou 0.5 com `k>=2`, 0.25 no CV2 com `k>=8`), modificador `CLOTH` (massa 0.08, tension/compression 15, bending 2, `air_damping` 1.5, quality 5, colisão com `distance_min` 0.008), `hide_render` + `display_type WIRE` + `hide_set(True)` para o depsgraph continuar calculando; `_follow_sim_guides_node_group` monta o *Geometry Nodes* que soma `(pos - rest_pos)` amostrado em `sim_g0/sim_g1/sim_g2` com pesos `sim_w`; `compute_guide_bindings` usa trava de clump `(g,g,g)`/`(1,0,0)` quando o `clump` do cabelo mapeia 1:1 nos guias e a mediana das distâncias raiz-raiz fica abaixo de 6 cm, senão top-3 por inverso do quadrado da distância (`KDTree` quando há mais de 3 guias); `_ensure_collision_on_character` liga `COLLISION` nos meshes de pele (espessura 0.008/0.005, fricção 15). Teste novo `parse_style_records_uses_sys_header_dimensions_for_non_monotonic_curves` com `z` = `[0.0, 0.20, 0.12, 0.60, 0.50, 1.0]`, exigindo 2 estilos de 6 amostras e ponta em `z = 1.0` |

Os quatro commits são exatamente os quatro merges da janela: `merge_commit_sha` de `#914`, `#915`, `#916`
e `#918` é igual ao SHA do commit correspondente, e nenhum outro merge aparece acima de `last_run`
`2026-12-10T22:33:24Z` (a página de 100 fechadas por `updated` desc termina em `2026-12-03T07:33:04Z`).

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#919` | Fix skin tattoo melanin blending and per-record transparent compositing (`created_at` `2026-12-12T14:24:17Z`, head `efbd51e3c2f2c9e654ef21a28cc203793d87e98b`, base `e78164c6`, 1 commit, +221/-30 em 2 arquivos, `mergeable_state` **blocked** com os três checks `build (ubuntu-latest)`, `build (macos-latest)` e `build (windows-latest)` em `completed success`, `Fixes #903`) | Pelo diff: `peddeco::Layer` ganha `skin_blend` (offset `0x458e0d4c`, preso em `0.0..=1.0`) e `record_name` (hash `0xacec22be` do registro dono), com `VERSION` 9→10 e `BAKE_RULE` 20→21 para invalidar cache. `bake_pbr_mapped` deixa de pintar direto na pele quando `skin_blend > 0`: cada registro é assado antes num buffer transparente *straight-alpha* sRGB reutilizável (`rec_buf`), e o *flush* aplica `skin_mod = (1-m) + m*s`, `ink = t*skin_mod`, `out = s*(1-a) + ink*a`; no buffer vazio o pixel recebe a cor crua em vez de passar por `Multiply`/`Screen`/`Overlay`, então um `Screen` dentro de registro de tatuagem não clareia mais a pele por baixo. Quando existe overlay, a mesma passada acumula o *over* em espaço linear. Teste novo `skin_blend_melanin_absorption_and_transparent_record_buffer` cobre tinta verde-azulada em pele marrom (deve sair carvão neutro), `Screen` em registro `skin_blend > 0` (deve igualar `Normal` no canvas vazio) e `skin_blend == 0` (deve continuar clareando) | Não casa com nenhum dos 24 `D-xx` do `SixNG` (nenhum é sobre `peddeco`/tatuagem/composição de blend). Declara `Fixes #903` ("Hair doesn't match after export"), issue vizinha do `#918`, mas o diff não toca cabelo — a ligação com a #903 **NAO VERIFICADO** |

## Pull requests mesclados (4)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#914` | clothsim: XPBD cloth solver, mesh cage binder, SEC_* spring solver | `9b7c665d` (`merged_at` `2026-12-11T19:44:39Z`) | Exatamente o que o corpo promete: módulo `clothsim` autocontido, sem chamador na GUI (a integração é a `#915`). `lib.rs` muda uma linha só. Nenhum arquivo existente foi alterado |
| `#915` | GUI: Animation Player hair/Verlet cloth/soft-body toggles | `260f813e` (`20:24:11Z`) | Um único arquivo (`model_view.rs`), +965/-1. A remoção de uma linha é o campo novo no `Default for Hair`/`ModelView`. Os *toggles* nascem desligados; o carregamento dos conjuntos de tecido é preguiçoso via `AsyncGenSlot` |
| `#916` | chore: bump version to 0.49.0 | `ec47169a` (`20:59:45Z`) | Só versão |
| `#918` | groom: header style counts para coiled locks + `--physics` no Blender | `e78164c6` (`2026-12-12T13:56:15Z`) | Duas metades independentes, ambas presentes no diff: o `fix` do `groom.rs` (tamanho de registro vindo do *system page*, com o scanner monotônico preservado como fallback) e a física opcional do script Blender. O teste `compute_pin_weights(4) == [1.0, 0.5, 0.0, 0.0]` confirma o ramo `k>=2` |

## Cruzamento com o catálogo

- **Corrige `D-xx`?** Não. Nenhum dos quatro SHAs (`9b7c665d`, `260f813e`, `ec47169a`, `e78164c6`) está
  em `catalogo/defeitos.csv`, e nenhuma das 24 linhas do `SixNG` trata de tecido, tabela de estilo de
  groom ou composição de tatuagem. As linhas mais próximas por assunto são `D-03` (normal map/tangente)
  e `D-19`/`D-22` (textura/mip), todas alheias ao diff.
- **Abre defeito novo?** Não verificado por execução. Observações de leitura do diff, sem confirmação
  empírica:
  - `9b7c665d`: `dt_total` é preso em `1/240..1/30`, então a simulação fica lenta em quadros acima de
    240 fps e o `substeps` derivado de `ceil(dt*120)` satura em 4; `MAX_SECONDARY_ANGLE_DEG` é limite
    duro de 25° e não é configurável pela API pública; `compute_smooth_normals_into` recebe `fallback`
    único, sem ponderação por área.
  - `260f813e`: `detect_clip_reset` dispara em qualquer variação de `0.08` do *scrubber* durante a
    reprodução (um arrasto lento para trás reinicia a física); `cloth_target_meshes` casa por prefixo de
    nome em minúsculas, o que pode pegar peça diferente da pretendida quando o outfit tem nomes
    sobrepostos.
  - `e78164c6`: `sys_count` é `u8` e o laço aceita até 255 registros sem teto próprio, dependendo só de
    `st + stride*count <= end`; o `break` do ramo novo limpa `styles` mas não tenta os índices seguintes
    quando um registro isolado tem `lo/hi` não finito; a trava de clump compara a mediana das distâncias
    em 6 cm mas mantém a decisão global para o cabelo inteiro.

## Confiança

**Verificado nesta execução:** coleta de `default_branch`, `pushed_at`, `updated_at` e
`open_issues_count` pela API REST; head por `git ls-remote`; `compare` de cursor a head (`ahead` 4,
`behind` 0); a janela de PRs mescladas pela API de fechadas ordenada por `updated` desc (a página
termina em `2026-12-03T07:33:04Z`, abaixo do cursor); estatística e lista de arquivos de cada PR pela
API de `files`; os cinco diffs baixados por `Accept: application/vnd.github.v3.diff` e lidos — `#916`
(1.019 bytes) e `#919` (18.142 bytes) na íntegra, `#918` (39.189 bytes) na íntegra, `#914` (88.513
bytes) e `#915` (46.087 bytes) por assinaturas públicas, hunks de estrutura e trechos de implementação;
árvore do head `e78164c6` baixada por codeload (tarball 4.541.492 bytes, somente leitura em `%TEMP%`,
sem escrita no repositório); e, rodando nessa árvore, `cargo test -p sixng-core --lib` =
**771 passed / 0 failed / 8 ignored** (exit 0, 2,77 s), com `groom::tests::
parse_style_records_uses_sys_header_dimensions_for_non_monotonic_curves` ok e os cinco testes de
`clothsim` ok (`cloth_sim_pins_rest_lengths_and_tether_clamp`,
`cloth_sim_collider_push_out_and_nan_resilience`,
`cloth_cage_bind_exact_identity_falloff_and_bind_space_roundtrip`,
`secondary_bone_sim_prefix_matching_clamp_damping_and_reset`,
`cloth_sim_body_binding_fallback_and_rest_depth_clearance`) — `live_retail_cloth_sim_smoke` está na
lista de `ignored`, logo não roda por padrão; mais `python -m unittest discover -s scripts/tests -p
test_blender_hair_curves.py` = **9 testes OK**.

**NAO VERIFICADO:** `cargo test --workspace` (só `sixng-core --lib`: `sixng-gui` não foi compilado,
então os 2 testes novos da `#915` em `model_view.rs` não rodaram); `check_metal_rust_pin.py`; o script
Blender dentro do `bpy` (o unittest roda sem Blender e valida só as funções puras — pesos de pin,
elegibilidade, pareamento de guias); o comportamento visual da física de tecido e da tatuagem em GPU; e
o E2E com `packs.rpf` real.
