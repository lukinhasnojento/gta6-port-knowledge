# holdmysocks/SixNG — atualização de 2026-11-29 16:00

## Resumo

Cursor `41816ab5` → head `95facb59` na branch `master`, `ahead 62` (62 no JSON, 61 sem documento). **40
documentados** (o teto), de `264a3cd2f7` (03:34Z) a `c8488c16c4` (09:30Z); **21 ficam** para o próximo ciclo. O
repositório trabalha em squash: cada linha de commit é uma PR mesclada, com o número no fim da mensagem, então a
tabela de commits e a de mescladas descrevem o mesmo conteúdo visto por dois ângulos. A janela de merges é grande —
**62 PRs** entre 03:34Z e 15:55Z — e cobre três blocos: leitura de dados do jogo (script-code, groom, vehicles,
scaleform, paths, weapons), **Map 3D** (nuvens, água, sombras, VRAM, texturas BCn) e **FaceGraph/expressões**
(MLPs, solvers, morph targets no glTF).

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `264a3cd2f7` | holdmysocks | Add script-code, a reader for the compiled story scripts (#385) (#567) | 8 arquivos, +821/-82: `sixng-core/src/gameexe.rs` novo (+172) lê o executável do jogo **como arquivo** (nunca o inicia, funciona em qualquer plataforma) e `gamecipher.rs` passa a tirar dali os endereços fixos (-81 linhas de tabela duplicada); `sixng-cli/src/script_code.rs` (+113) indexa todos os scripts em `index.jsonl` |
| `fd006ec076` | holdmysocks | atomic: retry rename on Windows sharing/lock violations (SIX-239) (#568) | `atomic.rs` +7/-1: o retry de rename deixa de testar só `PermissionDenied` e passa a aceitar a violação de compartilhamento/bloqueio do Windows (os error 32/33), que outro escritor renomeando sobre o mesmo alvo provoca |
| `651a3c8f45` | holdmysocks | Vehicle lights: decode light-animation waveform and colour atlases (SIX-46, SIX-85) (#569) | 4 arquivos, +268/-15: `vehlights.rs` +216 decodifica o campo `1b953013` (`texture64`) como id do atlas de onda-de-luz e cor, com os passos (offset de fase, tipo de flash); o viewer decodifica o atlas numa thread de trabalho |
| `05e2d9803b` | holdmysocks | Decode groom A4/A5 skin weights and wire animal fur strand colour/param sets (#570) | `groom.rs` +171: seções A4 (S×8 índices de osso u8) e A5 (S×8 pesos u8 somando ~255, normalizados pela soma) passam a ser lidas; `model_view.rs` +219 liga o esqueleto/pelagem do animal às seções |
| `20010928b0` | holdmysocks | Map 3D: early-Z sky pass and two-channel L2-cached cloud noise (SIX-211) (#571) | `atmo.rs` +171: ruído de cobertura de nuvem assado uma vez em textura 512² RG16F (1 MiB, residente em L2); `render3d.rs` põe o céu em `CompareFunction::Equal` com profundidade 0.0 reversa, desenhado depois da geometria opaca |
| `ce3e5b9faf` | holdmysocks | Add selectable LOD level export for characters, vehicles, and models (#562) (#572) | 11 arquivos, +1033/-113: `ExportOptions` ganha `LodSelection` (número, lista "1,2" ou "all"); `outfit.rs` +144 calcula métricas por LOD (vértices, bytes de índice/vértice) e `vehexport.rs` +121 resolve as entradas irmãs `<stem>_hi`/`_mid` |
| `3555d29ce6` | holdmysocks | script-code: decode all 530 VM opcodes, switch tables, and header fields (SIX-262) (#573) | `scriptcode.rs` +477/-26: decodifica as 530 opcodes da VM, tabelas de switch (com contagem de alvos inválidos) e campos de cabeçalho; a saída JSON ganha `switches`, `switch_targets`, `bad_switch_targets` e `undecoded` |
| `46f22f6786` | holdmysocks | Version 0.16.0 (#574) | `Cargo.toml`/`Cargo.lock` +4/-4: versão 0.15.2 → 0.16.0 |
| `53f8f52c32` | holdmysocks | Bake animal coat tint-mask palettes (ped_standard_animal, SIX-261) (#575) | `pedtint.rs` novo (+124) e `partskin.rs` +83: assa a paleta de cor do pelo a partir da máscara de tint linear (R/B = máscaras de mancha, G = sombreamento) para gado, cervo e peixe; `export.rs` +115 publica `animal_tint` |
| `fa0f6a9e29` | holdmysocks | Garment fabric: speculartex R/G/B wear, patterns, preset priority, and materialid red channel (SIX-260) (#576) | 6 arquivos, +796/-111: `fabric.rs` +446 usa o `speculartex` R/G/B como desgaste, aplica `tintablepatternmap` e camadas de máscara (trims, washes, prints); o preset de roupa **passa a vencer** o swatch/ média plana guardada no item |
| `00c238c563` | holdmysocks | Liveries: glass opacity, vehicle-alpha _COLOR0 zones, layer sort, emissive/decoded fields (SIX-109) (#577) | 7 arquivos, +228/-54: adesivos de vidro/alfa de veículo passam a guardar a zona no byte 0 de `_COLOR0` (não no byte 3 de `_COLOR1`); adesivos ordenados de forma estável por `layer`; cache de liveries vai de `f4` para `f5` |
| `4aea264267` | holdmysocks | sixng-core: add 13 verified matlib names, update swizzle_status and g_DefaultTexture note (#578) | `names.rs` +30: 13 nomes de parâmetro de matlib verificados (bloco de abrasão de arma); `texture.rs` +48 muda o status de BC1/BC2/Bc4 para "verified"; a nota de `g_DefaultTexture` passa a descrevê-lo como textura 1×1 branca opaca embutida |
| `f52fada515` | holdmysocks | Paths: decode rail network, road corridors, road classes, and flags (#579) | `paths.rs` +419/-9: nova constante `CORRIDOR = 0x527c_e554` (cadeias de corredor/GPS, arquivo próprio sob a raiz `be1b26a5`), rede ferroviária e classes de via; `export.rs` +43 publica os dois arquivos |
| `7ba2176441` | holdmysocks | Wire hair FresnelScale into both hair-fibre ambient and unclamped standard BSDF (SIX-155) (#580) | `hairtone.rs` +7 e `shader.wgsl` +19/-9: `FresnelScale/255` passa a modular o ambiente das fibras capilares e o BSDF padrão não clampado; fios padrão carregam `1000 + FresnelScale/255` em uv1.y |
| `1234605ca1` | holdmysocks | scenes: wire cutscene dialogue rows, voice-stem audio links, and nested subtitle events (SIX-169) (#581) | `cutscene.rs` +217/-52: `CATALOG_VERSION` 9 → 10, ponteiro de `fwAnimSceneEventListData` lido por evento; `audiometa.rs` documenta o u32 final das 3.459 vozes; `scenes_view.rs` +211 mostra diálogo e endereços de áudio resolvidos |
| `fe174a966a` | holdmysocks | Switch Opus decoding to pure-Rust rusty-opus and drop CMake dependency (SIX-102) (#582) | 9 arquivos, +98/-91: sai `libopus`/CMake, entra `rusty-opus`; `.cargo/config.toml` perde o bloco `[env]`; README, `THIRD_PARTY_NOTICES.md` e o CI ("Build without opus-decode feature") acompanham |
| `398cb0e9ac` | holdmysocks | Decode crMotionDictionary and crMotionMatcherDictionary resources in anim.rpf (SIX-261) (#583) | `anim.rs` +236/-9: checagem de cabeçalho comum passa a cobrir `crClipDictionary`, `crMotionDictionary` e `crMotionMatcherDictionary` (ponteiros em +0x08), com as duas novas classes decodificadas |
| `d242b6bc14` | holdmysocks | Implement smh_gen_16 parallel-transport single-guide clumping and mode 4 centroid clumping (SIX-155, SIX-152) (#584) | `groom.rs` +228/-19: três modos de agrupamento de fios — 2 (por thread), 1 = transporte paralelo ao redor da raiz de um guia (`smh_gen_16`) e o centroide do triângulo (modo 4) |
| `2e1f2d7130` | holdmysocks | Weapons: decode mod-swap conditions, 8d690ccf presets, and w_at_* parts (SIX-68) (#585) | `weapon.rs` +693: partes de arma com sufixo de LOD (`_receiver_01_hi`, `_barrel_02_hi`, `_stock_03_hi`), condições de troca de mod e presets `8d690ccf`; `model_view.rs` +120 expõe `weapon_builds` |
| `74b47b4b6d` | holdmysocks | scaleform: add GFX/ABC parser and scaleform CLI listing classes, packages, and symbols (SIX-105) (#586) | `gfx.rs` novo (+688): parser de `.gfx`/`.swf` — cabeçalho, classes e pacotes AS3 das tags `DoABC` (82/72), `SymbolClass`, `ExportAssets`; `main.rs` +121 com o comando |
| `e890207599` | holdmysocks | sixng-core: update stitches, four-layer, matlib names/docs, and DXGI names (SIX-68, SIX-137) (#587) | `material.rs` +65: documenta que `speculartex.B` contra `abrasionthreshold ± range` dirige desgaste de metallic/roughness/albedo/height; `texture.rs` mapeia os formatos 11 e 65 (`R16G16B16A16_UNORM`, `A8_UNORM`) |
| `43296ba984` | holdmysocks | Map 3D: game-driven coastal wave calming, sea/inland mask, and water optics (SIX-211) (#588) | `water.rs` +60 e `atmo.rs` +27: máscara mar/interior vem do canal R de `water_quality_control`, e o amortecimento de onda perto da costa entra no canal de controle `1 + sea + sea*wave`; o shader ganha `sea`/`wave_calm` |
| `272db1083f` | holdmysocks | Add animal coat variation switcher in viewer and --coat CLI option (SIX-261) (#589) | 10 arquivos, +219/-33: `partskin.rs` +116 expõe um índice de variação (0 = padrão, 1+ cicla presets do material, com volta); CLI ganha `--coat` e o viewer o seletor |
| `978c819020` | holdmysocks | Decode self (0x275822c4) and LOD 1-3 (hides_sub) outfit hide masks (SIX-119) (#591) | `pedlook.rs` +91: id de camada `joaat("self")` (0x275822c4) passa a ser máscara de auto-oclusão da própria parte sobre o byte 1 do stream 13; `glb.rs`/`model_view.rs` levam `region2` ao GLB |
| `31b8da9c2f` | holdmysocks | Add viewer camera presets, prev/next/random browsing, and drag-and-drop GLB open (SIX-103) (#592) | 4 arquivos, +424/-32: `render3d.rs` +106 com `CameraPreset`; `model_picker.rs` +90 com PRNG para escolha aleatória; `main.rs` +88 aceita `.glb` ou pasta `model.json` arrastada na janela |
| `c6c4b6f693` | holdmysocks | Version 0.16.1 (#595) | `Cargo.toml`/`Cargo.lock` +4/-4: 0.16.0 → 0.16.1 |
| `2231fee08f` | holdmysocks | Add optional Wavefront OBJ + MTL export output (SIX-104) (#590) | 13 arquivos, +583/-39: `obj.rs` novo (+383) escreve `.obj` + `.mtl` ao lado do `.glb` (só malha e materiais); opção `obj` no `ExportOptions` e flag de CLI |
| `2aeb11ddbd` | holdmysocks | Map 3D: stop cloning 19 MB heightmap every frame and trim per-frame CPU overhead (SIX-211) (#593) | `lights.rs` +32 troca `Vec<Vec<u32>>` por armazenamento plano de passo fixo (evita 4.096 alocações por reconstrução); `map3d.rs`/`world3d.rs` deixam de clonar o shared por frame (`started()`) |
| `622c5d81e2` | holdmysocks | map3d: damp night lunar cloud scatter and apply falloffExponent in local_e (#594) | `shader.wgsl` +27/-11: dispersão de nuvem lunar amortecida (detecção `dot(l, S.moon.xyz) > 0.99`) sem mexer no múltiplo-espalhamento solar diurno; `falloffExponent` aplicado em `local_e` |
| `9f472456f9` | holdmysocks | Vehicles: fit unswitched chassis sub-parts, filter switched elements & dmg randomize, fix sticker_list colours (SIX-46, SIX-109) (#597) | `vehexport.rs` +76: partes de chassi não comutadas passam a ser encaixadas por chave `(asset_or_model, bone)`; `vehicles.rs` atualiza `MOD_SLOT_NAMES` para 148; cache de adesivos vai para `sticker_list_v3.json` e liveries para `f6` |
| `6072ea7668` | holdmysocks | Derive cutscene mission story order from story flow graph (SIX-162) (#598) | `storyflow.rs` +892: ordem de missão derivada das tags RBF protegidas do pacote de história e do grafo de fluxo; GUI ganha `--order mission\|story` |
| `84a8f8a6d0` | holdmysocks | Decode 2-D facial clip controls and drive mouth/face rigs (SIX-244) (#599) | 5 arquivos, +615/-34: `anim.rs` aprende o tipo de valor 3 = `Vector2` (controles faciais 2-D: x = canal 4, y = canal 5); `facecontrols.rs`/`bodyshape.rs` mapeiam eixo 0/1 e `outfit.rs` +306 aplica as trilhas nos ossos |
| `aea722f52e` | holdmysocks | Decode ped decoration wrap, seam, dither, const-diffuse, and secondary-ink bake flags (SIX-242, SIX-258) (#600) | `peddeco.rs` +309/-51: as cinco texturas de decal fixas (`5adaff50`, `[u64; 5]`: difusa, normal, spec, spec2, quinto alvo) e as flags de wrap/seam/dither/difusa constante/tinta secundária |
| `958a540571` | holdmysocks | map3d: upload world3d terrain tiles on a background GPU thread (#601) | `world3d.rs` +179: novo `WgpuUpload` com device/queue clonados; `render3d.rs` +93/-63 passa cache de textura por parâmetro; o upload de tiles sai da thread de UI |
| `555c5e665bf` | holdmysocks | map3d: rotated 9-tap Poisson CSM with normal-offset bias and skip redundant shadow evals (#602) | `shader.wgsl` +111/-64: `SHADOW_POISSON` de 9 amostras em disco de Poisson rotacionado por pixel (`ign(px)`), com bias por normal e descarte de avaliações redundantes de sombra |
| `300572b9db` | holdmysocks | Vehicles: multi-level part-bone mounting and per-vehicle horn/siren audio decoding (SIX-46, SIX-85) (#603) | 4 arquivos, +719/-50: `audiometa.rs` +380 decodifica os grafos de áudio de veículo (`cls=168`, buzinas `cls=113`, sirenes `cls=112`); `vehexport.rs` +81 monta partes com pai por joint e herança de esqueleto |
| `43962b1942` | holdmysocks | Shape clothes through game garment rigs (rig_sets.zmt + anim.rigdict) (#604) | 5 arquivos, +524/-74: `bodyshape.rs` +408 lê os rigs de roupa do jogo (`rig_sets.zmt` + `anim.rigdict`) e `export.rs` passa `garment_rigs` para fora; roupas deixam de ser posadas pelo rig do corpo |
| `682b778718` | holdmysocks | map3d: cascade-cull map cells and identity-instanced terrain in shadow passes (#605) | `render3d.rs` +33/-9: célula de mapa tem (centro, raio) derivado da bbox quando `gm.world` é nulo, e o terreno entra nas passadas de sombra como instância de identidade com culling por cascata |
| `dda2f2130d` | holdmysocks | Decode two-layer tint weight, data channels, and 34 shader parameter names (SIX-68) (#606) | `names.rs` +47 (16 pares `lyr0/lyr1` exatos + constantes vizinhas); `material.rs` +34 documenta `lyr{0,1}materialatex` (R/G) em `standard_2lyr`/`prop_2lyr_batch`; `skinspec.rs` nomeia os offsets +0xa0 e +0xb4 |
| `c8488c16c4` | holdmysocks | Decode ComputeScheme and Formula expression solvers to animate head shape keys (SIX-244) (#608) | 7 arquivos, +1361/-39: `facegraph.rs` +779 decodifica `ComputeScheme` (tipo 99) e os solvers de fórmula; `gltf.rs` +91 escreve morph-target weights (`target.path = "weights"`, row-major `times × morph_count`); `outfit.rs` +254 avalia as trilhas faciais |

## Pull requests abertos (1)

Cursor de abertos `#566`; aberta acima dele: `#632`. O `gh pr list --state open --limit 50` devolveu 1, janela
completa.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `632` | Version 0.18.0 | 2 arquivos, +4/-4 (`release-v0.18.0`, holdmysocks): sobe `Cargo.toml` e `Cargo.lock` para 0.18.0 | NÃO — é o corte de versão; as 0.16.0/0.16.1/0.17.0 já entraram nesta mesma janela (#574, #595, #615) |

## Pull requests mesclados (62)

Todas em squash — o `merge_commit_sha` é o próprio commit na `master`. Nas 40 marcadas "ver tabela de commits", o
que entrou está descrito por diff na seção anterior; nas demais, a descrição vem da API da PR (arquivos, adições,
remoções) e dos caminhos alterados, sem leitura de patch.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `567` | Add script-code, a reader for the compiled story scripts (#385) | `264a3cd2f7` | ver tabela de commits |
| `568` | atomic: retry rename on Windows sharing violations (SIX-239) | `fd006ec076` | ver tabela de commits |
| `569` | Vehicle lights: decode light-animation waveform and colour atlases | `651a3c8f45` | ver tabela de commits |
| `570` | Decode groom A4/A5 skin weights and fur colour/param sets | `05e2d9803b` | ver tabela de commits |
| `571` | Map 3D: early-Z sky pass and two-channel L2-cached cloud noise | `20010928b0` | ver tabela de commits |
| `572` | Add selectable LOD level export for characters, vehicles, models | `ce3e5b9faf` | ver tabela de commits |
| `573` | script-code: decode all 530 VM opcodes, switch tables, header fields | `3555d29ce6` | ver tabela de commits |
| `574` | Version 0.16.0 | `46f22f6786` | ver tabela de commits |
| `575` | Bake animal coat tint-mask palettes (ped_standard_animal) | `53f8f52c32` | ver tabela de commits |
| `576` | Garment fabric: speculartex wear, patterns, preset priority | `fa0f6a9e29` | ver tabela de commits |
| `577` | Liveries: glass opacity, _COLOR0 zones, layer ordering | `00c238c563` | ver tabela de commits |
| `578` | sixng-core: 13 verified matlib names, swizzle_status, g_DefaultTexture | `4aea264267` | ver tabela de commits |
| `579` | Paths: decode rail network, road corridors, road classes, flags | `f52fada515` | ver tabela de commits |
| `580` | Wire hair FresnelScale into hair-fibre ambient and standard BSDF | `7ba2176441` | ver tabela de commits |
| `581` | scenes: cutscene dialogue rows, voice-stem links, nested subtitles | `1234605ca1` | ver tabela de commits |
| `582` | Switch Opus decoding to pure-Rust rusty-opus, drop CMake | `fe174a966a` | ver tabela de commits |
| `583` | Decode crMotionDictionary/crMotionMatcherDictionary in anim.rpf | `398cb0e9ac` | ver tabela de commits |
| `584` | smh_gen_16 parallel-transport clumping and mode 4 centroid clumping | `d242b6bc14` | ver tabela de commits |
| `585` | Weapons: mod-swap conditions, 8d690ccf presets, w_at_* parts | `2e1f2d7130` | ver tabela de commits |
| `586` | scaleform: GFX/ABC parser and CLI listing classes/packages/symbols | `74b47b4b6d` | ver tabela de commits |
| `587` | sixng-core: stitches, four-layer, matlib names, DXGI names | `e890207599` | ver tabela de commits |
| `588` | Map 3D: coastal wave calming, sea/inland mask, water optics | `43296ba984` | ver tabela de commits |
| `589` | Animal coat variation switcher and --coat CLI option | `272db1083f` | ver tabela de commits |
| `590` | Add optional Wavefront OBJ + MTL export output (SIX-104) | `2231fee08f` | ver tabela de commits |
| `591` | Decode self (0x275822c4) and LOD 1-3 (hides_sub) hide masks | `978c819020` | ver tabela de commits |
| `592` | Viewer camera presets, prev/next/random, drag-and-drop GLB | `31b8da9c2f` | ver tabela de commits |
| `593` | Map 3D: stop cloning 19 MB heightmap every frame | `2aeb11ddbd` | ver tabela de commits |
| `594` | map3d: damp night lunar cloud scatter, apply falloffExponent | `622c5d81e2` | ver tabela de commits |
| `595` | Version 0.16.1 | `c6c4b6f693` | ver tabela de commits |
| `597` | Vehicles: unswitched chassis sub-parts, dmg randomize, sticker colours | `9f472456f9` | ver tabela de commits |
| `598` | Derive cutscene mission story order from story flow graph | `6072ea7668` | ver tabela de commits |
| `599` | Decode 2-D facial clip controls and drive mouth/face rigs | `84a8f8a6d0` | ver tabela de commits |
| `600` | Decode ped decoration wrap, seam, dither, const-diffuse, ink flags | `aea722f52e` | ver tabela de commits |
| `601` | map3d: upload world3d terrain tiles on a background GPU thread | `958a540571` | ver tabela de commits |
| `602` | map3d: rotated 9-tap Poisson CSM, normal-offset bias | `555c5e665bf` | ver tabela de commits |
| `603` | Vehicles: multi-level part-bone mounting, horn/siren audio | `300572b9db` | ver tabela de commits |
| `604` | Shape clothes through game garment rigs (rig_sets.zmt + rigdict) | `43962b1942` | ver tabela de commits |
| `605` | map3d: cascade-cull map cells, identity-instanced terrain | `682b778718` | ver tabela de commits |
| `606` | Decode two-layer tint weight, data channels, 34 parameter names | `dda2f2130d` | ver tabela de commits |
| `608` | Decode ComputeScheme and Formula solvers to animate head shape keys | `c8488c16c4` | ver tabela de commits |
| `607` | Body presets: include 179c8d5c overrides, stop caching index errors (SIX-264) | `95facb59`¹ | 3 arquivos, +226/-74 (`bodyshape.rs`, `pedlook.rs`, `model_view.rs`): presets de corpo passam a incluir as substituições `179c8d5c` e deixam de cachear erro de índice. **Não** está entre os 40 commits lidos: mesclada 09:55Z, o commit dela não entrou na faixa documentada |
| `609` | Liveries: cross-pack resolution, 4ac0906e sticker packs, material fields | —² | 2 arquivos, +188/-37 (`vehstickers.rs`, `livery_ui.rs`): resolução de adesivos entre pacotes e campos de material/normal/tag |
| `610` | Characters: resolve unlisted cs_ looks via data.rpf casting table (SIX-225) | —² | 1 arquivo, +245/-1 (`pedlook.rs`): looks `cs_` não listados resolvidos pela tabela de casting de `data.rpf` |
| `611` | Decode 4-layer ground shader variants and 13 parameter names (SIX-68) | —² | 2 arquivos, +57/-36 (`material.rs`, `names.rs`) |
| `612` | paths: decode all 784 CPathRegion files, tunnel/drawbridge extents | —² | 4 arquivos, +670/-21 (`paths.rs`, `meta7a.rs`, `names.rs`, `export.rs`) |
| `613` | Anim: decode all 5 mover track kinds and 15 companion hashes (SIX-51) | —² | 1 arquivo, +109/-5 (`anim.rs`) |
| `614` | map3d: hide RTGI proxies, throttle gather_lights, cache shadow cascades | —² | 6 arquivos, +181/-29 (`map3d.rs`, `shadow.rs`, `render3d.rs`, `mapbake.rs`, `map2d.rs`, `meta7a.rs`) |
| `615` | Version 0.17.0 | —² | 2 arquivos, +4/-4 (`Cargo.toml`, `Cargo.lock`): 0.16.1 → 0.17.0 |
| `616` | FaceGraph: decode protagonist Op 0x2e neural MLPs and e61e77fb solvers | —² | 1 arquivo, +819/-52 (`facegraph.rs`) |
| `617` | Animal facial expressions: decode Op 0x5c graphs, skin teeth/eyes, GLB | —² | 6 arquivos, +1296/-59 (`facegraph.rs`, `outfit.rs`, `pedskel.rs`, `export.rs`, `facecontrols.rs`, `model_view.rs`) |
| `619` | People: auto-load textures.rpf dedup/palettes, fix body-shape presets | —² | 7 arquivos, +275/-62 (`bodyshape.rs`, `fabric.rs`, `pedtint.rs`, `scan.rs`, `ttpf.rs`, `wardrobe.rs`) |
| `621` | GUI: texture-users in Setup wizard, missing-index Character hint | —² | 2 arquivos, +64/-4 (`pages.rs`, `model_view.rs`) |
| `622` | Bake ped_standard_muv metallicRoughnessTexture PBR maps on clothing | —² | 4 arquivos, +461/-27 (`export.rs`, `fabric.rs`, `matlib.rs`, `fabric.rs` do GUI) |
| `623` | Map 3D GPU: native .ttpf BCn streaming, array reclamation, lazy binds | —² | 5 arquivos, +1123/-387 (`ttpf.rs`, `bc.rs`, `glb.rs`, `gpu_draw.rs`, `render3d.rs`) — o maior diff da janela |
| `624` | map3d: backfill 108k unlinked placements from archetype_lod.jsonl | —² | 2 arquivos, +316/-11 (`map2d.rs`, `mapbake.rs`) |
| `625` | Map 3D visuals (PR 1): ambient bounce wash, Fresnel rim, 2-layer PBR | —² | 2 arquivos, +113/-38 (`shader.wgsl`, `atmo.wgsl`) — o título declara "fix" para o wash de bounce |
| `626` | map3d: DXGI VRAM budgeting, cell startup race fix, idle model eviction | —² | 3 arquivos, +331/-47 (`map3d.rs`, `map_cells.rs`, `mem.rs`) — declara "race fix" |
| `627` | Map 3D PBR & multilayer: RG PBR (0x4), _COLOR1 weights, 2/4-layer | —² | 5 arquivos, +579/-42 (`cells.rs`, `glb.rs`, `render3d.rs`, `render3d_metal4.rs`, `world3d.rs`) |
| `628` | Map 3D visuals (PR 2): 4-layer ground, 2-layer world blending | —² | 1 arquivo, +191/-24 (`shader.wgsl`) |
| `629` | Refresh hair selection on same-session outfit reload, groom spinner | —² | 2 arquivos, +93/-26 (`hairlink.rs`, `model_view.rs`) |
| `630` | map3d: in-place texture upgrades, native .ttpf BCn, 1024px near ring | —² | 3 arquivos, +247/-85 (`map3d.rs`, `map_cells.rs`, `mem.rs`) — declara "bucket hole fix" |
| `631` | Map 3D GPU: pool world3d terrain tiles (BC1) and rigged rigid props | —² | 2 arquivos, +30/-9 (`render3d.rs`, `world3d.rs`) |

¹ O `merge_commit_sha` de `#607` é `95facb59`, que é o **head atual** e está fora da lista de 62 commits
devolvida pelo `compare` no recorte lido; por isso não há linha de commit para ele.
² As PRs `#609`–`#631` foram mescladas **depois** do 40º commit documentado (`c8488c16c4`, 09:30Z) e ficam para o
próximo ciclo; o `merge_commit_sha` delas não é afirmado aqui porque nenhuma foi lida por diff. O que está na
coluna é o que a API da PR informa (arquivos, linhas, caminhos).

## Cruzamento com o catálogo

- **Nenhum** dos 40 hashes de commit desta faixa está nas colunas `introduzido`/`corrigido` de
  `catalogo/defeitos.csv` (24 linhas de SixNG, 262 hashes no arquivo inteiro).
- **Corrige D-xx?** Nenhum pelo hash. Sobreposições de área, registradas sem afirmar correção:
  - `9f472456f9`/`#597` mexe em `sticker_list` (cache `v2` → `v3`) e em cores de adesivo. **D-20** descreve
    "expressão da lista de cores do sticker (defeito de branch, nunca chegou ao master)" e está **sem hash de
    correção**. É a mesma área; o defeito do catálogo diz explicitamente que não chegou à `master`, então este
    commit não é a correção dele. **NÃO VERIFICADO** se o sintoma de D-20 pode reaparecer por outro caminho.
  - `43296ba984`, `622c5d81e2` e `fa0f6a9e29` mexem em cor de água/pelo/roupa. **D-24** ("cor da configuração
    tratada como linear quando é valor de display") está **sem hash de correção** e é a mesma família (espaço de
    cor na conversão). Nenhum dos três toca o caminho de configuração do catálogo — não fecha a linha.
  - `55c5e665bf` (sombras), `626` e `630` (VRAM, race de célula, textura) são a frente de **D-05**/**D-22**
    (decodificação e contagem de texturas) apenas pelo tema textura/mapa; sem relação de correção.
- **Abre defeito novo?** Nada verificado. Um ponto de atenção honesto: `#625`, `#626` e `#630` são declaradas
  "fix" no título e tocam o mesmo trio de arquivos (`map3d.rs`, `map_cells.rs`) em sequência na mesma hora — o
  padrão clássico de correção que introduz o próximo defeito. O diff de `#625`–`#630` **não foi lido** (ficaram
  fora do teto de 40), então qualquer afirmação sobre elas seria invenção. **NÃO VERIFICADO**.

## Confiança

- **Verificado por API**: `default_branch` = `master` (igual ao estado); head `95facb59`; `compare`
  `41816ab5...95facb59` com `status=ahead`, `ahead_by=62`, 62 commits no JSON, 61 sem documento; 40
  documentados (teto); **62 PRs mescladas** com `merged_at > 2026-11-29T02:43:28Z`; 1 PR aberta acima de `#566`.
- **Verificado pelo diff**: as 40 linhas da tabela de commits vêm do patch de
  `repos/holdmysocks/SixNG/commits/<sha>`.
- **NÃO VERIFICADO**: (1) as 22 PRs `#607`–`#631` — só os metadados da API foram lidos, nenhum patch; (2) se os
  testes do repositório passam (nenhum CI consultado); (3) a afirmação do catálogo de que D-20 "nunca chegou ao
  master"; (4) qualquer fechamento de defeito do catálogo — nenhum foi afirmado.
- **Dívida medida**: restam **21 commits** entre o novo cursor (`c8488c16c4`, 09:30Z) e o head, mais as 22 PRs
  mescladas depois dele. Este repositório entrou no deep dive pela primeira vez em três ciclos (ficou fora do teto
  em 03:00 e 15:00 com 57 commits e 57 merges na fila).
