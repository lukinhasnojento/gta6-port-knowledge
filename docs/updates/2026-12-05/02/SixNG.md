# holdmysocks/SixNG — atualização de 2026-12-05 02:00

## Resumo

A fila de 18 commits deixada pela execução de 01:00 (`#796`–`#819`) fecha nesta hora: são 18
squashes de PR, de `d7aec65c` (2026-12-03T07:36Z) a `8f8114d4` (2026-12-04T22:48Z), e a contagem
de merges na janela bate 1:1 (18 commits, 18 PRs). O tema é a camada de roupa/acessório de ped:
novo catálogo de clothskin lido de PSO e de wardrobes `0x7a`, exportação das texturas-fonte cruas,
metallicRoughness para shaders PBR, cabelo-em-roupa (clothing-with-fur) sem depender do TOC, além
de um script Blender de facial rig e do modo `--rig helpers`. Uma correção declarada (`#814`,
`Fixes #811`) foi confirmada pelo diff. Cursor avança até o head.

## Commits novos (18)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `d7aec65c` | Brandon Villar | chore: bump version to 0.31.4 (#796) | Só `Cargo.toml` (+1/−1) e `Cargo.lock` (+3/−3): versão do workspace. Nenhum código. |
| `5166b446` | Brandon Villar | pedlook: dynamic multi-token ped model name recovery and version-tolerant cutscene catalog (#797) | `pedlook.rs` +974/−27. O catálogo de cutscene passa a ser lido por um struct mínimo próprio (`SceneCatalog`) que ignora `CATALOG_VERSION`, então cache antigo com `dicts`/`files` continua servindo. `NAMES_VERSION` 5→6. Nova recuperação de nomes estruturados: `KeySet` com bloom de 16 KB (2 048 `u64`) e joaat incremental (`joaat_step`/`joaat_finish`); vocabulário extraído das text tables (só as "em inglês" — ≥5 strings com `" the "` — senão todas): palavras de 3–24, compostos de duas palavras com frequência ≥2 e tokens curtos ≤14. Semeia códigos de região de 2 letras sondando pares `s_f_x_<cc>_<w>_00`/`s_m_x_<cc>_<w>_00`; varre stems de serviço no vocabulário; expande `_00`..`_15` parando após 2 faltas; e faz descoberta de arquétipos ambientais de 9 tokens em ponto fixo (até 3 rodadas de região/estilo/corpo/tier). Confirmação exige ≥3 acertos, par f/m, par de dois tiers ou match no id de 64 bits de `scene_peds`; `is_model_name` passa a aceitar o token de idade `k`/`i`. |
| `02277793` | Brandon Villar | chore: bump version to 0.31.5 (#798) | Só versão (`Cargo.toml` +1/−1, `Cargo.lock` +3/−3). |
| `2ca15992` | Brandon Villar | Export per-model folders and --raw-textures collector (PR 1/2) (#800) | Novo `rawtex.rs` (397 linhas): `RawTexSink` grava PNGs em `<root>/<categoria>/`, deduplica por caminho relativo (inclusive entre threads) e escreve `manifest.json` ordenado com `part`/`material`/`slot`/`hash`/`note`. `enter()`/`current()` expõem o sink ao processo. Flag `--raw-textures` em `outfit`, `vehicle`, `weapon` e `export`, mais `+Raw tex` na GUI. `library.rs` resolve a subpasta por modelo (`characters/<stem>`, `vehicles/<model_key>`, `weapons/<stem>`) e cai para a pasta plana antiga quando o prefixo casa. `link_textures` copia cada textura decodificada (e a embutida) para `raw_textures/base/` com o papel do slot no manifesto. |
| `13b1dde4` | Brandon Villar | export(peds): wire raw source textures for tattoos, hair under-layers, skin overlays, and fabric (#802) | Liga os coletores crus: `tattoos/` recebe cada slot de cada camada de decoração (diffuse, normal, spec, spec_aux, spec2 e a máscara pareada) nomeado pelo hash; `fabric/` recebe, por sub-material ativo (até 8), `tilematerialmap`, `tilenormalmap`, `tintablepatternmap` e `tintmaskmap_<n>` mais os três mapas do `StitchAtlas` quando há costura; `hair_under/` recebe `mask`/`direction`/`detail` de todas as zonas (nota diz se é escalpo/TEXCOORD_3 ou corpo/TEXCOORD_2) e `skin_overlays/` recebe `mask`/`tile`/`normal`, todos com cache por hash. `bake_decorations` ganha `part` para etiquetar o manifesto. |
| `3dbd89a1` | Brandon Villar | chore: bump version to 0.32.0 (#803) | Só versão. |
| `f7257634` | Brandon Villar | scripts: add pure-Python procedural Blender facial control board (blender_facerig.py) (#805) | Novo script de 1 506 linhas (mais 98 de teste): monta um board facial de 41 ossos ao lado da cabeça, `FACERIG_ROOT` com `Copy Transforms` para `SKEL_Head` (fallback `BM_Head` Location+Rotation para escala de cabeça não distorcer o curso), widgets em coleção oculta `WGT_*`, `Limit Location`/`Limit Rotation` por driver (`SLIDER_TRAVEL = 0.01 m`, `ROT_TRAVEL = 1/3 rad`), alvos `EyeTargetMaster`/`EyeTarget.L-R`/`EyeTrack.L-R` derivados de `FB_L/R_Eyeball` com `Copy Rotation`, detecção das malhas por shape keys `face_*` e instalação de até 340 drivers (99 diretos + 241 correções), pulando chave/dependência ausente com relatório. Roda como `blender --python` ou como add-on 4.3+/5.x. |
| `b4353c0b` | Brandon Villar | Add reverse ped-usage lookups and baked-helpers rig mode (#808) | Novo `Cmd::PedUsers` com exatamente um de `--drawable`, `--texture` ou `--groom`, devolvendo `peds` com contagem de nomeados e `ped_0x…`; o core ganha `peds_using_drawable/texture/groom`. Novo `RigMode::BakedHelpers` (`--rig helpers`): `is_baked_helper_bone` mantém tudo exceto `BM_*`/`GM_*`; `simplify_rig_with` passa a compartilhar o bake de body-shape e a ortogonalização de binds dos dois modos, e no modo helpers quantiza até 8 influências em `JOINTS_0/WEIGHTS_0` + `JOINTS_1/WEIGHTS_1` (maior resto) em vez de colapsar para 4. Cabelo de cabeça também é preso a `SKEL_Head` nesse modo. |
| `9f294bab` | Brandon Villar | Export glTF metallicRoughnessTexture for standard & ped PBR shaders (Refs #806) (#807) | Corrige a documentação dos slots (`c6f46e79` = `speculartex`, R metal / G rugosidade linear em `standard*` e `ped_standard*`; `2bb2ede8` = `lyr0materialatex` em 2 camadas) e cria `rg_pbr_spec_slot`, que decide por família de shader e exclui skin/head/eye/MUV/vehicle/foliage/water/3–4 camadas. `write_rg_mr_png` reempacota para `R=255, G=G, B=R` (descarta o Z reconstruído do BC5) em `<stem>_mr.png` e o material glTF usa esse URI. Textura BC5 marcada como `speculartex`/`speculartex2`/`lyr0materialatex` deixa de ser classificada como normal map. |
| `db256851` | Brandon Villar | GUI: add clickable 'Used by peds' lookups and Rig mode selector (PR 3/3) (#809) | Seletor de rig (`native`/`helpers`/`simple`) na biblioteca e no viewer, com rótulo e tooltip por modo; seção expansível "Used by N peds" para drawable, groom e hash de wardrobe, com link que abre o ped e rótulo `cs_ali (Ali)` ou `ped_0xdeadbeef`; `texture_view` ganha os usuários do hash. |
| `dabcaac8` | Brandon Villar | chore: bump version to 0.33.0 (#810) | Só versão. |
| `030fd4fa` | Brandon Villar | Add cached standalone clothing skin lookup from wardrobe PSO and 0x7a items (#812) | Novo `clothskin.rs` (752 linhas). Percorre o índice de `packs.rpf` em paralelo, lê itens `f795e8ba` de PSOs e de recursos `0x7a`, segue a cadeia `TemplateName` (até 6 níveis, com detecção de ciclo), prefere o estado `base`, e ignora o branco `5d7a3a87cc19967d` e os dummies `2e679672…`/`d2288f45…`/`13b3a5b9…`. Resolve `Material`→`skinspec` para `spec`/`spec2`, aceita `[0,0,0]` como cor preta real só quando a paleta não é `ped_tint_generic_clean`, e escolhe uma variante por GUID com ranking (sRGB pintado > preset de tecido > tint de 3 linhas com paleta explícita > cor plana > paleta fallback). Cache versionado em `<work>/index/cloth_skins.json`. |
| `82d89ea3` | Brandon Villar | Fix 3-row ped clothing tinting and standalone MUV clothskin textures (Fixes #811) (#814) | Correção. Novo `bake_ped_3row_diffuse_png` aplica `pedtint::bake_tint_3row` a `diffusetex` linear: `col = palette(G, r0)`, lerp por R para `r1` e por B para `r2`, exatamente a fórmula descrita como `PS_DeferredPedTexturedNC`. `bake_ped_tint` deixa de exigir `mean_r ≥ 240` e alfa 96–160 para shaders MUV (o `speculartex2` pode ser o dummy `5d7a3a87…` ou um mapa escuro de balaclava) e escolhe entre mapa empacotado e `speculartex2` conforme existam. `is_three_row_tint_mask` separa máscara RGB (≥25 % dos pixels com `R<16 && B<16`) de abrasão centrada em 128. `ClothSkinFallback` leva tint/cor plana/preset do registro da cabeça para partes sem override de outfit; `pedtint::resolve` passa a tratar `[0,0,0]` como preto real quando a paleta é explícita; `bake_fabric` aceita o stub `cloth_preset`. |
| `3d8964c9` | Brandon Villar | hair: load clothing-with-fur grooms, garment-albedo tinting, and outfit tex_remap (#813) | `garment_fur_sets` resolve colour set e param set do `hairsets` pelo GUID do wardrobe ou por `asset_id(placeholder)` e marca `needs_surface_tint` quando o set é branco puro (`is_albedo_tinted_colour_set`, todos os stops ≥0.99). `SkinTint::from_glb_in` passa a ler PNG externo relativo ao GLB, restringe a amostragem a um único drawable (para roupa vizinha não vazar cor na costura) e guarda uma `SurfaceUvTex` quando todas as primitivas compartilham uma imagem; `uv_matches_groom` valida o `root_uv` do groom contra o `TEXCOORD_0` da malha (erro mediano < 0.05 UV). `PartFx.tex_remap` propaga remaps de textura do outfit (trocas de máscara de tint e de normal) para `ExportOptions`. |
| `299bfa4e` | Brandon Villar | Bump version to 0.34.0 (#815) | Só versão. |
| `c8846f8f` | Brandon Villar | hair: infer clothing-with-fur links without TOC cipher and sample root_uv without strand tables (#817) | `hairlink.rs` +681/−1, `CACHE_VERSION` 6→7. Descobre drawables de roupa com pelo (tipo `dr`, sem `cr`/hair/beard/brows/lashes no nome, presentes na tabela de peças e em `hairsets`), marca como livres os slots alfabéticos onde eles caem, agrupa peças em cadeias de LOD (mesmos ossos, root box a 2 mm, menos fios) e distribui as peças aos drawables do intervalo por DP monotônico (aceita n, n−1 ou n+1 peças e pula peças de gap) mais casamento húngaro por distância mediana raiz→malha, exigindo `SKEL_*` compatível (75 %) e caixa do groom dentro da malha +15 cm. |
| `a5b83a3f` | Brandon Villar | GUI: add one-click Animation Exporter buttons in Model Viewer (#818) | Botões `Export clip (.glb)` e `Export dict (N)` no viewer, montando a linha de comando `anim-only` para personagem, animal, cutscene e dicionário; `clip_export_stem` gera nome legível, limitado e sem colisão (`anim@demo/walk` → `anim_demo__walk`); usa o rig mode selecionado. |
| `8f8114d4` | Brandon Villar | Bump version to 0.35.0 (#819) | Só versão. Head atual. |

## Pull requests abertos (0)

Nenhuma PR aberta acima do cursor `last_pr_number = 819`. A lista de abertas devolveu vazio para
`number > 819`.

## Pull requests mescladas (18)

Todas são squash: o `merge_commit_sha` é o próprio commit da linha. A numeração não segue a ordem
de merge (`#808` entrou 27 s antes de `#807`; `#813` entrou 2 min depois de `#814`; `#800` antes de
`#799`/`#801`, que não existem como PR mesclada).

| # | Título | Merge (sha · merged_at) | O que entrou de fato |
|---|---|---|---|
| `#796` | chore: bump version to 0.31.4 | `d7aec65c` · 2026-12-03T07:36:56Z | Só versão. |
| `#797` | pedlook: dynamic multi-token ped model name recovery and version-tolerant cutscene catalog | `5166b446` · 2026-12-03T08:01:45Z | Recuperação de nomes 6/9 tokens e leitura tolerante de catálogo antigo. |
| `#798` | chore: bump version to 0.31.5 | `02277793` · 2026-12-03T08:05:31Z | Só versão. |
| `#800` | Export per-model folders and --raw-textures collector (PR 1/2) | `2ca15992` · 2026-12-03T17:41:42Z | `RawTexSink` + flag + subpastas por modelo. |
| `#802` | export(peds): wire raw source textures for tattoos, hair under-layers, skin overlays, and fabric | `13b1dde4` · 2026-12-03T18:18:09Z | Quatro coletores crus ligados ao sink. |
| `#803` | chore: bump version to 0.32.0 | `3dbd89a1` · 2026-12-03T18:22:57Z | Só versão. |
| `#805` | scripts: add pure-Python procedural Blender facial control board | `f7257634` · 2026-12-04T03:50:53Z | `blender_facerig.py` (1 506 linhas) + testes. |
| `#808` | Add reverse ped-usage lookups and baked-helpers rig mode | `b4353c0b` · 2026-12-04T12:53:10Z | `ped-users` no CLI e `--rig helpers` com 8 influências. |
| `#807` | Export glTF metallicRoughnessTexture for standard & ped PBR shaders | `9f294bab` · 2026-12-04T12:53:37Z | Repack RG→glTF MR e correção dos papéis dos slots. |
| `#809` | GUI: add clickable 'Used by peds' lookups and Rig mode selector (PR 3/3) | `db256851` · 2026-12-04T13:32:19Z | Widgets de usuários do ped e combo de rig. |
| `#810` | chore: bump version to 0.33.0 | `dabcaac8` · 2026-12-04T13:36:35Z | Só versão. |
| `#812` | Add cached standalone clothing skin lookup from wardrobe PSO and 0x7a items | `030fd4fa` · 2026-12-04T18:19:11Z | `clothskin.rs` com ranking e cache. |
| `#814` | Fix 3-row ped clothing tinting and standalone MUV clothskin textures (Fixes #811) | `82d89ea3` · 2026-12-04T18:59:32Z | Tint de 3 linhas, fallback de clothskin, `[0,0,0]` preto real. |
| `#813` | hair: load clothing-with-fur grooms, garment-albedo tinting, and outfit tex_remap | `3d8964c9` · 2026-12-04T19:01:30Z | Tint por albedo da roupa, `root_uv` e `tex_remap`. |
| `#815` | Bump version to 0.34.0 | `299bfa4e` · 2026-12-04T19:08:03Z | Só versão. |
| `#817` | hair: infer clothing-with-fur links without TOC cipher and sample root_uv without strand tables | `c8846f8f` · 2026-12-04T21:56:44Z | Inferência de vínculo sem TOC (DP + húngaro). |
| `#818` | GUI: add one-click Animation Exporter buttons in Model Viewer | `a5b83a3f` · 2026-12-04T22:39:57Z | Botões de export de clipe/dicionário. |
| `#819` | Bump version to 0.35.0 | `8f8114d4` · 2026-12-04T22:48:46Z | Só versão; head atual. |

## Cruzamento com o catálogo

- **Nenhum hash de catálogo.** Os 18 hashes de commit (e os 18 `merge_commit_sha`, que coincidem)
  foram conferidos contra os 382 tokens hexadecimais de `catalogo/defeitos.csv`, inclusive por
  prefixo de 7 nos dois sentidos: zero interseção. Nenhuma linha de `SixNG` cita qualquer um dos
  commits desta hora.
- **D-02** (TOC do RPF9 nunca lido) é tocado **por mecanismo**, não por hash: `030fd4fa` monta o
  catálogo de clothskin a partir do índice do `packs.rpf` + metadados de PSO/`0x7a`, e `c8846f8f`
  infere os vínculos de cabelo-em-roupa sem o cipher do TOC — os dois contornam a ausência da
  leitura do TOC em vez de implementá-la. **Não fecha D-02.**
- **D-11** (parâmetros de material lidos no offset errado) não é reivindicado aqui: `9f294bab`
  corrige o **papel** de um slot (`c6f46e79`/`2bb2ede8` como metal/rugosidade), o que muda a
  interpretação dos canais, mas nenhum offset de parâmetro é alterado no diff.
- **Nenhum defeito novo é aberto por leitura de diff.** O candidato mais próximo seria a mudança de
  significado de `c6f46e79` por família de shader, e o diff fecha isso com a lista de exclusão de
  `rg_pbr_spec_slot` e o teste `rg_pbr_spec_slot_covers_verified_standard_and_ped_and_excludes_special`.

## Confiança

- **Verificado:** os 18 diffs foram lidos (não só as mensagens); a contagem do `compare`
  (`ahead_by = 18`, `behind_by = 0`, `status = ahead`) e a lista de 18 merges conferem 1:1; os
  hashes das PRs acima são os `merge_commit_sha` devolvidos pela API REST; `default_branch` é
  `master`; a lista de PRs abertas acima de `#819` está vazia.
- **Não verificado:** nada foi compilado ou executado — nenhum `cargo build`, `cargo test`, Blender
  ou asset do jogo. Os números de comportamento citados (16 KB de bloom, 340 drivers, 8 influências,
  limiares de 25 %/15 cm/0.05 UV) vêm do código e dos comentários dos próprios commits, não de
  medição. Os testes unitários adicionados nos diffs existem, mas não foram rodados aqui.
- **Ressalva de escopo:** esta hora cobre apenas os 18 commits que estavam pendentes; o restante da
  dívida anterior do `SixNG` já foi documentado nas horas de 00:00 e 01:00. O teto de 40 commits não
  foi atingido, então o cursor vai ao head sem `commit_cursor`/`head_at_run`.
