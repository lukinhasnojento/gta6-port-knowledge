# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 22:00

## Resumo

Três commits novos no topo — todos no workflow anti-spam `.github/workflows/game-requests.yml` —, zero
merges na janela e **21 PRs abertas** acima do cursor `#3263`, quase todas de memória de GPU. O cursor de
commits continua **parado em `c7ad22ab`**: o `compare` devolve `ahead_by` 1.263 e só 250 posições no
JSON, e a fila herdada (166 commits sem documento) não cabe numa execução. O head da hora é `716a0c99`.

## Commits novos (3)

Conferido por API: `compare/f72cec77...716a0c99` → `ahead_by: 3`, `behind_by: 0`. `f72cec77` é o último
commit documentado na execução de 21:00; `fbe3dc20` já existia às `21:13:18Z`, mas nasceu **depois** da
leitura de head daquela execução (que começou `21:07Z`) — daí a contagem de 1 commit na hora anterior.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `fbe3dc20` | trustno1-coder | Game-requests workflow: delete requests instead of answering them | `+34/−16` no único arquivo do workflow. Muda o comportamento de **responder** para **remover**: comentário que pede o jogo é apagado e o autor avisado; discussão é apagada ou, se a API recusar, esvaziada, fechada e travada; issue é esvaziada, fechada e travada (só admin apaga issue). Os gatilhos ganham `edited` em `issues`, `issue_comment`, `discussion` e `discussion_comment`, para pegar post editado depois. O regex `GAME` cresce: `(?:main\|retail\|original\|xbox\|console\|real) (?:game )?exe(?:cutable)?` e `game ?exe(?:cutable)?` entram, e `down ?link\|dl` entra nas construções de link. O cabeçalho do arquivo é reescrito para descrever o novo comportamento |
| `7995b81b` | trustno1-coder | Game-requests workflow: catch "do you have the main exe", skip warnings and technical comments | `+15/−4`. Acrescenta a regra `\b(?:do\|does\|did)\s+(?:you\|u\|ya\|any ?one\|…)\s+(?:still\s+)?(?:have\|got\|has)\s+(?:(?:main\|retail\|original\|xbox\|console\|real\|game\|official)\s+)+(?:game\s+)?(?:exe\|executable\|dump\|files?)\b` (o "do you have the main exe" que apareceu seis vezes sem casar). Estreita o "i need/want" tirando `dont have`/`don't have`/`do not have`, que casava comentário técnico. `WHERE` deixa de aceitar qualquer `how … get` e passa a exigir `how (do\|can\|could\|to\|did\|would\|should) (i\|we\|…)?` antes do verbo, para não tomar "How far can you get" por pedido. Entra o filtro `NOT` (`sharing\|posting\|no\|not\|n't\|never\|without` em até duas palavras antes do casamento) e um helper `asks()` que percorre todos os casamentos e descarta os que vêm logo depois de aviso ("sharing links … would get the repo removed") |
| `716a0c99` | trustno1-coder | Game-requests workflow: catch a post that is only the game, its files or its exe | `+2/−0`: uma expressão ancorada que casa post composto **só** pelo nome do jogo/arquivos/exe cercado de enchimento (`hi`, `help`, `pls`, `?`): `^\W*(?:(?:hi\|hello\|hey\|yo\|help\|pls\|please\|plz\|bro\|guys\|sir\|any ?one\|anybody\|someone\|need\|want\|i\|the\|a\|for\|me\|my\|main)\W+)*` + `GAME` + `\W*(?:(?:file\|files\|pls\|…\|\?)\W*)*$`. Perguntas que dizem mais ("does the game exe need to be in the same folder?") continuam de fora |

## Pull requests abertas (21 acima do cursor `#3263`; 100 devolvidas pela API, mínima `#2940`)

| # | Autor | Título | Arquivos (API) | Cobre defeito conhecido? |
|---|---|---|---|---|
| `#3336` | AimLogin | Shaders: VICTORY_WAVE_VERIFY=check, a report-only checker that proves wave64 forms meet their group barriers | `emit/verify_groups.rs` +2.750, `wave_interp.rs` +929, `w64_check.rs` +382, testes +1.595/+889/+527, `translate.rs` +5 | Não |
| `#3332` | Maverick0351a | host: use zero-allocation wide_each_scoped in sift_front and sift_refreshes | `crates/victory-gpu/src/host.rs` +20/−20 | Não |
| `#3326` | igorevv | fix: stop when the D3D12 download fails | `apps/victory/src/play.rs` +11/−5, `victory-formats/src/texture.rs` +10/−2, `scripts/play-foxhound.ps1` | Não |
| `#3315` | TheSovietWaffle | Windows 10 unit tests: a staged D3D12 Agility SDK gives them SM 6.6 | `build.rs` e `agility.rs` (37 linhas) em `victory-gpu` e `victory-shader`, `emit/bitcode/opt.rs` +9 | Não |
| `#3311` | ShalakZ | Play: a shader-model probe with no answer on Windows 11 starts as before, without fetching the Agility SDK | `apps/victory/src/play.rs` +6 | Não |
| `#3309` | spk-c | GPU: index recorded steps for submission prechecks (draft) | `host.rs` +207/−15 | Não |
| `#3308` | invismann | Fix outdoor shadows at 5120x1440 DLAA | `emit/wide_shadow_tiles.rs` +152, `run.rs` +17, `shader_cache.rs` +2, `emit/mod.rs` +4 | Não |
| `#3299` | Heldenkrieger01 | Textures: fit streamed mip levels into the fullest suitable tile heap | `tiles.rs` +31/−9 | Não |
| `#3298` | Heldenkrieger01 | GPU: share indirect argument scratch after completed lists reset | `host.rs` +12/−2, `host/uav_pool.rs` +4/−4 | Não |
| `#3297` | Heldenkrieger01 | Textures: release outgrown zero buffers when their last list resets | `texture.rs` +35/−13, `host.rs` +9/−1 | Não |
| `#3293` | spk-c | gpu: coalesce concurrent failed low-memory window searches (draft) | `upload.rs` +54/−9 | Não |
| `#3292` | spk-c | gpu: avoid unrelated range-lock wakeups and linear overlap scans (draft) | `rangelock.rs` +27/−6 | Não |
| `#3281` | RanoGames | gpu(book): drop Notice on SetPrivateDataInterface failure instead of leaking | `replay/record.rs` +0/−1 | Não |
| `#3278` | RanoGames | gpu(panel): retire old Buffers on format/scale change instead of mem::forget | `book.rs` +3/−3 | Não |
| `#3277` | Maverick0351a | queue, host: exclude skipped PageRange runs in land_before_remap | `queue.rs` +44/−2, `host.rs` +2/−2 | Não |
| `#3274` | t91a60 | fix: ignore stale plain VICTORY_FRAMEGEN_X in settings() (#966) (draft) | `apps/victory/src/play.rs` +31 | Não |
| `#3272` | Maverick0351a | resource: check unmapped_only instead of host_idle.is_some() in let_go_idle | `resource.rs` +2/−2 | Não |
| `#3271` | B0tis | CPU-bound frames: read-back lock fix, drop causes and refresh census, opt-in APU async and upload headroom | `draw.rs` +96, `host.rs` +136, `apu.rs` +162/−44, `resource.rs`, `shadow.rs`, `watch.rs`, `bench.ps1` | Não |
| `#3268` | banaanpapa | GPU: a refresh on several threads without its two contended locks; benches of placements and of one sparse buffer by address; audit section 11 | `host/bus.rs` +262/−22, `host/placement.rs` +330, `shadow.rs` +111, `docs/unified-memory-audit.md` +208 | Não |
| `#3267` | CuteBooty | Memory line: take the texture census on a thread of its own, in chunks, every 60 s | `copystat.rs` +93/−2, `resource.rs` +50/−15 | Não |
| `#3265` | atk3001 | Ray tracing: the builder's geometry buffers are made ready before it reads them (zero triangles) | `dxr.rs` +104/−4, `memory.rs` +24 | Não |

## Pull requests mescladas (0)

A paginação de `pulls?state=closed` até `updated_at` anterior a `last_run` não devolveu nenhum
`merged_at` posterior a `2026-11-29T21:25:00Z`.

## Cruzamento com o catálogo

- Corrige `D-xx`? **Não.** Os 3 hashes não casam com nenhum dos 262 tokens de `catalogo/defeitos.csv`;
  `trustno1-coder/VIctory-NVIDIA` não tem linha própria no catálogo.
- Abre defeito novo? **Nenhum.** Os três commits são regra de workflow (apagar pedido de jogo), não
  caminho de renderização ou de memória. O risco do `NOT`/`asks()` é falso negativo (pedido que escapa
  da regex), não defeito de emulador.
- Por área, hipótese e não catálogo: `#3265` ("zero triangles") descreve a mesma classe de sincronização
  que `#3298`/`#3299` (recurso lido antes de estar pronto) — famílias D-06/D-17 do acervo, sem que o
  catálogo tenha linha deste repositório.

## Confiança

**Verificado por API:** `compare/c7ad22ab...716a0c99` → `ahead_by` 1.263 com 250 posições no JSON;
`compare/f72cec77...716a0c99` → `ahead_by` 3, com os três hashes e datas de committer; o patch completo
dos três commits; a lista de PRs abertas (100 devolvidas, máxima `#3336`, 21 acima de `#3263`) e a lista
de arquivos de cada uma das 21; nenhuma PR mesclada na janela.

**Não verificado:** o conteúdo exato dos 166 commits sem documento (163 herdados do estado anterior mais
os 3 desta hora) não foi reaberto — a contagem de 163 vem do estado gravado nas horas anteriores, não de
recontagem. Os ~998 commits que o `compare` não devolve continuam sem medida direta: o `ahead_by` (1.263)
é a única evidência de que existem. O corpo das 21 PRs abertas não foi lido; a coluna de arquivos é a
lista da API e o título é do autor. Nada foi executado.
