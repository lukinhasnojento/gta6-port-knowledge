# holdmysocks/SixNG — atualização de 2026-12-05 00:00

## Resumo

A `master` está **98 commits à frente** do cursor `dca17106` (2026-11-30T19:44Z a 2026-12-04T22:48Z) e
não recebeu nada nas últimas duas horas: o head `8f8114d4` está parado desde `22:48:46Z` de 04/12.
Esta execução documenta os **40 primeiros** da fila, `3ae079d1` a `2485d807`, todos squashes de PR
entre `#693` e `#739` e todos do mesmo autor. A faixa é a virada do acervo para **exportação de cena
montada**: interior MLO completo (GLB/OBJ com salas, entity sets, luzes, portais, colisão e probes),
veículo e arma montados, e uma leva de decodificadores de metadata (MoVE, água, população, som,
fontes, presets de shader). Há seis correções reais de mecanismo pelo diff, nenhuma delas com hash do
catálogo. Os 58 restantes ficam para os próximos ciclos; o cursor avança até `2485d807`, não até o head.

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `3ae079d1` | Brandon Villar | core,cli: add sixng interior-export assembled MLO interior GLB/OBJ exporter (SIX-205) (#693) | Novo `interior_export.rs` (+1.454): acha os `CMloArchetypeDef` (`0x10506455`) em `levels.rpf`, resolve cada prop e shell em todos os arquivos indexados, decodifica cada drawable uma vez e emite cena montada (`<slug>.glb` com nós `Room_*`/`EntitySet_*`, `.obj`+`.mtl` opcional, `scene.json`). `gltf.rs` (+298) ganha `SceneAsset`/`SceneInstance`/`SceneRootTransform` e o escritor de cena instanciada; `export.rs` ganha `tint_colours_row(palette, colours, tint_row)`, que desloca a linha da paleta por `tint_row` com fallback para a linha 0, e `re_tint_groups`. |
| `0cbcda88` | Brandon Villar | hairtone,peddeco,bodyshape: fix fresh-install PSO hash lookups and dilate UV seam gutters (SIX-242, SIX-266) (#694) | **Correção.** `tex_ref_hash()` resolve o flag de habilitação da referência de textura (`0x91053a31`) por nome de campo, por `"91053a31"` e por `"enable"`, e devolve `0` só quando o flag é falso — sem o dicionário de nomes, `m["enable"]` não existia e toda camada era lida como desligada. `bodyshape::pso_field()` faz o mesmo para `Item`/`Key`/`Values`/`Name`/`Value` por PascalCase, joaat e hex. `peddeco::UvMap::dilate_gutters()` (+75) dilata as UVs mapeadas 8 texels para dentro das gutters, sem sobrescrever texel coberto por triângulo de outro conjunto (`tattooproj::at_tris()`), para a filtragem bilinear e os mips não lerem pele não pintada na costura do pescoço. `hairtone` `VERSION` 5→6 e `peddeco` `BAKE_RULE` 16→17 invalidam o cache assado. |
| `e3cd99de` | Brandon Villar | bodyshape: run cull-volume surface and shape rigs on _cull_NN garments (SIX-203, GH #688) (#695) | A seleção de rigs de bind-pose deixa de exigir `dictionary == "generated@source"` e passa a incluir também `canonical@source`; entram os rigs de transferência de superfície (`GarmentSurface*Cull*`, `BandanaSurface*Cull*`, que copiam os ossos `GM_U01_*` para os `GM_CULL_*`), os `Garment_Shapes` de cull-volume (`CullCollar*`, `Cull*_Dress`, `CullHoodUp`, sem o `SleeveRoll` de runtime), `Accessory_Shapes` quando o rig set não tem nenhum em `identity` e `MuffinDrape`. Ficam de fora `Bounds`, `PoseDeformation`, `BaseDeformation` e `Body_Shapes`. |
| `5e7df23b` | Brandon Villar | Version 0.22.2 (#696) | Só `Cargo.toml`/`Cargo.lock`: `0.22.1` → `0.22.2`. |
| `28a38ade` | Brandon Villar | export: bind emissiveanimatedtexture & 6-face interior cubemaps + Wave 2 shader metadata (#697) | `export.rs` (+317): os extras de material passam a carregar `emissive_animated`, `interior_parallax`, `parallax` e `foliage_cutout`; entram os parâmetros `e5b043d3` (`emissiveanimatedtexture`), `6f5ab90c` (`emissivedistortiontexture`), `5737dcca` (terceira camada emissiva RGBA), os dois cubemaps de interior falso `17d3b5c2`/`633aef4d` e o atlas de cortina `6994ef3f`. O `emissive_animated` vira fallback quando `emissivetex` não existe. |
| `7709ac32` | Brandon Villar | core,cli: add KHR_lights_punctual lights, portals, collision, and probes to sixng interior-export (SIX-205) (#698) | `interior_export.rs` (+932/−57) passa a emitir `KHR_lights_punctual` por luz do MLO (`lights_exported`), quads de portal translúcidos, a malha de colisão de física ligada ao interior (via entrada de bounds explícita) e as caixas de probe (`7bef699e`) em nós `ReflectionProbes`. `gltf.rs` ganha `SceneLight`/`SceneLightKind` (Point e Spot com cone interno/externo em radianos) e `scene_glb_with_lights`. CLI: `--no-lights`, `--portals`, `--collision`, `--collision-id`, `--probes`. |
| `1575ee98` | Brandon Villar | Decode RAGE MoVE v19 animation state-machine networks (movenet + move-networks CLI) (#701) | Novo `movenet.rs` (+1.226): container multi-rede v19 — magic `MoVE`, `+0x04` versão 19, `+0x18` `def_data_size`, `n_requests`/`n_flags`/`tail_flag`/`n_params` (tipo 0=real, 1=bool, 2=clip, 3=animation, 4=expressions, 7=filter) e `node_data`; decodifica StateMachine, ISM e os nós filhos. CLI `move-networks` grava `move_networks/` com contagem por rede. |
| `88034d4f` | Brandon Villar | hair: wire HairContextSetup clump/curl/frizz/flyaway modifiers, bound modifiers, and wet shading (#702) | `hairtables.rs` (+150) define os modificadores afins por contexto (raio, comprimento, `curl_amplitude`/`frequency`, `frizz_start`, `flyaway_*`, `clump_profile_multiplier`) e `HairBoundModifier`; `hairsim.rs` (+356) aplica os presets medidos (`Wet` humano `[0.2, 0.5]`, fita `[0.08, 0.06]`) e o viewer passa a escurecer o albedo por absorção de água (`1 − 0.42·wet`). |
| `48ce3f8b` | Brandon Villar | vehicles,weapons: optical weapon sight glass, full retail lamp/dash parity, and suspension/aero/gear-door rig (#699) | `pso.rs` troca `steering_locks()` por `handling_summaries()`/`HandlingSummary`, acrescentando `fSuspensionRaise` (`0xf413_4b36`) e os ângulos de porta de trem de pouso (`LandingGearHandlingData` `5ed163ea`); `vehicles.rs` grava `suspension_raise` e `landing_gear_doors` no `vehicles.json`. `glb.rs` ganha `is_weapon_optic_shader` (`348b6795`, `706a491e`, `9a1c2a40`) e `optic_glass_transmission`, com Beer-Lambert por absorção e retícula preta estampada no caso do `706a491e`. Viewer ganha curso de suspensão, cambagem, spoiler, limpador e portas de trem. |
| `3745f1a1` | Brandon Villar | shader.wgsl: retail wetness porosity/puddles, Model Viewer specular AA, and backlit foliage SSS (#700) | Só `shader.wgsl`: a inclinação molhada vira `saturate(1.53846·(n.y − 0.35))` em vez de `smoothstep(0.3, 0.8, n.y)`; o escurecimento por porosidade é ponderado por `(1 − metal)·smoothstep(0.15, 0.65, rough)` (metal e clearcoat não perdem cor), poça achata a normal em superfície para cima, e a rugosidade cai para 0.05 só onde há água. |
| `8a541a11` | Brandon Villar | gui(rt): colored glossy/clearcoat/glass RT reflections, 8-tap soft RT shadows/AO & hybrid cutout/hair shadow parity (#703) | `gpu_rt.rs` (+349/−101): o jitter do sol vira disco de Vogel estratificado de 4 taps com PCG próprio; entra o storage `RT_MATS` (`@group(3) @binding(1)`) com o albedo médio e o emissivo por material, alimentado por `render3d::rt_material_color()` e versionado por `mat_rt_ver`, para a reflexão traçada devolver a cor do próprio modelo; AO sobe para 4 raios e o cabelo ganha sombra do corpo opaco (`model_hair_body_shadow`). |
| `36098854` | Brandon Villar | core,cli: decode common.rpf world environment, fog, clouds, visualsettings, trains, and optical profiles (sixng world-env) (#704) | Novo `world_env.rs` (+1.151): decodifica 11 conjuntos XML/texto de `common.rpf` — `FogVolumeProfileList` + `CScatteringTransmittance__FogVolumeListData`, `CustomClouds` (camadas Nimbus/Cumulus/Stratus/CirroStratus), `visualsettings.dat` (gi.*, chuva, água, sombra, bloom, molhado), `CTrainConfigs`, `CProceduralInfo`, `RegionTintMap`, `CScenicViewManager`, `CParkingSplines`, `Sprinklers__RootData` e os perfis ópticos de difração/glint. CLI `world-env` grava um JSON por conjunto + GeoJSON. |
| `bb8603d0` | Brandon Villar | Version 0.23.0 (#709) | Só versão em `Cargo.toml`/`Cargo.lock`: `0.22.2` → `0.23.0`. |
| `5f3fff7f` | Brandon Villar | hair,cli: support animal fur export, animal fragphys colliders, and skin tinting in sixng outfit --hair (#705) | `hairexport.rs` (+331): `animal_fur_sets()` resolve cor e conjunto de parâmetros do pelo pelo asset id de 64 bits do placeholder em `hairsets`; `SkinTint` monta um grid espacial das cores lineares da pele do próprio modelo para tingir `mix(C, C·T, tint_weight)` por fio. No CLI, `--hair` deixa de exigir `pedlook::look()` quando o alvo é animal e passa a montar os grooms a partir das entradas `*_body/_head` em vez das `_fur_`. |
| `1b934cab` | Brandon Villar | material: fix inverted interior parallax cubemap/atlas slots + Wave 2 disassembled slot roles (#706) | **Correção.** `material.rs` desinverte os três slots de parallax de interior: `17d3b5c2` é o cubemap da sala (`TextureCube` com sentinela de mip no canto), `6994ef3f` é o atlas 2×2 de quadrante (`interiorlayerdiffusemap`) e `633aef4d` é o cubemap de máscara de sala iluminada. Acrescenta `739e3d0d` como altura de POM lida do azul do `speculartex2`, mas **só** nas famílias `standard_pxm*` (o mesmo hash é spec em outras), além do spec map de folhagem (`255417c3`/`c6f46e79`) e do mapa de sujeira de limpador do vidro de veículo (`fa9cc069`/`f151c063`). |
| `b01d9a88` | Brandon Villar | Decode 5 auxiliary 0x045a88ea audio metadata schemas (audiodata + audio-systems CLI) (#707) | Novo `audiodata.rs` (+1.111): schema 25 `Curves` com as 12 classes e avaliador, 41 `Categories` (hierarquia de mixagem), 20 `ModularSynth` (presets e bytecode DSP), 61 `DynamicMixer` (patches, cenas, grupos) e 26 `AudioConfig` (constantes, rotas de submix, compressor, EQ, reverbs). CLI `audio-systems`. |
| `e8a28bb1` | Brandon Villar | core,cli: decode world reflection probes (7bef699e) with world transform, GeoJSON, and 3D GLB (sixng probes) (#708) | Novo `probes.rs` (+656): layout do `ReflectionProbe` de 96 B (`+0x00` centro, `+0x10` min, `+0x20` max, `+0x30` quatérnio, `+0x40` influência, `+0x50` prioridade, `+0x58` guid); lê os probes externos de `CMapData.4d4a0635` e os internos de `CMloRoomDef.4b496f93`, estes transformados para mundo por cada `CMloInstanceDef`. CLI `probes` com `--bbox`, `--exterior-only`, `--interior-only`, `--min-priority` e `--glb`. |
| `c1861f70` | Brandon Villar | Decode Waypoint Recordings (0xc90d1c34) and Driving Corridor Splines (0x25a62b77) + GeoJSON export (#711) | Novo `recordings.rs` (+762): waypoint recordings com waypoints de 80 B (`0x32302f9a` posição, `0x3822a63d` heading, `0x1dcf3afe` curvatura, `0xe63580e5` velocidade-alvo, larguras de corredor esquerda/direita, flags de 33 bits e índices de link `-1 = nenhum`) e splines de corredor de direção com segmentos de 40 B e fatias de 96 B. CLI `recordings` grava JSONL + GeoJSON FeatureCollection. |
| `dfcb86a0` | Brandon Villar | Export parity: vehicle --window-tint, GUI assembled MLO interior-export (SIX-205) & animal/hair outfit forwarding (#710) | `vehexport.rs`: tabela `DEFAULT_WINDOW_TINTS` de cinco presets (`ef71c095`) e `resolve_window_tint()` por índice, hex ou rótulo; o catálogo de placas passa a ser carregado **uma vez** no `main` e reaproveitado, em vez de reaberto em cada caminho. GUI: botão que monta o comando `sixng interior-export` a partir do modelo carregado, repasse de `--coat` e `--hair-style` no export de outfit. |
| `9f2016a2` | Brandon Villar | peddeco,export: multi-target PBR decoration baking (SV_Target1 normal, SV_Target2 spec/MR, SV_Target4 spec2) (#713) | **Correção de bake.** `peddeco` `VERSION` 8→9 e `BAKE_RULE` 17→18; o decal passa a expor `normal_texture()`/`spec_texture()`/`spec2_texture()` e os words constantes `const_extra[4]` de `10c4c2d8[1..5]`; `export.rs` assa também normal (`SV_Target1`), spec/MR (`SV_Target2`) e spec2 (`SV_Target4`) ao lado do difuso, com `replace_uri_filename` para o nome do mapa acompanhar o slot. Antes só o difuso sobrevivia ao bake. |
| `bbf7f6d5` | Brandon Villar | vehicles(gui): live vehicle local lights, lens coronas, floor beam pools, and chameleon/satin paint finishes (#712) | `FINISHES` passa de 5 para 7 (`chameleon`, `satin`); o shader ganha os modos `5` (filme fino Belcour-Barla com `fin`/`fin2`) e `6` (satin, `rough 0.34`), emite luzes locais do veículo com coroa de lente e poça de luz no piso de estúdio (`floor_lit` a partir de `LG[3]` e do plano de chão em `F.cam_pos.w`), e o buffer de glow deixa de ser condicionado a `hdr` — antes as luzes do veículo não apareciam no viewer não-HDR. |
| `6db8b1fd` | Brandon Villar | gui(fabric,model_view): live garment PBR metallic/roughness and multi-target decoration normal/MR baking (SIX-212) (#714) | `fabric.rs` ganha as duas conversões explícitas de canal — `gltf_mr_to_verified_rg` (`[255,rough,metal,255]` → `[metal,rough,255,255]`) e `verified_rg_to_gltf_mr` (o inverso) —, que é onde G e R estavam trocados no caminho de bake; `model_view` extrai pixels lineares de `glb::Image` (mips crus, PNG em disco ou hash TTPF de 16 hex) para assar normal e MR por decal no viewer. |
| `58e701ed` | Brandon Villar | Version 0.24.0 (#715) | Só versão: `0.23.0` → `0.24.0`. |
| `18656f16` | Brandon Villar | Fix hair alignment in Blender for body-shaped characters (#716) (#717) | **Correção.** `blender_hair_curves.py` ganha a mudança de base Y-up→Z-up (`_YUP_TO_ZUP`), lê `matrix` coluna-maior do glTF e compõe as matrizes de mundo da malha; no core, `hairexport::glb_joint_skins()` calcula `world_posed × inverseBindMatrix` por junta e `StrandPrim.transform` leva essa matriz para o nó, com `gltf.rs` decompondo em TRS só quando a matriz é TRS exata. Antes o cabelo nascia em bind neutro e desalinhava em personagem com body-shape. |
| `7294160d` | Brandon Villar | Add Blender Rigify conversion script for character GLBs (#719) | Novo `scripts/blender_rigify.py` (+903) com testes (+214): alinha um metarig Human do Rigify (corpo e dedos, **sem** o face rig, para preservar `FACIAL_*` e os shape keys) aos joints `SKEL_*` avaliados e dirige o esqueleto nativo a partir dos ossos `DEF-*` por offsets por osso, sem salto de rest pose. |
| `1380a468` | Brandon Villar | outfit,cli,gui: add --rig simple (~68-bone SKEL_* humanoid rig) with body-shape baking and hair alignment (SIX-214) (#720) | `outfit.rs` (+550) cria `RigMode::{Native, Simple}`: o modo simples assa a deformação ativa de body-shape/`BM_*`/`GM_*` na geometria de rest e nos morph targets, normaliza as bind matrices mantidas para escala unitária e funde os pesos dos ossos auxiliares no ancestral `SKEL_*` mais próximo (top-4 `JOINTS_0`). CLI `--rig`, checkbox no viewer, e o CLI repassa `baked_head_skin_rage`/`_gltf` ao cabelo. |
| `c6819d17` | Brandon Villar | Version 0.25.0 (#721) | Só versão: `0.24.0` → `0.25.0`. |
| `b4080451` | Brandon Villar | Animal fur surface deformation in Blender, hair physics polish, and bird feather PBR extensions (#722) | `blender_hair_curves.py` (+278) passa a ligar pelo corporal e de animal à malha de pele mais próxima por `rest_position` + Geometry Nodes "Deform Curves on Surface" (`--no-surface-deform` mantém o attachment estático); `hairsim.rs` ganha `turntable_yaw_rate`/`turntable_pivot` (força centrífuga, Coriolis e arrasto relativo na mesa giratória) e `coil_stiffness` por guia (até 2,5× em cachos e tranças); `material.rs` aplica `KHR_materials_sheen` a `ped_standard_animal` a partir de `animalsheenblend` (`236d4ff4`) e `animalsheencolor` (`0046746c`) e sobe o teto de espessura de filme fino de 1.200 para 2.000 nm (penas de pavão e íbis). |
| `25510653` | Brandon Villar | feat(water): decode WaterData (0xd61c731e) quads and structured ocean/shore-wave configs (sixng water-quads) (#724) | Novo `waterdata.rs` (+1.509): layout do `WaterData` (256 B, `+0xE0` array de `WaterQuad`) e do `WaterQuad` de 44 B — `minX/minY/maxX/maxY` em `i16` de metro, quatro bytes `a1..a4`, `offset`, `z` de elevação, `Type` 0..4 (retângulo e quatro triângulos) e flags; soma os presets de oceano, curvas de acalma, constantes de patch e `ShoreWavePlacementData` (434 patches / 7.839 pontos de controle). CLI `water-quads` com `--sea-only`/`--inland-only` e GLB opcional. |
| `e38bec31` | Brandon Villar | gui: add retail POM, animated emissives, fake-interior parallax, and explicit translucency (#725) | `glb.rs` (+245): `is_interior_parallax_shader` (quatro hashes), `animated_emissive_mode` (1 = rolagem/pulso, 2 = distorção RG, 3 = três camadas) e `is_pxm_shader`; `shader.wgsl` ganha `cube_strip_uv()`, que mapeia direção 3D num strip 6×1 com clamp por face (sem sangramento de mip entre faces) para os cubemaps de interior falso montados como atlas, e `pbr3 = [translucency, aniso HG, escala de altura POM, modo emissivo]`. |
| `81a20baa` | Brandon Villar | Model Viewer: HDR ACES 1.3 bloom, retail timecycle presets & RT reflection polish (#726) | `atmo.wgsl` (+95) ganha extração de brilho com joelho suave por canal de pico (sirene azul e lanterna vermelha estouram como farol branco), downsample 13-tap de Karis/Jimenez e um passe `fs_tonemap_viewer` com ACES 1.3 RGC; `render3d` liga `viewer_postfx` (alvo `Rgba16Float`) e `SIXNG_BLOOM` (padrão 0.35); `model_view` ganha presets de timecycle (clima/hora/`game_sky`) e o IBL do domo cai de 0.14 para 0.028 para não estourar cromado à meia-noite. |
| `b9773320` | Brandon Villar | feat(world): decode CPopScheduleList, zone modelset schedules, CScenarioPointManifest and GameShapes layer manifests (sixng popzones) (#732) | Novo `popzones.rs` (+872): `CPopScheduleList` (`0x3ae4b192`, 137 schedules, 1.334 `PopGroup` de 88 B com 12 bytes de peso por faixa de duas horas, 2.651 itens, 9.763 sub-entradas, 1.288 overrides), zone modelset schedules (`0x84ad3cfd`, 751 zonas, 1.310 janelas de horário, 9.040 registros `ModelSet`, 8 faixas de orçamento), `CScenarioPointManifest` (`0x54fa14df`, 1.358 grupos) e os 64 manifests `GameShapes` (`0xb00ffafc`). CLI `popzones`. |
| `5b327f71` | Brandon Villar | Decode full retail Schema 18 Speech metadata and WaveSlotsList manifest (#733) | Novo `speechmeta.rs` (+731): Schema 18 (`Speech`) completo — `BankRef` de 5 B que mapeia ref de 16 bits ao hash do container, `VoiceTable` (`{hash, bank_ref, takes}` ordenado) **com a cauda `n_ext`**, que antes era lida como zero constante mas carrega entradas secundárias nas vozes de mundo aberto (`len == 8 + 8·n_contexts + 8·n_ext`), `ContextVoiceList` reversa, conjuntos de variação e exchange — mais o `WaveSlotsList` NUL-delimitado de `audio.rpf`. CLI `speech-meta`. |
| `296cbaab` | Brandon Villar | cloth,outfit,cli: pair retail phVerletCloth & char_bipedbounds garments and add sixng outfit --cloth GLB export (SIX-217) (#731) | `cloth.rs` (+1.057): `parse_dependency_table()` lê o SwissTable `0x5000_0060` (`@113b56010` para personagem/garment/cabelo) e separa `n_cloth = w0 & 7` de `n_other = w0 >> 3`, guardando os `COL_FILE_ID` de 64 bits do `rpf9toc`; o export grava `garment_cloth.json`. `outfit::export_outfit_lod_full()` exporta as malhas `phVerletCloth` dos garments vestidos (pesos de pin, restrições Verlet de estiramento/cisalhamento/dobra) alinhadas ao body-shape e à pose, mais as cápsulas `char_bipedbounds_*` como `<out>.cloth.glb`. CLI `--cloth`. |
| `074a8ef9` | Brandon Villar | vehicles(weapons): add sixng weapon assembled GLB/OBJ exporter, retail attachment bone aliases, and GUI export parity (#728) | Novo `weaponexport.rs` (+1.081): monta a arma modular inteira num GLB — esqueleto `WAP_*` da base, cada peça colocada por `weapon::place()` (cadeia multi-passe `AAP_<slot>` → `WAP_<slot>`), presets `8d690ccf`, `matlib` assado em albedo sRGB por texel + PNG metallic-roughness, e vidro óptico preservando `KHR_materials_transmission`. `weapon.rs` ganha `alias_mounts()`, que resolve os nomes de osso de montagem que não batem (`w_at_optic_*` sem osso → `WAP_Rail_Optics`, supressor → `WAP_Muzzle`, trilho inferior → `WAP_Rail_Front_Bot`). |
| `e4c7e342` | Brandon Villar | feat(world): decode CCarParkManager (0x447b8fe0) and World Elevator System (0xa41c7ed3) (sixng carparks, sixng elevators) (#729) | Novos `carparks.rs` (+929) e `elevators.rs` (+657): `CCarParkManager` de 1.936 B com array de `CCarPark` de 240 B (zonas de vagas em grade ou curva, entradas, pesos de veículo, tags, posição/orientação/escala, densidade, bitsets de flag) — 1.492 lotes, 9.434 faixas de grade + 187 curvas, 40.429 vagas, 1.632 entradas, 349 perfis — e o `ElevatorManager` de 80 B com `ElevatorCar` de 272 B (velocidade, aceleração, blocos de áudio, extensões de cabine) e `ElevatorShaft` de 128 B (20 carros, 473 poços, 1.941 paradas). CLI `carparks` e `elevators`, ambos com GeoJSON/GLB. |
| `6a28cc8f` | Brandon Villar | vehicles(gui): live vehicle glass wiper-arc dirt (f151c063) and micro-scratch/haze (815bad47/84d22f74) sliders (#737) | Só desgaste **visual** de vidro, sem deformar malha: o shader usa o mapa `f151c063` (mudança de UV por face — para-brisa ocupa o quadrante superior esquerdo de `TEXCOORD_3` e mapeia na metade dos dois limpadores), mistura cor de lama e sobe a rugosidade; `815bad47`/`84d22f74` entram como micro-risco e névoa de poeira. `render3d` acende os bits 16 e 17 do `has` e empacota os níveis em `F.mode.y`; dois sliders e `--glass-dirt`/`--glass-scratch`. |
| `8cc3305c` | Brandon Villar | peddeco,matlib,fabric: add SKIP_ALBEDO (0x1000) overlay flag and ped_standard_muv seam-stitch baking (SIX-217) (#736) | `peddeco::SKIP_ALBEDO` (`0x1000`) faz a camada de overlay aplicar só normal e spec/roughness, sem misturar albedo, e resetar a cavidade de pele para `0.494118` quando a cobertura passa de 0.1. `fabric.rs` (+310) decodifica o atlas global de costura `ped_stitches_d`/`_ma`/`_n` (2.048×128, R/G/B = máscaras de tint e linha, A = cobertura) e `matlib` resolve `stitchesblendamount` (`22a03a4c`) + `stitchtint[0..=2]` (`1c85bdf6`) por preset. |
| `a7ca0c5a` | Brandon Villar | Decode RAGE bitmap font metrics (0x8731ec16) and SPS1 shader presets (#735) | Novos `fontmetrics.rs` (+409) e `sps.rs` (+223): métricas BMFont/SDF — raiz de 48 B (`line_height`, `baseline`, `atlas_width/height`), glifos de 32 B (`codepoint`, retângulo no atlas, offset, avanço) e pares de kerning de 12 B — gravando inclusive `.fnt`; e a tabela `SPS1` de `common.rpf` (magic `SPS1`, 858 presets) com caminho `.sps`, shader base e draw bucket 0..7. CLI `font-metrics` e `shader-presets`. |
| `2485d807` | Brandon Villar | chore: bump version to 0.26.0 (#739) | Só versão: `0.25.0` → `0.26.0`. Último commit desta faixa; é o novo cursor. |

## Pull requests abertos (0)

Nenhuma PR aberta no repositório. O maior número observado na API é `#819`; `last_pr_number` segue em
`819` e nenhuma aberta apareceu acima dele.

## Pull requests mescladas (40 de 98 na janela)

Todas as 40 abaixo são squash: o `merge_commit_sha` devolvido pela API é exatamente o commit da tabela
acima, e o `merged_at` bate com a data do commit.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| #693 | core,cli: add sixng interior-export assembled MLO interior GLB/OBJ exporter (SIX-205) | `3ae079d1` | Ver commit `3ae079d1` acima. |
| #694 | hairtone,peddeco,bodyshape: fix fresh-install PSO hash lookups and dilate UV seam gutters | `0cbcda88` | Idem `0cbcda88` — inclui a correção do leque de textura em instalação nova. |
| #695 | bodyshape: run cull-volume surface and shape rigs on _cull_NN garments | `e3cd99de` | Idem `e3cd99de`. |
| #696 | Version 0.22.2 | `5e7df23b` | Idem `5e7df23b`. |
| #697 | export: bind emissiveanimatedtexture & 6-face interior cubemaps + Wave 2 shader metadata | `28a38ade` | Idem `28a38ade`. |
| #698 | core,cli: add KHR_lights_punctual lights, portals, collision, and probes to interior-export | `7709ac32` | Idem `7709ac32`. |
| #699 | vehicles,weapons: optical weapon sight glass, full retail lamp/dash parity, suspension/aero/gear-door rig | `48ce3f8b` | Idem `48ce3f8b`. |
| #700 | shader.wgsl: retail wetness porosity/puddles, specular AA, and backlit foliage SSS | `3745f1a1` | Idem `3745f1a1`. |
| #701 | Decode RAGE MoVE v19 animation state-machine networks (movenet + move-networks CLI) | `1575ee98` | Idem `1575ee98`. |
| #702 | hair: wire HairContextSetup clump/curl/frizz/flyaway modifiers, bound modifiers, and wet shading | `88034d4f` | Idem `88034d4f`. |
| #703 | gui(rt): colored glossy/clearcoat/glass RT reflections, 8-tap soft RT shadows/AO & hybrid shadow parity | `8a541a11` | Idem `8a541a11`. |
| #704 | core,cli: decode common.rpf world environment, fog, clouds, visualsettings, trains, optical profiles | `36098854` | Idem `36098854`. |
| #705 | hair,cli: support animal fur export, animal fragphys colliders, and skin tinting in outfit --hair | `5f3fff7f` | Idem `5f3fff7f`. |
| #706 | material: fix inverted interior parallax cubemap/atlas slots + Wave 2 disassembled slot roles | `1b934cab` | Idem `1b934cab` — o título diz "fix" e o diff troca de fato os papéis de slot. |
| #707 | Decode 5 auxiliary 0x045a88ea audio metadata schemas (audiodata + audio-systems CLI) | `b01d9a88` | Idem `b01d9a88`. |
| #708 | core,cli: decode world reflection probes (7bef699e) with world transform, GeoJSON, and 3D GLB | `e8a28bb1` | Idem `e8a28bb1`. |
| #709 | Version 0.23.0 | `bb8603d0` | Idem `bb8603d0`. |
| #710 | Export parity: vehicle --window-tint, GUI assembled MLO interior-export & animal/hair forwarding | `dfcb86a0` | Idem `dfcb86a0`. |
| #711 | Decode Waypoint Recordings (0xc90d1c34) and Driving Corridor Splines (0x25a62b77) + GeoJSON | `c1861f70` | Idem `c1861f70`. |
| #712 | vehicles(gui): live vehicle local lights, lens coronas, floor beam pools, chameleon/satin finishes | `bbf7f6d5` | Idem `bbf7f6d5`. |
| #713 | peddeco,export: multi-target PBR decoration baking (SV_Target1 normal, SV_Target2 spec/MR, SV_Target4 spec2) | `9f2016a2` | Idem `9f2016a2`. |
| #714 | gui(fabric,model_view): live garment PBR metallic/roughness and multi-target decoration baking | `6db8b1fd` | Idem `6db8b1fd`. |
| #715 | Version 0.24.0 | `58e701ed` | Idem `58e701ed`. |
| #717 | Fix hair alignment in Blender for body-shaped characters (#716) | `18656f16` | Idem `18656f16`. |
| #719 | Add Blender Rigify conversion script for character GLBs | `7294160d` | Idem `7294160d`. |
| #720 | outfit,cli,gui: add --rig simple (~68-bone SKEL_* humanoid rig) with body-shape baking | `1380a468` | Idem `1380a468`. |
| #721 | Version 0.25.0 | `c6819d17` | Idem `c6819d17`. |
| #722 | Animal fur surface deformation in Blender, hair physics polish, bird feather PBR extensions | `b4080451` | Idem `b4080451`. |
| #724 | feat(water): decode WaterData (0xd61c731e) quads and structured ocean/shore-wave configs | `25510653` | Idem `25510653`. |
| #725 | gui: add retail POM, animated emissives, fake-interior parallax, and explicit translucency | `e38bec31` | Idem `e38bec31`. |
| #726 | Model Viewer: HDR ACES 1.3 bloom, retail timecycle presets & RT reflection polish | `81a20baa` | Idem `81a20baa`. |
| #728 | vehicles(weapons): add sixng weapon assembled GLB/OBJ exporter, retail attachment bone aliases | `074a8ef9` | Idem `074a8ef9`. |
| #729 | feat(world): decode CCarParkManager (0x447b8fe0) and World Elevator System (0xa41c7ed3) | `e4c7e342` | Idem `e4c7e342`. |
| #731 | cloth,outfit,cli: pair retail phVerletCloth & char_bipedbounds garments and add --cloth GLB export | `296cbaab` | Idem `296cbaab`. |
| #732 | feat(world): decode CPopScheduleList, zone modelset schedules, CScenarioPointManifest, GameShapes | `b9773320` | Idem `b9773320`. |
| #733 | Decode full retail Schema 18 Speech metadata and WaveSlotsList manifest | `5b327f71` | Idem `5b327f71`. |
| #735 | Decode RAGE bitmap font metrics (0x8731ec16) and SPS1 shader presets | `a7ca0c5a` | Idem `a7ca0c5a`. |
| #736 | peddeco,matlib,fabric: add SKIP_ALBEDO (0x1000) overlay flag and seam-stitch baking | `8cc3305c` | Idem `8cc3305c`. |
| #737 | vehicles(gui): live vehicle glass wiper-arc dirt and micro-scratch/haze sliders | `6a28cc8f` | Idem `6a28cc8f`. |
| #739 | chore: bump version to 0.26.0 | `2485d807` | Idem `2485d807`. |

**As outras 58 PRs mescladas desde `2026-11-30T16:37:55Z`** (`#741`–`#819`, de `2026-12-01T22:32Z` a
`2026-12-04T22:48Z`) não entram neste documento: o teto de 40 commits por deep dive corta a faixa em
`2485d807`. Elas ficam na fila com o cursor de commits.

## Cruzamento com o catálogo

- **Nenhum hash do catálogo na janela.** Os 98 hashes de commit (e os 40 `merge_commit_sha`, que os
  repetem) contra os **270 tokens** de `introduzido`/`corrigido` de `catalogo/defeitos.csv`, inclusive
  por prefixo de 7 nos dois sentidos: zero interseção.
- **Toca D-02 por mecanismo, parcialmente?** `296cbaab` (`#731`) lê o TOC do RPF9 (`rpf9toc::COL_FILE_ID`)
  a partir da tabela `0x5000_0060` em `packs.rpf` para parear garment e `phVerletCloth`. **D-02** é
  "TOC do RPF9 nunca lido: nomes e offsets vêm de carving (limitação estrutural)"; aqui o TOC é
  consumido para resolver dependências por GUID, não para nomear arquivos. É avanço na mesma direção
  do `51c49c33` de 03/12, mas **não** é o conserto do decodificador de arquivo: os nomes continuam
  vindo de carve na maior parte do código.
- **Toca a classe de D-11 (parâmetro de material lido no lugar errado)?** `0cbcda88` (`#694`) conserta
  leitura de campo de PSO que dependia do dicionário de nomes (sem ele, `enable` ausente → hash `0`) e
  `1b934cab` (`#706`) desinverte três slots de parallax que estavam nomeados um pelo outro. São o
  mesmo **tipo** de falha de D-11, mas nenhum dos dois é o defeito descrito ("valores de parâmetro de
  material lidos no offset errado, quase todos errados"), que permanece registrado como histórico.
- **Abre defeito novo?** Não identificado pelo diff. Duas mudanças mexem em cache assado e por isso
  são relevantes: `9f2016a2` sobe `VERSION` 8→9 e `BAKE_RULE` 17→18 no `peddeco` e `0cbcda88` sobe
  `VERSION` 5→6 no `hairtone` — as duas invalidam cache antigo em vez de reciclá-lo, que é o caminho
  seguro.
- Os outros 34 commits são capacidade nova (decodificadores de formato e render do viewer), não
  correção de defeito catalogado.

## Confiança

- **Verificado por API**: `compare/dca17106...master` devolve `ahead`, `behind_by = 0`, `ahead_by = 98`
  e 98 commits retornados (o endpoint não cortou em 250); lista de PRs abertas vazia; 98 PRs fechadas
  com `merged_at > 2026-11-30T16:37:55Z`, paginadas até `updated_at` de `2026-11-26T14:03Z`;
  `merge_commit_sha` de `#693` é `3ae079d1` e de `#739` é `2485d807` (amostras conferidas item a item
  contra a lista de commits).
- **Verificado por diff**: todos os 40 commits tiveram arquivos, `+`/`−` e hunks lidos; as descrições
  acima vêm do patch, não da mensagem. Nas correções (`0cbcda88`, `e3cd99de`, `1b934cab`, `9f2016a2`,
  `18656f16`) o par antes/depois está no diff e é citado.
- **NAO VERIFICADO**: nenhum `cargo build`, `cargo test` ou execução do GUI; nenhum asset do jogo foi
  aberto. Afirmações de formato (offsets, structs, contagens de registros como 1.492 lotes ou 858
  presets) são o que o código declara e implementa, não uma reextração independente do RPF.
- **NAO VERIFICADO**: se as três matrizes de câmera→junta do `18656f16` e o modo `--rig simple` do
  `1380a468` produzem os GLBs alinhados no Blender — o commit entrega script e teste unitário de
  geometria, não uma execução do Blender no CI.
- **Divergência declarada**: 98 commits à frente do cursor e 98 PRs mescladas na janela — bate 1:1,
  porque toda commit da `master` é squash de PR. Desta faixa, 40 foram documentados.
- **Cursor**: `last_commit`/`commit_cursor` avançam de `dca17106` para `2485d807` (40º commit da
  faixa) e `head_at_run` grava `8f8114d4`; `last_run` avança de `2026-11-30T16:37:55Z` para
  `2026-12-01T21:08:47Z` (`mergedAt` de `#739`, o último merge documentado — não a hora da execução).
  58 commits e 58 PRs seguem pendentes.
