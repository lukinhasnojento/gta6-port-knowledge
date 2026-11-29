# holdmysocks/SixNG — atualização de 2026-11-29 22:00

## Resumo

Um commit novo na `master`: o squash de `#647` (`a93398f2`), que preserva o canal A do
`speculartex` como máscara de recorte nas variantes `ped_standard_muv_cutout*`/`alpha*` e reseta a
transformação da cabeça do cabelo na recarga de groom. Zero PRs abertas. A contagem de commits (1) não
bate com a de merges na janela (0) por um motivo apurado: o `merged_at` de `#647` é `21:12:40Z`, doze
minutos **antes** do `last_run` de `21:25:00Z` — a execução anterior leu a PR como aberta e ela fechou
durante aquela coleta.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `a93398f2` | Brandon Villar | Preserve ped_standard_muv_cutout alpha and reset hair head transform on groom reload (#647) | 5 arquivos, +350/−48. `crates/sixng-core/src/fabric.rs` (+164/−12) documenta `SPECULAR_PARAM` (`c6f46e79`) com um canal A que antes ninguém lia e acrescenta: `HARD_ALPHA_BLEND_PARAM = "e9437406"` (`joaat("hardalphablend")`); quatro hashes de shader em `PED_MUV_CUTOUT_SHADERS` (`c78a3e26` cutout, `6f3c7994` cutout_secmo, `6bbcfeda` lod_muv_cutout, `1df84fef` blendshape_cutout) e quatro em `PED_MUV_ALPHA_SHADERS` (`1c43a65b`, `10cdeb80`, `9880a0c9`, `ff74d1ad`); predicados `is_muv_cutout`/`is_muv_alpha`/`is_muv_cutout_or_alpha`; e `apply_hard_alpha_blend(alpha, h)` que afia a borda em torno de 0,5 — `eps = max(1e-4, 1−h)`, `lo = sat(0,5−eps)`, `hi = sat(0,5+eps)`, `lerp(alpha, sat((alpha−lo)/(hi−lo)), h)`, no-op com `h ≤ 0`. `export.rs` (+76/−18) e `pedtint.rs` (+12/−2) passam a levar o canal A adiante em vez de descartá-lo; `sixng-gui/src/model_view.rs` (+81/−10) e `fabric.rs` (+17/−6) consomem o novo recorte e reaplicam a transformação da cabeça quando o groom é recarregado (era o segundo sintoma do título: cabelo deslocado depois da troca de groom) |

## Pull requests abertas (0)

A API devolve lista vazia em `pulls?state=open`. `#647` era a única e foi mesclada.

## Pull requests mescladas (0 na janela)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#647` | Preserve ped_standard_muv_cutout alpha and reset hair head transform on groom reload | `a93398f2` (`merged_at` `21:12:40Z`, fora da janela por 12 min) | Conferido por API: `state: closed`, `merged_at: 2026-11-29T21:12:40Z`, `merge_commit_sha` `a93398f2`, `base: master`, 5 arquivos, +350/−48 — exatamente o commit documentado acima. O merge é squash: o commit tem um único pai, `2ed8781d`, que era o cursor |

## Cruzamento com o catálogo

- Corrige `D-xx`? **Não.** `a93398f2` não casa com nenhum dos 262 tokens de `catalogo/defeitos.csv`;
  `holdmysocks/SixNG` não tem linha própria no catálogo.
- Abre defeito novo? **Nenhum identificado no diff.** O commit troca descarte silencioso de canal por
  leitura explícita por hash de shader; o risco de lista fechada (shader novo fora das oito entradas cai
  no caminho antigo) está no desenho, não é defeito observado.
- Por área, hipótese e não catálogo: a família "canal do `speculartex` mascarado/descartado" já apareceu
  nas horas de 27/11 e 28/11 (`#508`, `#534`) sem linha no catálogo; este é o terceiro commit da série.

## Confiança

**Verificado por API:** `compare/2ed8781d...a93398f2` → `ahead_by: 1`, `behind_by: 0`; o objeto do
commit (autor, `committer.date` `21:12:38Z`, pai único `2ed8781d`, stats e lista de arquivos) e o patch;
o objeto da PR `#647` (`merged_at` `21:12:40Z`, `merge_commit_sha` `a93398f2`, `changed_files: 5`,
+350/−48); lista de PRs abertas vazia; a paginação de PRs fechadas não devolveu nenhum `merged_at`
posterior a `21:25:00Z`.

**Não verificado:** nada foi compilado nem executado; o efeito em tela ("cabelo deslocado", "recorte do
ped") vem da mensagem do commit e dos nomes no diff, não de reprodução. O comportamento exato do
`hardalphablend` contra o shader original do jogo não foi comparado com referência.
