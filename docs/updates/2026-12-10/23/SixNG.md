# holdmysocks/SixNG — atualização de 2026-12-10 23:00

## Resumo

Janela de **11 commits e 11 merges por squash** entre `2026-12-10T03:04:08Z` e `2026-12-10T22:33:24Z`,
do `0.46.0` ao `0.48.0`, com três releases publicadas. O tema da janela é **fechar o ciclo da feature de
lojas/catálogo que entrou na hora 03:00**: `#900` traz a view "Shops & Catalog" para a Library, e as seis
`fix` seguintes (`#904`, `#907`, `#908`, `#909`, `#910`, `#911`) corrigem sincronismo de UI,
remapeamento de textura de catálogo, assamento de decalque em UDIM 2×W, binding de pelo de roupa e malha
de esqueleto. Nenhum hash aparece em `catalogo/defeitos.csv`; `#909` é candidata a tocar `D-04`.

## Commits novos (11)

`0bfaefb7924dff4c2676ccef46741d4d8988bb54` (cursor) → `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7`
(head, `total_commits` 11, `ahead_by` 11, `behind_by` 0). Soma dos 11 diffs: **+3.805/−498**.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `4a45f186ae` | Brandon Villar | feat(gui): Library Shops & Catalog, Model Viewer Sold-in badge, updater, nested game folder (#900) | `library.rs` ganha `View::Shops` e um `ShopsState` inteiro (kind Clothing/Barbershop/Tattoo, `shop_type`, `store`, `slot_filter`, `fit`, `search`, `drawable_to_id`) e `open_shops_filter(shop_type, store)`; o catálogo carrega/assenta em **thread** (`start_shops_load` → `ShopCatalog::build`/`load` em `std::thread::spawn`, resultado num `Arc<Mutex<Option<Result<…>>>>`, spinner e botão "Retry build"). `model_view.rs` agrupa o bloco de variantes e acrescenta `sold_in_badge_ui`: `CollapsingHeader` "🛍 Sold in N store(s)" com faixa de preço min/max, tooltip por `store`/`menu_category`/`price` e clique devolvendo `(shop_type, store)`. `pages.rs` cria `has_direct_game_layout` (exige `levels.rpf` **e** `data/ttdb`) e `detect_nested_game_root`, que só resolve quando **exatamente um** subdiretório imediato tem o layout, e avisa na UI de setup e de settings com botão que troca o `Game folder`. `updater.rs` compara nome de asset e linha de SHA-256 em **minúsculas** (`asset_lower`, `eq_ignore_ascii_case`) — antes um asset `SixNG-…` não casava com `sixng-…` e a release era rejeitada. `main.rs` encaminha `open_shop` para a Library. |
| `5746a55a1f` | Brandon Villar | chore: bump version to 0.47.0 (#901) | `Cargo.toml` (`workspace.package.version`) e os três pacotes em `Cargo.lock`: `0.46.0` → `0.47.0`. Nada além disso. |
| `d8ef33004b` | Brandon Villar | fix(hair): GUI preview settling, skip `Surface::clear` quando há body bounds (#904) | `hairexport.rs`: os 200/33 são quase todos **testes** (dois novos: `surface_clear_is_skipped_when_capsule_or_box_bounds_are_present`, `surface_clear_is_never_run_on_facial_grooms`). A lógica muda em três pontos: novo `is_facial_groom` (slot `brows`/`lashes`/`beard` por nome/eslot); novo `surface_for_clear(name, extras, colliders)` que devolve `None` para facial groom e `None` quando o `Colliders` tem cápsula ou caixa (`c.dist([0,0,0]) < f32::MAX`), e só então `Surface::clear` roda; e **remove** `character_surface` (a `Surface` montada vértice a vértice a partir das malhas do GLB, com `skip` de head/hair/eyes/teeth e conversão Y-up→Z-up) junto do `with_surface` em `character_colliders`. Efeito real: `settle` deixa de empurrar fios por normais de superfície e passa a depender dos bounds de cápsula/caixa do corpo. |
| `03003126ef` | Brandon Villar | Tile UV0 garment decals across 2-tile unfolded UDIM fabric canvases (SIX-268) (#905) | Novo `Space::Tiled2X` em `peddeco.rs` com mapeamento `(2·u).rem_euclid(1.0)` — repete o decalque UV0 nos dois tiles do canvas 2W×H — e `BAKE_RULE` **19 → 20** (invalida bake em cache). O override de folha (`l.is_sheet()`) passa a valer **só** em `Space::BodyUpper` (`if l.is_sheet() && space == Space::BodyUpper`). Em `export.rs`, `build_drawable` coleta `fabric_udim2: Vec<usize>` e o repassa a `bake_decorations` (assinatura nova); lá, `is_fabric_udim2` desliga o caminho antigo (`udim_unfold = !second && !is_fabric_udim2 && …`), `second` passa a ser `matches!(space, BodyUpper \| SecondSet)` em vez de `space != Part`, e `bake_space` escolhe `Tiled2X` para canvas 2×W. `model_view.rs` faz o mesmo no preview via `base_key.contains("#udim2")`. |
| `38472e2b83` | Brandon Villar | chore: bump version to 0.47.1 (#906) | `0.47.0` → `0.47.1` nos mesmos quatro lugares. |
| `9256ad68a9` | Masimar | fix(text,cli): tabela de texto ilegível conta como erro; `ttpf --hash` com vírgula (#907) | `text.rs::read_all`: `crate::scan::read_entry(&a.path, e).ok()?` (que **descartava em silêncio** a tabela quando o índice era anterior ao patch do arquivo) vira `match` que faz `errors.fetch_add(1, Relaxed)` e devolve `None`; o `?` continua no fluxo, mas agora o contador reporta. `main.rs`: `#[arg(long)] hash: Vec<String>` ganha `value_delimiter = ','`, então `--hash a,b` funciona além de `--hash a --hash b`. |
| `95c6869874` | Brandon Villar | fix(shops,pedlook,export): lookup de catálogo não bloqueante, `tex_remap` de catálogo, fallback de MUV placeholder (#908) | `shops.rs` (+304): `ShopCatalog::get_cached` deixa de rodar `WorkCache::get_or_try_init` (que **construía** o catálogo na thread chamadora) e passa a usar `CATALOG_CACHE` chaveado por `(work_dir_gen, work)` com `CATALOG_BUILD_LOCK` duplo-checked; novo `get_if_loaded` documentado como O(1) na thread de UI, `try_lock`, e nunca dispara `build`. `DrawableSlotMap`/`bound_drawable_slots` monta o mapa `(diffusetex, bumptex)` únicos por drawable de `texture_users.jsonl.gz` (exato + stem `_full`), e `resolve_tex_remap_from_slots`/`resolve_drawable_tex_remap(_hex)` traduzem `skins` do item em pares `(old, new)` "paridade com `wardrobe::set_textures`", pulando placeholder. `pedlook.rs` (+207): `merge_catalog_variants` preenche `tex_remap` de verdade (antes `Vec::new()`), `drawable_variants` usa cache **por geração** e `look_raw` (sem decodificar mip BC7 de `approx_body_skins` nem `dressed_first`), com `fallback_drawable_bound_slots` lendo o `Resource` direto quando o índice de texturas não existe. `export.rs` (+200/−123): extrai `part_skin_allows_linear_muv(has_preset, any_placeholder_muv)` e `clothskin_should_run(has_outfit_style, any_placeholder_muv, any_unpainted_muv)`; em `head_skin_shaders`, drawable 100 % placeholder MUV agora aceita injeção linear de shade/spec/normal **mesmo com preset**, e o bloco `cloth_skins` roda nesses casos preenchendo só slot `spec`/`spec2` que esteja em placeholder, com `srgb_albedo`, `preset`, `tint` e `flat_colour` **suprimidos quando há outfit style** para não sobrescrever a variação. |
| `78ec93e036` | Brandon Villar | fix(gui): lookups de variante com guarda de geração, badge de loja não bloqueante, paridade de styling (#909) | Só `model_view.rs` (+332/−81). Introduz `AsyncGenSlot<K, T>`: token atômico de geração que `begin()` avança e limpa, `complete(gen, key, res)` grava **somente se** a geração ainda for a ativa, `run_catching` envolve o trabalho em `catch_unwind` (pânico vira `Err`, não spinner eterno) e `take_current(expected_key)` só entrega resultado da geração/chave vigente. Os três slots existentes (`groom_ped_users`, `drawable_ped_users`, `drawable_variants`) migram para ele, e nasce `drawable_sold_in_slot` para carregar `shops_v1.json` em background via `get_if_loaded`. `part_fx_from_item_styling` ganha `drawable_name` e resolve `tex_remap` do catálogo contra os slots do drawable, para `#shop=<id>` casar com o picker de variação. `fx_export_flat_colour`/`fx_export_preset` documentam e aplicam a precedência do CLI (preset suprime tint/flat; flat sem preset encaminha os dois), e `colour_part` para de re-tintar o que `export.rs` já assou por paleta. Testes: `async_gen_slot_rejects_stale_out_of_order_and_catches_panics` (A→B com A terminando depois, A→B→C, e pânico) e `fx_export_helpers_match_cli_precedence`. |
| `a8ec877469` | Brandon Villar | fix(gui): binding de pelo de roupa por skinning barycentric dos triângulos da malha renderizada (#910) | Só `model_view.rs` (+554/−86). `FurRig` deixa de escolher o vértice mais próximo e passa a guardar triângulos (`FurTri`) em grid espacial por peça: `fur_closest_point_on_tri` (regiões de Voronoi de Ericson, devolve baricêntricas + distância²) e `blend_tri_skin` (mistura `(joints, weights)` dos 3 cantos, funde junta repetida e quantiza as 4 influências para somar 255). `nearest_tri_skin_in_grid` adiciona desempate de **5 mm** por normal para fora ao longo da direção de crescimento do fio, para dobras de axila/ virilha não pegarem a face oposta; `nearest_tri_skin_for` cai para o grid de vértices quando a malha não tem índice. `bind_groom_for` com `garment = Some(..)` passa a usar **sempre** skinning baricêntrico no root (o caminho antigo `a4_usable` com `strand_skin`/`guide_skin` fica só para pelo de animal). Motivador declarado: pelo de groom A4/A5 preso a `BM_*`/`MH_*` não acompanha roupa presa a `GM_*`/`SKEL_*`. |
| `bd0fe000e9` | Brandon Villar | fix(rig,blender): preserva GM de punho/panturrilha, colapsa GM podado em helper anatômico, constrange GM por padrão (#911) | `outfit.rs` (+312/−5, quase todo teste): `RigMode::BakedHelpers` mantém `GM_*` só quando **efetivamente skinnado** a algum vértice; `is_anatomical_deform_helper` aceita `RB_*` e `MH_*` anatômicos e exclui cosméticos (`COSMETIC_MH_EXCLUDED_TOKENS`, espelhado no Python); `bone_anatomical_side`/`helper_side_compatible` impedem `GM_*` central de colar em helper lateral e lado L de colar em R; `pick_pruned_gm_target` preserva ancestral que já é helper anatômico, senão colapsa no helper compatível mais próximo dentro de `GM_PROXIMITY_HELPER_MAX_DIST`, permitindo `SKEL_*` estritamente mais próximo dentro de `GM_PROXIMITY_SKEL_OVERRIDE_DIST`, e por fim cai no ancestral. `blender_helper_constraints.py`: `--gm-orbits`/`--no-gm-orbits` (**padrão passa a ser ligado**, antes desligado) e `_match_gm_helper_follow` com `SixNG_TGT_*`; `blender_simplify_armature.py` ganha as funções equivalentes em Python (`_pick_pruned_gm_target`) mais testes espelhados (`test_pruned_gm_proximity_collapse_matches_outfit_rs`). |
| `2d2b4f78e7` | Brandon Villar | chore: bump version to 0.48.0 (#912) | `0.47.1` → `0.48.0` nos mesmos quatro lugares. Head atual. |

## Pull requests abertos (0)

`pulls?state=open&per_page=100` devolve **lista vazia**. `open_issues_count` = **0**. As três issues que
a janela fechou: `#875` (`Clothings store`, `closed_at` `2026-12-10T03:45:30Z`, 1 s depois do merge de
`#900`), `#806` (`Request/wishlist for various QOL general improvements`, `20:03:25Z`, pelo `#909`, cujo
corpo traz `Fixes #806`) e `#833` (`general visual issues with some npc's`, `20:55:55Z`, pelo `#910`,
cujo corpo traz só `Refs #833`).

## Pull requests mesclados (11)

Cada `merge_commit_sha` é idêntico ao SHA do commit homônimo no `compare` (squash), e cada `merged_at`
está a ≤ 1 s do `author.date`:

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#900` | feat(gui): Library Shops & Catalog view, Sold-in badge, updater case matching, nested game-folder warning | `4a45f186ae9f1c8db7e0b3ce0188e4709bee78fb` | O que a PR promete, verificado no diff: 4 dos 5 arquivos são os anunciados; `library.rs` +701 é a view nova, `model_view.rs` +252/−46 é o badge + reagrupamento do bloco de variantes, `pages.rs` +104 é o detector de pasta aninhada com teste, `updater.rs` +43/−15 é a comparação case-insensitive. Promete "nested game folder warning" — o diff **avisa e oferece trocar**, não corrige sozinho o caminho salvo. |
| `#901` | chore: bump version to 0.47.0 | `5746a55a1f09054f86e2ce1f5e5e1fc31abc250d` | Igual ao prometido: 4 linhas de versão. |
| `#904` | fix(hair): match GUI preview settling by skipping `Surface::clear` when body bounds exist | `d8ef33004b2478ef7608e968bf632ac38cf28cf2` | Igual ao prometido, com escopo maior: além do caso "body bounds existem", o diff **remove a `Surface` de corpo inteira** (`character_surface`) e nunca roda `clear` em facial groom. |
| `#905` | Tile UV0 garment decals across 2-tile unfolded UDIM fabric canvases | `03003126efdb00fc815197be84d1812b001acb6b` | Igual ao prometido: `Space::Tiled2X`, `BAKE_RULE` 20, `is_sheet` restrito a `BodyUpper`, caminho no export e no preview. O `Plane: SIX-268` do título não corresponde a issue alguma na janela da API de issues (`state=all`, 100 mais recentes, até a `#813` de `2026-12-04T18:34:36Z`): o único item que cita `268` é a própria PR `#905`. Se existe issue mais antiga com esse id, NAO VERIFICADO. |
| `#906` | chore: bump version to 0.47.1 | `38472e2b83ad51ecc780ce4849f1c900fb0b2722` | Igual ao prometido. |
| `#907` | fix(text,cli): count unreadable text tables as errors, comma-separated `ttpf --hash` | `9256ad68a91f7d040b59203724c7774147bd8f80` | Igual ao prometido, nas duas frentes e nos dois arquivos. Autoria de **Masimar**, não do mantenedor. |
| `#908` | fix(shops,pedlook,export): non-blocking catalog lookup, catalog `tex_remap`, placeholder MUV fallback | `95c68698744aa48150c795e328414d0b10d16d2a` | Igual ao prometido, e o `tex_remap` é o item mais substancial: antes `merge_catalog_variants` gravava `Vec::new()`, agora resolve contra `texture_users.jsonl.gz` com fallback lendo o `Resource`. |
| `#909` | fix(gui): generation-guarded variant lookups, non-blocking shop badge, catalog styling parity | `78ec93e036f2367bb6b5449a3816d6507d171b73` | Igual ao prometido — e os três itens do título aparecem no diff (`AsyncGenSlot`, `get_if_loaded` + `drawable_sold_in_slot`, `part_fx_from_item_styling` com `tex_remap`). |
| `#910` | fix(gui): bind garment fur via barycentric triangle skinning from rendered garment mesh | `a8ec8774694b309ebe4ad078f065ebcecf91d82b` | Igual ao prometido: o caminho de pelo de roupa migra inteiro para baricêntrico. A PR diz que fecha `#833` ("visual issues with some npc's"); o texto do commit é só `Refs #833` e a issue fechou por isso mesmo — **cobertura parcial da issue não foi verificada**. |
| `#911` | fix(rig,blender): preserve wrist/calf GM helpers, merge pruned GM to anatomical helpers, constrain GM by default | `bd0fe000e9d394282aef98378606756f6d8375c0` | Igual ao prometido. O "constrain GM by default" é mudança de **padrão de comportamento** no script Blender (`--no-gm-orbits` passa a ser o opt-out). |
| `#912` | chore: bump version to 0.48.0 | `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` | Igual ao prometido; release `v0.48.0` publicada `22:33:52Z`, 28 s após o merge. |

## Cruzamento com o catálogo

- **Corrige `D-xx`? Nenhuma confirmação.** Busca dos 11 SHA curtos (`4a45f186ae`, `5746a55a1f`,
  `d8ef33004b`, `03003126ef`, `38472e2b83`, `9256ad68a9`, `95c6869874`, `78ec93e036`, `a8ec877469`,
  `bd0fe000e9`, `2d2b4f78e7`) em `catalogo/defeitos.csv` e `catalogo/defeitos.md` devolve **0**.
- **`D-04` — candidata, NÃO confirmada** ("modelo antigo exibido sob o nome novo — corrida de
  carregamento assíncrono", `introduzido 6b68f75`, `corrigido` vazio). `#909` (`78ec93e036`) cria
  `AsyncGenSlot::complete`, que grava o resultado **só se** `gen` ainda for a geração ativa, e o teste
  `async_gen_slot_rejects_stale_out_of_order_and_catches_panics` modela exatamente "A→B com A
  terminando depois de B". É o mesmo modo de falha do `D-04`, mas o commit fecha `#806` (QOL) e não
  referencia o defeito; sem rodar a GUI não há como afirmar que o sintoma do `D-04` desapareceu. O
  catálogo **não** foi alterado nesta execução.
- **`D-16` — vizinha, não tocada** ("strings de text tables lidas sempre na primeira página do blob").
  `#907` (`9256ad68a9`) mexe em `text.rs`, mas só no `read_entry` de `read_all` (contagem de erro); o
  caminho de offset de página não aparece no diff.
- **`D-22` — vizinha, não tocada** ("contagem de mips subcontada"). Nenhum dos 11 diffs toca
  `fix_mip_counts` nem `ttpf::BAKE_*`.
- **Abre defeito novo? Não verificado — três pontos de atenção pelo diff:**
  - `#904` (`d8ef33004b`) **remove** `character_surface`: quando o modelo só tem colliders de ponto
    (sem cápsula/caixa), o `Surface::clear` continua rodando — é o que o próprio teste 3 afirma
    (`col_pts` = `Surface::clear` ainda aplica). Para acessórios finos (colares, correntes) o comentário
    removido citava justamente normais viradas para dentro; não há medição no diff de que o novo
    caminho preserva esses casos.
  - `#908` (`95c6869874`): `cached_catalog_read`/`cached_catalog_store` guardam `&'static` via
    `Box::leak` — cada troca de `work_dir_gen` vaza o catálogo anterior em vez de liberá-lo.
  - `#900` (`4a45f186ae`): o casamento case-insensitive do updater faz `lower.find(&asset_lower)` e
    fatia a **linha original** na mesma posição; correto para ASCII, e o teste novo cobre só o formato
    exato do `release.yml`.
- **Atenção de comportamento em `#911` (`bd0fe000e9`):** `--gm-orbits` passa a ser o padrão. Quem
  chamava o script esperando `GM_*` rígido agora precisa passar `--no-gm-orbits` — mudança de padrão,
  não de opção.

## Confiança

**Verificado:** `default_branch` (`master`, igual ao estado) e head
`2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` por `git ls-remote` em `refs/heads/master`;
`compare/0bfaefb7...master` = `ahead` com `ahead_by` 11 e `behind_by` 0; 11 merges na listagem
`pulls?state=closed&sort=updated&direction=desc` com `merged_at` > `2026-12-10T03:04:08Z`, todos com
`merge_commit_sha` igual ao SHA do commit e nenhuma PR fechada sem merge na janela; os 11 diffs foram
baixados por `repos/holdmysocks/SixNG/commits/{sha}` e lidos (hunks, assinaturas e corpos de teste);
`open_issues_count` 0 reconferido e as três issues fechadas com `closed_at` e relação com o PR; releases
`v0.47.0`/`v0.47.1`/`v0.48.0` com `published_at`. Cursor do estado bate exatamente com o último commit
documentado na hora 03:00 (`0bfaefb7`).

**NAO VERIFICADO:** nada foi compilado nem executado — `cargo test --workspace`,
`cargo test -p sixng-core --lib`, `pytest scripts/tests/test_blender_*.py` (mesmo com testes novos em
`scripts/tests/`, que só foram lidos), `check_metal_rust_pin.py` e os checks de CI das 11 PRs. Nenhuma
medição visual: se `Tiled2X` elimina o decalque esticado em 2× no jogo real, se o binding baricêntrico de
`#910` remove a calvície ao levantar o braço, se o novo `GM_*` padrão de `#911` melhora a deformação no
Blender, e se o badge "Sold in" mostra preços corretos em `shops_v1.json` construído de `packs.rpf`.
A afirmação de `#910` de cobrir `#833` e a de `#905` sobre `SIX-268` são **alegações do autor**. O
`updated_at` do repositório (`2026-12-10T19:32:34Z`) está **atrás** do `pushed_at`
(`2026-12-10T22:33:29Z`), assimetria de metadado já registrada nas horas anteriores — por isso o cursor
usa `compare` + `ls-remote`, não `updated_at`.
