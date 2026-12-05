# holdmysocks/SixNG — atualização de 2026-12-05 23:00

## Resumo

Um commit novo e uma PR mesclada (#826, squash), sem PR aberta. O commit passa a carregar o segundo
conjunto de influências de skin (`JOINTS_1`/`WEIGHTS_1`) no viewer de personagem e, no mesmo diff,
substitui a leitura de `WEIGHTS_0` por uma que entende `u16` e `f32` normalizados, além de `u8`.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `5b3f259cf4153ed71c63d004145c94e02dad6e00` | `holdmysocks` (`2026-12-05T23:03:25Z`) | `gui: preserve JOINTS_1/WEIGHTS_1 8-bone skinning in character viewer (Plane: SIX-250) (#826)` | 2 arquivos, +408/−56 (`glb.rs` +165/−13, `model_view.rs` +243/−43). (1) `glb.rs`: novo `ExtraSkin { joints1, weights1 }` com `is_empty()` e `for_vert(vi)`, mantendo `Mesh`/`Vertex` intactos; `load_with_skin2` que delega a um `load_inner` com a flag `capture_skin2`; a captura só acontece se a malha é `skinned`, tem juntas e os dois acessores têm pelo menos `n` elementos e algum peso `WEIGHTS_1` não nulo — senão fica `ExtraSkin::default()`. (2) `glb.rs`: novo `Doc::weights4`, usado tanto em `WEIGHTS_0` (antes `d.u8x4(w)`) quanto em `WEIGHTS_1`: `componentType` 5121 (`u8`) lê direto, 5123 (`u16`) converte com `(x*255+32767)/65535`, 5126 (`f32`) faz clamp em `[0,1]` e arredonda; qualquer outro tipo cai no `u8x4` sem aviso. (3) `model_view.rs`: `export_load_shaped` passa a devolver `(Model, Vec<ExtraSkin>, lods, info)` e a carregar via `load_with_skin2`; `load_parts` carrega `rig_skin2` em paralelo a `rig_parts`. (4) `apply_pose` soma os 8 pesos no denominador e acumula as 8 transformações; `rig_character` remapeia as 8 influências para o esqueleto compartilhado, funde juntas repetidas em uma única entrada (até 8 slots), ordena por peso decrescente, mantém as 4 maiores e renormaliza para 255 com o resto no slot 0; `place_attached` e `on_head` também passam a olhar as 8. (5) Três testes novos: `load_with_skin2_reads_second_four_influences`, `apply_pose_uses_all_eight_influences` e `rig_character_merges_eight_influences_onto_shared_skeleton`. |

## Pull requests abertos (0)

Nenhuma. A consulta `pulls?state=open&per_page=100` devolve lista vazia.

## Pull requests mesclados (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#826` | `gui: preserve JOINTS_1/WEIGHTS_1 8-bone skinning in character viewer (Plane: SIX-250)` | `5b3f259c` (`merged_at` `2026-12-05T23:03:26Z`, `merge_commit_sha` `5b3f259c`, `commits: 1`, base `master`) | É o commit acima: squash de uma PR de autor `holdmysocks` com +408/−56 em 2 arquivos. O diff entregue corresponde ao que a descrição promete — `JOINTS_1`/`WEIGHTS_1` lidos e usados em `apply_pose`, `rig_character`, `place_attached` e `on_head`, mais o conserto de `WEIGHTS_0` — e não mexe em `cells.rs`, `world3d.rs` nem em layout de `Vertex`. O que a descrição promete e o diff **não** mostra: nenhuma validação de que o número de influências seja exatamente 8 (o código aceita qualquer quantidade que caiba em `[u16; 4]` por acessor) e nenhuma correção da nota de UI que ainda anuncia o corte em 4 (ver Confiança). |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. Nenhum dos 24 defeitos do `SixNG` em `catalogo/defeitos.csv` trata de
  skinning: os mais próximos são `D-04` (corrida de carregamento assíncrono), `D-17` (contagem de
  meshlet lida como `u16`) e `D-23` (UV de ground), todos de outra área. O hash `5b3f259c` não aparece
  em nenhuma linha do catálogo.
- **Abre defeito novo?** Pelo diff, três pontos ficam em aberto, nenhum deles com sintoma observado:
  (a) a string de nota em `load_parts` continua dizendo "the first four of a vertex's eight bone
  weights are used", agora falsa para o caminho `rig_character`, que usa as 8 — o diff altera o código
  e deixa a nota intacta; (b) `Doc::weights4` cai silenciosamente em `u8x4` para `componentType`
  desconhecido, sem erro; (c) `ExtraSkin::is_empty()` devolve verdadeiro se **qualquer** dos dois
  vetores estiver vazio, o que é conservador, mas significa que um GLB com `JOINTS_1` e sem
  `WEIGHTS_1` é descartado em silêncio. Nada disso é um `D-xx` novo — é observação de diff, não
  defeito confirmado.

## Confiança

**Verificado pela API:** `compare/8d110da6...master` com `status: ahead`, `ahead_by: 1`, `behind_by:
0`; SHA, autor, data, mensagem e lista de arquivos do commit; o patch completo dos 2 arquivos; a PR
`#826` com `merged_at`, `merge_commit_sha`, `commits: 1`, `additions: 408`, `deletions: 56`,
`changed_files: 2`, base `master`; lista de PRs abertas (vazia) e a primeira página de 100 fechadas por
`updated` descendente, cujo merge mais antigo acima da janela é `#824` em `2026-12-05T14:33:43Z`, igual
ao `last_run`. A contagem de commits (1) e a de PRs mescladas (1) reconciliam.

**NAO VERIFICADO:** não há clone local do `SixNG` nesta máquina, então nada foi compilado nem testado —
`cargo test --workspace`, `cargo build -p sixng-gui` e a verificação visual na GPU são afirmações do
corpo da PR, não medições desta rotina. As afirmações sobre "distorção de busto" e "roupa atravessando
a pele" vêm da descrição da PR; o diff mostra o mecanismo (peso perdido ao truncar em 4), não o
sintoma. A nota de UI desatualizada foi lida no patch; não foi verificado se alguma outra tela repete
a mesma frase. O tipo `componentType` real dos assets exportados não foi inspecionado.
