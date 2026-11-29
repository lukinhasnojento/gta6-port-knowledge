# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-28 20:00

## Resumo

Duas coisas na mesma hora: a `main` andou de `32ecacfa` para `923e38cc` (**188 commits**, dos quais
documento os 40 primeiros) e **70 PRs parados foram mesclados em dois segundos** — 69 às
`19:39:38Z`/`19:39:39Z`, mais o `#669`. É a maior leva de merges já registrada no acervo para este
repositório: PRs abertos desde o fim de outubro entraram de uma vez, na ordem em que o GitHub os
resolveu, não na ordem do número. O conteúdo dos 40 commits é desempenho e conserto de memória:
comparação AVX2 de páginas de sombra, pool de `shadow::exact()`, admissão de VRAM, barreiras de
aliasing, leitura de página antes do remapeamento, e a porta de `face-relocation` para Wave32.

## Commits novos (40 de 188)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `a296b056` | Walid ben miled | shadow: compare the refresh's pages with the AVX2 routine that already existed | +1/−1 em `shadow.rs`: a cópia do refresh troca `dword_runs(at, held, title, 0)` por `word_runs(at, held, title)`, a comparação larga (AVX2) que já existia. |
| `260e4461` | Walid ben miled | shadow: the same AVX2 compare for the copy-back runs | +1/−1 em `put_changed`: mesma troca, agora nos runs de copy-back (o caminho antigo só era usado quando `runs.len() > 64`). |
| `6beaf03a` | BE29ZZ | perf(gpu): pool and recycle `shadow::exact()` buffers with GPU quarantine | +673/−50 em `shadow.rs`/`descriptor/host.rs`: pool de buffers `exact` com `exact_alloc_size()` (em vez de `next_multiple_of(256)`) e `trim_exact_pool(pressured())` chamado em `let_go_idle`. |
| `7871f8fd` | JARVIX | frame rate: patch the title limiter when the microsecond clock is set | +62/−21 em `run.rs`, `frame.rs`, `victory-loader/src/frame_rate.rs`: `asked_interval_us()` lê `VICTORY_FRAME_INTERVAL_US` (1.000–1.000.000 µs, o launcher usa 1000 sem teto) e o intervalor do título é reescrito para casar — antes um relógio de 1 ms convivia com o limitador de 33,3 ms do título. |
| `48ff43c4` | mikey | fix(gpu): check moved-texture bytes before keeping old slot view (`VICTORY_KEEP_SHOWN=checked`) | +109/−12 em `descriptor/host.rs`: `kept_meanwhile(&old, &view)` substitui `kin(&old,&view).kept(keep_shown())`; a view antiga só é mantida quando os bytes movidos conferem. |
| `fdd2c4af` | shawn | Sweeps behind flights every 15 s while memory is not pressed | +35/−1 em `host.rs`: o intervalo fixo de 1.500 ms passa a `self.sweep_every_ms()` (`VICTORY_SWEEP_EVERY_MS`, 15.000). |
| `dbefb1f3` | shawn | Sweeps: the card counts as pressed at the texture room line, not at 97% of its budget | +11/−4: o teste de pressão da placa usa `resource::room_line` em vez de 97% do orçamento; o comentário mede o custo do critério antigo (~150.000 slots retidos por uma linha de 5 s durante um minuto). |
| `d4d71935` | yujqitm | Port face-relocation Wave32 meets | +905/−32 em 17 arquivos. Entra `Op::VolatileLoad` no bitcode (carga em grupo que o laço de espera precisa repetir, não dobrada com carga anterior), `SLOT_MEET` tratado como slot nosso no pipeline host, contadores `DEFRAG_DISPATCHES`/`DEFRAG_GROUPS`/`DEFRAG_INDIRECT` para o programa `02384a60fda6f2d0` e log no fim do título. A UI (`host/menu.rs`) passa a chamar o item de "FACE RELOCATION AND HEAT HAZE" em vez de "DECAL DEFRAG"; o `VICTORY_LEAVE_OUT` não muda. |
| `a878b767` | yujqitm | Merge latest NVIDIA main into face-relocation port | Merge +3656/−154 em 28 arquivos: integração da `main` na branch da porta, antes do merge final. |
| `d30ce360` | Wiktorxd-1 | perf(gpu): reuse `draw::State` allocations across reset and cache target state sync | +57/−4 em `draw.rs`: `State` reaproveitado entre resets e o sync de estado do alvo passa a ser cacheado. |
| `e4098562` | Wiktorxd-1 | perf(gpu): stack-allocate RTV descriptor handle array in `set_targets` | +26/−10: o array de handles RTV sai do heap e vai para a pilha em `set_targets`. |
| `91cd1172` | BlackBookOfficial | GPU: reclaim unmapped host textures under host memory pressure | +125/−11 em 4 arquivos: sob pressão de memória do host, texturas de host não mapeadas são recuperadas. |
| `a60f2cc8` | BlackBookOfficial | Merge `origin/main` into `perf/host-texture-reclaim` | Merge +186/−44 em 7 arquivos: integração da `main` na branch da recuperação. |
| `ec2fac51` | wike1701 | perf(gpu): skip 1500 ms synchronous full-heap texture pass before bakes when `VICTORY_BAKE_SOURCES` is on | +40/−10: com o switch ligado, o passe síncrono completo do heap antes dos bakes (1.500 ms) é pulado. |
| `f9a889bd` | PsyloZ | Frame generation: the card's limit applies when it is switched off too | +3/−2: o limite de frame rate da placa passa a valer também com a geração de quadros desligada. |
| `ea84c54b` | PsyloZ | Shaders: `VICTORY_NAN_SCRUB=1` ported to this base (off by default) | +39/−2: escrita de shader/imagem cujo valor é NaN/Inf vira 0; o nome entra na chave do cache **só enquanto ligado**, para não invalidar cache feito sem ele. |
| `e2d7854e` | PsyloZ | Reflections: no sky for opaque and transparent rays that found nothing | +99/−15 em 3 arquivos: raio opaco/transparente sem acerto devolve "sem céu" em vez de amostrar o céu — o grão branco no piso. |
| `bf8f3dc0` | Wiktorxd-1 | perf(gpu): pack active `HeapRanges` densely and cut `heap_buffer_pass` overhead | +104/−42: os ranges ativos são empacotados densamente e o passe de heap perde trabalho por buffer. |
| `dad477db` | Kyle Soderlund | Shaders: the console's waterfall over a first-lane table offset is proven by its shape where the per-lane form cannot follow it | +346/−1 em `emit/lower.rs`: prova de forma para o waterfall sobre offset de tabela de primeira lane, quando a forma per-lane não consegue segui-lo. Corpo: passe de decal com 149 barreiras de grupo → 41 e 2,5–4 ms mais curto por frame onde a placa é o limite. |
| `f5bde6b5` | henriazz10 | victory-gpu: unlock write-fault opening by default and hoist `soft_runs` | +28/−13: a abertura de bloco com guarda por falta de escrita deixa de pegar o lock por padrão e `soft_runs` sai do laço. |
| `e1681b6c` | Wiktorxd-1 | fix(ambient,play): scrub NaN/Inf probes in raise and reserve VRAM headroom for multi-FG | +7/−3 em 2 arquivos: sonda NaN/Inf em `raise` e reserva de VRAM para frame generation múltipla. |
| `231a865f` | henriazz10 | perf(gpu): scale texture pass time cap with VRAM and catch-up backlog | +55/−4: o teto de tempo do passe de textura passa a escalar com VRAM e com o atraso de recuperação. |
| `2e855b0f` | Wiktorxd-1 | fix(gpu,shader): port NaN-safe compose clamp and pixel HDR range clamp | +56/−5 em 2 arquivos: clamp de compose à prova de NaN e clamp de faixa HDR no pixel. |
| `01e35e48` | Walking Sim Game | 1440p output: scale the UI like Series S does (menus and HUD 1.5× too large) | +73/−38 em `host.rs`: em 1440p a UI escala como no Series S; menus e HUD estavam 1,5× grandes. |
| `3f4c5bc8` | jhon17parizotto-byte | DLSS: keep upscaling when a driver override shrinks the optimal render size | +67/−4: se o override do driver reduz o tamanho ótimo de render, o upscale continua em vez de ser desligado. |
| `52a4d0e3` | Manley.B | Shaders: a loop retry that still needs 64 lanes leaves widen its blocks | +122/−3 em 2 arquivos: nova tentativa de laço que ainda precisa de 64 lanes deixa os blocos largos. |
| `c7651d1c` | kp | queue: `VICTORY_REMAP_SYNC=1` runs the queues' line before a page-mapping copy (off) | +37/−1: com o switch, a linha das filas roda antes da cópia de mapeamento de página. |
| `f629b525` | Manley.B | Shaders: a test of an LDS exchange inside a loop, through `emit()` | +159 em 2 arquivos: teste de troca por LDS dentro de laço, pelo `emit()`. |
| `145aedeb` | kp | queue: the `remap_sync` note says the source's step also landed flights before the remap (`20315a5`), which this tree lacks | +7: nota de documentação no código dizendo que o passo da origem também pousava voos antes do remapeamento, e que esta árvore não tem esse commit. |
| `1586707f` | kp | gpu: bake draws of written-down lists are translated at the title's call (`VICTORY_THIN_BAKE`, 2 by default) | +303/−27 em 3 arquivos: os draws de listas "finas" passam a ser traduzidos na chamada do título, não depois. |
| `e0db1870` | kp | gpu: the title's barrier groups are read, and `VICTORY_GROUP_WAITS` picks which of them wait for earlier shader writes | +183/−4: os grupos de barreira do título passam a ser lidos e o switch escolhe quais esperam escritas anteriores. |
| `cd02cc3a` | jhon17parizotto-byte | DLSS: cache the raw optimal settings, decide the range fallback per frame | +37/−30: as configurações ótimas cruas ficam em cache; a decisão de queda de faixa é por frame. |
| `e80187fd` | kp | queue: flights that may write pages land before a page-mapping copy remaps them | +78/−12 em 2 arquivos: voos que podem escrever páginas pousam antes de a cópia de mapeamento remapear (`VICTORY_LAND_BEFORE_REMAP=0` desliga). |
| `d8b247d2` | kp | Merge `origin/main` into `port/open-world-slot` | Merge +1195/−61 em 11 arquivos. |
| `275044b0` | Burak Bayraktaroglu | Residency: `VICTORY_WAIT_RESIDENT=textures` waits for textures only | +34/−10: a espera de residência passa a considerar só texturas quando o switch pede. |
| `e29efec1` | henriazz10 | victory-gpu: read soft runs under the guards lock; `FAULT_UNLOCKED` via `toggled!` | +4/−16: `soft_runs` volta para dentro do lock das guardas e `FAULT_UNLOCKED` passa a vir de `toggled!`. |
| `cfbd2bc9` | Manley.B | GPU: heap samplers keep point mips when anisotropic, as static samplers do | +122/−50 em 4 arquivos: sampler de heap anisotrópico preserva os mips de ponto como o sampler estático (porta de Marvisak#2031). |
| `25b3b5ce` | Mit1123 | Fix VRAM admission and movie/FSR3 handling in `victory-gpu` | +1001/−63 em 6 arquivos: admissão de VRAM, locação do filme Bink e FSR3. É o commit de conteúdo do `#669`. |
| `8bcfc259` | Mit1123 | Add files via upload | +28/−3 em `crates/victory-gpu/src/streamline/fsr.rs`: parte do `#669` (FSR). |
| `ca983549` | Mit1123 | Add files via upload | +37/−12 em `crates/victory-hle/src/modules/bink.rs`: parte do `#669` (locação do Bink). Ver Confiança e o `#1444`. |

## Pull requests abertos (16)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#1444` | IMPORTANT: frame generation stays off in the whole game since `#669` (movie gate now opt-in) | +28 em `host/menu.rs` e `streamline.rs`: torna o portão de filme opt-in (`VICTORY_MOVIE_GATE=1`). Corpo: desde `#669` todo Bink renova a locação de filme, então o portão nunca abre e a geração de quadros fica **desligada no jogo inteiro**. | **Regressão introduzida por merge desta janela** — ver Cruzamento. |
| `#1442` | gpu: lock-free refresh checks, single-lock scoped pool, zero-clone `card_dirty` (rebased `#1094`) | +744/−150 em 6 arquivos: epochs atômicos por página, `copied: Box<[AtomicU64]>`, SeqLock em `Shadow::ranged`. | Não; desempenho. |
| `#1441` | Indirect batches: a list lets go of scratch buffers it has not used of late | +23/−1 em `host.rs`: `batch_place` não guarda mais os buffers do gravação mais cheia para sempre. Corpo mede 12.719 buffers / 3,2 GB em 8 min e queda de 11,1 → 14,3 GB contra orçamento de 13,3 GB. | Não catalogado; é retenção de memória. |
| `#1440` | shader: a node test that misses every node asks nothing of title memory | +47/−17 em `emit/intersect.rs`: com `VICTORY_BVH_MISS=1`, `bvh_miss()` não consulta o diretório de memória do título nem anota falta de página. | Não. |
| `#1438` | Thin lists: a state call repeated right after itself is left out (`VICTORY_THIN_COALESCE=1`, off) | +114/−2 em `list/thin.rs`. | Não. |
| `#1437` | GPU: shader cache keyed by `LOOPS_WAVE` and `LDS_FIRST_INIT`; F8/F7 let texture copies go by hand | +144/−22 em 5 arquivos: `VICTORY_LOOPS_WAVE` e `VICTORY_LDS_FIRST_INIT` entram na chave do cache; F8/F7 forçam a varredura de ociosos. | **Classe de `victory-fork` D-02** (chave do cache sem os switches que mudam o código gerado). |
| `#1436` | Credit the texture budget only for reusable pool ranges | +59/−5 em `pool.rs`. | Não. |
| `#1431` | GPU: forward all dimensions of direct mesh dispatches | +43/−24 em `draw.rs`/`list.rs`: o `List6` direto substituía Y e Z por 1 (4×3×2 virava 4×1×1 e gerava geometria com eixo zero). | Não catalogado; comportamento errado com sintoma. |
| `#1426` | Add a fenced D3D12 resource retention probe | +485 em exemplo + doc + script Python. | Não; instrumento. |
| `#1425` | perf(gpu): VRAM DEFAULT sampled-slot marks with async present readback… | +247/−163 em 4 arquivos: `SLOT_SAMPLED` em VRAM, readback assíncrono a cada 30 frames, chave de cache corrigida. | Área de `VIctory` D-02 (chave de cache), sem ser a linha. |
| `#1421` | Shaders: preserve SCC on signed scalar add and subtract | +106/−10: `S_ADD_I32`/`S_SUB_I32` passam a deixar SCC como *overflow* com sinal; antes um `S_CSELECT_B32` posterior caía em `Unsupported`. | **Classe de `VIctory` D-24** (carry/SCC ausente em cadeia de 64 bits) e de `XCL` D-13. |
| `#1418` | (Opt-in, +1 fps) Prepare the next submission while the last one is sent | +643/−65 em 3 arquivos; rebase de `#1066`. | Não. |
| `#1417` | Launcher: the game writes its log itself, not through a PowerShell pipe | +39/−3 em `scripts/play-foxhound.ps1`. Corpo mede escrita de stderr de até 94,7 ms por linha pelo pipe contra 4 ms em arquivo. | Não catalogado; já foi `#169`, reaberto. |
| `#1414` | Avoid unused VRAM slack for oversized COPY-queue transfers | +58/−2 em `host/upq.rs`: aloca a largura pedida em vez de arredondar para potência de dois acima do limite de retenção. Mede 255 MiB a menos pedidos. | Não. |
| `#1413` | BVH trace: a summary every 600 frames of copies made from stale sizes | +92/−2 em `memory.rs` + doc. | Não; diagnóstico de `#1412`. |
| `#1411` | Reduce memory use on 8 GiB GPUs | +47/−24 em 5 arquivos: residência de mip sob demanda automática até 8 GiB, headroom de render target de 3 → 2,5 GiB, pool de staging ocioso 512 → 256 MiB. | Não. |

## Pull requests mesclados (70)

Todos em `main`; 69 em `19:39:38Z`–`19:39:39Z`, nenhum com merge anterior na janela.

| # | Título | Merge | Hora |
|---|---|---|---|
| `#686` | GPU: a texture read back again after its memory is reused is re-registered (porta de fxceless#1376) | `dc5b8db2` | 19:39:38Z |
| `#732` | Docs: troubleshoot a black screen after shader precompilation | `7de0eb16` | 19:39:38Z |
| `#787` | GPU: fix D3D12 debug-layer state/type errors in the ambient stand-ins | `075d08a5` | 19:39:38Z |
| `#797` | perf(gpu): reduce TextureQueue lock hold time, TELL fallbacks, and zero-work locks | `c0fb0be1` | 19:39:38Z |
| `#801` | victory-gpu: stall-free per-draw zero-alloc and COM fast paths (2,74×) | `7ac8d7b6` | 19:39:38Z |
| `#803` | Memory line: tell dead render-target copies from held ones (#791) | `0e1e52cb` | 19:39:38Z |
| `#816` | Texture and staging blocks made with the pool's lock let go | `c3b4571f` | 19:39:38Z |
| `#851` | Add opt-in neutral probe light workaround for false red/blue flashes | `017f3f3c` | 19:39:38Z |
| `#852` | Add optional scene-only gray shadow lift before UI composition | `4bad34f7` | 19:39:38Z |
| `#865` | Shaders: emit waveGetLaneIndex in the entry block for console_lane and thread_id | `188c3bb3` | 19:39:38Z |
| `#892` | Texture read-back: the ocean's height map in SW_64KB_R_X is tiled for each console | `a9567c18` | 19:39:38Z |
| `#902` | Texture layouts: mips in the tail report the surface's swizzle mode | `24848b85` | 19:39:38Z |
| `#903` | Texture layouts: refuse the swizzle modes GFX10 does not allow | `e7e940c3` | 19:39:38Z |
| `#905` | GPU: a blocking fence wait waits until the value is reached | `81b36533` | 19:39:38Z |
| `#912` | DirectStorage: EnqueueSignal, the error calls, Query, the legacy CreateQueue and QueryInterface | `4be33a33` | 19:39:38Z |
| `#913` | HLE: the blocking XGameSave calls, and XStore's product and licence calls through the block | `dc6f7216` | 19:39:38Z |
| `#932` | Texture layouts: every pipe and bank XOR mode is addressed, on both consoles | `4fd96c18` | 19:39:38Z |
| `#938` | Faces with only eyes and teeth: the face programs are exempt from VICTORY_LDS_BOUNDS | `e41744e8` | 19:39:38Z |
| `#949` | Add an opt-in Wave32 path for the water portal compute shader | `e09f44a7` | 19:39:38Z |
| `#958` | F1 menu: THIN LISTS without "HEADS MAY BE MISSING" | `0b4805a0` | 19:39:38Z |
| `#991` | Upload and shared buffers cut from blocks, not each an allocation of its own | `8b0a9e7c` | 19:39:38Z |
| `#999` | fix(gpu): only emit D3D12 aliasing barriers on pooled placed textures | `ad000575` | 19:39:38Z |
| `#1016` | fix(formats): reject block-compressed 1D textures | `facd4b0d` | 19:39:38Z |
| `#1074` | Textures picked by index: shaders mark the slots they sample (off by default) | `67059484` | 19:39:38Z |
| `#1093` | cores: place dual-CCD V-Cache CPUs on CCD0 and isolate victory-submit on a dedicated core | `6da8e376` | 19:39:38Z |
| `#1107` | Test: the water's GenerateTiles tile split on a host of 32-lane waves | `e362226e` | 19:39:38Z |
| `#1115` | Series S picture 640x360 (DLSS ultra performance), and a driver DLSS override | `d619bb2a` | 19:39:38Z |
| `#1122` | Indirect light stand-in: VICTORY_AMBIENT_ASIDE=1 makes its passes on a thread of ours | `8dc1ed0f` | 19:39:38Z |
| `#1125` | Pipelines: VICTORY_PIPELINE_NOW_FIRST=1 makes a requested pipeline a draw of this frame | `18f7c8bb` | 19:39:38Z |
| `#1134` | perf(gpu): lock-free has_pending fast path in Shadow::nothing_new and writes_pending | `8462e8d5` | 19:39:38Z |
| `#1145` | Slot eviction takes textures picked by index that no shader sampled (draft, on `#1074`) | `f485bb92` | 19:39:38Z |
| `#1160` | Clippy: green on main again (the four findings since 9b712a6) | `b544b434` | 19:39:38Z |
| `#1179` | Fix green/black textures on 8 GB GPUs (target reserve settle, slot eviction, neutral stand-in) | `20c79c6f` | 19:39:38Z |
| `#1183` | GPU: small unordered-access textures get their host copies with their views | `3f3ed855` | 19:39:38Z |
| `#1197` | GPU: mesh vertex blocks cut off at the end of a 4 MiB window | `f2217874` | 19:39:38Z |
| `#1259` | perf(formats): reduce mip layout heap allocations | `0445761b` | 19:39:38Z |
| `#1264` | GPU: distant buildings black: small textures packed back to back made one another's slots null | `b2a0f996` | 19:39:38Z |
| `#1299` | Series S without DLSS: the title's own TAA in place of its FSR4 network (+16% numa RTX 3060) | `f8b86d39` | 19:39:38Z |
| `#1400` | perf(shadow): batch card.dirty in merge_under_writes and binary-search skip in land_card | `f2784d61` | 19:39:38Z |
| `#145` | shadow: use the existing AVX2 compare for the refresh and copy-back runs | `d9167f67` | 19:39:39Z |
| `#181` | perf(gpu): pool and recycle shadow::exact() buffers with GPU quarantine | `78c9ec38` | 19:39:39Z |
| `#222` | fix(shader): calculateLOD array coords, split wave64 masks, one interpolation mode per row | `f757138f` | 19:39:39Z |
| `#243` | fix(gpu): a dispatch waits for its compute pipeline until it is made | `17612c32` | 19:39:39Z |
| `#257` | fix(gpu): failed swap-chain creation and resize are retried once a second | `41c1805d` | 19:39:39Z |
| `#269` | frame rate: patch the title limiter when the microsecond clock is set | `9e710ab5` | 19:39:39Z |
| `#280` | fix(gpu): verify moved-texture bytes before keeping old slot view | `da59eee5` | 19:39:39Z |
| `#340` | Sweeps behind flights every 15 s while memory is not pressed | `e6cf4008` | 19:39:39Z |
| `#378` | Port face-relocation Wave32 per-wave meetings from cool_fox | `dea9857a` | 19:39:39Z |
| `#390` | draw: reuse State allocations across reset, cache target state sync, and stack-allocate RTVs | `59c0f9ee` | 19:39:39Z |
| `#394` | GPU: reclaim unmapped host textures under host memory pressure | `d700a154` | 19:39:39Z |
| `#423` | perf(gpu): skip 1500 ms synchronous full-heap texture pass before bakes | `d5796748` | 19:39:39Z |
| `#428` | Reflections: no white grain on floors; frame gen limit when switched off; NaN scrub port | `4f7ba21d` | 19:39:39Z |
| `#448` | draw: pack active HeapRanges densely and cut heap_buffer_pass overhead | `aa59a821` | 19:39:39Z |
| `#458` | Shaders: waterfall over a first-lane table offset proven by its shape (149 → 41 barreiras) | `039c833a` | 19:39:39Z |
| `#516` | victory-gpu: open write-faulted guarded blocks without the guards' lock by default | `8d9f6f3b` | 19:39:39Z |
| `#521` | ambient,play: scrub NaN/Inf probes in raise and reserve VRAM headroom for multi-FG | `3a96d4de` | 19:39:39Z |
| `#532` | victory-gpu: let the texture pass spend more of a frame on cards over 12 GB | `dcc09b0c` | 19:39:39Z |
| `#534` | gpu,shader: port NaN-safe compose clamp and pixel HDR range clamp | `8f136ed7` | 19:39:39Z |
| `#541` | 1440p Native UI Scaling Fix | `f68597bb` | 19:39:39Z |
| `#558` | DLSS: keep upscaling when a driver override shrinks the optimal render size | `3297f192` | 19:39:39Z |
| `#620` | gpu: bake draws translated at the title's call and VICTORY_GROUP_WAITS | `fa89296f` | 19:39:39Z |
| `#631` | queue: flights that may write pages land before a page-mapping copy remaps them | `1d9b492f` | 19:39:39Z |
| `#654` | Residency: VICTORY_WAIT_RESIDENT=textures waits for textures only | `b0b2d7fc` | 19:39:39Z |
| `#656` | GPU: heap samplers keep point mips when anisotropic (porta de Marvisak#2031) | `0c027b0c` | 19:39:39Z |
| `#669` | Fix black faces/objects VRAM admission, Bink movie lease, FSR3 handling, and clzero stub reachability | `7627be14` | 19:39:39Z |
| `#697` | Write watch: a submission's askings hold only the pages they ask about | `e56b61d6` | 19:39:39Z |
| `#703` | Pipelines: the heads' blend-shape map is made when its pipeline is created | `79fa2ae4` | 19:39:39Z |
| `#712` | docs: the render-target reserve on a 4 GB card, and two causes of a black cutscene | `acb46aaf` | 19:39:39Z |
| `#740` | Card steps: serve constant fills behind placed copies from destination shadow | `540cd967` | 19:39:39Z |
| `#766` | docs: what was learned on an RTX 5090 D | `0bc2438a` | 19:39:39Z |

Comparação com o que o PR prometia: para os PRs cujo commit de conteúdo caiu nos 40 documentados
(`#145`→`a296b056`/`260e4461`, `#181`→`6beaf03a`, `#269`→`7871f8fd`, `#280`→`48ff43c4`,
`#340`→`fdd2c4af`, `#378`→`d4d71935`, `#390`→`d30ce360`/`e4098562`, `#394`→`91cd1172`,
`#423`→`ec2fac51`, `#428`→`f9a889bd`/`ea84c54b`/`e2d7854e`, `#448`→`bf8f3dc0`,
`#458`→`dad477db`, `#516`→`f5bde6b5`, `#521`→`e1681b6c`, `#532`→`231a865f`,
`#534`→`2e855b0f`, `#541`→`01e35e48`, `#558`→`3f4c5bc8`, `#620`→`1586707f`/`e0db1870`,
`#631`→`e80187fd`, `#654`→`275044b0`, `#656`→`cfbd2bc9`, `#669`→`25b3b5ce`/`8bcfc259`/`ca983549`)
o diff corresponde ao título e ao corpo. Nos demais, o título e o hash do merge foram conferidos e o
conteúdo **não** foi lido nesta execução.

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum dos 188 hashes de commit da janela casa com os 270 tokens de
  `catalogo/defeitos.csv` (conferido por prefixo de 7 caracteres). Os 70 hashes de merge **não** foram
  varridos contra o catálogo — foram lidos por título e por área. O repositório não tem linhas
  próprias no catálogo: as linhas de `VIctory` são do fork `Marvisak/VIctory`.
- **Por classe, sem fechar linha:** o PR aberto `#1437` acrescenta `VICTORY_LOOPS_WAVE` e
  `VICTORY_LDS_FIRST_INIT` à chave do cache de shader — é exatamente a classe de **`victory-fork`
  D-02** ("chave do cache de shader não incluía os switches de wave"), reaberta neste fork por dois
  switches; o PR aberto `#1421` devolve SCC a `S_ADD_I32`/`S_SUB_I32`, classe de **`VIctory` D-24** e
  de **`XCL` D-13**; o `#458` (mesclado, `039c833a`) e o `dad477db` mexem no waterfall de primeira
  lane, área de **`VIctory` D-06** (descritor lido de `v_readfirstlane_b32` tratado como per-lane em
  qualquer lugar).
- **Abre defeito novo?** **Sim, e é o achado da hora.** O merge `#669` (`7627be14`, 19:39:39Z) toca
  `crates/victory-hle/src/modules/bink.rs` (`ca983549`, +37/−12) e `#1444` — aberto às 20:08Z,
  dez minutos depois do merge — afirma que, desde ele, **toda chamada Bink renova a locação de filme**
  e o portão de filme passa a segurar todo present, o que desliga a geração de quadros (DLSS FG e
  FSR 3 FG) no jogo inteiro. O diff do `#669` confirma que o arquivo do Bink mudou; o efeito em
  runtime é alegação do autor do `#1444` e **não foi reproduzido aqui**. Fica como candidato a linha
  do catálogo, não como linha.

## Confiança

- **Verificado por diff:** os 40 commits (arquivos, adições/remoções e hunks), os 16 PRs abertos
  (corpo, arquivos e contagem) e o vínculo `#669` → `25b3b5ce`/`8bcfc259`/`ca983549` (a API do PR
  devolve os quatro commits e o `merge_commit_sha` `7627be14`).
- **Verificado por API:** 70 merges na janela (`merged_at` > `2026-11-28T19:01:28Z`), todos com
  `merge_commit_sha`; `compare 32ecacfa...923e38cc` = `ahead 188`, `behind 0`.
- **NÃO VERIFICADO:** 148 dos 188 commits (o teto de 40 corta a faixa; o cursor fica em `ca983549`);
  o conteúdo dos 58 PRs mesclados que não mapeiam para os 40 documentados; o efeito em runtime do
  `#1444` (o portão de filme sob Bink contínuo) — é alegação do PR; os números de desempenho citados
  (`2,74×`, `+16%`, `149 → 41` barreiras) são do corpo dos PRs, não medidos aqui; nenhum dos 16 PRs
  abertos foi executado.
- **Título:** o `#1444` se chama, literalmente, "IMPORTANT, needs urgent attention: …". Reproduzi o
  começo do título; o restante está parafraseado no cabeçalho da tabela.
