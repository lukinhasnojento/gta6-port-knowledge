# holdmysocks/SixNG — atualização de 2026-11-29 21:00

## Resumo

Cinco commits novos entre `20:16:01Z` e `20:43:04Z`, todos na `master` (head `2ed8781d`), que são os
cinco PRs mesclados na janela: três correções de sintoma do Map 3D (`SIX-211`), a CLI `raw-decode`
liberada de pasta de jogo (`#641`) e a versão 0.19.1. Uma PR aberta nova (`#647`, `SIX-268`) não foi
mesclada. A fila de commits zera: o cursor avança para o head.

## Commits novos (5)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `7476263b` | Brandon Villar | Map 3D visuals: eliminate glowing bloom squares… (SIX-211) (#642) | `atmo.wgsl` (+53/−15) e `shader.wgsl` (+64/−27). Cria `safe_rgb`/`safe_hdr` (rejeita NaN por `v == v`, valores > 65000 e negativos) e aplica em histograma de exposição, todos os taps de bloom, upscale e tonemap. Troca o downscale 13-tap por Jimenez com peso de Karis (5 caixas 2×2, centro 0,5 e cantos 0,125, dividido por Σw) e um `bloom_cap` com joelho suave em 4.0 (assíntota 8.0) por tap, substituindo o corte único em 64.0; o upsample passa a `mix(finer, tent, 0.5)` em vez de somar o nível fino inteiro (o comentário do diff nomeia a causa: acúmulo não normalizado de 6× no pirâmide virava quadrado branco). Em `shader.wgsl` entra AA especular geométrico de Tokuyoshi/Kaplanyan (`rough_spec = sqrt(rough² + min(0,5·(|dpx n|² + |dpy n|²), 0,18))`, clamp 0,0025..1) em `mesh_colour` e `fs_cell`, `spec` limitado a 24 sob HDR, `safe_norm` (fallback de normal), e o `glint` da água limitado a 8,0 antes de multiplicar pelo sol. |
| `ed198bcd` | Brandon Villar | map3d: fix 180-deg reload, highway handover pop-out, stationary jitter, and midday glows (SIX-211) (#644) | `map3d.rs` (+132/−43) e `map_cells.rs` (+40/−7). `band_unit`: para `kind ≤ 1` ou raio ≥ 8 m o limite alto da LOD HD vira `lod_dist + min(rad,120)` com piso em `NATIVE_LO[1]·1,2` (o comentário mede o buraco 99..158 m de autoestrada); o piso da LOD1 (`l == 1`) passa a `min(child_lod_dist,165)·0,85`, e o teste novo fixa 110,5 para `child_lod_dist` 130. `IDLE_MODEL_CAP` 160 vira `max(budget.models/2, 1200)` e as células/células-modelo num anel de 360° renovam o LRU (`near·2,5` em `map_cells.rs`), o que sustenta a promessa do 180°. `govern` ganha cooldown de 1 s, histerese 1,05/0,50 e passos de 1,12/1,08. Nova `USE_PRELOAD` (anel `near .. near·1,65`) mantém a célula desenhando enquanto os modelos do anel próximo carregam; `HANDOVER_S` sobe de 6 s para 60 s como resguardo e `has_handover()` dispara um `dirty` quando um modelo terminou de carregar. Modelos `Slot::Failed` deixam de contar como pendência de handover. Prioridade de carregamento: estruturas (`kind ≤ 1 \|\| rad ≥ 12`) levam multiplicador 0,25 e "desenhado" cai de 3,0 para 2,0. Luzes: `want_glow` é desligado entre 8 h e 18 h, intensidade de sombreamento limitada a 250 e a de glow a 120. |
| `dfda7595` | Brandon Villar | Map 3D: close gpu_draw texture-write race and smooth RT BLAS streaming (#643) | `gpu_draw.rs` (+12/−3): depois de `g.built = g.gen`, `drop(guard)` e um segundo dreno de `self.writes` com `mem::take` antes de devolver o `Snapshot`, fechando a janela em que uma escrita de camada enfileirada por worker entre o dreno inicial e a publicação entrava em um frame. `gpu_rt.rs` (+46/−22): `PRUNE_FRAMES` 180 → 600 (~10 s a 60 fps), nova `MAX_BLAS_BUILDS_PER_FRAME = 24` com `select_nth_unstable_by` escolhendo por `d²` da câmera e `last_scene_hash = 0` quando sobra fila (o frame seguinte continua o lote); `sun_shadow_n` valida `sun_len`, `n` e `org` contra NaN antes de inicializar o `rayQuery` e devolve 1,0 (sem sombra) em vez de lançar raio inválido. |
| `d86560d9` | Brandon Villar | CLI: allow raw-decode to run without a game directory (fixes #641) (#645) | `sixng-cli/src/main.rs` (+12/−7): `Cmd::RawDecode` é tratado no início de `run()` (antes de `game_root(cli)`) quando `--bench` não está ligado, e o braço original vira `unreachable!`; teste de integração novo `crates/sixng-cli/tests/raw_decode_standalone.rs` (+106) com três casos: decodifica um RGBA de 1×1 sem `--game` (confere assinatura PNG), falha com erro de I/O e não com "no game folder set" quando a entrada não existe, e mantém `info` exigindo a pasta. |
| `2ed8781d` | Brandon Villar | Version 0.19.1 (#646) | `Cargo.toml` e `Cargo.lock`, +4/−4: só a versão do pacote. Nenhum código. |

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#647` | Preserve `ped_standard_muv_cutout` alpha and reset hair head transform on groom reload | 5 arquivos, +350/−48, autor `holdmysocks`, aberta `20:58:59Z`, ramo `people/six-268-cutout-and-hair`. Diz fechar dois bugs de roupa/cabelo relatados no `#385` (`SIX-268`): preserva o `A` de `speculartex` nas bakes de roupa não-tecido (`pedtint.rs`, `export.rs::bake_ped_tint`) e reseta a transformação da cabeça ao recarregar o *groom*. O corpo foi lido por API; o patch não foi lido. | Não por hash: `SIX-268` não casa com nenhum token do catálogo do repositório. |

## Pull requests mesclados (5)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#642` | Map 3D visuals: eliminate glowing bloom squares… | `7476263b` | O conteúdo de `7476263b` acima (2 arquivos WGSL). |
| `#644` | map3d: fix 180-deg reload, highway handover pop-out… | `ed198bcd` | O conteúdo de `ed198bcd` acima (2 arquivos Rust). |
| `#643` | Map 3D: close gpu_draw texture-write race and smooth RT BLAS streaming | `dfda7595` | O conteúdo de `dfda7595` acima. |
| `#645` | CLI: allow raw-decode to run without a game directory (fixes #641) | `d86560d9` | O conteúdo de `d86560d9` acima, incluindo o teste novo. |
| `#646` | Version 0.19.1 | `2ed8781d` | Só a versão. |

Os cinco merges são *squash*: o sha do merge é o próprio commit da tabela e cada um está na faixa do
`compare` de `6cbc102b`, então a contagem de PRs mescladas (5) bate com a de commits da janela (5).

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash: nenhum dos cinco hashes aparece em `corrigido` de
  `catalogo/defeitos.csv` (24 defeitos do repositório, 24 tokens). Os três PRs de Map 3D nomeiam
  `SIX-211`, que é o identificador do projeto, não um defeito do catálogo.
- **Abre defeito novo?** Nada no diff lido indica regressão. Dois pontos ficam como observação, não como
  defeito: `want_glow` desligado de 8 h a 18 h é uma regra global no caminho das luzes colocadas, e a
  intensidade de sombreamento passa a ser limitada a 250 (luz de título acima disso perde intensidade).
  Ambos são intencionais segundo os comentários do próprio diff.

## Confiança

Verificado: as cinco faixas de patch completas por `repos/holdmysocks/SixNG/commits/<sha>` (nenhum
arquivo truncado nas quatro primeiras; a quinta é só versão), o `compare` de `6cbc102b...master`
(`ahead_by` 5, sem `diverged`), a lista de PRs mescladas por `merged_at > 2026-11-29T19:30:00Z` (5) e o
PR `#647` por `repos/.../pulls/647` (título, corpo, tamanho e ramo).

Não verificado: a execução do jogo — nada aqui foi rodado; os sintomas (`SIX-211`, `#641`) são os que os
PRs declaram. O patch do `#647` não foi lido, só o corpo. As contagens de arquivos do `#647` vêm da API.
