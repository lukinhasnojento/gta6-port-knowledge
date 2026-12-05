# holdmysocks/SixNG — atualização de 2026-12-05 18:00

## Resumo

Cinco commits novos na janela aberta em `2026-12-04T22:48:47Z`, todos merges squash de PR
(`#820`–`#824`, `2026-12-05T12:23:40Z`–`14:33:43Z`): a dupla de exportação de pelo de roupa e
ribbons de cabelo (`#820`, `#821`) e o atualizador opt-in da GUI (`#823`), entre dois bumps de
versão (`0.35.0`→`0.36.0`→`0.37.0`). O head vai de `8f8114d4` a `8d110da6`; **zero** hash de
catálogo nos cinco commits. O diff de `#820` é o único com correção declarada: ele troca a textura
única de garment por superfícies UV por material, passa a comparar UV módulo 1,0 (UDIM) e deforma o
pelo da roupa pela pose de body-shape antes de amostrar cor.

## Commits novos (5)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `ae90bcd2` | Brandon Villar | Deform garment fur with body shape and harden garment UV sampling (#820) | 4 arquivos, +1072/−146. Em `hairexport.rs`, `SkinTint.uv_tex: Option<SurfaceUvTex>` vira `uv_surfaces: Vec<SurfaceUvTex>`: as primitivas são agrupadas por `(índice da textura, bits do base factor, tint_mask)` e cada grupo guarda sua própria lista de `(pos_rage, uv0)`, em vez de uma textura única com fallback de vértice mais próximo entre materiais. `matching_uv_surface` compara `root_uv` do groom com o UV do vértice mais próximo **módulo 1,0** (`du = d − round(d)`), exige mediana < 0,05 e desempata pela menor mediana de distância 3D — o que aceita UDIM `[0,2]` e separa materiais. Novas `deform_groom_by_skin` (mescla até 8 influências A4/A5 por `meta7a::joaat(osso)`, com alias do nome-base antes de `.`; reescala `lengths` e `sim.rest` pela razão de comprimento de cada segmento, com clamp 0,1–10, e recalcula `root_box`/`group_box` pelo deslocamento e escala médios), `deform_groom_by_mat4` (transformação rígida) e `deform_groom_by_vertex_deltas` (deslocamento por IDW dos 8 vértices neutros mais próximos, célula de 4 cm, `soft² = 0,02²`, raios 1/3/6 células). No CLI, `export_outfit_lod_complete_with_baked_skins` devolve as matrizes `P·B⁻¹` de `Simple`/`BakedHelpers` e o `--hair` deforma o pelo de garment **antes** de `SkinTint`/colliders; no rig `Native` o `piece_with_skin_mat_map_and_deform` aplica `post_skin_rage` depois de montar as primitivas. Na GUI, `GarmentSurface` guarda `skin_by_hash_rage`, `rigid_xform_rage` (caso `head_shape`) e `wrap_deltas_rage`, deforma o groom antes de `rest_pts`/settling, e `want_key` ganha um FNV-1a de `BodyShape` (`garment_shape_key`) para invalidar o cache quando um slider muda; pelo de garment sai do corte por células de pele da cabeça em `load_query_sel`. Dois testes novos no core e um na GUI. |
| `0abd2f1c` | Brandon Villar | Add game-ready skinned --hair-ribbons export and GUI Hair export presets (PR 2/2) (#821) | 3 arquivos, +1045/−8. Novo `--hair-ribbons[=MM]` no `outfit`: constrói malha de fitas triangular double-sided a partir das primitivas de fio (2 vértices por ponto, 6 índices por segmento, lado estável por projeção do lado anterior, queda de 72 % na largura até a ponta). Sem largura explícita, a meia-largura vem da largura do fio com multiplicador `1/√share` (até 4,5×, teto de 4,5 mm e piso ligado ao comprimento do fio). `glb_skeleton` reconstrói o esqueleto do GLB (matrizes locais por TRS ou `matrix`, IBM invertida como bind, pose quando difere > 1e-4), para as fitas compartilharem índices e bind; `JOINTS_0`/`WEIGHTS_0` vêm das influências A4/A5 (ou dos três guias do coat) quantizadas nas 4 maiores e normalizadas em 255, com fallback para `BM_Head`/`SKEL_Head`/ossos da peça ou junta `SKEL_*` mais próxima. O GLB sai por `gltf::mesh_glb` com material `doubleSided`, `roughness 0.55`, cor por `COLOR_0`; o relatório passa a `format: "ribbons"` com vértices, triângulos e `skinned`. Na GUI, presets `FullCurves`, `GameRibbons` (densidade 0,25, 12 mil fios, 4 pontos, sem guias) e `Custom` aplicam os mesmos campos. Teste novo de fita. |
| `4b53554e` | Brandon Villar | Bump version to 0.36.0 (#822) | 2 arquivos, +4/−4: `[workspace.package] version` e as três entradas `sixng-cli`/`sixng-core`/`sixng-gui` de `Cargo.lock` passam de `0.35.0` para `0.36.0`. Nada de código. |
| `fc25898c` | Brandon Villar | Add opt-in self-updater to sixng-gui (Plane SIX-249) (#823) | 5 arquivos, +2624/−0; `crates/sixng-gui/src/updater.rs` é novo com 1.809 linhas. Consulta `api.github.com/repos/holdmysocks/SixNG/releases/latest`, ignora draft/prerelease e downgrade, e só aceita HTTPS de quatro hosts (`api.github.com`, `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`), seguindo no máximo 5 redirecionamentos com validação por salto (agente `ureq`/`rustls`). Exige SHA-256 (`asset.digest` `sha256:<hex>` ou linha `SHA-256 <asset>: <hex>` do corpo da release); sem digest, recusa. Extrai zip/tar.gz recusando `..`, caminho absoluto/prefixo, symlink que escapa, com tetos de 512 MiB no arquivo, 1 GiB extraído e 4.096 entradas; valida o payload, troca binário/.app em staging atômico (Windows preserva `work/`, `out/` e `sixng-settings.json`) e relança. Recusa rodar em build de Cargo. O modo padrão é `Off` (zero tráfego); o primeiro uso mostra prompt único de opt-in, e a checagem de startup só roda com opt-in, sem wizard de setup e sem argumentos de CLI. Banner, modal de confirmação e página de settings completam a UI; dez testes cobrem semver, allowlist, traversal, zip/tar e troca no Windows. |
| `8d110da6` | Brandon Villar | Bump version to 0.37.0 (#824) | 2 arquivos, +4/−4: as mesmas quatro linhas de versão, agora `0.36.0`→`0.37.0`. Nada de código. |

## Pull requests abertos (0)

`gh pr list --repo holdmysocks/SixNG --state open` devolve lista vazia em `2026-12-05T18:40Z`.
Nada a catalogar.

## Pull requests mesclados (5)

Coleta REST (`pulls?state=closed&sort=updated&direction=desc`), filtrada por `merged_at >
2026-12-04T22:48:47Z`. As cinco batem **uma por commit** com o `compare`, inclusive o
`merge_commit_sha`:

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#820` | Deform garment fur with body shape and fix garment UV sampling | `ae90bcd2` (`2026-12-05T12:23:40Z`) | O conteúdo descrito na linha `ae90bcd2`: UV por material com wrap módulo 1,0 e deformação do pelo de roupa por skin/mat4/deltas. O título promete `fix garment UV sampling`; o assunto do commit diz `harden`. O diff confirma as duas coisas: corrige a amostragem (uma textura só, escolhida por `multi_tex`, caía em vértice mais próximo) e acrescenta o caminho UDIM/multi-material. |
| `#821` | Add game-ready skinned --hair-ribbons export and GUI Hair export presets (PR 2/2) | `0abd2f1c` (`2026-12-05T13:42:10Z`) | Fitas triangulares esquiadas com top-4 pesos, `--hair-ribbons` e presets da GUI. Declara ser a segunda parte da pilha iniciada em `#820`. |
| `#822` | Bump version to 0.36.0 | `4b53554e` (`2026-12-05T13:48:06Z`) | Bump de workspace e lock. |
| `#823` | Add opt-in self-updater to sixng-gui (Plane SIX-249) | `fc25898c` (`2026-12-05T14:27:37Z`) | Módulo de atualização com verificação SHA-256, extração segura e troca/relançamento; default `Off`. |
| `#824` | Bump version to 0.37.0 | `8d110da6` (`2026-12-05T14:33:43Z`) | Bump que fecha a janela; head atual. |

Contagem confere: **5 commits = 5 PRs mescladas**, sem merge sem commit nem commit sem PR.

## Cruzamento com o catálogo

- **Critério 1, por hash: não acionou.** Os cinco SHAs completos e os cinco `merge_commit_sha`
  contra as 270 linhas de `catalogo/defeitos.csv`, zero interseção, inclusive por prefixo de 8.
- **Nenhum defeito do catálogo cobre a área.** Das 24 entradas de `SixNG` (D-01 a D-24), nenhuma
  trata de amostragem UV de garment, fitas de cabelo ou atualizador. **D-23** (`UV das camadas de
  ground em 4 camadas: 64 por unidade em vez de 128`, `2ef8b8c`) é escala de UV de camadas de solo,
  não toca `hairexport.rs`/`model_view.rs` e não é fechada por `ae90bcd2`. **D-02** (TOC do RPF9
  nunca lido) não é tocada: não há mudança em `rpf9toc` nem leitura de TOC na janela.
- **Defeito novo?** Nenhum identificado na leitura do diff. Pontos que merecem acompanhamento, sem
  afirmar defeito: (a) `matching_uv_surface` aceita qualquer superfície com mediana < 0,05 e o
  desempate só entra quando as medianas empatam em 1e-4 — duas superfícies com UVs semelhantes e
  posições 3D próximas podem trocar de material; (b) as razões de comprimento em
  `deform_groom_by_skin`/`deform_groom_by_mat4` são presas a 0,1–10, então body-shapes extremos
  saturam o comprimento em vez de acompanhar a escala real; (c) `sample_uv` foi reduzido a
  `sample_uv_surface(0, uv)` e continua existindo como atalho — os chamadores da janela foram
  atualizados, mas um consumidor externo da API perderia as superfícies 1..n. Todas as três são
  observações de leitura, não regressões medidas.
- **Cobertura de teste no próprio commit:** `ae90bcd2` traz
  `deform_groom_by_skin_blends_weights_scales_lengths_and_updates_box` e
  `skin_tint_matching_uv_surface_wraps_udim_and_separates_materials`;
  `0abd2f1c` traz teste de fita; `fc25898c` traz dez testes de atualizador.

## Confiança

- **Verificado pela API:** os cinco commits (`sha`, autor, data, arquivos, adições/remoções e patch
  completo lido para `ae90bcd2`, `0abd2f1c`, `fc25898c`, `4b53554e`, `8d110da6`); `compare`
  `8f8114d4...8d110da6` = `ahead 5`, `behind 0`; as cinco PRs com `merged_at` na janela e
  `merge_commit_sha` igual ao commit correspondente; lista de PRs abertas vazia; `default_branch` =
  `master`.
- **NAO VERIFICADO:** compilação, `cargo test` e comportamento em execução — não há clone local do
  repositório nesta máquina e nada foi buildado; a descrição é leitura de diff. Também não foi
  verificado se as releases reais publicam `asset.digest`/linha `SHA-256`, nem o resultado visual da
  deformação de pelo e das fitas.
- **Método:** sem subagente disponível nesta execução; os cinco commits foram processados em
  sequência, dentro do teto de 40. Nenhuma falha de coleta, nenhum `403`.
