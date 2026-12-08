# holdmysocks/SixNG — atualização de 2026-12-08 01:00

## Resumo

Zero commits e zero merges: o `master` está parado em `014196fb` desde `2026-12-07T23:06:59Z`
(`compare` `identical`, confirmado por `git ls-remote`). A hora tem **uma PR aberta** — `#871`, head
`cee21c9a`, **+1554/−121 em 8 arquivos**, aberta às `2026-12-08T01:05:07Z` — que leva para a exportação
dois efeitos que até agora só existiam no shader: o micro-detalhe de pele (`DETAIL_NORMAL_ATLAS` /
`DETAIL_CONTROL_ATLAS`) e o `tilenormalmap` de tecido, além de destravar o bake de normal overlay em
partes de corpo cujo `base_uv` é 1. O delta de commits é vazio; o que se documenta aqui é o diff da PR
aberta, lido arquivo por arquivo.

## Commits novos (0)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| — | — | — | — |

`gh api repos/holdmysocks/SixNG/compare/014196fbab8fd6e48acf19584d8eea2608a4bdf2...014196fbab8fd6e48acf19584d8eea2608a4bdf2`
devolve `{"status":"identical","ahead_by":0,"behind_by":0,"total_commits":0}`. O head lido por
`repos/holdmysocks/SixNG/commits?per_page=1` é `014196fbab8fd6e48acf19584d8eea2608a4bdf2`, o mesmo do
cursor, e `git ls-remote` devolve o mesmo SHA para `refs/heads/master` e para `refs/tags/v0.43.1`.

O `pushed_at` do repositório avançou para `2026-12-08T01:05:05Z`, **mas não houve escrita na branch
default**: é o envio do branch da PR (`shaders/six-258-skin-cloth-detail-normals`), dois segundos antes do
`PullRequestEvent` de `holdmysocks` às `01:05:07Z` que abriu a `#871`. `updated_at` continua
`2026-12-07T23:50:48Z`, o mesmo valor da hora 00:00.

Teto de 40 commits: não acionou — 0 de 40.

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#871` | Bake skin micro-detail and cloth tilenormalmap normals on export | Assar na exportação (PNG) os normais de micro-detalhe de pele e o `tilenormalmap` de tecido, honrando `--bake-res`; consertar o normal overlay pulado em partes com `base_uv == 1`; preencher `bumptex`/`speculartex`/`speculartex2` de cabeça quando faltam e cair no normal do pai quando a peça de guarda-roupa zera; e evitar aplicação dupla ao recarregar o GLB na GUI | Não casa com hash de `D-xx`; assunto vizinho de `D-03` (normal map em frame tangente errado) e de `D-22` (mips), sem tocá-los |

Metadados verificados: autor `holdmysocks`, `created_at` `2026-12-08T01:05:07Z`, base `master`
`014196fb`, head `cee21c9aa40d1f6050db1b49db25618ee264cdf8`, `mergeable: MERGEABLE`,
`mergeStateStatus: BLOCKED`, 0 comentários, 0 reviews, checks `build (macos-latest)`,
`build (ubuntu-latest)` e `build (windows-latest)` todos `pending` no momento da leitura. Corpo declara
`Fixes #863 (Plane SIX-258)`; a issue `#863` ("Bug Report: Skin normal maps aren't being baked, and they
are still their raw game version", de `2026-12-07T18:03:53Z`) segue **aberta**, com 7 comentários.

### O que o diff faz, por arquivo (head `cee21c9a`)

Soma conferida: 333+296+22+3+185+588+123+4 = **1554** adições e 38+7+1+2+51+12+8+2 = **121** remoções,
batendo exatamente com `additions`/`deletions` da API de PRs.

**`crates/sixng-core/src/skinspec.rs` (+588/−12)** — o núcleo do bake de pele.
- `DetailConfig` (`of()` só para `is_skin_shader`): `slices: [u32; 16]` montado de `DETAIL_TABLE_PARAM`
  (`a6b9e97a`, três words → 16 nibbles via `detail_slices`), `strength: [f32; 2]` de `6022028b.xy`,
  `uv_scale: [f32; 2]` de `6022028b.zw`, `forced_slice` de `24ffd0a6` (default `-1.0`). `cache_key()` é
  FNV-1a de 32 bits sobre `b"skindet1"` + slices + strength + uv_scale, usado no nome do PNG.
- `DetailNormalTile` e `DetailControlTile`: cadeia completa de mips com wrap. O downsample 2×2 parte de
  `sum` em `[2,2]` (normal) e `2u32` (controle), isto é **média + 0,5/255** — o comentário do próprio
  código chama de atenuação para não aliasar o tecido em `1K`/`2K`. `sample_level` é bilinear com
  `rem_euclid` (borda que envolve) e `sample` interpola dois níveis (trilinear).
- `load_detail_normal_tiles` / `load_detail_control_tiles`: cache `OnceLock<Mutex<HashMap<u32, Arc<…>>>>`
  por índice de slice, decodificando com `ttpf::decode_rgba_slice(tx, &data, 0, sl.min(max_sl))` — slice
  pedido acima do total cai no último em vez de falhar.
- `sample_spec2_mask_and_regions`: máscara = `R` de `speculartex2` em bilinear; região = nibble alto de
  `G`, pegando **mínimo e máximo** da vizinhança 2×2 e limitando a 15, que é como o código reproduz o
  `textureGather` do shader. Quando as duas regiões diferem, o bake **média as duas amostras**.
- `bake_detail_normal_with`: `tn.xy += strength.y · mask · (rg·2 − 1)` sobre o normal base, com
  renormalização quando `|xy|² ≥ 1` (zera `z`); LOD isotrópico fixo por textura,
  `lod = clamp(log2(max(uv_scale/target)·tile_dim), 0, 8)`, aplicado por texel com `u·uv_scale`. Respeita
  `bake_target_dims(..., bake_res)` e serializa por `high_res_bake_guard`.
- `bake_detail_control_with`: `srgb→linear`, `clamp(1 + strength.x · mask · (2c − 1), 0, 1)`, reencoda
  com `srgb8` (só canais RGB; alfa intacto).
- `write_baked_detail_normal_png` / `write_baked_detail_control_png`: gravam
  `<stem>_skindet_{key:08x}{res_tag}.png` ao lado do original, com `bake_res_suffix(bake_res)`; devolvem
  `None` (sem gravar) quando a força correspondente é ~0.
- Um `#[test]` novo (`detail_normal_and_control_bake_match_shader_and_average_region_boundaries`, atlas
  4×2 com `speculartex2` de duas regiões).

**`crates/sixng-core/src/fabric.rs` (+296/−7)** — `tilenormalmap` no bake de tecido.
- `NormalTex` novo (mips RG + `sample(u, v, foot)`), carregado por `texture_normal(game, &t.normal_map)`
  e ligado em `Sub.tile_normal`; `Sub.detail_normal_blend` vem de `matlib`.
- `Fabric::has_tile_normal()` = alguma sub-material ativa com `tile_normal` e `detail_normal_blend > 1e-4`.
- `Baked` ganha `nrm_px: Option<Vec<u8>>`; `bake_at_res` passa a ser um invólucro de
  `bake_with_normal(... bake_normal: false)`, então o caminho antigo continua idêntico.
- `bake_with_normal`: flags por texel ganham `FLAG_UV1_FLIP = 1<<3` (Jacobiano UV1→UV0 com `det < 0`) e um
  buffer `rot_byte` de 1 byte por texel com o ângulo `atan2(du.y, du.x)` quantizado em 256 passos, ambos
  propagados junto de `uv`/`foot`/`sub` no BFS do gutter. O normal base é o `bumptex` do tecido,
  redimensionado por `resize_normal_rgba` quando menor, ou plano `[128,128,255,255]`.
- Composição: aplica `rot` do tile, gira por `J^T` (com sinal de `scale`, e espelhamento quando
  `FLAG_UV1_FLIP`), e compõe por RNM (`peddeco::blend_normal_rnm`). Se `detail_normal_blend > 1`, a
  perturbação é **escalada** e o peso do RNM fica em `1.0` (o clamp do `matlib` é `0..2`, então o ramo
  existe de fato).
- Um `#[test]` novo (`bake_with_normal_rotates_tilenormalmap_and_attenuates_high_frequency_weave`) com
  três casos: tile girado 90°, UV1 espelhado e xadrez de alta frequência.

**`crates/sixng-core/src/skinoverlay.rs` (+185/−51)** — o conserto do `base_uv == 1`.
- `bake_rgba_with` é partido: a rasterização de UV0 sai para `rasterize_uv2_map(w, h, uv_dst, uv2,
  indices)`, que devolve `(uv2_map, foot_map)` com o mesmo gutter BFS (16 px até 2K, até 32 px em
  4K/8K) e a mesma prioridade de triângulo distinto sobre strip de cintura não dividida.
- Entram `bake_rgba_ex` / `bake_rgba_ex_with`, que recebem um `uv_dst` **separado** do `uv_base`: o difuso
  continua em UV1 e o normal overlay rasteriza o próprio mapa `UV0 → UV2`. `bake_rgba` fica como invólucro
  com `uv_dst == uv_base`, preservando os chamadores antigos.
- `BAKE_VERSION` 5 → **6** (invalida os `*_skinov_<fp>.png` já assados).
- Um `#[test]` novo (`bake_rgba_ex_bakes_uv0_normals_when_diffuse_uses_uv1`).

**`crates/sixng-core/src/export.rs` (+333/−38)** — integração no `build_drawable` e no tecido.
- Antes do bake de decorações, varre `info.shaders` e, para cada shader de pele visível
  (`!is_hidden`) com `DetailConfig` e com um `speculartex2` que não seja placeholder (`width`/`height`
  > 8), roda **primeiro o normal e depois o controle, em sequência** — o comentário diz que a ordem evita
  que buffers de trabalho ≥ 4K se sobreponham. Troca `st.normal`/`st.base` pelos PNGs assados e marca
  `skin_detail_baked[si]`.
- `detail_json` ganha `baked_normal`, `baked_control` e `baked` (= ambos) em `extras.skin_spec.detail`,
  mas **só** quando o bake aconteceu.
- `bake_fabric`: chave do cache vai de `v8` a **`v9`** e ganha `want_tile_nrm` como componente; se
  `want_tile_nrm` e o `_nrm` ainda não existe, força o rebake; passa o `st.normal` como `base_normal` e
  grava `p_nrm` quando `painted > 0 || had_tile_nrm`.
- O texto de `rec["applied"]` deixa de dizer "Not applied: … the tile normal map" e passa a descrever o
  `tilenormalmap` composto por RNM com `detailnormalblendamount`.
- Preenchimento defensivo de cabeça: injeta `bumptex`, `speculartex`, `speculartex2` e extras de rosto
  mesmo quando o drawable liga `diffusetex` direto; e cai no primeiro normal de pai não nulo (ou no normal
  de pele de cabeça) quando a entrada de guarda-roupa sobrescreve albedo com `Normal == 0`.
- Guarda thread-local `VIEWER_PREVIEW` + `enter_viewer_preview()`/`is_viewer_preview()`.
- Dois `#[test]` novos (`part_skin_normal_falls_back_to_parent_and_bound_head_triggers_spec2_fill` e o do
  guard, no módulo `dictionary_tests`).

**`crates/sixng-core/src/matlib.rs` (+22/−1)** — `DETAIL_NORMAL_BLEND = 0x545a_21f2`
(`detailnormalblendamount`), lido com `num("detailnormalblendamount").unwrap_or(1.0).clamp(0.0, 2.0)`,
`#[serde(default = "default_one")]` em `Layer`/`Tile`/`SubSurface`, e a descrição de `applied` atualizada.

**`crates/sixng-core/src/outfit.rs` (+3/−2)** — remove o `base_uv_idx == 0` do `norm_buf` e passa
`uv_norm = p.uvs.first()` quando `base_uv_idx != 0`, chamando `bake_rgba_ex`.

**`crates/sixng-gui/src/glb.rs` (+123/−8)** — ao recarregar um GLB exportado, lê `baked`/`baked_normal`/
`baked_control`; quando ambos estão assados, **suprime** `spec2`, `normal_sheet` e `control_sheet` e zera
as duas forças; com bake parcial, zera só o canal assado. `occlusion` e `translucency` continuam vindo do
`extras`. Um `#[test]` novo (`load_suppresses_live_skin_detail_when_baked_while_keeping_occ_and_sss`).

**`crates/sixng-gui/src/model_view.rs` (+4/−2)** — o mesmo destravamento do `base_uv != 0` no
`bake_skin_overlays` da GUI (com `uv_norm = uv[0]`) e `enter_viewer_preview()` em volta de
`export_entry` no `export_load_shaped`, para a prévia do visualizador não assar o detalhe que ela aplica
em tempo real.

### Observações de diff

- `had_tile_nrm` é recalculado logo depois de `want_tile_nrm`, com a mesma expressão
  (`want_tile_nrm && fab.has_tile_normal()`) — redundante, sem efeito.
- `rot_byte` quantiza o ângulo em 256 passos: erro máximo de ~0,7° (meio passo de 1,406°), abaixo do que a
  precisão de `u8` do `FLAG_UV1_FLIP` já implica, mas é uma perda que o shader não tem.
- O downsample dos atlas soma 0,5/255 antes de normalizar (`sum` inicia em 2), então um mip de um tile
  uniformemente +X converge para o valor original, mas um tile neutro converge para 128,5/255 e não
  128/255 — desvio de meio nível, coerente com o propósito declarado (anti-alias), não neutro.
- `bake_detail_normal_with` calcula o LOD uma vez por textura (isotrópico), não por texel: em superfícies
  com `uv_scale` muito anisotrópico o detalhe pode sair mais borrado ou mais nítido que o shader.
- O ramo `blend > 1.0` multiplica `nx0`/`ny0` **antes** do RNM e fixa o peso em 1,0; como o `matlib` aceita
  até 2,0, o resultado em `blend = 2` é o dobro da perturbação, não o dobro da mistura.
- O bake de detalhe de pele roda sobre `st.normal`/`st.base` já materializados; se o `--bake-res` for maior
  que o normal de origem, `bake_target_dims` amplia o buffer e o detalhe é aplicado já ampliado.
- Os 8 arquivos não incluem `shader.wgsl`, `render3d.rs` nem as structs de `glb::*`: o caminho de render em
  tempo real não muda nesta PR, o que é verificável pela lista de arquivos da API (não pela mensagem).
- 5 `#[test]` novos no total, exatamente os 5 que o corpo da PR alega.

## Pull requests mesclados (0)

Nenhum merge desde `2026-12-07T23:06:59Z`. A página de 100 PRs fechadas por `updated` descendente
(`repos/holdmysocks/SixNG/pulls?state=closed&sort=updated&direction=desc&per_page=100`) termina em
`2026-12-01T21:14:36Z`, abaixo do cursor, então a janela inteira está coberta; o merge mais recente da
página é a `#869` (`merged_at` `2026-12-07T23:06:59Z`, merge `014196fb`), que é exatamente o `last_run`.

## Cruzamento com o catálogo

- **Corrige `D-xx`?** Não por hash. `grep` de `cee21c9a` e `014196fb` em `catalogo/defeitos.csv` = 0; os
  únicos hashes de correção do `SixNG` no catálogo continuam `b7fbe3a` (`D-01`) e `839e852` (`D-03`).
- **`D-03`** ("Normal map iluminado em frame tangente errado e flip duplo de verde", corrigido em
  `839e852`) é o vizinho de assunto mais próximo: a `#871` acrescenta perturbação de normal em espaço
  tangente UV0 com convenção DirectX (`+Y` para baixo) e reconstrução de `Z`, e reorienta o normal de tile
  para UV0 por `J^T`. É o mesmo **assunto**, em outro estágio (bake de exportação, não o shader ao vivo), e
  a PR não altera o `shader.wgsl`. Não fecha nem reabre `D-03`.
- **`D-22`** ("Contagem de mips subcontada pelo descritor") também é vizinho: a PR constrói as cadeias de
  mips dos atlas por conta própria (`DetailNormalTile`/`DetailControlTile`) em vez de confiar na contagem
  do descritor. É contorno, não correção da linha do catálogo.
- **Abre defeito novo?** Nenhum defeito observado em execução — não houve build nem export nesta
  verificação além do `cargo test`. Candidatos a linha nova, todos **não confirmados**:
  (i) `extras.skin_spec.detail.baked` é gravado só quando o bake ocorre, então um GLB exportado antes desta
  PR e recarregado depois mantém o detalhe vivo aplicado — não há campo de versão no `extras`;
  (ii) o LOD isotrópico por textura (acima) diverge do shader em UV anisotrópico;
  (iii) `bake_detail_control_with` mexe só em RGB e deixa alfa como estava, o que é correto para difuso
  opaco mas não foi testado com `alpha_preserved`.
- **`D-20`** ("expressão da lista de cores do sticker, defeito de branch, nunca chegou ao master") não tem
  relação: o branch da `#871` é `shaders/six-258-skin-cloth-detail-normals`.

## Confiança

**Verificado nesta execução**
- `compare/014196fb...master` = `identical` (0/0) e head `014196fb` por dois caminhos independentes
  (`repos/.../commits?per_page=1` e `git ls-remote refs/heads/master`).
- `default_branch` dos dois ativos igual ao estado (`master`, `main`).
- Lista de arquivos e contagem de linhas da `#871` pela API (`pulls/871/files`), com a soma batendo
  1.554/121; os 8 diffs lidos (214.634 bytes de patch), incluindo os 5 `#[test]` novos.
- Estado da PR (`MERGEABLE`/`BLOCKED`, 0 comentários, 0 reviews), os 3 checks `pending`, a base
  `014196fb` e o head `cee21c9a`.
- Issues do repositório: `#863` aberta com 7 comentários, `#870` aberta, `#858`/`#762` fechadas.
- Página de 100 PRs fechadas cobrindo a janela inteira (termina em `2026-12-01T21:14:36Z`), com a `#869`
  como merge mais recente.
- Árvore do head da PR (`cee21c9a`) baixada por `codeload` (4.377.945 bytes) e
  `cargo test -p sixng-core --lib --offline` executado sobre ela: **736 passed / 0 failed / 7 ignored**,
  **exit 0**. O baseline do head `014196fb` (hora 23:00) era 732 passed, então os **4** testes novos de
  `sixng-core` desta PR entram exatamente: `part_skin_normal_falls_back_to_parent_and_bound_head_triggers_spec2_fill`,
  `bake_with_normal_rotates_tilenormalmap_and_attenuates_high_frequency_weave`,
  `bake_rgba_ex_bakes_uv0_normals_when_diffuse_uses_uv1` e
  `detail_normal_and_control_bake_match_shader_and_average_region_boundaries`, todos `ok`. O quinto
  `#[test]` novo (`load_suppresses_live_skin_detail_when_baked_while_keeping_occ_and_sss`) está em
  `crates/sixng-gui/src/glb.rs` e não roda nesse filtro.
- Os 13 `gone` reconferidos por HTTP (nove 451, quatro 404).

**NAO VERIFICADO**
- Funcionamento visual do bake: o corpo da PR alega inspeção de recortes em 4K/8K e medições de pico de
  memória (607 MiB a 4K, 1,25 GiB a 8K); nada disso foi reproduzido — não houve export com assets do jogo
  nesta verificação.
- `cargo test --workspace` (só o `-p sixng-core --lib` foi pedido) e `scripts/check_metal_rust_pin.py`.
- Os checks de CI da PR, que estavam `pending`; o resultado deles não foi esperado.
- Se a média das duas regiões de `speculartex2` reproduz exatamente o `textureGather` do shader em borda
  de região com filtro bilinear: a correspondência é declarada no comentário do código e num teste
  sintético de atlas 4×2, não conferida contra o shader.
