# holdmysocks/SixNG — atualização de 2026-12-07 23:00

## Resumo

Dois commits e duas PRs mescladas desde o cursor `76d90bf7`: a `#868` passa a manter os ossos
`BM_L_Trapezius`/`BM_R_Trapezius` no `--rig helpers` quando eles têm peso ativo, em vez de colapsá-los
no `BM_*_Clavicle` (o par do lado Rust do que a `#867` fez no script de Blender na hora anterior); a
`#869` é só o bump `0.43.0` → `0.43.1`. Nenhuma PR aberta, nenhuma issue nova; a `#863` continua aberta.

## Commits novos (2)

`compare/76d90bf7...master` = `ahead` (`ahead_by` 2, `behind_by` 0, `total_commits` 2), os dois squash
de PR com pai único e na mesma ordem dos `merge_commit_sha`. Head `014196fb`, confirmado por
`git ls-remote` (`refs/heads/master`).

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `8ce00055` | Brandon Villar | outfit: retain actively skinned BM_*_Trapezius bones in --rig helpers (#868) — `2026-12-07T22:31:09Z`, **+69/-1** em 1 arquivo (`crates/sixng-core/src/outfit.rs`) | Acrescenta `pub fn is_bm_joint_volume_bone(name: &str) -> bool` = `name.starts_with("BM_") && name.contains("_Trapezius")` (outfit.rs:1736) e muda o ramo `RigMode::BakedHelpers` de `simplify_rig_with` (:2048-2052) de `is_baked_helper_bone(name)` **ou** `(is_gm_joint_volume_bone(name) && skinned_joints[i])` para `is_baked_helper_bone(name)` **ou** `((is_gm_joint_volume_bone(name) \|\| is_bm_joint_volume_bone(name)) && skinned_joints[i])`. `skinned_joints` já era calculado sobre `p.joints`/`p.weights` (peso default `[255,0,0,0]` quando `weights` é `None`) **e** sobre `joints1`/`weights1` (:2016-2036), então peso em `JOINTS_1` também conta. O caminho de colapso não muda: todo osso descartado é mapeado para o ancestral mantido mais próximo (:2077-2109), a pose `P·B⁻¹` é assada em posições/normais/tangentes/morphs, e os `bind` mantidos são ortonormalizados no pivô já moldado com `pose = None`. O único teste novo (`baked_helpers_keeps_active_bm_trapezius_and_drops_unskinned`, :3797-3862) monta 6 juntas e cobra 3 mantidas: `SKEL_ROOT`, `SKEL_L_Clavicle` e `BM_L_Trapezius` (esquiado), com `BM_R_Trapezius` (sem peso), `BM_L_Trap` (sem `_Trapezius`) e `BM_L_Clavicle` podados; confere o reparent em `SKEL_L_Clavicle`, `pose = None`, escala unitária no `bind` (`x_axis` com comprimento 1), pivô `z = 1.52`, a posição do vértice assada por `1.52 + (1.60-1.50)*1.05 = 1.625` e o remapeamento dos índices `[trap_i, clav_i]` em `JOINTS_0`. |
| `014196fb` | Brandon Villar | chore: bump version to 0.43.1 (#869) — `2026-12-07T23:06:59Z`, **+4/-4** em 2 arquivos | `Cargo.toml`: `[workspace.package] version` `0.43.0` → `0.43.1` (+1/-1). `Cargo.lock`: as entradas de `sixng-cli`, `sixng-core` e `sixng-gui` passam a `0.43.1` (+3/-3). Nenhuma linha de código. |

## Pull requests abertos (0)

A lista `repos/holdmysocks/SixNG/pulls?state=open` devolve **0**. A única PR que estava acima do cursor
(`#868`, documentada em detalhe na hora 22:00 com head `bec27c96` e +69/-1) foi mesclada nesta janela.

## Pull requests mescladas (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#868` | outfit: retain actively skinned BM_*_Trapezius bones in --rig helpers | `8ce00055`, `merged_at` `2026-12-07T22:31:10Z`, squash de 1 commit | O commit descrito acima. A PR estava aberta às 22:00 com head `bec27c96` e base `803e63cf` (reconferidos nesta hora); o squash saiu com pai `76d90bf7` (o master depois da `#867`), ou seja, o GitHub reaplicou o patch — e o **diff é byte a byte o mesmo** da PR: `8ce00055` e `pulls/868` têm SHA-256 `4494ac769396a876…` e 5.344 bytes, com +69/-1 em 1 arquivo nos dois. Corpo da PR diz `Refs #858` e alega `cargo test --workspace` com 910 passando e `check_metal_rust_pin.py` PASS — **NAO VERIFICADO**. |
| `#869` | chore: bump version to 0.43.1 | `014196fb`, `23:06:59Z`, squash de 1 commit | Só o bump, como descrito acima. Head da PR `acd7404c`; o diff do squash é o mesmo da PR (SHA-256 `ce21d322fe164fdc…`, 972 bytes, +4/-4 em 2 arquivos). O corpo da PR está literalmente truncado no próprio GitHub (`Bump workspace version to \`). |

## Cruzamento com o catálogo

- **Corrige `D-xx`?** Não. `grep` de `8ce00055` e `014196fb` em `catalogo/defeitos.csv` = **0 linhas**;
  `grep` de `Trapezius` também = 0. As 24 linhas do `SixNG` tratam de decode de RPF/TOC, BC1/BC6H/BCPack,
  ordem de eixo da posição, parâmetros de material, meshlet, UV de ground e cor de configuração —
  nenhuma de retenção de osso na simplificação de rig. `D-01` e `D-04` são vizinhas só por assunto
  (esqueleto/drawable), não por mecanismo.
- **Abre defeito novo?** Nenhum confirmado, sem reprodução. Três observações de diff:
  1. O comentário `///` de `is_baked_helper_bone` (outfit.rs:1691-1699) continua afirmando que camadas
     “static `BM_*` body-morph” são descartadas por inteiro e que só os `GM_*` de cotovelo/joelho são
     retidos seletivamente; depois deste commit isso é falso para `BM_*_Trapezius` esquiado — o
     doc-comment não foi atualizado.
  2. `skinned_joints` marca como esquiado qualquer índice presente em `p.joints` **mesmo sem `weights`**,
     por causa do default `[255,0,0,0]` (:2023). Esse comportamento já existia para `GM_*`, mas agora
     alcança também o trapézio: uma malha que traga `joints` sem `weights` mantém o `BM_*_Trapezius`
     “ativo” sem ter peso nenhum.
  3. `is_bm_joint_volume_bone` é substring crua (`BM_` + `_Trapezius`), sem a exclusão de gêmeo cull que
     o caminho `GM_*` faz com `GM_CULL_`; se existir um `BM_*_Trapezius_CullVolumes…`, ele também é
     retido quando esquiado. A existência real desse nome nas instalações **NAO VERIFICADO** (não há
     assets no acervo nem no repositório).

## Observações de diff

- Manter o trapézio com o `BM_*_Clavicle` podado divide a influência que antes ia toda para o clavicle:
  quem estava pesado no `BM_L_Trapezius` fica no osso mantido (com a escala 1.05 da pose assada na
  geometria) e quem estava no `BM_L_Clavicle` cai em `SKEL_L_Clavicle`. O teste cobre exatamente essa
  divisão (`joints[0][0] = trap_i`, `joints[1][0] = clav_i`), mas não mede deformação em malha real.
- A asserção de escala do teste olha só `x_axis`; a de pivô olha só `w_axis.z`. Um `bind` com escala
  residual em Y/Z passaria.
- O `--rig clean` (`is_clean_native_bone`, :1743-1750) já mantinha **todo** `BM_*`; este commit só
  alinha o modo `helpers` a esse comportamento para o trapézio esquiado, e o resto dos `BM_*` continua
  sendo colapsado no `helpers`.

## Confiança

**Verificado nesta execução:**
- Os dois diffs foram baixados inteiros por `Accept: application/vnd.github.v3.diff` (5.344 e 972 bytes)
  e lidos; os hashes SHA-256 de `commits/<sha>` e `pulls/<n>` coincidem nos dois pares, então o squash
  não reescreveu o conteúdo.
- Árvore do head `014196fb` baixada por `codeload` (tarball de **4.364.499 bytes** em
  `%TEMP%\sixng-2300-tree`, somente leitura), com as linhas citadas conferidas nela (outfit.rs:1691-1738,
  2004-2109, 3797-3862; `Cargo.toml` e `Cargo.lock`).
- `cargo test -p sixng-core --lib` na árvore do head: **732 passed / 0 failed / 7 ignored** (739 no
  total), `cargo` exit 0, 2,54 s — um a mais que os 731 medidos na hora 22:00, exatamente o `#[test]`
  novo de `#868`; `outfit::tests::baked_helpers_keeps_active_bm_trapezius_and_drops_unskinned ... ok`.
- `git ls-remote https://github.com/holdmysocks/SixNG.git refs/heads/master` devolve `014196fb…`, igual
  ao head do `compare` e ao `merge_commit_sha` de `#869`.

**NAO VERIFICADO:**
- `cargo test --workspace` (a alegação de “910 passed” é do corpo da #868), `cargo test -p sixng-cli` e
  `-p sixng-gui`.
- `python scripts/check_metal_rust_pin.py` (o corpo da #868 alega PASS com `0aa2a1f6…`).
- O E2E que a #868 alega ter feito no CLI `--rig helpers` com personagem masculino e feminino
  (`BM_L_Trapezius` → `SKEL_L_Clavicle` retido, “0 clutter bones”), o E2E com `packs.rpf` real, a
  renderização em GPU e os checks de CI macOS/Windows.
