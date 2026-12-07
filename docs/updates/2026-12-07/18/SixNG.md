# holdmysocks/SixNG — atualização de 2026-12-07 18:00

## Resumo

Nove commits e nove merges numa janela de 17 h 10 min, todos squash 1:1 (cada `merge_commit_sha` é o
SHA do commit). A janela tem três assuntos: **resolução de bake** (`#855` no core, `#856` no
CLI/GUI), **pelo de roupa e stubble** (`#852`, mais o Blender `Deform Curves on Surface`) e
**rig `helpers`/`clean` com facegraph sem TOC** (`#859`, `#860`), com três bumps de versão
(`0.40.1` → `0.41.0` → `0.42.0`). Duas PRs abertas no fim da janela, `#862` e `#864`, continuam a
issue `#858` e propõem `--rig clean` e um allowlist de `GM_*` mais largo. Nada no catálogo; a issue
`#863` (normal map de pele cru) é vizinha de assunto de `D-03` e não casa com nenhum defeito.

## Commits novos (9)

Nove de nove documentados; o teto de 40 não cortou. Ordem cronológica.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `394e247fdffe5b07edb1f4b168a0775f3a9ad478` | holdmysocks | `Fix accessory garment-rig deformation and active-state preset isolation (#851)` (`2026-12-07T01:24:31Z`, **+361/−70 em 6 arquivos**) | Mesmo patch que a hora 01:00 leu como PR aberta (`8af71d9f`): `bodyshape.rs:1744-1748` deixa de descartar todo `*BaseDeformation*` e aceita só `Garment_BaseDeformation` com `Upper02`/`Lower02` (`:1762` inclui na cadeia, propagando `GM_U01_*` posado a `GM_U02_*`); nova `garment_rigs_for_skeleton_with_fallback` (`:1853-1900`) herda a cadeia `GarmentSurface`+`Garment_Shapes` da peça Layer-1 vestida quando o drawable tem `GM_U01_*`/`GM_L01_*` e nenhum `PROP_RIGSETS` próprio, filtrando `!contains("Cull")` (`:1884`); `outfit_layer_rig_sources` (`:1904`) escolhe a primeira `top` (senão `full`) e `bottom` (senão `full`), recusando vazio/`_nude_`/`head_`; `rig_uses_inputs` (`:1942`) passa a ver canais escalares `bone_in` `t == 3`; `outfit_accessory_controls` aceita `Accessory_BaseDeformation` e insere os hashes type-3 fora do corpo. `export.rs`: `PartLayer` ganha `rig_source_upper/lower` (`:574`, `skip_serializing_if`) lidos por `ped_skin` em `dname.to_ascii_lowercase()` (`:4895-4905`). `wardrobe.rs:520`: `chain_state_rigs` resolve `PROP_RIG_PRESETS`/`0xb70a22c1[0x46e1a048]` em duas passadas — estado ativo exato na cadeia inteira; estado base (`st.first()` de cada item) só quando **as duas** listas ficam vazias (`:597`). CLI monta as fontes em `main.rs:2927-2942`; GUI em `model_view.rs:10048-10057` (`export_load_shaped` ganha o 11º parâmetro). 4 testes novos |
| `d3941a20dff3d7f7dc3bb539661fccb461fe48f4` | holdmysocks | `Fix garment fur surface alignment, Blender rigging, and facial stubble/lashes (#852)` (`2026-12-07T02:26:13Z`, **+951/−35 em 5 arquivos**) | `hairexport.rs` ganha `SurfaceDeform` (≈370 linhas): casa a malha neutra da peça com a malha moldada por `GM_*`/`BM_*`/`Wrap` e transporta cada guia pelo baricêntrico + rotação de frame + `scale = sqrt(área_t/área_b)` preso em `[0.25, 4]`; `deform_groom` aborta se a mediana das raízes ficar a mais de 25 mm (`> 0.025²`) e reescala `lengths`/`sim.rest`; `from_drawable_and_glb` pareia vértices do drawable LOD0 em `packs.rpf` com o GLB exportado por UV (grade 1e-4 com fallback 1e-3) e distância < 0,12 m, exigindo ≥ 50 % dos triângulos casados. `HeadConform` ganha `target_n` e **levanta** deslocamento normal negativo dentro de 12 mm quando a direção do fio não aponta para trás (`:1988-2023`), o que tira o stubble enterrado. Novo `slot_colour_with_assets` cai no `colour` de `hair_asset_sets` quando o outfit não nomeia cor (cílios, barba). `main.rs`: em `--rig simple`/`helpers` o pelo de roupa é deformado pelo `SurfaceDeform` do drawable neutro + GLB antes do tint, com fallback para skinning; em **Native** `rigid_xform = None` e `post_skin_rage = None` (rest space, para o `Deform Curves on Surface` do Blender). `model_view.rs`: `GarmentSurface.surface_deform`, `build_surface_deform` a partir dos vértices pré-pose, `facial_hair_fallback_params` (cílios 0,13 mm, sobrancelha 0,16, barba 0,20, com taper) e `min_conf` 0,05 para `lashes`/`brows`/`beard` quando `off_head == 0`. `blender_hair_curves.py`: mapa UV `SixNG_FurUV` por triângulo (`packed_tri_uvs`, célula disjunta com margem 5 %) para raiz de pelo de roupa quando o UV de arte espelha ou usa tile UDIM. 4 testes novos (Cargo) e 1 Python |
| `07268e36c793d2f9778b33aa5c95f1dd35725296` | holdmysocks | `chore: bump version to 0.40.1 (#853)` (`2026-12-07T02:32:01Z`, +4/−4) | `Cargo.toml` e `Cargo.lock`: `0.40.0` → `0.40.1`. Sem código |
| `8f7f797b35151902af62b9c404319256bad9b936` | holdmysocks | `shaders: add core bake resolution override plumbing and RAM guardrails (#855)` (`2026-12-07T10:34:44Z`, **+797/−116 em 6 arquivos**) | `export.rs` ganha o núcleo da resolução de bake: constante `MAX_BAKE_RES = 8192`, presets `[0,1024,2048,4096,8192]`, um `AtomicU32` de processo + `Cell` thread-local (`enter_bake_res`/`BakeResGuard`), `parse_bake_res`/`format_bake_res`, `bake_target_dims` (mantém proporção, nunca reduz, teto 8192), `bake_wide_target_dims` (canvas `2W×H` preso ao teto, `out_w` múltiplo de `k`), três resize paralelos — bilinear RGBA, **nearest** para `speculartex2` (o canal `G` é ID discreto de região) e bilinear de normal com renormalização por texel —, `bake_res_suffix` (`_r4096`) e `high_res_bake_guard` (mutex de processo para bake com aresta ≥ 4096, reentrante na mesma thread). `fabric.rs`: `bake_at_res` com os mesmos flags empacotados em `u8` (own/clear/cut), crescimento de gutter por fronteira BFS em vez de 4 varreduras, cache `v8`/`v8mr` com tag de resolução. `peddeco.rs`: `uv_layout_to` amostra direto no canvas alvo. `outfit.rs`: overlay de pele e camada inferior de cabelo redimensionados, com `{res_tag}` no nome do PNG. 3 testes novos |
| `882cb1e867a7c4feae52aab87b0fa59a40f97772` | holdmysocks | `cli,gui: add --bake-res auto\|1k\|2k\|4k\|8k export resolution override (#856)` (`2026-12-07T11:29:23Z`, **+186/−10 em 5 arquivos**) | `--bake-res` em `extract`, `extract-category`, `outfit`, `vehicle` e `weapon` com `parse_bake_res_cli` (`auto`/`0` e `1k..8k`/`1024..8192`, `16k` recusado); `OutArgs.opts()` chama `export::set_bake_res`. GUI: `bake_res_combo_ui` (`Auto`/`1K`/`2K`/`4K`/`8K`, um só combo em Library, Model Viewer e Archives), `bake_res_cli_arg`, `App.bake_res`, e um `ResetBakeRes` por `Drop` que devolve 0 ao fim da task de extração. 1 teste novo que percorre os cinco subcomandos |
| `13f192285b1a3b7b1e1f67d1c7a8b194659829cb` | holdmysocks | `chore: bump version to 0.41.0 (#857)` (`2026-12-07T11:35:09Z`, +4/−4) | `0.40.1` → `0.41.0`. Sem código |
| `a7762545e6b7f98f1f3cfdab4b088584e22179b8` | holdmysocks | `Unify Blender Scripting-tab in-scene workflow and --mode helpers parity (Plane SIX-259, Fixes #858) (#859)` (`2026-12-07T13:34:15Z`, **+1075/−88 em 9 arquivos**) | Os cinco scripts Blender passam a rodar na aba Scripting sobre uma cena já importada. `blender_hair_curves.py` ganha `parse_args`, resolução de armadura por nome/ativo/seleção/`SKEL_`, três modos in-scene (`convert_meshes` converte `MESH` de line-strip importada em `CURVES` lendo `points_per_strand`/`_WIDTH`/`_CLUMP`/`_VARIANT`/`Color`, `rebind_curves` religa curves existentes, `pick_file` abre o file picker) e painel `SixNG`. `blender_simplify_armature.py` espelha o allowlist do Rust (`SKEL_`, `MH_`, `RB_`, `FB_`, mais `GM_*` de `_Elbow`/`_Knee` ativamente esquiados) e ganha painel/operador; `blender_rigify.py`, `blender_raw_materials.py` e `blender_facerig.py` ganham entrada in-scene e o `facerig` detecta a armadura por malha filha/modificador. 3 testes Python novos |
| `c054e41fd8a3a615695f2a2524af78fb5f93954f` | holdmysocks | `Refine --rig helpers bone allowlist and add dynamic non-TOC facegraph fallback (#860)` (`2026-12-07T14:14:08Z`, **+742/−25 em 2 arquivos**) | `outfit.rs`: `is_baked_helper_bone` deixa de ser «tudo menos `BM_*`/`GM_*`» e vira allowlist `SKEL_`/`MH_`/`RB_`/`FB_`; `is_gm_joint_volume_bone` continua só `_Elbow`/`_Knee`, agora condicionado a osso ativamente esquiado (`skinned_joints`, lido de `JOINTS_0`+`JOINTS_1`). Efeito real: `PH_*`, `OH_*`, `HH_*`, `XH_*`, `EO_*`, `IK_*`, `FACIAL_*`, `LOC_*`, `GRP_*` deixam de ser mantidos. `facegraph.rs`: quando o TOC é ilegível (`archive_tables` → `None`, ou `SIXNG_NO_TOC`), `nets_for_head`/`solver_for_head`/`secondary_solver_for_head` caem num catálogo dinâmico: varre PSOs pequenos de `051c6b17` (`head_to_scheme`/`head_to_secondary` e contagem de referências LOD0/LOD1), varre entradas `RageObj` sem nome por tamanho de página (`176` para constantes; `0x18..=65536` para grafo/esquema) e casa `ComputeScheme`↔`(Formula, Constants)` por um **DP monotônico** com bônus de `total_inputs == n_in` e proximidade do passo mediano. O catálogo é cacheado em `<work>/index/facegraph_nontoc_<stem>.json` com `version`+`archive_size`+`archive_mtime`. 2 testes novos |
| `ba3b9baa8ec77f3b08d9298f1b41e3992f925d48` | holdmysocks | `chore: bump version to 0.42.0 (#861)` (`2026-12-07T14:20:17Z`, +4/−4) | `0.41.0` → `0.42.0`. Sem código; é o head da janela |

**Nenhum commit é reescrita de histórico:** `compare/9328b03b...master` devolve `status: ahead`
(`ahead_by` 9, `behind_by` 0), não `diverged`. Os nove `merge_commit_sha` de `#851`, `#852`, `#853`,
`#855`, `#856`, `#857`, `#859`, `#860` e `#861` são exatamente os nove SHA da lista, na mesma ordem, e
cada commit é squash de pai único — a contagem de merges bate 1:1 com a de commits da janela.

## Pull requests abertos (2)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#862` | Expand Blender `--mode helpers`, add `--mode clean`, and add native helper constraints script (Plane SIX-259, `Fixes #858`) | `created_at` `2026-12-07T17:57:49Z`, head `9ccf82e66609834b4522d539864d0f4c5c13fec8`, base `ba3b9baa`, 1 commit, **+1296/−69 em 5 arquivos** (`README.md`, `scripts/blender_helper_constraints.py` novo, `scripts/blender_simplify_armature.py`, 2 arquivos de teste), `mergeable_state` `blocked`: `build (ubuntu-latest)` e `build (windows-latest)` `success`, **`build (macos-latest)` `cancelled`** | Não — nenhum SHA/termo casa `catalogo/defeitos.csv` |
| `#864` | Expand `--rig helpers` bend-joint `GM` volume helpers and add `--rig clean` mode | `created_at` `2026-12-07T18:07:31Z`, head `f6080379ffb3178fcefc37293c2a5aba025ef995`, base `ba3b9baa`, 1 commit, **+358/−31 em 3 arquivos** (`outfit.rs`, `sixng-cli/src/main.rs`, `sixng-gui/src/model_view.rs`), `mergeable_state` `blocked` com macOS `in_progress` e ubuntu/windows `success` | Não — tema (rig) fora das 24 linhas `D-xx` do repositório |

Pelo diff (não pela mensagem):

- **`#864` — allowlist de junta mais largo.** `is_gm_joint_volume_bone` passa a aceitar `_Elbow`,
  `_Knee`, `_Thigh01`, `_ThighButt`, `_Pelvis`, `_Delt`, `_Armpit`, `_Trap`, `_UpperArm01`, excluindo
  `GM_CULL_*`; o gate continua «ativamente esquiado», agora por vértice (`used > 0`). Novo
  `RigMode::Clean` com aliases `raw-clean`/`native-clean` e `clean_rig`: mantém `is_clean_native_bone`
  (`SKEL_`, `BM_`, `GM_`, `MH_`, `RB_`, `FB_`, `SEC_`, `EarRig_`, `EarJaw_`, `FACIAL_`), todo osso com
  peso > 0 e o fecho de ancestrais, **sem** assar `BM_*`/`GM_*` em geometria e sem tocar `bind`/`pose`;
  índices que apontam para junta descartada caem em `0` (`unwrap_or(0)`) — só alcança peso zero, porque
  qualquer junta com peso é mantida. 6 testes novos, incluindo um `GM_CULL_*` esquiado que **precisa**
  ser descartado.
- **`#862` — espelho Python do rig + constraints de helper.** `blender_simplify_armature.py` ganha
  `is_gm_joint_volume_bone`/`is_clean_deform_bone`/`_prune_clutter_bones` e `active_bones` medido por
  `_collect_skinned_bone_names` (grupos de vértice com peso > 0), então a paridade com o Rust é por
  peso, não por nome. Novo `scripts/blender_helper_constraints.py` (≈700 linhas) planeja `RB_*` roll e
  bend drivers por proximidade de pai/filho, proíbe ciclo, limpa constraints antigas num container
  próprio e expõe painel `SixNG`. As duas PRs são declaradamente 1:1 e dependem uma da outra, mas cada
  uma tem base `ba3b9baa` — nenhuma inclui a outra; mergear só a `#862` deixaria o Python à frente do
  Rust (`--mode clean` no Blender sem `--rig clean` no CLI).

## Pull requests mescladas (9)

Todas squash, `merge_commit_sha` = SHA do commit. `merged_at` em ordem.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#851` | Fix accessory garment-rig deformation and active-state preset isolation | `394e247f`, `2026-12-07T01:24:32Z` | Idêntico ao que o commit entrega (acima); é a PR que a hora 01:00 documentou aberta com head `8af71d9f` e +361/−70 |
| `#852` | Fix garment fur surface alignment, Blender rigging, and facial stubble/lashes | `d3941a20`, `02:26:13Z` | Idem; inclui o único arquivo Python com teste novo da janela (`tests/test_blender_hair_curves.py`, +54) |
| `#853` | chore: bump version to 0.40.1 | `07268e36`, `02:32:01Z` | Bump |
| `#855` | shaders: add core bake resolution override plumbing and RAM guardrails | `8f7f797b`, `10:34:45Z` | Idem; 3 testes novos em `export.rs` e `fabric.rs` |
| `#856` | cli,gui: add `--bake-res` auto\|1k\|2k\|4k\|8k export resolution override | `882cb1e8`, `11:29:24Z` | Idem; fecha a issue `#854` (aberta `09:20:48Z`, fechada `11:29:25Z`) |
| `#857` | chore: bump version to 0.41.0 | `13f19228`, `11:35:10Z` | Bump |
| `#859` | Unify Blender Scripting-tab in-scene workflow and `--mode helpers` parity | `a7762545`, `13:34:16Z` | Idem; declara `Fixes #858` mas **não fechou** a `#858` (segue aberta) |
| `#860` | Refine `--rig helpers` bone allowlist and add dynamic non-TOC facegraph fallback | `c054e41f`, `14:14:09Z` | Idem; a troca de allowlist é a que **remove** `FACIAL_*`/`PH_*` do `helpers` (ver Confiança) |
| `#861` | chore: bump version to 0.42.0 | `ba3b9baa`, `14:20:17Z` | Bump; é o head |

**O que o squash não preservou:** nada. Cada merge tem um único pai (`merge_commit_sha` igual ao SHA do
commit) e as estatísticas por commit batem exatamente com as do `/files` de cada PR: `#851` +361/−70 em
6 arquivos, `#852` +951/−35 em 5, `#853` +4/−4 em 2, `#855` +797/−116 em 6 (**2 commits** na PR, mas um
único squash), `#856` +186/−10 em 5, `#857` +4/−4 em 2, `#859` +1075/−88 em 9, `#860` +742/−25 em 2 e
`#861` +4/−4 em 2. O `compare` devolve **25 arquivos** e a união dos arquivos dos nove commits é também
de 25 — nenhum arquivo ficou de fora. Ressalva de contagem: a soma das estatísticas por commit dá
**+4124/−356** e o `compare` dá **+4115/−347**; os 9/9 de diferença não foram explicados (não há arquivo
faltando, e não foi possível isolar o commit responsável), e ficam registrados como divergência em vez
de arredondados.

## Cruzamento com o catálogo

- **Corrige algum `D-xx`?** Não. Nenhum dos nove SHA (nem o head `ba3b9baa`) aparece em
  `catalogo/defeitos.csv` (`grep` = 0 linhas por SHA). As 24 linhas do `SixNG` são de decode — RPF/TOC
  (`D-01`, `D-02`, `D-16`), BCn/BC6H/BCPack (`D-06`–`D-09`), normal/tangente (`D-03`), materiais e
  cores de veículo (`D-11`–`D-15`, `D-24`), meshlets (`D-17`), UI (`D-18`) e `extract` (`D-19`,
  `D-22`). A janela mexe em rig de armadura, pelo de roupa e resolução de bake, que não têm linha.
- **Abre defeito novo?** Nada confirmado por evidência de execução. Candidatos a linha, todos
  observação de diff e **não** defeito comprovado: (a) `--bake-res 1k` pode gerar bake de tecido
  **menor** que o `Auto`, porque o caminho `Auto` mantém o piso de 2048 px de `fabric.rs` e o explícito
  vai a 1024 — o nome «minimum target» não promete reduzir o default; (b) `fabric.rs` troca a amostra
  da shade map de `x / up` por índice proporcional `x * sw / w`, mudança que também vale no `Auto` e
  não é bit-idêntica quando `sw != bw`; (c) `#860` descarta `FACIAL_*` do `--rig helpers`, e pesos
  desses ossos passam a ser fundidos no ancestral mantido; (d) a issue **`#863`** («Skin normal maps
  aren't being baked, and they are still their raw game version», `18:03:53Z`) é vizinha de assunto de
  `D-03`, mas descreve ausência de bake de normal de pele, não frame tangente — não foi reproduzida.

## Confiança

**Verificado nesta execução:**

- `default_branch` dos dois ativos por `gh api repos/<o>/<r> --jq .default_branch` (`master`/`main`,
  iguais ao gravado); `repos` com 2 entradas, igual à leitura inicial; nenhum `last_commit` nulo.
- Delta de commits por `repos/{o}/{r}/compare/9328b03b...master` (`ahead` 9, `behind` 0) e delta de
  merges pela API REST `pulls?state=closed&sort=updated&direction=desc&per_page=100`, filtrando
  `merged_at > 2026-12-07T00:22:58Z`; a página termina em `2026-12-01T20:46:09Z`, abaixo do cursor,
  logo a janela está inteira. Nove merges = nove commits, casados por `merge_commit_sha`.
- Os nove diffs foram baixados inteiros por `Accept: application/vnd.github.v3.diff`
  (972 a 67.404 bytes cada; 293.433 bytes no total) e lidos nas partes que descrevem comportamento; as
  estatísticas por arquivo vêm de `repos/{o}/{r}/commits/<sha>`.
- As duas PRs abertas foram lidas pelo diff (`pulls/862`, `pulls/864`) e os `check-runs` do head de cada
  uma foram consultados (é de lá que vem o macOS `cancelled` da `#862`).
- Cobertura HTTP dos 13 `gone`: nove 451 e quatro 404, sem retorno.
- `cargo test -p sixng-core --lib` na árvore do head `ba3b9baa` (tarball `codeload` de 4.336.921
  bytes extraído em `%TEMP%\sixng-1218`, somente leitura, com o `target/` da verificação da hora 01:00
  reaproveitado): **725 passed / 0 failed / 7 ignored** (732 no total), `cargo` exit 0, 2,66 s de
  execução. A árvore de referência da hora 01:00 (`8af71d9f`) media 714 passed; a diferença de **+11**
  não fecha com a contagem bruta dos diffs, que adicionam **16** blocos `#[test]` no total (4 em `#851`,
  3 em `#852`, 5 em `#855`, 1 em `#856` — este no `sixng-cli` — e 3 em `#860`). A reconciliação teste a
  teste não foi feita; fica registrada como divergência de contagem, não como falha (0 failed).

**NAO VERIFICADO:** `cargo test --workspace`, `cargo test -p sixng-cli`/`-p sixng-gui`, os testes
Python dos scripts Blender (`python -m unittest` em `scripts/tests`), a paridade byte a byte entre
`RigMode::Clean` do `#864` e `--mode clean` do `#862` (as duas PRs ainda não estão no head), os checks
macOS das duas PRs abertas, o E2E com `packs.rpf` real (nada nesta janela foi executado contra o jogo),
a renderização em GPU/Blender do pelo de roupa e do `Deform Curves on Surface`, e a atribuição da
mudança de `updated_at` do `xbox-emulator` para `2026-12-07T03:06:41Z` (sem push, `compare` `identical`
— o evento que a causou não foi identificado).

**Observações abertas (diff, não mensagem):**

- `#851`: o filtro `!p.contains("Cull")` da cadeia herdada exclui `..._CullVolumes_Garment_BaseDeformation_...`,
  que é exatamente o rig que a outra metade do mesmo commit autoriza; a fonte herdada é a primeira peça
  na ordem de seleção (sem camada nem prioridade); `full` serve de `upper` e `lower`; `has_u01` vence
  `has_l01`; a passada de estado base de `chain_state_rigs` só roda com as duas listas vazias, então um
  preset ativo em um item suprime GUIDs de base dos outros.
- `#852`: em `--rig native` o pelo de roupa deixa de receber `rigid_xform`/`post_skin_rage` — o consumidor
  que lê o GLB de fios sem Blender passa a ver curvas em rest space, e a ligação depende do
  `Deform Curves on Surface`; `SurfaceDeform` exige ≥ 50 % dos triângulos casados por UV e aborta acima
  de 25 mm de mediana; o clamp de escala `[0.25, 4]` é arbitrário; `matches_surface_placeholder` casa
  por stem sem `_full`, então `x_full` e `x_cull_01` colidem se ambos existirem na cena.
- `#855`: o gutter de decal é `8 * max(w,h)/2048` preso em 16 px e o de tecido `4 * ...` preso em 16;
  o guard de alta resolução serializa bakes ≥ 4096 por mutex de processo, mas o fan-out Rayon interno
  continua usando todos os núcleos, então o teto real de RAM é «um bake 4K+ por vez», não «um por
  thread»; `bake_wide_target_dims` faz `(4096, 4096, k=2, res=4096) → (4096, 2048)`, ou seja, um canvas
  2W×H pode sair **mais baixo** que o pedido no eixo H para caber no teto.
- `#860`: os limiares do scan sem TOC são constantes de header (`0x5000_0060` em `0x18`, página `176`,
  byte `0x4e` em `0x60`); se o formato mudar, o catálogo volta vazio em silêncio (o cache é aceito só
  por `version + archive_size + archive_mtime`); `#860` remove `FACIAL_*`/`PH_*`/`OH_*`/`HH_*`/`XH_*`
  do `--rig helpers` — quem dependia de `FACIAL_*` no rig assado perde os pesos para o ancestral.
- `#864`: `clean_rig` remapeia junta descartada para o índice `0`; hoje só atinge peso zero, mas um
  `JOINTS_1` com peso residual não nulo apontaria para `SKEL_ROOT`.
