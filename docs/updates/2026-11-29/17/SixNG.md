# holdmysocks/SixNG — atualização de 2026-11-29 17:00

## Resumo

Faixa de 25 commits, `c8488c16` → `c931221e`, todos merges de PR na `master` e todos descritos abaixo.
A hora é de Map 3D (a série `SIX-211`, `#623`–`#634`) e de formatos do jogo (liveries `SIX-109`, paths,
animações, FaceGraph). Dois merges entraram depois do `last_run` de 16:12Z: `#633` e `#634`.

## Commits novos (25)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `e652a55b` | Brandon Villar | Liveries: cross-pack resolution, `4ac0906e` sticker packs, sticker material/normal/tag fields (SIX-109) (#609) | `vehstickers.rs` (+187/−36): resolve a textura do adesivo em qualquer pack (não só no pack do veículo) e adiciona os campos `STICKER_MAT_TEXTURE` (`0xaa79df8a`, roughness-metallic-AO), normal e tags `Required`/`Blocked` (`fc1c7000.b6b97572`) e `presetTags`; o docstring passa a listar como não decodificado só o que sobra (nomes de `Location` além de `body_all`, tabelas de spawn). `livery_ui.rs` migra o cache de `vehicle_liveries_f6.json` para `f7`. |
| `6bf10297` | Brandon Villar | Characters: resolve unlisted `cs_` looks via `data.rpf` casting table (SIX-225) (#610) | `pedlook.rs` (+245/−1): antes de desistir de um look `cs_` sem entrada, consulta a tabela de casting de `data.rpf`, que mapeia o nome curto do personagem ao id de modelo listado (`cs_mischa` → `cs_mattia`, `cs_blair` → …). |
| `522bbc93` | Brandon Villar | Decode 4-layer ground shader variants and 13 parameter names (SIX-68) (#611) | `material.rs`: a decodificação das variantes `standard_uber_4lyr*` passa a nomear método/intensidade/blend de tint de textura e de vértice e a escala de máscara por camada; `names.rs` acrescenta os trios de UV/clamp do macro, o par de método de tint, o multiplicador de tesselação e os quads de curvatura de `lyr2`/`lyr3`. |
| `7ce5046a` | Brandon Villar | paths: decode all 784 CPathRegion files, tunnels, drawbridges, and enums (#612) | `export.rs` (+42) e `paths.rs`: os 784 `CPathRegion` são lidos (nós, links, junções virtuais, spawn links) e exportados junto com túneis e pontes móveis; `meta7a.rs` registra `CPathRegion`, `CPathNode`, `CPathNodeLink`, `CNodeAddress`, `CPathVirtualJunction` e `CSpawnLink` entre os nomes de estrutura. |
| `4b187d1a` | Brandon Villar | Anim: decode all 5 mover track kinds and 15 companion track hashes (SIX-51) (#613) | `anim.rs` (+109): `bonescale` (`0x7aaa9f60`) entra ao lado de rotação/translação, e os cinco tipos de track do *mover* mais 15 hashes de track companheiro passam a ser decodificados em vez de ignorados. |
| `69c83056` | Brandon Villar | Body presets: include `179c8d5c` overrides and stop caching index errors (SIX-264) (#607) | `bodyshape.rs` (+102/−45): um cache process-wide novo guarda `Ok(T)` para sempre e **nunca** guarda `Err`, então indexar `anim.rpf`/`common.rpf` no meio da sessão passa a valer na chamada seguinte; entram os overrides de `179c8d5c`. `pedlook.rs` (+113) acompanha com o `game_root` resolvido uma vez por look. |
| `ab6ee2e2` | Brandon Villar | map3d: hide RTGI/light-blocker proxies, throttle gather_lights, cache stationary shadow cascades (SIX-211) (#614) | `meta7a.rs`: novo hint `gi_proxy` (`*gi_proxy*`, 120 modelos / 377 placements) e `light_blocker` somado ao `light_proxy`, com `fizzblocker`/`door_blocker` mantidos visíveis; `mapbake.rs` ganha `RF_GI_PROXY` (bit 128) dentro de `RF_HIDE`; `map2d.rs` recalcula os bits de proxy ao carregar; `map3d.rs` só reconstrói a grade de luzes depois de 32 m de deslocamento e troca as distâncias por quadrados pré-computados; `render3d.rs`/`shadow.rs` ganham `inst_ver` e `due_cascades`, que redesenha uma cascata só quando `view_proj` ou o hash da cena muda (`cascade_cache_skips_unchanged_and_redraws_on_change`). |
| `312dc5a2` | Brandon Villar | Version 0.17.0 (#615) | `Cargo.toml`/`Cargo.lock`: `0.16.1` → `0.17.0`. |
| `7ee17513` | Brandon Villar | FaceGraph: decode protagonist Op `0x2e` neural MLPs and `e61e77fb` secondary solvers (#616) | `facegraph.rs` (+819/−52): decodifica os grafos neurais MLP do protagonista (op `0x2e`) e os solvers secundários de 78 entradas (`0x339174cf` → 294 saídas, `0x45dc9969` → 275, `0x22e1f477`), com seções de entrada (`+0x58`) e saída (`+0x128`) de canais de osso (máscara de eixos `0..=2`, bit `0x80` = delta aditivo). |
| `bed0b6a6` | Brandon Villar | Animal facial expressions: decode Op `0x5c` graphs, bind teeth/eyes, and wire GLB + viewer playback (#617) | +1.296/−59 em seis arquivos: `facegraph.rs` reconhece o pipeline animal (`0xed4d1acb…`), `facecontrols.rs` traz os nomes `CTRL_{C,L,R}_*` e os kinds `bonetranslation`/`bonerotation`/`bonescale`, `pedskel.rs` monta `animal_with_head` (esqueleto do fragmento raiz + o facial do drawable da cabeça, porque `teeth_*`/`eye_*` só trazem paleta), `outfit.rs` converte Euler/quaternion, `export.rs` usa esse esqueleto e `model_view.rs` liga a reprodução. |
| `f6eb507c` | Brandon Villar | People: auto-load `textures.rpf` dedup/palettes and fix `BodyShapePreset`/`anim.rpf` fallback (SIX-265) (#619) | `scan.rs` ganha `scan_entries_in_memory` (varre o RPF em paralelo sem escrever índice); `pedtint.rs`/`ttpf.rs` trocam `OnceLock<Result<…>>` por cache que só guarda sucesso e caem na varredura em memória quando `textures.rpf` não está indexado; `bodyshape.rs` propaga o erro de `anim.rpf` não indexado em vez de substituir por `"Average"` (0 peso, 0 músculo); `wardrobe.rs` reconhece o hash `BodyShapePreset` sem dicionário de nomes; `fabric.rs` idem para a biblioteca. |
| `9da8d226` | Brandon Villar | GUI: add texture-users step to Setup wizard and show Character outfit-index hint (SIX-266) (#621) | `pages.rs`: o assistente ganha o passo `tex_users`, marcado quando `<work>/index/texture_users.jsonl.gz` não existe; `model_view.rs` explica a queda para as partes próprias do personagem quando falta o índice de usuários de textura. |
| `baed8653` | Brandon Villar | Bake `ped_standard_muv` metallicRoughnessTexture PBR maps on clothing export (#622) | `fabric.rs` (+270): o bake de roupa passa a produzir o mapa `metallicRoughnessTexture` glTF (specular/metálico/rugosidade por camada com `tintmaskroughness*`/`tintmaskmetallic*`), e `export.rs` publica `pbrMetallicRoughness.metallicRoughnessTexture` com fatores 1.0; `matlib.rs` registra `roughnessmapblendamount` (`0xcf86f980`), `tileroughnessmultiplier`, `tilemetallic`, `tileflags`, `tilepresetflags`. |
| `0c8b3959` | Brandon Villar | Map 3D GPU: native `.ttpf` BCn streaming, array reclamation, lazy mat bind groups, in-place texture upgrades (SIX-211) (#623) | +1.123/−387: `ttpf.rs` extrai a cadeia de mips já comprimida pelo jogo (`BC1`/`BC3`/`BC4`/`BC5`/`BC7`) e `bc.rs` passa a representar esses formatos, com compressão BC1/BC3 em CPU só como queda; o resto é o caminho de upload/reclamação de arrays e bind groups de material montados sob demanda. |
| `908a6b7c` | Brandon Villar | map3d: backfill unlinked placements from `archetype_lod.jsonl` at bake and load time (#624) | `mapbake.rs` (+129) e `map2d.rs` (+187): placements cujo modelo não foi ligado no bake são preenchidos a partir de `archetype_lod.jsonl` na hora do bake e de novo no load, em vez de ficarem como placeholder. |
| `cb4eb6fa` | Brandon Villar | Map 3D visuals: fix ambient bounce wash, cell Fresnel rim, 2-layer PBR, glass & foliage (SIX-211) (#625) | `atmo.wgsl`: o bounce do solo passa a usar `ambient_bounce_intensity` do timecycle aplicado ao hemisfério inferior (`e_dir * air_glow.w * 0.65 * bounce_k`), em vez de isotropicamente nas faces para cima — era o que lavava as sombras. `shader.wgsl` (+103/−31): Fresnel por célula, PBR de 2 camadas, vidro e folhagem. |
| `28117f85` | Brandon Villar | map3d: DXGI VRAM budgeting, fix cell startup race, and evict idle models (#626) | `map3d.rs` (+77): orçamento de VRAM lido do DXGI, cache LRU de modelos fora de tela/célula substituída e fatia de evicção por quadro; `map_cells.rs` (+86): estado `USE_HANDOVER` corrigido para não largar a célula antes de a passada por placement assumir (era a corrida de início de célula). |
| `9c854a99` | Brandon Villar | Map 3D PBR & multilayer: verified RG PBR (`0x4`), `_COLOR1` weights, 2-layer/4-layer textures & params (SIX-211) (#627) | `glb.rs` (+494): tipo `MultiLayer` com `Two` (slots `lyr1_diff`, `lyr1_nrm`, `lyr1_mata`, `control`, `dirt`; `M.tile.w = 3.0`) e `Four` (`lookup` + 5 slots; `M.tile.w = 4.0`), mapeado nos 8 bindings `@group(1)` existentes e em `MatU::glass` com `glass[3][3] = 0.0` para não ligar vidro de ped; `render3d.rs` leva `mat_glass_u` ao uniforme. |
| `3eb511e8` | Brandon Villar | Map 3D visuals (PR 2): 4-layer ground and 2-layer world blending in `shader.wgsl` (SIX-211) (#628) | `shader.wgsl` (+191/−24): o blending de 2 camadas do mundo e as 4 camadas de solo passam a ser resolvidos no shader com os pesos de `_COLOR1` e o `tile.w` que marca 3.0/4.0. |
| `7f023be5` | Brandon Villar | Refresh hair selection on same-session outfit reload and show groom loading spinner (#629) | `hairlink.rs` (+40/−25): o cache de vínculo de cabelo deixa de ser `OnceLock` e passa a ser revalidado por chave, então trocar de outfit na mesma sessão atualiza a seleção; `model_view.rs` mostra indicador enquanto o groom carrega. |
| `33f06f35` | Brandon Villar | map3d: in-place texture upgrades, native `.ttpf` BCn, VRAM-scaled `max_tex`, and unlinked bucket hole fix (#630) | `map3d.rs` (+237/−78): `Req` ganha a marca de modelo já residente que só precisa de textura, permitindo trocar a textura no lugar; `max_tex` passa a escalar com a VRAM; o bucket de não ligados deixa de abrir buraco. `map_cells.rs`: ajuste do raio `NEAR`. |
| `95facb59` | Brandon Villar | Map 3D GPU: pool world3d terrain tiles (BC1) and rigged rigid props into `gpu_draw` (SIX-211) (#631) | `render3d.rs`: os tiles de terreno do `world3d` (BC1) e os props rígidos rigados passam a sair dos pools de `gpu_draw` (o modelo sem strand hair entra no caminho pooled); `world3d.rs` comprime as texturas em BC quando `TEXTURE_COMPRESSION_BC` existe e `SIXNG_MAP_NO_BC` não está setado. |
| `d21c44f6` | Brandon Villar | Version 0.18.0 (#632) | `Cargo.toml`/`Cargo.lock`: `0.17.0` → `0.18.0`. |
| `2b66f0cf` | Brandon Villar | Map 3D visuals: tighten `filled_ground` shoreline `wet_sand` band to sea level (SIX-211) (#633) | `shader.wgsl` (+14/−12): a faixa de areia molhada do `filled_ground` é presa ao nível do mar, com as cores de areia seca/úmida reajustadas; antes a faixa subia acima da linha d'água. |
| `c931221e` | Brandon Villar | Map 3D: collapse pooled decal draws, halve resize VRAM peak, debounce array reclaim (#634) | `gpu_draw.rs`: `Arr` ganha `empty_since` e `EMPTY_RECLAIM_FRAMES = 180`, então um array de textura vazio só é reclamado depois de 180 quadros (fim do ping-pong de bind groups); `render3d.rs`: os alvos MSAA/HDR/depth antigos são liberados **antes** de alocar os novos (`prev_egui_id`), cortando o pico de VRAM na troca de resolução. |

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#635` | map3d: fix ultrawide GPU spill loop, terrain roof flashes, and SLOD1 dead zone (SIX-211) | Ramo `map3d-v0181-ultrawide-fix`, 3 arquivos (`map3d.rs`, `map_cells.rs`, `world3d.rs`, +258/−81). O corpo declara três regressões do `v0.18.0`: o falso "GPU memory full"/`pressure 2` que entra em laço por causa de staging transitório de ~0,5 GB, telhados/terreno piscando em distância média, e a zona morta de SLOD1. | Não há hash do catálogo. É regressão **declarada pelo autor**; o diff da PR não foi lido (só a lista de arquivos e o corpo). |

## Pull requests mesclados (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#633` | Map 3D visuals: tighten `filled_ground` shoreline wet_sand band to sea level (SIX-211) | `2b66f0cf` (16:55:44Z) | Um único arquivo (`shader.wgsl`, +14/−12): as constantes de areia seca/úmida e a largura da faixa litorânea. Não há teste junto; é mudança visual. |
| `#634` | Map 3D: collapse pooled decal draws, halve resize VRAM peak, debounce array reclaim (SIX-211) | `c931221e` (17:07:06Z) | Dois arquivos: `gpu_draw.rs` (+20/−6) com o atraso de 180 quadros para reclamar array vazio, e `render3d.rs` (+36/−23) liberando os alvos antigos antes de criar os novos. O título promete "collapse pooled decal draws", que aparece no diff como mudança no caminho de desenho agrupado; a parte de decals não foi conferida linha a linha. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. Nenhum dos 25 hashes nem dos 2 hashes de merge casa com os 262 tokens de
  `catalogo/defeitos.csv` (comparação por prefixo de 7, nos dois sentidos).
- **Abre defeito novo?** Nada observado no diff. O candidato seria a regressão que a `#635` declara
  (ultrawide, telhados, SLOD1) — mas ela **não foi reproduzida nem verificada aqui**: é afirmação do autor
  da PR, e o diff dela não foi lido. Também não há entrada de catálogo para o SixNG nessa área.
- `f6eb507c` e `69c83056` mexem no mesmo terreno (cache de erro de índice em `bodyshape.rs`) e são
  complementares, não contraditórios: `#607` cria o cache que não guarda erro e `#619` propaga o erro em vez
  de mascará-lo.

## Confiança

**Verificado.** Os 25 commits foram lidos pelo `repos/{o}/{r}/commits/{sha}` (mensagem, estatísticas e
hunks); as afirmações da tabela vêm dos hunks, não do assunto. Os dois merges da janela foram conferidos
por `merged_at` na API REST de pulls fechados. `default_branch` reconferido (`master`). Faixa contínua e
sem `diverged`.

**Não verificado.** (1) Nenhum teste foi executado; os nomes de teste citados são os que aparecem no diff.
(2) Não há build nem execução do SixNG, então os efeitos de render (bounce, cascatas, BCn) são o que o
código faz, não o que se viu na tela. (3) A PR `#635` só foi lida por metadados (título, arquivos, corpo).
(4) A contagem de PRs mescladas na janela (2) **não bate** com a contagem de commits da faixa (25): a faixa
começa em 09:30Z e 23 desses merges têm `merged_at` anterior ao `last_run` de 16:12Z. É divergência de
recorte, registrada e não preenchida por invenção.
