# holdmysocks/SixNG — atualização de 2026-12-06 20:00

## Resumo

Dois commits e duas PRs mescladas por squash na janela, ambos do mesmo fluxo de textura crua: `#845`
(`32441a00`) tira o bloco `muv_pbr_spec` do gate `if o.png`, grava o DDS nativo e o PNG cru em
`raw_textures/base/`, adiciona `metallic_roughness` a `materials.json`/`model.json` e amplia o fallback
`cloth_skins` para roupa MUV não‑placeholder sem albedo; `#844` (`d6951117`) acrescenta o script Blender
de 1.444 linhas que consome essa saída (`scripts/blender_raw_materials.py`, mais 300 linhas de teste
puro‑Python). Uma PR aberta, `#846` (`8efa8469`), troca o checkbox `+DDS` por um seletor `Tex:` nos três
lugares onde se exporta modelo. `compare` `b861d665...master` = `ahead` 2 / `behind` 0.

| | |
|---|---|
| Cursor anterior | `b861d665` (`last_run` `2026-12-06T17:55:35Z`) |
| Head novo | `32441a00600d79d7879054d16912cf520a51fd24` (`2026-12-06T20:10:22Z`) |
| Commits na janela | **2** (documentados: 2 — o teto de 40 não cortou) |
| PRs mescladas | **2** (`#844`, `#845`) |
| PRs abertas acima do cursor `#840` | **1** (`#846`) |
| Reconcílio | 2 commits = 2 merges; página de 100 fechadas por `updated` desc termina em `2026-12-01T03:26:51Z`, abaixo do `last_run` |

## Commits novos (2)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `d6951117` | Brandon Villar (`holdmysocks`) | Add Blender raw-texture PBR node-group script (Plane SIX-255, Refs #843) (#844) | **+1746/-0 em 3 arquivos**: `README.md` +2 (uma linha de uso), `scripts/blender_raw_materials.py` +1444 (novo) e `scripts/tests/test_blender_raw_materials.py` +300 (novo). O script lê o JSON chunk do GLB e `<model_dir>/raw_textures/manifest.json`, resolve por `(part, shader_index, hash8)` → `extras["textures"]` (por `hash64`, depois caminho relativo `png`/`dds`) → URI `*_muv_mr.png` (procura `<hash>.png`/`.dds` em `raw_textures/base/` e ao lado do MR), descartando `PLACEHOLDER_HASHES` (`5d7a3a87cc19967d`, `2e67967223889f9d`, `d2288f458ac8c7e2`) e textura com `width/height <= 8`; **limpa o node tree do material** e o reconstrói com um único `ShaderNodeGroup` de uma das quatro famílias (`SixNG_Raw_StandardPBR`, `SixNG_Raw_MUV`, `SixNG_Raw_PedSkin`, `SixNG_Raw_PedEye`). Por família: `_wire_directx_normal` faz `1 - G` por `ShaderNodeSeparateColor` + `ShaderNodeMix` (fator `DirectX Normal Flip`) antes do `ShaderNodeNormalMap`; StandardPBR mistura `Default Metallic/Roughness` com `Specular.R/G` pelo fator `Has Specular Map`; MUV tem dois ramos — `Asset.Material` (`R` metálico, `G` rugosidade, selecionado por `Use Asset Material`) e curvatura (`Spec.G` em blend `OVERLAY` com força `Curvature Strength`, `Spec.B` em `LINEAR_LIGHT` a metade, e rugosidade `Base + (Spec2.G - 0.5) * Roughness Overlay Strength * Has Specular2 Map` com `use_clamp`); PedSkin faz AO `lerp(1.0, Spec.B, Occlusion Strength * Has Specular Map)`, rugosidade `Spec.G` com fallback 0.55, `Subsurface Weight = clamp(Spec.R - Translucency Bias) * SSS Weight * Has Specular Map`, `Specular IOR Level = clamp(F0 / 0.08)`, `SSS Radius` normalizado pelo maior raio (piso 0.02); PedEye força `Metallic = 0` na córnea, usa `Spec.R` só em eye cap (`Is Eye Cap * Has Specular Map`) e `IOR = 1.376`. Alpha: em MUV vem de `spec_node.Alpha`, nos outros do albedo. `--keep-baked-albedo` preserva a imagem de Base Color do GLB e zera `Curvature Strength` quando não há `Asset.Material`. |
| `32441a00` | Brandon Villar (`holdmysocks`) | export: include Asset.Material muv_pbr_spec in --raw-textures, --tex dds, standalone extract, and materials.json (#845) | **+170/-46 em 1 arquivo** (`crates/sixng-core/src/export.rs`). (1) `metallic_roughness` entra em três pontos: `readable_materials` (export.rs:282) e os dois construtores por shader — `build_drawable` (:2463) e `export_entry_in_siblings` (:5226) —, com valor `st.metallic_roughness` ou, na falta, `pbrMetallicRoughness.metallicRoughnessTexture.uri` do material glTF de mesmo índice. (2) O bloco de `head`/`muv_pbr_spec` **deixa de estar sob `if o.png`** (:2944): o caminho PNG salva o cru `<hash>.png` em `raw_textures/base/` com `slot: "muv_pbr_spec"` e reempacota `<hash>_muv_mr.png`; o caminho DDS chama `ttpf::write_dds` para `textures/ttpf/<hash>.dds` e copia para `raw_textures/base/<hash>.dds`. (3) O reempacotamento vira a função `pack_rg_to_gltf_mr` (R=255, G=`src[1]`, B=`src[0]`, A=255) e `write_rg_mr_png` passa a usá-la. (4) `clothskin_applies(any_placeholder_muv, any_unpainted_muv, srgb_albedo) = any_placeholder_muv \|\| (any_unpainted_muv && srgb_albedo)` e `head_skin_shaders` passa a disparar também para MUV não‑placeholder sem albedo; dentro do laço, cada injeção (`SLOT_SPEC`, `SLOT_SPEC2`, `bumptex 1e77bf4c`) só ocorre em shader placeholder **ou** quando o slot atual está vazio/`<= 8x8` (`slot_is_placeholder`), e o ramo `shade_h` só vale para placeholder; `rec["muv_pbr_spec"]` é gravado quando `has_tex(cs.spec) && (srgb_albedo \|\| (cs.preset == 0 && cs.spec != shade_h))` (:4496). (5) Um teste novo no fim do arquivo. |

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#846` | gui: add Tex: PNG / PNG + DDS / DDS export format selector | Aberta `2026-12-06T20:22:24Z` (head `8efa8469`, base `master`, +113/-10 em 3 arquivos; `Fixes #843`). Pelo diff: cria `TexExportFormat {Png, Both, Dds}` com `from_flags`/`to_flags` — `(false,false)` mapeia para `Png` na exibição — e `tex_format_combo_ui`, um `ComboBox` com `id_salt` que **só escreve de volta nos dois bools quando uma opção é clicada** (`picked`); usa o combo nas três linhas de exportação da Library (`lib_char_export_tex_fmt`, `lib_veh_export_tex_fmt`, `lib_model_export_tex_fmt`) e na toolbar do Model Viewer (`mv_export_tex_fmt`), removendo o checkbox `+DDS` e o tooltip antigo "untick PNG in the Browser bar"; em `main.rs`, o loop de UI passa a copiar `model.export_tex_{png,dds}` para `self.tex_{png,dds}` depois de renderizar Library e Model Viewer (antes só empurrava `self` → `model`), e os checkboxes `PNG`/`DDS` da aba Archives ganham tooltip dizendo que estão sincronizados; o teste `tex_cli_arg_maps_png_and_dds_checkboxes` ganha round-trip das três opções, render headless do combo e a asserção de que render passivo preserva `(false,false)` | Não. Nenhuma linha de `catalogo/defeitos.csv` do `SixNG` trata de seleção de formato de textura na GUI; a issue que ele fecha é `#843` (aberta e fechada nesta janela, sem correspondência no catálogo) |

## Pull requests mescladas (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#844` | Add Blender raw-texture PBR node-group script (Refs #843) | `d69511179429a75dfbfac8cdf0e526383d5324ab`, squash, `merged_at` `2026-12-06T19:57:41Z`, +1746/-0 em 3 arquivos | Exatamente o que a PR promete: script novo + teste + 1 linha de README. O corpo alega "zero Rust changes" — confere (só `.py` e `README.md`). O corpo alega Blender 5.3 E2E com 17 materiais e render Cycles OPTIX em RTX 4080: **NAO VERIFICADO** (não há Blender nesta máquina). O que deu para executar foi a suíte puro‑Python do próprio arquivo, e passou (ver Confiança). |
| `#845` | Export Asset.Material muv_pbr_spec in --raw-textures, --tex dds, standalone extract, and materials.json | `32441a00600d79d7879054d16912cf520a51fd24`, squash, `merged_at` `2026-12-06T20:10:23Z`, +170/-46 em 1 arquivo | Os quatro pontos prometidos aparecem no diff de `export.rs`; dois deles com escopo maior do que o texto sugere: (a) o arquivo cru `<hash>.png` é salvo **antes** da checagem de `p_mr` já existente, então sai mesmo quando o PNG MR não é regravado; (b) a URI do MR é atribuída a **todos** os shaders MUV que não têm MR (`for (s, st) in info.shaders.iter().zip(shader_tex.iter_mut())`, :2992-2996), não só ao shader cujo índice gerou o `muv_mat` da metadata. O corpo alega `cargo test --workspace -j 4` completo e E2E em dados retail (DDS-only com 0 PNG, `--tex both --raw-textures`, `extract` em máscara novelty): **NAO VERIFICADO** nesta hora — só a leitura do código e do teste novo. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. `grep` de `d6951117` e `32441a00` em `catalogo/defeitos.csv` = **0 linhas**. O
  `SixNG` segue com 24 linhas e só D-01 (`b7fbe3a`) e D-03 (`839e852`) têm `corrigido` preenchido.
- **D-11** (valores de parâmetro de material lidos no offset errado) é a linha mais próxima por assunto —
  ambos mexem em mapa de material — mas D-11 trata do **offset de leitura dos parâmetros**, e o commit lê
  `muv_pbr_spec` do registro `cloth_skins` e a URI já resolvida do glTF; a linha não ganha hash.
- **D-19** (`extract --force` não reescrevia texturas compartilhadas) é vizinho pelo mesmo padrão de
  `first_write_this_run`/`o.force` que `write_rg_mr_png` usa, mas o commit não altera esse gate.
- **Abre defeito novo?** Dois candidatos, ambos **NAO VERIFICADO** contra dados retail:
  1. `export.rs:2992-2996` aplica o mesmo `<hash>_muv_mr.png` a todo shader MUV sem MR do drawable
     (roupa + acessório recebem o mapa da cabeça).
  2. `export.rs:2964` usa `store.best_mip(t)` em vez do mip 0. Em `ttpf.rs:351-362` `best_mip` devolve o
     **maior mip inteiramente fora de chunks BCPack indescodificáveis** — quando o mip 0 cai num chunk
     assim, o `<hash>.png` cru e o `_muv_mr.png` saem de um mip menor, enquanto o `<hash>.dds` carrega a
     cadeia inteira: os dois arquivos crus ficam com resoluções diferentes.

## Confiança

**Verificado nesta execução:**
- `gh api` de `compare/b861d665...master` (`ahead_by` 2, `status` `ahead`), das duas PRs mescladas e da
  PR aberta, com arquivos, estatísticas e patches completos (não só mensagem).
- `merges` conferidos por `merge_commit_sha`: `#844` → `d6951117`, `#845` → `32441a00`; os dois iguais ao
  SHA do commit squash. Janela de fechadas coberta até `2026-12-01T03:26:51Z`.
- Árvore de `32441a00` baixada por `codeload` para `%TEMP%` (tarball de 4.285.713 bytes, somente
  leitura) e lida nos pontos citados: `crates/sixng-core/src/export.rs` (:282, :2944-3021, :3310-3311,
  :3422-3475, :4436-4515, :5213-5226, :7711) e `crates/sixng-core/src/ttpf.rs` (:351-362).
- `scripts/blender_raw_materials.py` e `scripts/tests/test_blender_raw_materials.py` baixados de
  `raw.githubusercontent.com/.../d6951117` e a suíte rodada com Python 3.15.2:
  `python -m unittest discover -s tests` → **Ran 7 tests, OK** (0 falhas).
- `grep` do catálogo: 0 linhas para os dois SHAs; 0 linhas para `metallic|roughness|MUV|Asset.Material`
  — o catálogo do `SixNG` não tem linha sobre esse assunto.

**Não verificado:**
- `cargo test --workspace` nesta hora (o corpo de `#845` alega passar; não foi reexecutado).
- E2E em Blender 5.3, contagem "17 materiais / muv 10, ped_skin 4, standard_pbr 2, ped_eye 1" e render
  Cycles OPTIX em RTX 4080 (corpo de `#844`): **NAO VERIFICADO**.
- E2E retail que `#845` alega (DDS-only com 0 PNG; `--tex both --raw-textures`; `extract` em máscara
  novelty; pata com `GarmentPreset` intocada): **NAO VERIFICADO**.
- Que entradas `cloth_skins` de roupa `GarmentPreset` nunca tenham `srgb_painted = true` — é a premissa
  que sustenta o comentário "leaving standard GarmentPreset garments untouched". O teste só prova a
  tabela de decisão `clothskin_applies`, não a distribuição real dos dados.
- Que o `muv_pbr_spec` seja de fato BC5 (a nota gravada no `manifest.json` afirma "BC5 Z ignored"); o
  formato real do arquivo não foi aberto.
- Semelhança byte a byte entre o branch das PRs e o commit squash: conferida por arquivos e
  estatísticas, não por hash de árvore.

**Observações de diff (fatos do código, sem correção):**
- `export.rs:2944`: o bloco agora roda mesmo sem `--tex png` nem `--tex dds` — nesse caso ele cria
  `textures/ttpf/`, calcula `muv_mat`/`muv_note` e não grava nada.
- `slot_is_placeholder` (`export.rs:4427`) trata **slot ausente** como placeholder (`find` → `None` →
  `is_none_or` verdadeiro): um shader não‑placeholder sem slot de spec recebe `cs.spec`. É coerente com
  a intenção, mas o nome da checagem promete mais do que faz.
- No script Blender, `_pick_best_file` prefere `.png` a `.dds` sempre — e com `--raw-textures` os dois
  existem; o `.dds` (sem perda) nunca é o escolhido. `_is_stub_size` exige `isinstance(width, int)`, logo
  um `manifest.json` com `4.0` (float) não conta como stub e pode ser ligado ao material.
- `_wire_directx_normal` liga o fator ao `inputs[0]` do `ShaderNodeMix` e A/B em `inputs[2]/[3]` — é a
  convenção do Mix novo (Blender 4.x), não do antigo MixRGB.
- Em MUV, o Alpha do grupo vem de `spec_node.Alpha` (`rewire_material`, ramo `is_alpha`), não do alpha do
  albedo; `extract_muv_is_cutout_or_alpha` decide o modo por hash de shader e por `alphaMode` do glTF.
- `classify_shader_family` cai em `standard_pbr` para qualquer hash/nome não reconhecido — inclusive
  `ped_standard_secmo`, que o teste fixa como `standard_pbr`.
- `process_scene` chama `bpy.ops.wm.read_factory_settings(use_empty=True)` quando recebe caminho de GLB:
  rodar o script na aba Scripting com `ARGS = ["arquivo.glb"]` descarta a cena aberta.
