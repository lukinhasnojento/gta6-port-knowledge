# holdmysocks/SixNG — atualização de 2026-12-04 23:00

## Resumo

O repositório andou **138 commits** desde o cursor `372403f6` (2026-11-30T03:54Z a 2026-12-04T22:48Z),
todos squashes com sufixo de PR entre `#650` e `#819` e 137 deles do mesmo autor. Esta execução documenta os **40
primeiros** da faixa, de `2976b382` a `dca17106`: são cinco dias de decodificação de formato (rádio,
heightmap PAMH, MLO, cover points, pavimento, schedules, occluders, PSO1 big-endian, cenários,
cutscene, gramáticas de dispatch) e de render do Model Viewer (frame generation, RT por ray query,
PBR de veículo/ped, ACES 1.3), com quatro correções reais de mecanismo pelo diff. Os 98 restantes
ficam para os próximos ciclos; o cursor avança até `dca17106`, não até o head.

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `2976b382` | Brandon Villar | Viewer: show the 3D views at their real brightness (SIX-211) (#650) | `accum.rs`/`render3d.rs`: nova `shown_view_formats(fmt, views)` devolve `Rgba8Unorm` como view format quando a textura é mostrada no egui; a textura passa a ser criada com esse formato, então o sampler do egui não decodifica sRGB e a imagem deixa de sair escura. |
| `f27f3e48` | Brandon Villar | feat(gui): add opt-in pure-WGSL 2x frame generation (SIX-94) (#651) | Novo `framegen.rs` (+974): resolve o depth 4× MSAA reversed-Z num alvo `R32Float` 1×, calcula motion vectors de câmera em `Rg16Float` e faz reprojeção/interpolação bidirecional ciente de profundidade em WGSL puro; toggle no `model_view` e alvos no `render3d`. |
| `51c49c33` | Brandon Villar | bink: resolve RPF9 movie paths and categories from BINK_FILE XMLs (#652) | `bink.rs` (+174): lê o file id de 64 bits do TOC do RPF9 (`COL_FILE_ID`) e casa contra os XMLs `BINK_FILE` para recuperar caminho e categoria do `.bk2`; CLI ganha `--name` (regex) e grava `movies.json` com os campos novos. |
| `d487868a` | Brandon Villar | core,cli: decode PAMH (HMAP) tiled & global dual-plane min/max heightmaps (#653) | Novo `heightmap.rs` (+364): decodifica o `PAMH`/`HMAP` dual-plane — overview global de `144×164` (128 m/amostra) em `common.rpf` e `1.476` blocos `512×512 m` em `levels.rpf`; o CLI troca o leitor antigo e escreve PNG de 16 bits + JSON com o world box. |
| `efc2a447` | Brandon Villar | Vehicles: classify all 41 retail shaders and preserve viewer choices on vehicle export (#654) | `material.rs` passa de três hashes de veículo para a tabela completa dos 41 (`2lyr_clearcoat`, `2lyr_sheen`, `2lyr_secmo`, wheel/tyre…); `vehexport.rs` ganha `VehicleExportOverrides` e `is_wheel_rim_shader`; o viewer carrega configuração, peças, pintura e rodas escolhidas para o export. |
| `78c6bcf4` | Brandon Villar | core: decode MLO portals, full rooms/timecycles, reflection probes, and entity-set locations (#656) | `meta7a.rs` (+428) define `MLO_ROOM` `0x0b1811f1` (112 B), `MLO_PORTAL` `0x995072ca` (88 B) e `MLO_ENTITY_SET` `0xd6a799f9` (40 B); `interiorents`/`export` passam a emitir portais, timecycles por sala, reflection probes e localização das entity sets. |
| `31dc0129` | Brandon Villar | radio: decode schema 86 stations, playlists, tracks and schema 166 sound-sets (#657) | Novo `radio.rs` (+900): decodifica o grafo de metadata `Music` (schema 86) e os sound-sets `Sounds` (schema 166), liga faixas a bancos Opus/durações e recupera nomes de estação do pack manifest e das text tables; comando `sixng radio`. |
| `f69f5b9d` | Brandon Villar | material/gltf: classify 75+ retail PBR shaders and emit glTF 2.0 PBR extensions (SIX-277) (#658) | `material.rs` (+320) cobre 75+ famílias PBR (glass, blur_transmission, iridescence, diffraction…); `gltf.rs` varre os `uri` de textura dentro de qualquer `KHR_materials_*` e o export aplica as extensões no material. |
| `fc5c5613` | Brandon Villar | Export character pose, facial expressions, clip, head skin, and hair from viewer and CLI (#655) | Novo `pedpose.rs` (+502): pose manual em graus nos eixos Y-up convertida exatamente para as matrizes de junta Z-up do RAGE, e pesos de morph target escritos em `mesh.weights`; entram `--pose` e expressão facial no CLI e o caminho `export_outfit_lod_posed`. |
| `b1120554` | Brandon Villar | feat(gui): Model Viewer hardware RT lighting, real ground shadows, and timecycle sky/IBL (#659) | `gpu_rt.rs` (+566/−71) generaliza o ray query do wgpu 30 de sombras para reflexões e AO; `render3d` troca o blob de sombra por um quad catcher com a projeção real do sol; `atmo` ganha `with_turn` e o shader resolve céu/IBL do timecycle. |
| `01bf07f1` | Brandon Villar | Version 0.20.0 (#660) | Só `Cargo.toml`/`Cargo.lock`: `0.19.1` → `0.20.0`. |
| `1dfd42b9` | Brandon Villar | cutscene: decode 12 timeline event families across story000 scene files (#661) | Novo `cutscene_events.rs` (+921): percorre `fwAnimSceneEventListData` (`0xeed7e46f`), seções `0x64e8ac67` e listas filhas `0x88095688` acumulando `startTime`, e decodifica 12 famílias de evento (cortes de câmera, áudio, luz, fades, legendas…). |
| `6a8c3434` | Brandon Villar | core,cli: decode GameShapes spatial volumes, volumetric fog, and timecycle/region zones (#662) | Novo `gameshapes.rs` (+890): os 8 primitivos de `GameShape__*`, `FogVolumeProfileList`, volumes de timecycle modifier e o `LocationNameLoopkup`, com nomes de layer vindos de `GameShape__LayerDef`. |
| `bd1b43ad` | Brandon Villar | Hair & fur: real-time XPBD/Verlet strand physics, retail context setups, and live bone colliders (SIX-270) (#663) | Novo `hairsim.rs` (+1.067) implementa XPBD/Verlet com as equações `smh_sim_1` (compliance de dobra, damping, clamp `sys+0xF4`, leash); `groom.rs` ganha `style_steps`, `cull_groups` e clamp; `hairexport` cria `BoneBoundPiece` para colisores ligados a osso; `hairtables` cobre as 10 bases `rage__crsmHair*`. |
| `bcb40fcd` | Brandon Villar | Vehicles: retail license plates, SDF compositor, window tints, and Beer-Lambert vehicle glass (SIX-278) (#664) | Novo `vehplates.rs` (+831): família `af8b78f0` de placas e tints `ef71c095`, com compositor SDF + normal de emboss que substitui a textura placeholder `5d7a3a87`; o vidro do veículo passa a Beer-Lambert com transmitância por canal. |
| `e68847b5` | Brandon Villar | material: complete retail specialized shader family coverage and LOD wetness slot docs (SIX-277) (#665) | Só `material.rs` (+165): completa as famílias especializadas de ped (`lod_head`, `skin_tattoo_bake`, `secmo`, `muv_blendshape`, `muv_alpha`…) e documenta os slots de wetness do LOD. |
| `cf698f5e` | Brandon Villar | core,cli: decode navmeshes.rpf CoverPoint tiles (15.47M points) and CCoverSwapManifest (#666) | Novo `coverpoints.rs` (+511): `9.602` tiles de cobertura de 128 m (`2283b2cb`) e o `CCoverSwapManifest` `b6dbe11b` (1.829 entradas), com censo de flags/altura e saída `tiles.jsonl`. |
| `83acf6cc` | Brandon Villar | Vehicles: decode 47 GTA VI modular handling structs and 77 handling fields (#667) | `meta7a`/`names` ganham 47 structs de handling e 77 nomes de campo (joaat case-sensitive); `pso.rs` rotula o componente pelo hash de struct resolvido em vez de por heurística de campos. |
| `1589e9fc` | Brandon Villar | Export fidelity: PBR/alpha OBJ+MTL, hair out dir, coat/head-skin forwarding, viewer Export button (#670) | `obj.rs` escreve `Ni`/`Pc`/`Ps` etc. a partir das extensões glTF; o Model Viewer ganha botão Export que enfileira o job (`export_request`), pasta de saída sincronizada e opção `.obj`. |
| `2ecc2071` | Brandon Villar | uiflow: decode fwui flow blocks, screens, movie views, feedback and movie subtitles (#669) | Novo `uiflow.rs` (+813): blocos `rage__fwuiFlowBlock`, `UIScreen`, `UIMovieView`, `uiFeedbackContext` e `CMovieSubtitleContainer`, com export opcional de `.srt`. |
| `0b6b350a` | Brandon Villar | Add glTF PBR roughness/specular and viewer spec parity for ped eyes, eyecaps, and heads (#668) | `skinspec` distingue corpo, cabeça e olhos (`HEAD_SHADERS`, `EYE_SHADERS`, `eye_cap`) e `glb.rs` trata o `G` do `speculartex` como rugosidade com `F0 = 0.04·(1+fresnel)`, em vez do caminho antigo só de pele. |
| `257b0db9` | Brandon Villar | hair: wire per-groom HairContextSetupPreset and HairLODPreset hashes (#671) | `groom.rs` lê `driver_bones` (`sys+0xB8`), `context_preset` (`+0xC8`) e `lod_preset` (`+0xCC`); `hairtables::resolve_context_setup`/`resolve_lod_preset` resolvem o preset real do groom, e o viewer usa o LOD do próprio groom. |
| `29f6b70c` | Brandon Villar | gui(shaders): retail GTA VI PBR BRDF parity and ACES 1.3 tonemapper in Model Viewer (SIX-277) (#672) | `render3d` envia `pbr0/pbr1/pbr2` (sheen, clearcoat, filme fino, retroreflexão, difração, F0, córnea); o `shader.wgsl` implementa Charlie sheen, clearcoat e a compressão de gamut do ACES 1.3 (`aces_rgc_ch`). |
| `0e9667f9` | Brandon Villar | core,cli: decode PSO LENM enum tables and CPavementRegion sidewalk network (sixng pavement) (#673) | `pso.rs` decodifica `LENM` (header de 24 B, entradas de 16 B `{i64 valor, u32 joaat}`); novo `pavement.rs` (+856) lê `CPavementRegion` `0x79986c4a` por tile de 512 m e costura links `CPavementNodeAddress` entre tiles. |
| `0ac9a034` | Brandon Villar | Version 0.21.0 (#674) | Só versão em `Cargo.toml`/`Cargo.lock`. |
| `f19fd70f` | Brandon Villar | core,cli: fix PSO LRSC root, decode 0x44 SSO + 0x73 map, and decode 0x32fe61ed dispatch grammars (#675) | **Correção:** o root do `LRSC` passa a ser lido no `+0x10` do header copiado (`0DRPz`) em vez de assumido; `meta7a` ganha o `0x44` (SSO) e o `0x73` (mapa flat com capacidade/contagem e slots de chave zero); novo `dispatch.rs` (+683) lê as gramáticas `0x32fe61ed`. |
| `1e1de31e` | Brandon Villar | gui(vehicles): fix dual-source glass alpha, rear defroster layer, and license plate albedo (SIX-278) (#676) | **Correção:** `glass.wgsl` grava `alpha = 1 - t_max` em vez de 0; o `shader.wgsl` mistura a camada de desembaçador `1ab4ab97` sob o bit 512; a placa limpa `COLOR_0` e o tint de peça (bit 8) para não sair cinza-escura, com `metal 0.12`/`rough 0.28`. |
| `1942709c` | Brandon Villar | Decode full Verlet cloth & character soft-body format, surface mesh GLB, and char_bipedbounds pairing (#677) | `cloth.rs` (+777/−49): identifica o tag `0x7d8f3db3` em `0x1C`, liga ossos de garment (`GM_*`) e de corpo (`BM_*`/`MH_*`/`RB_*`), exporta a malha de superfície em GLB e pareia `char_bipedbounds`. |
| `eeafa354` | Brandon Villar | core,cli: decode world NPC daily schedules (CPedSchedulePack PSO + RBF0, sixng schedules) (#678) | Novo `pedschedules.rs` (+1.324): `CPedSchedulePack` `8cee47f4`, volumes box/sphere/cilindro, rotas de commute/patrol, blocos de 24 h e grupos de tarefa (`ScenarioName`, `RouteName`, `PedRole`, `Priority`). |
| `211372f1` | Brandon Villar | Inherit TemplateName Material in skinspec so 100% of character heads receive facial speculartex PBR (#679) | `skinspec` sobe o cache para v3 e herda o material do `TemplateName` quando o preset de cabeça deixa `Material = 0`, fazendo o `speculartex` facial chegar aos heads que antes caíam no default. |
| `44cb02e0` | Brandon Villar | core,cli: fix 0x4d 4-byte hash in meta7a and decode 2,275 story000_script mission layouts (0xf4fc446b) (#680) | **Correção:** `0x4d` sai da lista de tipos de 8 bytes e passa a hash de 4, o que realinha o registro; em cima disso, novo `storylayouts.rs` (+914) decodifica `0xf4fc446b` (ped/outfit, veículo, prop, waypoint, volume por estágio). |
| `c9e0661d` | Brandon Villar | core,cli: decode world BoxOccluder OBBs and OccludeModel meshes (sixng occluders) (#681) | Novo `occluders.rs` (+765): `BoxOccluder` `0x3a282e1d` com `rage__spdOBB` embutido e `OccludeModel` `0xa36c4ead`; escreve GeoJSON e GLB de visualização. |
| `a7410ce1` | Brandon Villar | pso: decode legacy big-endian PMAP/PSCH PSO1 files (100% retail PSO coverage) (#682) | `pso.rs` (+577/−23) passa a ler as seções `PSIN`/`LSCH` big-endian do PSO1 legado (tabela de instâncias e schema de 32 B por struct), fechando a cobertura dos PSOs de retail. |
| `d191f084` | Brandon Villar | Version 0.22.0 (#683) | Só versão. |
| `145b4bc3` | Brandon Villar | core,cli: decode world ambient scenario points, chains, and clusters (sixng scenarios) (#685) | Novo `scenarios.rs` (+911): `CScenarioPoint` `0x12b53255` (GUID, 256 bits de flags com 41 nomes), arestas `9a19b3ae`/`1fced0e2` e clusters `cddaba88`, com GeoJSON opcional. |
| `f71f9dbc` | Brandon Villar | outfit: bake painted scalp hair & brow under-layers and export overlay/raw maps (SIX-266) (#686) | Novo `hairtone::UnderPaint` (+354): assa o cabelo pintado do couro cabeludo e a sobrancelha no diffuse da cabeça e exporta overlay UV0 + mapas crus `mask`/`direction`/`detail`; os tipos saem do `model_view` para o core. |
| `ce1c4a1a` | Brandon Villar | Map 3D: switch LODs at their parent's distance and draw drawbridges in cells (SIX-211) (#684) | `cells.rs` passa de 8 para 12 floats por placement (flag de fallback e distância de fallback); `map3d`/`map_cells` fazem o LOD trocar na distância do pai e `map2d` carrega os links de LOD do export; o shader lê 3 vec4 por placement. |
| `257e5b39` | Brandon Villar | peddeco: bake garment prints & shirt logos in exports and 3D viewer, export overlay/raw decals (SIX-242) (#687) | `peddeco` ganha `MappedRecord` (UV do registro mapeada no `TEXCOORD_0` da malha) e o bake passa a distinguir tattoo/maquiagem de estampa de roupa; o viewer assa logo de camisa no tecido depois da cor da peça. |
| `0d2cfad9` | Brandon Villar | bodyshape: honor dst register in RIG0 opcode 0x86 additive pass (SIX-203) (#689) | **Correção:** o passe aditivo lê entradas de 6 bytes `(src, weight, dst)` e escreve `dst` (translação `src + w·delta`, escala idem, rotação `q·delta^w`), inclusive com peso zero; antes o destino era implícito e os acumuladores de garment não eram inicializados. |
| `dca17106` | Brandon Villar | Version 0.22.1 (#690) | Só versão. Último commit desta faixa; é o novo cursor. |

## Pull requests abertos (0)

Nenhuma PR aberta. O maior número observado na API é `#819`; `last_pr_number` estava em `647`.

## Pull requests mescladas (40 de 138 na janela)

Todas as 40 abaixo são squash: o `merge_commit_sha` devolvido pela API é exatamente o commit da
tabela acima, e o `merged_at` bate com a data do commit.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| #650 | Viewer: show the 3D views at their real brightness (SIX-211) | `2976b382` | Ver commit `2976b382` acima. |
| #651 | feat(gui): add opt-in pure-WGSL 2x frame generation (SIX-94) | `f27f3e48` | Idem `f27f3e48`. |
| #652 | bink: resolve RPF9 movie paths and categories from BINK_FILE XMLs | `51c49c33` | Idem `51c49c33`. |
| #653 | core,cli: decode PAMH (HMAP) tiled & global dual-plane min/max heightmaps | `d487868a` | Idem `d487868a`. |
| #654 | Vehicles: classify all 41 retail shaders and preserve viewer choices on vehicle export | `efc2a447` | Idem `efc2a447`. |
| #656 | core: decode MLO portals, full rooms/timecycles, reflection probes, and entity-set locations | `78c6bcf4` | Idem `78c6bcf4`. |
| #657 | radio: decode schema 86 stations, playlists, tracks and schema 166 sound-sets | `31dc0129` | Idem `31dc0129`. |
| #658 | material/gltf: classify 75+ retail PBR shaders and emit glTF 2.0 PBR extensions (SIX-277) | `f69f5b9d` | Idem `f69f5b9d`. |
| #655 | Export character pose, facial expressions, clip, head skin, and hair from viewer and CLI | `fc5c5613` | Idem `fc5c5613`. |
| #659 | feat(gui): Model Viewer hardware RT lighting, real ground shadows, and timecycle sky/IBL | `b1120554` | Idem `b1120554`. |
| #660 | Version 0.20.0 | `01bf07f1` | Idem `01bf07f1`. |
| #661 | cutscene: decode 12 timeline event families across story000 scene files | `1dfd42b9` | Idem `1dfd42b9`. |
| #662 | core,cli: decode GameShapes spatial volumes, volumetric fog, and timecycle/region zones | `6a8c3434` | Idem `6a8c3434`. |
| #663 | Hair & fur: real-time XPBD/Verlet strand physics, retail context setups, and live bone colliders (SIX-270) | `bd1b43ad` | Idem `bd1b43ad`. |
| #664 | Vehicles: retail license plates, SDF compositor, window tints, and Beer-Lambert vehicle glass (SIX-278) | `bcb40fcd` | Idem `bcb40fcd`. |
| #665 | material: complete retail specialized shader family coverage and LOD wetness slot docs (SIX-277) | `e68847b5` | Idem `e68847b5`. |
| #666 | core,cli: decode navmeshes.rpf CoverPoint tiles (15.47M points) and CCoverSwapManifest | `cf698f5e` | Idem `cf698f5e`. |
| #667 | Vehicles: decode 47 GTA VI modular handling structs and 77 handling fields | `83acf6cc` | Idem `83acf6cc`. |
| #670 | Export fidelity: PBR/alpha OBJ+MTL, hair out dir, coat/head-skin forwarding, viewer Export button | `1589e9fc` | Idem `1589e9fc`. |
| #669 | uiflow: decode fwui flow blocks, screens, movie views, feedback and movie subtitles | `2ecc2071` | Idem `2ecc2071`. |
| #668 | Add glTF PBR roughness/specular and viewer spec parity for ped eyes, eyecaps, and heads | `0b6b350a` | Idem `0b6b350a`. |
| #671 | hair: wire per-groom HairContextSetupPreset and HairLODPreset hashes | `257b0db9` | Idem `257b0db9`. |
| #672 | gui(shaders): retail GTA VI PBR BRDF parity and ACES 1.3 tonemapper in Model Viewer (SIX-277) | `29f6b70c` | Idem `29f6b70c`. |
| #673 | core,cli: decode PSO LENM enum tables and CPavementRegion sidewalk network (sixng pavement) | `0e9667f9` | Idem `0e9667f9`. |
| #674 | Version 0.21.0 | `0ac9a034` | Idem `0ac9a034`. |
| #675 | core,cli: fix PSO LRSC root, decode 0x44 SSO + 0x73 map, and decode 0x32fe61ed dispatch grammars | `f19fd70f` | Idem `f19fd70f` — inclui a correção do root `LRSC`. |
| #676 | gui(vehicles): fix dual-source glass alpha, rear defroster layer, and license plate albedo (SIX-278) | `1e1de31e` | Idem `1e1de31e`. |
| #677 | Decode full Verlet cloth & character soft-body format, surface mesh GLB, and char_bipedbounds pairing | `1942709c` | Idem `1942709c`. |
| #678 | core,cli: decode world NPC daily schedules (CPedSchedulePack PSO + RBF0, sixng schedules) | `eeafa354` | Idem `eeafa354`. |
| #679 | Inherit TemplateName Material in skinspec so 100% of character heads receive facial speculartex PBR | `211372f1` | Idem `211372f1`. |
| #680 | core,cli: fix 0x4d 4-byte hash in meta7a and decode 2,275 story000_script mission layouts (0xf4fc446b) | `44cb02e0` | Idem `44cb02e0` — inclui a correção do `0x4d`. |
| #681 | core,cli: decode world BoxOccluder OBBs and OccludeModel meshes (sixng occluders) | `c9e0661d` | Idem `c9e0661d`. |
| #682 | pso: decode legacy big-endian PMAP/PSCH PSO1 files (100% retail PSO coverage) | `a7410ce1` | Idem `a7410ce1`. |
| #683 | Version 0.22.0 | `d191f084` | Idem `d191f084`. |
| #685 | core,cli: decode world ambient scenario points, chains, and clusters (sixng scenarios) | `145b4bc3` | Idem `145b4bc3`. |
| #686 | outfit: bake painted scalp hair & brow under-layers and export overlay/raw maps (SIX-266) | `f71f9dbc` | Idem `f71f9dbc`. |
| #684 | Map 3D: switch LODs at their parent's distance and draw drawbridges in cells (SIX-211) | `ce1c4a1a` | Idem `ce1c4a1a`. |
| #687 | peddeco: bake garment prints & shirt logos in exports and 3D viewer, export overlay/raw decals (SIX-242) | `257e5b39` | Idem `257e5b39`. |
| #689 | bodyshape: honor dst register in RIG0 opcode 0x86 additive pass (SIX-203) | `0d2cfad9` | Idem `0d2cfad9` — inclui a correção do registrador de destino. |
| #690 | Version 0.22.1 | `dca17106` | Idem `dca17106`. |

**As outras 98 PRs mescladas desde `2026-11-29T23:18Z`** (`#691`–`#819`, de `2026-11-30T19:44Z` a
`2026-12-04T22:48Z`) não entram neste documento: o teto de 40 commits por deep dive corta a faixa em
`dca17106`. Elas ficam na fila com o cursor de commits.

## Cruzamento com o catálogo

- **Nenhum hash do catálogo na janela.** Os 138 hashes de commit e os 40 `merge_commit_sha` contra os
  366 tokens de `introduzido`/`corrigido` de `catalogo/defeitos.csv`, inclusive por prefixo de 7:
  zero interseção.
- **Corrige D-02 parcialmente?** `51c49c33` (`#652`) é o primeiro código do repositório que lê o TOC
  do RPF9 (`COL_FILE_ID`) em vez de depender só de carving para nomes — D-02 descreve exatamente
  "TOC do RPF9 nunca lido: nomes e offsets vêm de carving (limitação estrutural)". O commit resolve
  isso **apenas para os vídeos `.bk2`** e usa os XMLs `BINK_FILE` como fonte do caminho; não é um
  conserto do decodificador de arquivo em geral.
- **Abre defeito novo?** Não identificado pelo diff. As quatro correções (`f19fd70f`, `1e1de31e`,
  `44cb02e0`, `0d2cfad9`) consertam mecanismo de leitura/escrita sem introduzir caminho novo de
  parsing.
- Os outros 36 commits são capacidade nova (decodificadores e render), não correção de defeito do
  catálogo.

## Confiança

- **Verificado por API**: `compare/372403f6...8f8114d4` devolve `ahead`, `behind_by = 0`,
  `ahead_by = 138`, 138 commits retornados (sem corte de 250); lista de PRs abertas (0); 138 PRs
  fechadas com `merged_at > 2026-11-29T23:18Z`, paginadas até `updated_at` de `2026-11-26T14:03Z`;
  `merge_commit_sha` de `#650` é `2976b382` (amostra conferida contra a lista de commits).
- **Verificado por diff**: todos os 40 commits tiveram arquivos, `+`/`−` e hunks lidos; as descrições
  acima vêm do patch, não da mensagem.
- **NAO VERIFICADO**: nenhum `cargo build`, `cargo test` ou execução do GUI; nenhum asset do jogo foi
  aberto. As afirmações de formato (offsets, structs, contagens de registros) são o que o código
  declara e implementa, não uma reextração independente.
- **NAO VERIFICADO**: se o repositório continua público depois da segunda leva de DMCA — nesta
  execução ele respondia 200; o `pushed_at` do repo é `2026-12-04T22:48:51Z`.
- **Divergência declarada**: 138 commits à frente do cursor e 138 PRs mescladas na janela — bate. O
  `ahead_by` deste repositório não sofreu a não-reconciliação observada em `xcl`/`Xbox2Windows` nas
  execuções anteriores.
- **Cursor**: `last_commit`/`commit_cursor` avançam de `372403f6` para `dca17106` (40º commit da
  faixa); 98 commits e 98 PRs seguem pendentes.
