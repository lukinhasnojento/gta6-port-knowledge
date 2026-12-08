# holdmysocks/SixNG — atualização de 2026-12-08 02:00

## Resumo

Dois commits na branch default, ambos de PRs mescladas na janela: `#871` (`182a93a5`, 01:23:16Z), que
assa microdetalhe de pele e `tilenormalmap` de tecido nos PNGs de export, e `#872` (`0c216c3d`,
01:54:29Z), o bump `0.43.1` → `0.44.0`. A `#871` é a mesma PR que a execução das 01:00 documentou
aberta: o diff do commit tem o **mesmo SHA-256** do diff da PR (107.340 bytes nos dois) e a árvore do
commit é a do head da PR (`7d05cc9e…`). Nenhuma PR aberta sobrou e a issue `#863` fechou 1 s depois do
merge.

## Commits novos (2)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `182a93a506bb9af7dc28cf1dbd781495a17f1eeb` | Brandon Villar (`foiler25@gmail.com`), `2026-12-08T01:23:15Z` | `Bake skin micro-detail and cloth tilenormalmap normals on export (#871)` | Um único commit sobre `014196fb`, **+1554/−121 em 8 arquivos**. **`skinspec.rs` (+588/−12):** extrai `DetailConfig::of` (slices de `a6b9e97a`, `strength`/`uv_scale` de `6022028b`, `forced_slice` de `24ffd0a6`, chave FNV-1a `skindet1` sobre slices + forças + escalas para o nome do PNG) e cria `DetailNormalTile`/`DetailControlTile` com cadeia de mips própria (downsample 2×2 com semente `sum = 2` e divisão por 4, isto é média arredondada); `bake_detail_normal_with` reproduz `shader.wgsl::skin_detail`: máscara = `speculartex2.R` bilinear, região = nibble alto de `G` com média das duas regiões quando `gmin>>4 != gmax>>4`, `xy += strength.y·mask·(tile·2−1)` e `Z = sqrt(max(1−x²−y²,0))` com renormalização quando a soma passa de 1; `bake_detail_control_with` faz `lin *= clamp(1 + strength.x·mask·(2c−1), 0, 1)` em sRGB linearizado e volta a sRGB. Os dois respeitam `bake_target_dims(..., bake_res)` e `high_res_bake_guard`; `write_baked_detail_normal_png`/`write_baked_detail_control_png` gravam `<stem>_skindet_{key:08x}{res_tag}.png` ao lado do original. **`export.rs` (+333/−38):** em `build_drawable`, quando `o.png` e **não** é prévia do viewer, roda o passe de normal e depois o de controle **em sequência** (para os buffers de 4K+ não se sobreporem), troca `st.normal`/`st.base` pelo PNG assado e grava `baked_normal`/`baked_control`/`baked` em `extras.skin_spec.detail`; acrescenta `enter_viewer_preview`/`is_viewer_preview` (thread-local + guard RAII), `resolve_part_skin_normal` (normal do pai quando a peça zera `Normal`) e `head_needs_spec_or_normal_fill` (cabeça com `diffusetex` mas sem `bumptex`/`speculartex`/`speculartex2`), com o preenchimento correspondente nos dois caminhos de `head_skin_shaders`. **`fabric.rs` (+296/−7):** `NormalTex` de 2 canais com mips *wrapping* e amostragem trilinear por LOD isotrópico; `Tile`/`Sub`/`SubSurface` ganham `detail_normal_blend` (`detailnormalblendamount`); `bake_with_normal` grava por texel `rot_byte` (ângulo `atan2` do eixo U do UV1 quantizado em 256 passos) e o bit 3 (`FLAG_UV1_FLIP`) no buffer de flags, propaga os dois no BFS do gutter, gira a normal do tile de tile→UV1→UV0 por `J^T`, e compõe por `peddeco::blend_normal_rnm` sobre o `bumptex`; a chave do cache vai de `v8` a `v9` e `need_nrm` entra na condição de reconstrução. **`skinoverlay.rs` (+185/−51):** extrai `rasterize_uv2_map` e passa a aceitar `uv_dst` separado em `bake_rgba_ex`/`bake_rgba_ex_with`, rasterizando um mapa `UV0→UV2` próprio para o alvo de normal quando o difuso está em UV1; `any_norm_hit` conta como camada pintada; `BAKE_VERSION` 5→6. **`matlib.rs` (+22/−1):** `DETAIL_NORMAL_BLEND = 0x545a_21f2`, default `1.0`, `clamp(0,2)`. **`glb.rs` (+123/−8):** ao recarregar o GLB exportado, suprime `spec2`/`normal_sheet`/`control_sheet` e zera a força correspondente quando aquele canal já está assado, preservando oclusão e translucidez. **`model_view.rs` (+4/−2):** remove o gate `base_uv == 0` do normal overlay e envolve `export_load_shaped` em `enter_viewer_preview`. **`outfit.rs` (+3/−2):** mesma remoção de gate no export de outfit. |
| `0c216c3d01ec34795eec510426857b91c6914c2b` | Brandon Villar (`foiler25@gmail.com`), `2026-12-08T01:54:28Z` | `chore: bump version to 0.44.0 (#872)` | **+4/−4 em 2 arquivos**, pai `182a93a5`. `Cargo.toml` `[workspace.package] version = "0.44.0"`; `Cargo.lock` muda `version` de `sixng-cli`, `sixng-core` e `sixng-gui` para `0.44.0`. Nada mais. |

## Pull requests abertos (0)

`pulls?state=open` devolve lista vazia. O `open_issues_count` do repositório é 1, e a única entrada é a
issue `#870` (não é PR).

## Pull requests mesclados (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#871` | Bake skin micro-detail and cloth tilenormalmap normals on export | `182a93a5`, `merged_at` `2026-12-08T01:23:16Z` | Um commit sobre `014196fb` (não é merge de dois pais), árvore idêntica ao head da PR `cee21c9a` (`7d05cc9e…`) e diff byte a byte igual ao de `pulls/871` (SHA-256 `9658404d…`, 107.340 bytes). Entrou exatamente o que a PR prometia: bake de microdetalhe de pele (normal + controle) e de `tilenormalmap` de tecido no export, correção do overlay de normal em partes com `base_uv == 1`, preenchimento defensivo de `bumptex`/`speculartex`/`speculartex2` em cabeças que só têm `diffusetex`, e supressão do detalhe em GPU ao recarregar o GLB já assado. Fechou a `#863` no segundo seguinte (`closed_at` `01:23:17Z`). |
| `#872` | chore: bump version to 0.44.0 | `0c216c3d`, `merged_at` `2026-12-08T01:54:29Z` | Bump de workspace e dos três pacotes, `0.43.1` → `0.44.0`; +4/−4, sem código. |

## Cruzamento com o catálogo

- **Corrige `D-03`?** Não. `D-03` ("Normal map iluminado em frame tangente errado e flip duplo de
  verde") está registrado como corrigido em `839e852`, cujo diff mexe em `drawable.rs` (doc do frame dos
  tangentes), `glb.rs` (`uv0_tangents`, inserido antes de `half`, :348), `render3d_metal4.rs` e
  `shader.wgsl` — o frame passa a ser construído do UV0 e o verde é lido como está (DirectX). A `#871`
  **não toca** `render3d_metal4.rs` nem `shader.wgsl`, e o trecho que toca em `glb.rs` é
  `load_materials_and_images` (:1819), função diferente da do conserto de `D-03`; o bake novo escreve
  normal com convenção DirectX (`+Y` para baixo), a mesma que `D-03` fixou na renderização. Nenhum
  caminho do conserto de `D-03` foi reescrito.
- **Corrige `D-22`?** Não. `D-22` é a contagem de mips subcontada pelo descritor do TTPF; as cadeias de
  mips novas são construídas em CPU sobre o RGBA já decodificado (`NormalTex`, `DetailNormalTile`,
  `DetailControlTile`), sem ler contagem de mip do descritor.
- **Abre defeito novo?** Nada provado por leitura de diff; ficam registradas as observações abaixo, que
  são de código, não de resultado em imagem:
  - `had_tile_nrm = want_tile_nrm && fab.has_tile_normal()` recalcula a mesma expressão que `want_tile_nrm`
    já continha (`fab.has_tile_normal() && !is_viewer_preview()`), no mesmo escopo — redundante.
  - O downsample das três cadeias de mips usa `sum = 2u32` e divide por 4, o que é média **arredondada**;
    um tile neutro `128` converge para `128,5 → 128` no primeiro passo, mas o viés de +0,5/255 existe em
    todos os níveis.
  - O LOD é isotrópico (`foot` é o maior dos dois eixos); com UV anisotrópico o sample difere do
    `textureSampleGrad` do hardware, ao contrário do que o comentário "1:1" sugere.
  - `blend > 1.0` multiplica a perturbação e **fixa** o peso do RNM em `1.0`, embora `matlib` aceite
    `detailnormalblendamount` até `2.0`.
  - `bake_detail_control_with` mexe só em RGB e devolve o alfa intacto.
  - `resolve_part_skin_normal` cai no **primeiro** normal não nulo e armazenado da lista de
    `part_skins`, dependente da ordem quando há mais de um.
  - `head_needs_spec_or_normal_fill` testa `HEAD_SHADERS` e usa `1e77bf4c` literal para `bumptex`.

## Confiança

**Verificado:** `compare/014196fb...master` = `ahead` 2 / `behind` 0, head
`0c216c3d01ec34795eec510426857b91c6914c2b`; os dois commits lidos pelo diff inteiro (107.340 bytes do
`182a93a5` + 1.019 bytes do `0c216c3d`), com a soma por arquivo da API batendo com o corpo da PR
(1554/121 em 8 arquivos) e o diff do squash idêntico ao da PR (SHA-256 `9658404d…`); árvore do commit
igual à do head da PR (`7d05cc9e…`), o que faz valer para este código a execução de testes das 01:00
sobre a mesma árvore — `cargo test -p sixng-core --lib --offline` = **736 passed / 0 failed / 7 ignored**,
exit 0, incluindo os quatro testes novos de `sixng-core` (`part_skin_normal_falls_back_to_parent_and_
bound_head_triggers_spec2_fill`, `bake_with_normal_rotates_tilenormalmap_and_attenuates_high_frequency_
weave`, `bake_rgba_ex_bakes_uv0_normals_when_diffuse_uses_uv1`,
`detail_normal_and_control_bake_match_shader_and_average_region_boundaries`); lista de PRs abertas vazia,
`#872` com `merged_at` `01:54:29Z` e `open_issues_count` 1; `#863` com `closed_at` `01:23:17Z`; página de
30 fechadas por `updated` desc terminando em `2026-12-06T14:51:36Z`, abaixo do `last_run`
(`2026-12-07T23:06:59Z`).

**NAO VERIFICADO:** o E2E visual em 4K/8K que o corpo da PR alega (recortes de poro/vinco de lábio, trama
de denim girada, picos de 607 MiB a 4K e 1,25 GiB a 8K), `cargo test --workspace` (o corpo alega 915
passed), `scripts/check_metal_rust_pin.py` e os checks de CI da PR, que estavam `pending` às 01:05; o
efeito em imagem do viés de mip e do LOD isotrópico apontados acima; e se o normal DirectX assado é
consumido com a mesma convenção fora do viewer do projeto.
