# holdmysocks/SixNG — atualização de 2026-12-06 16:00

## Resumo

Depois de quatro horas vazias, a janela de 11 h 33 min trouxe **sete squash merges** do lote `v0.38.x` e o
começo do `v0.39.0`: `#831` (`de7d8809`) acrescenta exportação DDS DX10 sem perda; `#834` (`8eaf3b2b`)
faz o visualizador ler `metallicRoughnessTexture` de glTF e reordenar o PBR verificado; `#835`
(`47efd6fd`) conserta a conservação de largura de fio de cabelo/pelo sob orçamento e LOD; `#838`
(`e96a085c`) conserta ponte de UV0 em malha decimada, filtragem mip do skin overlay e seleção de vidro de
lente por área 3D; `#839` (`fecdf487`) acrescenta um script de simplificação de armadura para Blender.
Duas das sete são bumps de versão. Há **1 PR aberta** (`#840`) e uma issue nova na janela (`#833`). Zero
hash de catálogo.

## Commits novos (7)

`compare/b541c74f...master` = `ahead` (`ahead_by` 7, `behind_by` 0). Os sete são squash de um commit
cada; o teto de 40 não foi alcançado.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `de7d8809` | `holdmysocks` | `feat: lossless DX10 DDS export across TTPF, model exports, CLI, and GUI (#831)` | +558/−120 em 8 arquivos. `sixng-core/src/ttpf.rs` (+157/−1): `dimension` do `tex_info` deixa de ser `if is_3d() { 3 } else { 1 }` e passa a sair do `kind()` — `6 → 3` (3D), `4 → 2` (cubo), resto `1`; antes um cubo era anunciado como 1D. Nova `fit_mip_elements(lin, src_w, src_h, dst_w, dst_h, bpe)` preenche com zero ou corta o mip linear até o tamanho exato de blocos que o DDS DX10 espera (caso de cadeia BCn com dimensão não potência de dois), copiando linha a linha com `copy_w = min(src_w,dst_w)*bpe` e `copy_h = min(src_h,dst_h)`. Nova `write_dds_data(path, t, data, start_mip)` grava um `.dds` DX10 nativo **sem re-encode**: recusa `Fmt::Unknown`, exige `t.layout()`, calcula `ti.width/height` deslocando por `start_mip`, `ti.mips = len - start_mip`, converte blocos com `div_ceil(bd)` e chama `save_dds_slices` quando `l.slices > 1` ou `save_dds_mips` no caso 2D. Nova `write_dds(store, t, dir, force)` grava `<hash>.dds`, pula arquivo existente salvo `force && first_write_this_run(&p)`, e quando o `data_ex` pulou bytes de BCPack escolhe o primeiro mip fora dos blocos BCPack (`best_mip_where`) ou falha com “`{skipped} bytes in BCPack chunks, no mip outside them`”. `sixng-core/src/export.rs` (+224/−93): em `link_textures`, o bloco de PNG passa a viver dentro de `if o.png` e há ramo próprio de DDS; o status de saída desligada muda de `found (PNG output off)` para `found (texture output off)`; no ramo “embedded in the model”, quando o PNG está desligado o status vira `ok (embedded DDS)` e o `.dds` é copiado para o sink de texturas cruas com `slot_role` na nota. `sixng-cli/src/main.rs` (+52/−19): `OutArgs::opts` normaliza `tex` com `trim().to_ascii_lowercase()` antes de comparar; o subcomando `ttpf` ganha `--tex png\|dds\|both` (padrão `png`), e `--mip` passa a significar “mip inicial da cadeia” no DDS; o `index.json` muda a nota e a contagem `failed` vira `saturating_sub`. `sixng-core/src/rawtex.rs` (+15): `copy_png` passa a delegar para nova `copy_file`, que aceita qualquer extensão. GUI: `library.rs` (+8/−1), `main.rs` (+6), `model_view.rs` (+67/−6) e `texture_view.rs` (+29) acrescentam `export_tex_png`/`export_tex_dds` e `tex_cli_arg(png, dds)`, que devolve `both`/`dds`/`png` e cai em `png` quando as duas caixas estão desmarcadas. Teste novo `write_dds_data_writes_valid_dx10_2d_and_cube_mip_chains`: 16×16 BC7 com 3 mips gera 484 bytes (148 de cabeçalho + 256 + 64 + 16), confere `DDS `, `DX10`, altura/largura 16, `mipCount` 3, `DXGI_FORMAT_BC7_UNORM` 98, `TEXTURE2D` 3, `arraySize` 1 e a posição dos blocos `0xA0`/`0xB1`; começando no mip 1 gera 8×8 com 2 mips; um cubo 8×8 de 6 faces gera 628 bytes com `DDSCAPS2_CUBEMAP` `0xFE00` e `TEXTURECUBE` 4. |
| `12fe9d9e` | `holdmysocks` | `Bump version to 0.38.0 (#832)` | +4/−4 em 2 arquivos: `[workspace.package] version` em `Cargo.toml` e as três entradas `sixng-cli`/`sixng-core`/`sixng-gui` em `Cargo.lock`, todas de `0.37.1` para `0.38.0`. Nenhuma linha de código. |
| `8eaf3b2b` | `holdmysocks` | `Load glTF metallicRoughnessTexture in viewer and align verified RG PBR (#834)` | +375/−43 em 6 arquivos. `sixng-gui/src/glb.rs` (+184/−2): novo carregador `gltf_mr_by_key` com chave `"<path>#gltf_mr\|<max_tex>"`; lê o PNG, aplica `crate::fabric::gltf_mr_to_verified_rg` para trocar a ordem glTF (`G = roughness`, `B = metallic`) pela do visualizador (`R = metallic`, `G = roughness`, `B = 255`), reduz para `max_tex`, gera `mip_chain`, comprime em BC se pedido, e respeita `no_textures`/`skip_keys` (inserindo imagem de mips vazios no skip). `sixng-gui/src/fabric.rs` (+51): nova `bake_mr_only` calcula só o mapa `verified_rg_pbr` a partir do preset, sobre um `base` cinza `128,128,128,255`, sem tocar no difuso pintado já ligado; liga `packed`, marca `verified_rg_pbr = true`, zera `occlusion_only` e `mr`, com chave `#fabric3_<preset>#mr_only`. `sixng-core/src/export.rs` (+91/−37): `bake_fabric` é movido para **antes** do empacotamento `metallicRoughnessTexture` dos MUV, com o comentário “authored maps always win over preset MR fallbacks”; o laço que limpava o tint dos materiais assados sai do lugar antigo e vai junto. `sixng-gui/src/shader.wgsl` (+5/−2) e `render3d_metal4.rs` (+5/−2): em `mesh_colour`, `ao_b = select(p.b, 1.0, p.b < 0.004)` e os ramos de `speculartex` usam `ao_b` — mapa BC5 de 2 canais deixa `B = 0`, que antes era lido como oclusão total e apagava a luz ambiente. `model_view.rs` (+39): ajuste em `colour_part`. |
| `47efd6fd` | `holdmysocks` | `Conserve fur strand coverage across coat budget, LOD, and non-TOC installs (#835)` | +133/−14 em 2 arquivos. `sixng-gui/src/render3d.rs` (+41/−1): a largura de fio por quadro deixa de ser `(n_idx / n).clamp(1, 50)` e passa a ser `strand_width_factor(&l, n_idx, drawn_idx) = clamp(max(stored, strands) / drawn_strands, 1, 50)`, com `drawn_strands = strands * drawn_idx / n_idx` — agora o afinamento feito pelo construtor de pelo (`strands < stored`) entra na conta, não só o LOD de distância. Teste `strand_width_factor_conserves_stored_coverage_across_budget_and_lod` cobre metade desenhada → 2×, peça afinada pelo orçamento com `drawn == n` → 2×, LOD somado → 4×, clamp superior em 50× e `f(0,0)` finito. `model_view.rs` (+92/−13): `garment_fur_fallback_params` aperta a largura de `clamp(0.00025, 0.0006)` para `clamp(0.00024, 0.00042)` (doc: `0.24..=0.42 mm`, padrão `0.36`) e nova `garment_fur_fallback_lod(g_width, coat)` monta um `StrandLod` `version = 1` com `t` = média de 16 larguras (`min 0.0255`), `target = 1.5`, `dist_scale = 1.0`, `min_dist = 0.1`, `cutoff = 100.0`, `radius/shadow_scale/gi_scale = 0`, usado quando não há `lod_presets`/`hair_tables.json`; `COAT_STRANDS` (90 000) ganha `COAT_SEGMENTS = 90 000 * 9` e `COAT_MAX_STRANDS = 360 000`, e `coat_share(density, stored_strands, stored_segments) = density * min(by_segs, by_strands, 1)`, com `stored_segs = stored_strands * max(points_per_strand - 1, 1)` somado sobre os grooms — pelo curto de 2–3 pontos deixa de competir com cabelo de 10 pontos pelo mesmo teto de fios. O fallback de LOD é ligado nos três ramos de roupa (inclusive o catch-all de instalação sem TOC). |
| `fc396114` | `holdmysocks` | `Bump version to 0.38.1 (#836)` | +4/−4 em 2 arquivos: as mesmas quatro linhas de versão de `0.38.0` para `0.38.1` (`Cargo.toml` e três pacotes em `Cargo.lock`). |
| `e96a085c` | `holdmysocks` | `fabric, skinoverlay, viewer: guard LOD UV0 bridges, mip-filter skin overlays, pick lens glass by 3D area (#838)` | +408/−41 em 6 arquivos. `sixng-core/src/fabric.rs` (+73/−1): `Tri` ganha `mixed_sub` (“os três cantos não compartilham o sub-material de vértice”); em `bake`, `multi_tri = tris.len() > 16` e o laço descarta o triângulo antes de rasterizar quando `(mixed_sub && (du0 > 0.25 \|\| dv0 > 0.25)) \|\| (multi_tri && du0 > 0.30 && dv0 > 0.30)` — são as pontes que a decimação de LOD solda entre ilhas de UV0, que sobrescreviam couro/tecido vizinhos. Teste `mixed_sub_wide_seam_bridge_triangle_does_not_overwrite_uv_island`. `sixng-core/src/export.rs` (+5/−4): `fabric_triangles` calcula os três subs por canto e preenche `mixed_sub` em vez de ler só o primeiro vértice. `sixng-core/src/skinoverlay.rs` (+157/−16): `BAKE_VERSION` 3 → 4; novo `MipTex` (cadeia RGBA8 por média 2×2 — soma em `u32` começando em `[2,2,2,2]`, dividida por 4, ou seja arredondamento de +0,5 — e `sample(u, v, wrap, foot)` trilinear com `lod = log2(max(foot * base_dim, 1))` preso ao último mip e interpolação entre dois níveis), aplicado na amostragem de `bake_rgba_with`. `sixng-core/src/outfit.rs` (+12/−3): guarda os índices **antes** do cull (`unculled_indices`, só quando há skin overlay e `o.png` e não é `anim_only`) para o bake em espaço de textura não deixar corte de UV onde a pele está escondida dentro da bota. `sixng-gui/src/fabric.rs` (+9/−5) passa o `foot`. `sixng-gui/src/model_view.rs` (+152/−12): nova `pick_lens_transmission_sub`, que escolhe o registro de `Transmission` de lente por **área 3D** de triângulo (preferindo sub com `profile != 0` ou absorção/espalhamento não nulos, depois área, depois contagem de vértices, depois índice menor) em vez de contagem de vértices crus, para o nariz não ganhar do vidro. |
| `fecdf487` | `holdmysocks` | `feat: add Blender armature simplification script matching --rig simple/helpers (#839)` | +1206/−0: `scripts/blender_simplify_armature.py` (952 linhas, novo) e `scripts/tests/test_blender_simplify_armature.py` (252, novo), mais 2 linhas no `README.md` com o exemplo de uso. O script se declara equivalente 1:1 a `outfit.rs::simplify_rig_with`: `--mode simple` mantém os ~68 `SKEL_*` centrais (fora `SKEL_{L,R}_{Acromion,Scapula,Collarbone}` e os dedos secundários `Toe{10,20}`, fundidos em `Toe0`), assa a pose ativa de `BM_*`/`GM_*` na geometria de repouso preservando shape keys faciais, dobra pesos de osso colapsado no ancestral mantido (máx. 4 influências) e ortonormaliza as transformadas de repouso; `--mode helpers` mantém todos os `SKEL_*` e corretores (`MH_*`, `RB_*`, `PH_*`, `FACIAL_*`, `FB_*`), colapsando só `BM_*`/`GM_*` (máx. 8 influências); `--mode both` duplica armadura e malhas em `<Name>_Helpers` e `<Name>_Simple` mantendo o rig nativo. Inclui testes em Python puro sem Blender. |

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#840` | `fix(people): LOD0 dedupe, eye iris override, tucked waistband rig, Layer1 neckwear & boot cull clamp` | Aberta em `2026-12-06T16:38:43Z`, head `6b90cf88` sobre base `fecdf487`, `mergeable: true`, não é draft, `+797/−113` em 10 arquivos, branch `people/six-251-253-lod0-eyes-tuck-boots-chain`; declara “PR 2/3 do lote `v0.39.0`”. Pelo diff, são cinco frentes: (1) `outfit::dedupe_lod0`, que só chama `rank_entries_lods` quando um nome tem mais de uma cópia no arquivo e escolhe o LOD 0 real — antes `dedupe` pegava `max(usize)` e um pacote LOD1+LOD2 maior que o LOD0 virava bota/gola blocky; (2) `export::should_apply_part_skin`, que deixa o `part_skins` do guarda-roupa sobrescrever a íris padrão em shaders `ped_standard_eye*`; (3) `bodyshape::garment_rigs_for_skeleton` + `ensure_lower_surface_source` + `hips_waistband_rig_path`, que prependem `HipsWaistband_Lower_GarmentSurface_<F\|M>` em camisa `_tu_` que carrega `GM_L01_*` sem rig `*_Lower_GarmentSurface_*` próprio; (4) `outfit_accessory_controls`/`rig_floats_for_presets`/`drawable_uses_extra_controls`, que leem `PropertyTags[PROP_RIG_PRESETS]` (`0x179c8d5c`), deform assets (`Asset.b70a22c1[0x46e1a048]`) e mapas PSO minúsculos de `anim.rpf` (`890b5009`), filtram rigs `LOD1_/LOD2_/LOD3_` do LOD 0 e aplicam presets do menor para o maior; (5) `pedlook::hidden_masks_for_lod_split` + `outfit::cull_footwear_masks`, que limitam a máscara de esconder vinda do calçado a vértices abaixo da borda superior da bota. Cinco testes novos no diff (`should_apply_part_skin_overrides_eye_shader_only`, `ensure_lower_surface_source_prepends_hips_waistband_only_when_needed`, `preset_items_into_parses_lowercase_map_and_type_field`, `outfit_accessory_controls_resolves_state_and_deform_asset_presets`, `cull_footwear_masks_clamps_above_boot_rim`). | Contra o catálogo, nenhum: os cinco itens não correspondem a nenhum dos 24 `D-xx` do `SixNG`. Contra as issues abertas, o corpo declara `Fixes #825` (“Glitch Bake Textures?”, `2026-12-05T22:29:32Z`, texturas estranhas ao extrair `cs_mandy`) e `Refs #833` (camisa `_tu_` pequena, vidro de óculos sem tint, nome de `cs_hitman`, `2026-12-06T12:31:37Z`); se o diff de fato fecha `#825` **NAO VERIFICADO** — a issue mostra imagem, não arquivo, e a PR está aberta. |

## Pull requests mescladas (7)

Todas com `merge_commit_sha` igual ao SHA do head, base `master`, um commit cada (squash).

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#831` | `feat: lossless DX10 DDS export across TTPF, model exports, CLI, and GUI` | `de7d8809`, `merged_at` `2026-12-06T08:42:58Z` | O commit inteiro descrito acima: `write_dds_data`/`write_dds`/`fit_mip_elements` em `ttpf.rs`, ramo DDS em `link_textures`, `--tex` no subcomando `ttpf`, `copy_file` no sink de texturas cruas e as caixas de DDS na GUI. O corpo não foi lido nesta execução (o `compare` já entrega o assunto e o diff). |
| `#832` | `Bump version to 0.38.0` | `12fe9d9e`, `merged_at` `2026-12-06T08:48:32Z` | O bump de `0.37.1` para `0.38.0`, quatro linhas. |
| `#834` | `Load glTF metallicRoughnessTexture in viewer and align verified RG PBR` | `8eaf3b2b`, `merged_at` `2026-12-06T13:11:03Z` | O carregador de `metallicRoughnessTexture` com repack para `verified_rg_pbr`, `bake_mr_only`, a reordenação de `bake_fabric` antes do empacotamento MR “para o mapa autorado vencer o fallback do preset”, e o tratamento de `B < 0.004` como ausência de AO nos dois shaders. Bate com o título; o título não anuncia o conserto de AO, que está no diff. |
| `#835` | `Conserve fur strand coverage across coat budget, LOD, and non-TOC installs` | `47efd6fd`, `merged_at` `2026-12-06T13:51:22Z` | Os três itens que o corpo lista aparecem no diff: fator de largura `stored/drawn` (com teste), orçamento por segmento (`COAT_SEGMENTS`/`COAT_MAX_STRANDS`) e regra `StrandLod` de fallback para roupa sem tabela. Diferença em relação ao que a hora 01:00 documentou no `#828`: a faixa de largura do fallback passou de `[0.25, 0.60]` mm para `[0.24, 0.42]` mm, e o comentário da função foi atualizado junto. |
| `#836` | `Bump version to 0.38.1` | `fc396114`, `merged_at` `2026-12-06T13:57:09Z` | O bump de `0.38.0` para `0.38.1`. |
| `#838` | `Fix LOD fabric UV0 bridge smears, skin overlay mip aliasing/ankle cutoff, and sunglasses lens transmission selection` | `e96a085c`, `merged_at` `2026-12-06T14:51:34Z` | Os três consertos do título estão no diff: guarda de triângulo-ponte por `mixed_sub`+salto de UV0, `MipTex` trilinear no skin overlay (com `BAKE_VERSION` 4 e os índices pré-cull preservados), e escolha do `Transmission` da lente por área 3D. O “ankle cutoff” do título corresponde, no diff, a preservar os índices antes do cull em `outfit.rs`. |
| `#839` | `feat: add Blender armature simplification script matching --rig simple/helpers` | `fecdf487`, `merged_at` `2026-12-06T15:02:15Z` | O script de 952 linhas e o arquivo de testes de 252; o `README` ganha o exemplo `blender --background --python scripts\blender_simplify_armature.py -- work\out\jason.glb --mode both --save work\out\jason_rigs.blend`. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash. Nenhum dos sete SHAs (`de7d8809`, `12fe9d9e`, `8eaf3b2b`, `47efd6fd`,
  `fc396114`, `e96a085c`, `fecdf487`) aparece nas 24 linhas do `SixNG` em `catalogo/defeitos.csv`; os
  hashes de correção registrados continuam `b7fbe3a` (D-01) e `839e852` (D-03). Por área:
  **D-02** (TOC do RPF9 nunca lido) segue sendo o vizinho de `#835` — o fallback de LOD e de parâmetros
  existe para instalação **sem TOC**, e o commit não passa a ler TOC.
  **D-19** (`extract --force` não reescrevia texturas compartilhadas) é vizinho de `#831`: o caminho novo
  de DDS reusa `first_write_this_run`, o mesmo mecanismo que `write_png` já usava, de modo que uma
  textura compartilhada é reescrita uma vez por execução sob `--force`. Isso é a extensão do padrão ao
  DDS, **não** uma correção de D-19, cuja linha continua com `corrigido` vazio. **D-22** (contagem de mips
  subcontada pelo descritor) não é tocado: `write_dds_data` deriva `ti.mips` de `t.layout()`, como o PNG
  já fazia.
- **Abre defeito novo?** Nenhum fechado por inspeção. Observações de diff, sem juízo de gravidade:
  (a) `fit_mip_elements` preenche a sobra de um mip não potência de dois com **zero** em vez de replicar a
  borda, então a última coluna/linha de bloco de uma textura NPOT vira preto no DDS; (b) `write_dds`
  escolhe o primeiro mip fora do BCPack por `best_mip_where` e, se não houver, devolve erro — o arquivo
  `.dds` de uma textura só-BCPack simplesmente não sai, sem gerar um DDS parcial; (c) o limiar
  `p.b < 0.004` em `shader.wgsl`/`render3d_metal4.rs` transforma qualquer B quase-zero em AO 1,0,
  inclusive em mapa de 3 canais legítimo com oclusão muito escura — o comentário justifica pelo BC5 de
  2 canais, mas o teste é só de magnitude; (d) `strand_width_factor` usa `max(stored, strands)` como
  numerador; se algum grooms trouxer `stored < strands`, o fator fica em 1 e a conservação não vale para
  esse caso, que não tem teste; (e) `MipTex` arredonda para cima (+0,5 por canal) em cada nível, o que
  clareia levemente a cadeia em vez de truncar; (f) `pick_lens_transmission_sub` desempata pelo índice
  menor de sub-material, então duas lentes com a mesma área e o mesmo perfil resolvem sempre para o
  primeiro; (g) a `#840` está aberta e altera `outfit::dedupe` em um repositório cujo catálogo tem
  D-04 (“modelo antigo exibido sob o nome novo”) por corrida de carregamento — `dedupe_lod0` mexe em
  seleção de entrada, não em carregamento assíncrono, mas a vizinhança merece leitura quando a PR
  entrar.

## Confiança

Verificado pela API e pelo diff: `compare/b541c74f...master` = `ahead` (`ahead_by` 7, `behind_by` 0,
`total_commits` 7) e head `fecdf4873736f54f7470f5554ac67ba5809989f0`; `default_branch` = `master`; os sete
SHAs, autores (`Brandon Villar` nos seis primeiros — o login do repositório é `holdmysocks` — e
`Brandon Villar` no sétimo), datas de autor, assuntos, estatísticas e listas de arquivos; os campos das
sete PRs (`merged_at`, `merge_commit_sha` = SHA do head, base `master`); a PR `#840` (`created_at`,
`updated_at`, `mergeable`, `draft`, `additions`/`deletions`/`changed_files`, base/head, branch, corpo
integral) e as issues `#833`/`#825` (estado aberto, datas, corpo); o conteúdo dos hunks de `ttpf.rs`,
`export.rs`, `main.rs`, `rawtex.rs`, `model_view.rs` (`#831`), `glb.rs`, `shader.wgsl` e `fabric.rs` da
GUI (`#834`), `render3d.rs` e `model_view.rs` (`#835`), `fabric.rs`, `skinoverlay.rs`, `outfit.rs` e
`model_view.rs` (`#838`), do cabeçalho de `blender_simplify_armature.py` e do `README` (`#839`), e todas
as assinaturas de função e testes novos que a `#840` acrescenta.

Não verificado: não rodei `cargo test`, `cargo build`, `python scripts/check_metal_rust_pin.py` nem os
testes do script de Blender; as contagens do corpo da `#840` (`sixng-core` 705, `sixng-gui` 165,
`sixng-cli` 9) e a “verificação visual em 8 capturas headless” são **NAO VERIFICADO**. Não abri o corpo
das PRs `#831`–`#839` (só assunto e diff); o que os corpos prometem além do diff fica **NAO VERIFICADO**.
Reconciliação de contagem: **7 commits = 7 PRs mescladas**, todas squash de um commit com
`merge_commit_sha` igual ao SHA do head; 7 merges depois de `2026-12-06T00:49:30Z` na primeira página de
100 fechadas (que termina em `2026-12-01T03:03:31Z`) batem com os 7 commits do `compare`. A tabela de
pistas do procedimento continua inexistente (critério 3 não avaliável, vigésima nona execução).
