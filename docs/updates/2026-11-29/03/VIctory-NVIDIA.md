# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 03:00

## Resumo

O repositório não para de acumular: **404 commits** à frente do cursor `ca983549`, dos quais 145 não tinham
documento. Foram documentados os **40 primeiros sem documento** (o teto), até `0b8b6a19`. A janela tem 36
PRs mesclados, em dois lotes: **31 entre `00:24:47Z` e `00:24:48Z`** e **5 entre `02:13:35Z` e `02:13:36Z`**.

O conteúdo é a frente de memória de vídeo e o tradutor: marcação de slots amostrados por índice para a
evicção passar a poder soltar textura (`a410fd0f`, `f3b7e624`), o pool de buffers de cópia das listas
(`924911fb`, já documentado na hora anterior), aliasing de página física para alvos transitórios
(`6ba7fa82`), o pool de reserva de alvos que fazia 8 GB verdes/pretos (`c9c53541`), janelas de 4 MiB que
liam 2 MiB além (`906f6565`, `bfb37497`), a máscara de amostra de console que o slot 142 ignorava
(`0938dd9b`) e o `VICTORY_SAMPLED`/`SLOT_SAMPLED` novo no tradutor.

## Commits novos (40 de 145 sem documento na janela; 404 no total)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `1389a41f` | 101Leafy | Pipelines: VICTORY_PIPELINE_NOW_FIRST=1 makes a requested pipeline a draw of this frame or the last asked for before older requests | +31/−2 em `pipeline/make.rs`: `Pending` ganha `asked_frame: AtomicU64` (o último frame do título que pediu o pipeline e não o achou pronto), e o desempate passa a favorecer esse frame. |
| `a410fd0f` | psttt432454 | Textures picked by index: shaders mark the slots they sample (VICTORY_SAMPLED_MARKS=1, off by default) | +388/−13 em 10 arquivos. Módulo novo `crates/victory-gpu/src/sampled.rs` (227 linhas): o tradutor emite, por leitura/amostragem de textura vinda do heap, um bit no UAV de raiz `SLOT_SAMPLED = 251` (um bit por slot, `SAMPLED_MARKS` dwords cobrindo 2^22 slots); `descriptor::evictable_slots` devolve um quarto resultado com as texturas que nenhum shader marcou, e `slot_evict` só **conta** quantas poderia soltar — nada muda por padrão. |
| `843f9de6` | GRG-DA | Watch: a late lock-free fault no longer undoes the guard taken since | +75/−3 em `watch.rs`: `Opened` ganha `took: bool` — falso quando outro fault abriu o bloco e foi assentado no meio do caminho —, e a abertura enfileirada deixa de derrubar a guarda mais nova. |
| `694b97db` | GRG-DA | Watch: cover the TOLD path in the late-fault regression test | +18/−5: o teste de regressão enfileirava entrada sem `others`, então o ramo `TOLD.clear(other)` do conserto nunca rodava; agora a entrada diz a outra view como escrita e o teste confere as notas de guarda das duas. |
| `3826f89f` | ghptc | GPU: retain immutable SRVs for each depth-plane twin | +112/−87 em `host.rs`/`resource.rs`: o anel global de 256 `PLANE_VIEWS` podia dar a volta durante a gravação — até dentro de uma única textura em array — e draws gravados antes viam a camada errada. `Twin` ganha `plane_views` (heap sombreado por twin, um SRV por `(slice, mip)`), e a gravação retém o twin até o `reset`. |
| `d8dd7d81` | bentsignal | Sweeps: the card counts as pressed when the texture pass finds no room (VICTORY_SWEEP_PRESS_BY_ROOM) | +17/−3 em `host.rs`: o teste de "pressionado" comparava o uso do cartão com a linha de textura e esquecia o que o passo guarda para alvos e cópias; passa a perguntar como o passo de textura pergunta (`resource::room`), porque antes dizia "não pressionado" por segundos enquanto todo passo segurava textura. |
| `9d247769` | grosterr | Test: the water's GenerateTiles tile split on a host of 32-lane waves (ignored, on the card) | +364: `emit/water_tiles_tests.rs` (362 linhas) reproduz o `water_shading:CS_TransmissionVolumetrics_GenerateTiles` (`1aa247ed3653b616`) como programa wave64 pequeno, com duas listas appendadas por atômico (`s_ff1`/`s_bcnt1` de EXEC, `v_readfirstlane`, `v_mbcnt`), a segunda crescendo do fim; roda na placa e é `#[ignore]`. |
| `2396eda7` | adwen-007 | perf(gpu): lock-free has_pending fast path in Shadow::nothing_new and writes_pending | +13/−3 em `shadow.rs`: `has_pending: AtomicBool` espelha `!pending.is_empty()` sob o lock de `pending`, para `nothing_new`/`writes_pending` não pegarem o mutex quando não há nada. |
| `f3b7e624` | psttt432454 | Slot eviction takes textures picked by index that no shader sampled (VICTORY_SAMPLED_EVICT=1, off by default) | +156/−24 em `descriptor.rs`, `descriptor/host.rs` e `sampled.rs`: com `VICTORY_SAMPLED_EVICT=1` **e** as marcas ligadas, a evicção solta as texturas que slots por índice mostram quando nenhum shader marcou nenhum slot delas desde o `cutoff`, desde que os outros slots sejam reconstruíveis por um draw; os slots por índice voltam à fila assim que um shader os lê (`sampled::evicted`). |
| `6ba7fa82` | mikael-jarvinen | gpu: physical-page transient RT aliasing, lazy depth-UAV twins, and unmapped RT reclamation | +819/−40: `crates/victory-gpu/src/alias_rt.rs` novo (490 linhas) implementa aliasing por página física de alvos transitórios, profundidade e UAV (`VICTORY_ALIAS_TARGETS=1`), mais twins de profundidade-UAV preguiçosos e devolução de RT desmapeado; `resource.rs` (+174/−36), `host.rs` (+109/−4) e `inplace.rs` (+44) acompanham. |
| `e7d8150d` | trustno1-coder | README: RTX 20 and 30 cards get DLSS multi frame generation through MFG Unlocker | +9/−6: tabela de geração de quadros passa a atribuir DLSS MFG a RTX 20/30 via MFG Unlocker, marcado como mod de terceiro. Só documentação. |
| `4715a428` | ItsMK1 | Mouse and keyboard controls (ItsMK1/VIctory-MnK-patches) | +332: `crates/victory-hle/src/modules/mnk.rs` (288 linhas) mapeia teclado e mouse no pad, com `bindings.ini` (25 linhas) de modelo; `gameinput.rs` (+11) e `lifecycle.rs` (+8) religam os módulos quando `VICTORY_MNK_BINDINGS` está posto. |
| `2a66ef1b` | trustno1-coder | F1: MOUSE AND KEYBOARD on or off | +17: `apps/victory/src/play.rs` grava o `bindings.ini` padrão em `%LOCALAPPDATA%\victory` na primeira vez e inicia o jogo com ele; `host/menu.rs` ganha a linha no F1. |
| `20a62744` | T1bolus | Clippy: the fixtures return the lower call, not its let binding | +10/−6 em 4 arquivos: os fixtures devolvem a chamada `lower(...)` e não o `let` que a segura, para o Clippy parar de reclamar. |
| `1788f111` | CowboyBingus | fix(gpu): builder compacted sizes reach the title's copies (VICTORY_BVH_SIZE_COPY=1, off by default) | +112/−5 em 6 arquivos (`host/place.rs` +56, `queue.rs` +26, `memory.rs` +18, `shadow.rs` +6, `list.rs` +5): com o switch, uma cópia de até 64 bytes da página onde os programas de tamanho do builder escrevem — ou da cópia de host em que shaders escrevem — é servida com o tamanho compactado, em vez de o título ler a página crua. |
| `f4608f0c` | trustno1-coder | F1 frees the mouse, and sets mouse and keyboard bindings | +338/−26: `host/menu.rs` (+293) solta o cursor (seta livre, teclas do menu não vão ao jogo) enquanto o F1 está aberto, e `mnk.rs` (+37/−17) aceita mudança de binding pelo menu. |
| `9ce3cf9e` | trustno1-coder | Spam workflow: scam download posts removed automatically | +80: `.github/workflows/spam.yml` pontua issues/comentários pelos padrões de "GTA 6 PC port download", mediafire "crash fix" e "no viruses, just works"; 3 ou mais pontos remove; dono, membros e colaboradores nunca são tocados. |
| `c9c53541` | EduardoMFOliveira | Fix green/black textures on 8 GB GPUs (target reserve settle, slot eviction, neutral stand-in) | +32/−18: o limiar de `targets_kept()` desce de `most/2` (1.536 MB) para `(most/4).min(1 GiB)` (768 MB), então footprints de 1.185–1.450 MB de 8 GB/Series S/DLSS assentam em vez de prender 1,6–1,9 GB para sempre; `slot_evict()` passa a comparar os limiares com `room_line(budget)` já descontando `texture_room()`; `HostHeap::slots_showing()` confere `tabled_out() && tabled_stamp(i) != 0` em vez de `tabled_lately()`. |
| `cfa18bfb` | seabed-dev | GPU: small unordered-access textures get their host copies with their views (the terrain's page table) | +100: `descriptor.rs` e `resource.rs` passam a criar a cópia de host de textura pequena escrita por UAV quando a view é registrada, não quando alguém "nomeia" a textura — o programa do título pode receber a view de escrita e a de leitura do heap sem nunca nomear o recurso. |
| `43a998a8` | eleboucher | victory-gpu: arenas and windows on the card leave the texture queue's room, and the arenas line says card against shared memory | +71/−16: `memory.rs` e `resource.rs` descontam arenas e janelas do espaço da fila de texturas, e a linha de arenas passa a comparar cartão com memória compartilhada. |
| `11cb2ddc` | eleboucher | Windows keep their fifth of the budget free as well as the texture line | +3/−1 em `shadow.rs::window_room_for`: a janela também respeita o quinto do orçamento que a linha de textura já reservava. |
| `906f6565` | CristianCiubancan | GPU: a view without a length reads 2 MiB past its 4 MiB window | +93/−17 em `shadow.rs`: o título liga o bloco de vértices de cada mesh como view de raiz **sem comprimento**, e o console lê até onde o programa for; a janela por trás terminava na célula de 4 MiB e a leitura ia 2 MiB além. `unsized_window` passa a somar o alcance. |
| `bfb37497` | CristianCiubancan | GPU: every ask inside a cell names the cell's one long window | +26/−2: com o alcance, um pedido sem comprimento nomeava janela de 6 MiB enquanto um pedido com comprimento na mesma célula nomeava a de 4 MiB — duas cópias da mesma memória. Agora todo pedido da célula usa a janela longa única. |
| `9e8af3e8` | Damokles2 | perf(formats): avoid mip layout scratch allocations | +54/−3 em `victory-formats/src/texture.rs`: o cálculo de layout de mip deixa de alocar rascunho por nível (bpe/align calculados uma vez). |
| `71add4c9` | CristianCiubancan | GPU: small textures back to back do not make one another stale | +65/−1 em `descriptor/host.rs`: uma view posicionada marcava como obsoleta toda view mais velha cuja memória começasse a menos de 4 KiB — e o título empacota tabelas de cor de 256 bytes, dezesseis por bloco de 4 KiB. A regra passa a considerar o bloco das menores mips. |
| `5a9a51f6` | — | Series S without DLSS: the title's own temporal pass in place of its FSR4 network (VICTORY_RENDERER_TEMPORAL=1) | +41: `apps/victory/src/native_1440p.rs` (+30) e `run.rs` (+11) fazem a Series S, sem DLSS, passar pelo caminho FidelityFX do próprio título (renderer 7) em vez da rede FSR4 da build, atrás de `VICTORY_RENDERER_TEMPORAL=1`. |
| `99ddfad3` | — | Merge latest NVIDIA main into face-relocation port | +830/−14: merge de `main` no ramo do porte de face relocation; o diff é o que a `main` já tinha (workflows de spam/game-requests, `bindings.ini`, `mnk.rs`, `menu.rs`), não trabalho novo. |
| `3870d51b` | trustno1-coder | Fix Clippy warnings in Windows builds | +5/−6 em 4 arquivos: ajustes de `clippy` (descritor, shadow, gameinput, emit). |
| `79c5712d` | — | Keep depth buffer active in bounds test | +4/−3 em `pipeline/host.rs`: o teste de limites mantém o depth buffer ativo. |
| `4f60fbd8` | — | Allow root bindings template in asset policy | +9/−1 em `xtask/src/policy.rs`: a política de assets passa a aceitar o template de bindings de raiz. |
| `041d0ee6` | — | gpu: parallelize send::take copies with scatter, lock-free Card::before OnceLock, and prelude/make_waiting fast paths | +224/−42: `host/send.rs` (+128) paraleliza as cópias de `take` com scatter e guarda o endereço de GPU no `Memory { gpu }`; `Card::before` vira `OnceLock`; `host.rs` (+27/−10) e `shadow.rs` (+54/−19) ganham caminhos rápidos para prelude/`make_waiting`. |
| `8c062df3` | — | gpu: write-back L0 HostList scratch buffers for V-Cache fills and zero-COM Chunk.gpu cache | +118/−14: `host.rs` (+108) faz write-back dos buffers de rascunho L0 das listas de host para preenchimentos de V-Cache, e `send.rs` (+10) zera o cache de `Chunk.gpu`. |
| `225cba4e` | — | perf(shadow): batch card.dirty in merge_under_writes and binary-search skip in land_card | +175/−45 em `shadow.rs`: `card.dirty` é agrupado em `merge_under_writes` e `land_card` faz busca binária para pular. |
| `38fd3d93` | — | gpu: harden write-back fallback/pool scope, add mapped() barrier, opt-in VICTORY_SCRATCH_WB, and review polish | +103/−59: endurece o escopo de fallback/pool do write-back, adiciona barreira `mapped()`, `VICTORY_SCRATCH_WB` como opção e ajustes de revisão. |
| `fb798971` | — | Pool: the upload and shared buffers of #991 taken with #816's take_from | +1/−1 em `pool.rs`: resolve o conflito entre os dois PRs por `take_from`. |
| `d06e62a1` | — | Pool: #999's is_pooled beside main's reclaim key, under one name | +1/−4 em `pool.rs`: unifica `is_pooled` de um lado com a chave de reclaim do outro. |
| `f67a4539` | trustno1-coder | Merge pull request #1392 | +341/−55: o merge traz o pool por classe de tamanho para as cópias de lista (`HostList::upload`), `HAS_MADE_LATE` atômico em `descriptor.rs` e `has_prelude_uploads` em `host.rs`. |
| `0938dd9b` | — | Sample mask: masked draws discard the pixels OMSetSampleMaskX leaves out | +419/−14: `OMSetSampleMaskX` (slot 142 da lista nova) era ignorado, então os dois níveis de LOD que o título desenha com máscaras 2×2 complementares pintavam todos os pixels. O diff guarda `sample_mask: Option<u64>` no estado do draw, cria um shader de pixel gêmeo (cache separado via `with_pixel_mask`) que descarta por bit de amostra 0, e publica `USER_PIXEL_MASK = 0x108` na user data. |
| `1f6fa783` | trustno1-coder | Shaders: a volatile load is never hoisted out of a loop | +2/−1 em `emit/bitcode/opt.rs`: `Op::VolatileLoad(_)` entra na lista do que não é especulável, ao lado de `Store`/`AtomicRmw`/`CmpXchg`/`Phi` — o passe de invariantes de laço do #42 casava todas as ops menos essa. |
| `0b8b6a19` | trustno1-coder | Host lists: a pooled upload chunk made fresh carries its GPU address | +5/−1 em `host.rs`: o chunk novo do pool de upload era montado sem `gpu`; agora lê `GetGPUVirtualAddress()` na criação. É o 40º documento e o novo cursor. |

## Pull requests abertos (50 lidos)

A janela devolve 50 PRs com números de `#1831` a `#1923`, **todos acima do cursor `#1444`**; como o menor
número da janela é muito maior que o cursor, o total real é ≥ 50 e não está provado abaixo de `#1831`.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#1923` | victory warm: each pipeline without a host pipeline is told, with why (#1881) | Diz quais pipelines não foram feitos e por quê, em vez de só a contagem. | Não. |
| `#1921` | victory warm: a number the pipelines' file does not hold is told as not made | `known::make` pulava número ausente do `known-pipelines.bin` em silêncio. | Não. |
| `#1920` | Shaders: a test for LDS accesses outside the program's shared memory | Teste que faltava para `VICTORY_LDS_BOUNDS` (já no `main` desde `64d4931`). | Não. |
| `#1913` | perf(gpu,hle): carve dedicated P-core for submit thread on hybrid CPUs and remove MnK smoothing/deadzone step | `keep_submit_core()` passa a valer em CPU híbrida Intel, não só em AMD dual-CCD. | Não. |
| `#1912` | Bake: settle the flights in the air before a decoration bake reads title memory (VICTORY_BAKE_SETTLE) | Com `VICTORY_PLACED_READS`/`ORDER`, o passe que lê constantes na CPU podia ler antes dos voos pousarem. | Área de cópia assíncrona, sem hash. |
| `#1911` | Launcher: the Series S profile keeps 1,536 MB for render targets, not 3,072 | Perfil Series S reserva menos para alvos não feitos. | Não. |
| `#1909` | Textures: skip unchanged linear plane uploads and lockless-first plane reads (VICTORY_PLANE_SAME, VICTORY_PLANE_PIN) | Porte de `4349ab56` do `readmet3xt-lab/foxhound`. | Não. |
| `#1908` | Watch: avoid VirtualQuery in write-fault waits using OPEN_DONE (VICTORY_FAULT_ASK) | Porte do mesmo commit; tira `VirtualQuery` do caminho de espera de fault. | Não. |
| `#1904` | GPU: preserve pixel masks when linking oversized mesh shaders | A religação de mesh grande perdia o estado de máscara de amostra do pixel gêmeo. | Regressão de área; sem hash. |
| `#1903` | Build: export D3D12SDKVersion and D3D12SDKPath from GNU targets | Os `/EXPORT` e `/DELAYLOAD` só existiam para MSVC. | Não. |
| `#1901` | Keep explicitly empty shader settings separate from unset defaults in cache | Impressão digital do tradutor ganha byte de presença: vazio ≠ não definido (`#1896`). | Não. |
| `#1897` | Make every shader first on a new version's first start, and go by whether MFG Unlocker loaded | Três sinais do launcher que não significavam o que pareciam. | Não. |
| `#1894` | document final stabilization validation | +6.613/−171 em 89 arquivos; corpo vazio. Não dá para dizer o que propõe pelo corpo — só pelo título, "validação final de estabilização". | Não verificado. |
| `#1892` | A mods folder: load every DLL in %LOCALAPPDATA%\victory\mods before the title runs | Caminho de entrada para mods que não se disfarça de DLL de sistema. | Não. |
| `#1890` | Join adjacent D3D12 barrier calls | Draft; `VICTORY_JOIN_BARRIERS=1` agrupa barreiras adjacentes. | Não. |
| `#1888` | GPU: guard real VRAM budget margin in room() (VICTORY_ROOM_REAL, from FoxHound v0.8) | Reserva 256 MiB no `room()`; porte de FoxHound. | Não. |
| `#1887` | gpu: track physical-page ownership for alias_rt D3D12 aliasing barriers | Conserta barreira de aliasing emitida em excesso pelo `6ba7fa8`. | Corrige área de `6ba7fa82`. |
| `#1886` | Reject zero workers in translate and shaders | `--jobs 0` dava execução vazia com sucesso. | Não. |
| `#1879` | Shaders: Read uncompressed native records for embedded text shaders | Três programas de texto em registros `FSSM` comprimidos… não: **não comprimidos** (XDAT `0x0c`) não traduziam. | Não. |
| `#1878` | memory: keep a packed structure's pages when another one replaces it at the same address | Com RT ligado, dirigir rápido na cidade caía para 0,3–2 fps por até 60 s. | Área de estruturas em memória do título. |
| `#1877` | Draw: a held slot does not walk the pages first (part of #1521) | `mapped_bytes()` varria a textura inteira antes de perguntar se o cartão tem espaço. | Não. |
| `#1876` | mnk: recover from a poisoned mouse lock, and retry bindings that failed to load | Dois modos de o mouse/teclado morrerem até o fim da execução. | Não. |
| `#1874` | Avoid one-off threads for singleton shader inputs | `victory shaders`/preload criavam worker e davam join imediato para arquivo de um contêiner. | Não. |
| `#1872` | Run: a known build's missing game files are named before it runs (#421: +0x3e42541) | O crash `0x80000003` em `+0x3e42541` vem de `data\ttdb` de outro empacotamento; o PR nomeia o arquivo faltante. | Não. |
| `#1870` | The screen: a display request held for the whole run (a pad never counts as input) | Timer de atividade do host não vê o pad sintético e o Windows apagava a tela. | Não. |
| `#1869` | Launcher: warm used pipelines with the active play profile | `-WarmUsed` no `play-foxhound.ps1`. | Não. |
| `#1866` | Shaders: mesh groups in whole console waves, mesh loop limits through the loop's exit, 16-bit writes over registers the host lacks | Três casos achados pelo oráculo de shader, cada um compilado pelo DXC de console e comparado na placa. | Não. |
| `#1857` | cores: lower victory-list priority on V-Cache CCD and move ahead workers off CCD0 | Contenção no CCD0 de Ryzen 9950X3D. | Não. |
| `#1856` | hle: downgrade refused-DLL log from WARN to INFO | Item 5 de #1798. | Não. |
| `#1855` | Shaders: the host LDS wait cap uses checked_div, so clippy's manual_checked_ops no longer stops the check | O job de check falha no `main` em `lower.rs:2303`. | Não. |
| `#1854` | Fresh tables: a table refused dynamic slots reads a run another list made this frame (VICTORY_SAME_TABLES=1) | Desenho era descartado quando não havia slot dinâmico. | Não. |
| `#1853` | Watch: descriptor heap blocks open by 4 KiB part on a write fault (VICTORY_GUARD_PARTS) | Abre só a parte de 4 KiB que faltou. | Não. |
| `#1852` | Barriers: VICTORY_UAV_FOLD=1 folds a call's UAV barriers into one on every resource | Funde barreiras de UAV por chamada e as descarta quando nada escreve. | Não. |
| `#1851` | Waits: VICTORY_WAIT_SHARE=1 leaves out a title full wait when only bindings were made since the last one | Espera cheia redundante. | Não. |
| `#1850` | Residency: VICTORY_RESIDENT_LATER=1 asks new memory resident with EnqueueMakeResident | Tira o paginamento do thread que cria a memória. | Não. |
| `#1849` | Late fills: with VICTORY_TEAM_FAST=1, fills that only wait for flights are made behind a queue fence | Preenchimento de upload em thread própria. | Não. |
| `#1848` | Constant views: VICTORY_CBV_ONCE=1 gives views of the same bytes one copy until the list next writes title memory | Uma cópia por conjunto de bytes em vez de uma por view. | Não. |
| `#1847` | Device: methods 0x1c8/0x218 log their loose parts and metadata, VICTORY_LOOSE_PIPELINES=1 makes 0x218 compute pipelines | Os dois métodos devolviam `E_NOTIMPL` com log de poucas palavras. | Não. |
| `#1846` | GPU: VICTORY_GPU_TIMES times every noted command with submissions batched | Tempo por comando agrupado por pipeline no relatório de 5 s. | Não. |
| `#1845` | Card sends: VICTORY_SEND_PASS_ASIDE=1 makes the scatter pass on a thread of ours | Submissão não espera o driver montar pipeline. | Não. |
| `#1844` | Two-plane presents: VICTORY_COMPOSER_ASIDE=1 makes the composer on a thread of ours | Mostra o primeiro plano até o compositor ficar pronto. | Não. |
| `#1843` | Depth planes from twins: VICTORY_PLANE_ASIDE=1 makes each pipeline on a thread of ours | Mesmo padrão para planos de profundidade. | Não. |
| `#1841` | Scenes: VICTORY_SKIP_TO_IIS=1 sets the title's -skipToIIS switch | Novo `victory_loader::scenes` com patch do switch. | Não. |
| `#1840` | GPU: VICTORY_TRANSLATE_JOBS limits the translations the pipeline workers run at once | `auto` = CPUs − 14, mínimo 1. | Não. |
| `#1839` | GPU tests: pipeline tests skip where D3D12 refuses directly indexed heaps | Sem Agility SDK os testes falhavam; passam a pular com mensagem. | Não. |
| `#1838` | Host: VICTORY_DRIVER_CACHE=0 switches the driver's shader cache off for the run | Cold start repetível (exige modo desenvolvedor do Windows). | Não. |
| `#1837` | Present: a single R11G11B10_FLOAT or R9G9B9E5 plane is drawn into the FP16 swap chain, not dropped | Depende de #1709; só os dois últimos commits são do PR. | Não. |
| `#1836` | Speed up XMA audio decoding | Draft; tabelas para códigos de comprimento variável e cache de potências de quantização. | Não. |
| `#1835` | victory translate: VICTORY_EMIT_OUT writes each emitted shader's DXIL | Saída para `dxc -dumpbin`. | Não. |
| `#1831` | Keep the compute wait budget on the newest frame | Um `Present` tardio de frame antigo movia o slot do orçamento para trás. | Não. |

## Pull requests mesclados (36)

**Lote A — 31 PRs entre `2026-11-29T00:24:47Z` e `00:24:48Z`.** **Lote B — 5 PRs entre `02:13:35Z` e
`02:13:36Z`.** Todos os `merge_commit_sha` estão dentro dos 404 commits à frente do cursor; só os que caem
nos 40 documentados têm conteúdo lido.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#1062` | Memory by address: the arenas' writes are told, the kernel is not asked about them | `e74eb4ba` | +144/−7: arenas informam as escritas em vez de consultar o kernel. |
| `#1103` | Evaluate shader lane-mask selects iteratively | `6346a790` | +61/−14: seleção de máscara de lane avaliada em laço, não por recursão. |
| `#1111` | GPU: retain immutable SRVs for each depth-plane twin | `393d82f3` | +112/−87; mesmo conteúdo de `3826f89f` na faixa. |
| `#1285` | Shaders: honor byte width and signedness on CBV buffer loads | `76038b2b` | +123/−30: carga de `buffer_load` de CBV respeita largura e sinal. |
| `#1413` | BVH trace: a summary every 600 frames of copies made from stale sizes and copies landing on others | `aff85f19` | +92/−2: resumo periódico do traço de BVH. |
| `#1421` | Shaders: preserve SCC on signed scalar add and subtract | `ec611f8d` | +106/−10: SCC de add/sub escalar com sinal. |
| `#1436` | Credit the texture budget only for reusable pool ranges | `cc73da90` | +59/−5: orçamento só credita faixa de pool reutilizável. |
| `#1437` | GPU: shader cache keyed by LOOPS_WAVE and LDS_FIRST_INIT; F8/F7 let texture copies go by hand | `6785b6c2` | +144/−22: duas chaves novas no cache e atalhos F7/F8. |
| `#1440` | shader: a node test that misses every node asks nothing of title memory | `9e4c9104` | +47/−17: teste de nó que erra todos não pede memória do título. |
| `#1453` | GPU: discard whole-texture fingerprints when residency changes | `98dd3b07` | +20/−3. |
| `#1457` | Shaders: link oversized mesh exports to live pixel inputs | `5a418b99` | +300/−13 em 8 arquivos. |
| `#1463` | Use one shadow lock for copied pages and ranges | `7aa1e659` | +29/−27. |
| `#1466` | Size small view-created textures across the actual mip chain | `1fcafce1` | +26/−11. |
| `#1544` | victory-gpu: over budget, admit a first upload only into a free range that exists now | `641701d3` | +68/−7. |
| `#1571` | Trees: the instance culling given the wave-wide form (trees and bushes missing at a distance) | `ee9a21a6` | +12/−0: forma wave-wide para o culling de instância das árvores. |
| `#328` | perf(shader): reuse 64 KiB page directory lookups in ray walkers (VICTORY_MEMORY_NEAR) | `8b7b0c3e` | +373/−27. |
| `#403` | shader, gpu: port 32-lane BVH builder lowering, structure views, and GPURT node answer | `a5c5cf49` | +542/−66. |
| `#625` | Handle upload allocation failures and bound ray-tracing scans | `b5d203a0` | +115/−29. |
| `#651` | Shaders: a live set's registers are walked by their bits (port of Marvisak#1833) | `278026f4` | +54/−4: porte declarado. |
| `#664` | Shader cache: an entry another thread published meanwhile is taken (port of Marvisak#1324) | `701dcbc9` | +65/−3: porte declarado. |
| `#696` | shader: seed POPS collision wave_id, decode f16 inline floats, and exclude root constants as bases | `fd529705` | +503/−7. |
| `#716` | Shaders: a merged geometry shader's raw user-data address is title memory | `8b047e1d` | +95/−6. |
| `#718` | gpu: answer compacted sizes at the builder call | `7463e5ee` | +733/−11 em 7 arquivos; é a frente que `1788f111` complementa. |
| `#722` | gpu: keep faulted pages under a budget | `ea00b3cc` | +169/−16. |
| `#745` | Shader: Sign-extend SDWA 16-bit WORD_0 results | `a12dc33d` | +164/−5. |
| `#807` | Shader cache: six translator switches the key left out are in it, and a test checks every switch | `89bcee6e` | +100/−28. |
| `#845` | Shaders: enforce inactive-lane EXEC rules for DPP16, DPP8 and ds_swizzle_b32 (port of Marvisak#1582) | `c9063709` | +1.671/−23 em 3 arquivos. |
| `#888` | Shaders: retain empty-EXEC guards around a reachable loop | `5cfe1b61` | +52/−44. |
| `#925` | GPU: helper shaders compiled at run time fall back to DXC (Wine's compiler refuses many and drops [RootSignature]) | `77dfc7a8` | +381/−119 em 6 arquivos. |
| `#927` | Launchers: the card is not kept awake between submissions by default (#771) | `4911124e` | +7/−3. |
| `#971` | victory-gpu: ray-tracing arenas count against their own most, not the windows' card room | `941f3838` | +140/−20. |
| `#1860` | victory-shader: guard one-source quad broadcasts in divergent pixels (#1842) | `afa29566` | +65/−1. |
| `#1880` | Shaders: a program's constant table starts after its instructions | `568c5e5d` | +61/−6; é o `head` da branch. |
| `#1885` | Shaders: preserve symbolic lane provenance in whole-wave sections | `0e2a834e` | +382/−7. |
| `#1891` | Shaders: s_min and s_max set SCC to their comparison | `76a53113` | +29/−2. |
| `#809` | Shaders: an address with two computed terms is lowered, not refused (#773) | `39d603a8` | +287/−26 em 4 arquivos. |

## Cruzamento com o catálogo

- **O catálogo não cobre este repositório.** `catalogo/defeitos.csv` tem 13 repositórios (`AvatarManz`,
  `Belobug-AMD`, `DexNom`, `GTA6-Asset-Info`, `OpenScarlett`, `SixNG`, `TuxBox`, `victory-fork`, `VIctory`,
  `VItoriaBr`, `xbox-emulator`, `Xbox2Windows`, `XCL`) e **`VIctory-NVIDIA` não está entre eles**. Não há
  `D-xx` a cruzar; o critério 1 não pode acionar aqui por construção, e nenhum hash desta janela aparece nos
  262 valores de `introduzido`/`corrigido` (conferência feita mesmo assim).
- **Convergência com forks catalogados:** `#845` declara ser porte de `Marvisak#1582` (regras de lane
  inativa em DPP16/DPP8/`ds_swizzle_b32`), `#651` porte de `Marvisak#1833` e `#664` porte de
  `Marvisak#1324` — os mesmos consertos chegando por dois caminhos. Nenhum desses números corresponde a
  defeito de catálogo do `VIctory` (o catálogo do `VIctory` tem 27 linhas e não foi lido nesta execução).
- **Nenhum defeito novo do catálogo** é aberto: o catálogo não tem entrada para este repositório.

## Confiança

- **Verificado:** `compare ca983549...568c5e5d` devolve `status=ahead`, `behind_by 0`, `ahead_by **404**`;
  o JSON traz 250 posições. Os 40 hashes documentados foram escolhidos por **não** aparecerem em
  `docs/updates` (conferência por hash): 145 das 250 posições não tinham documento e foram tomadas as 40
  primeiras na ordem do `compare`.
- **Verificado:** cada uma das 40 linhas tem o diff lido em `repos/.../commits/<sha>` — arquivos, contagens
  e hunks. Onde o hunk não veio (diff grande), a linha diz o que os arquivos e as contagens mostram e não
  inventa conteúdo; isso vale para `3870d51b`, `79c5712d`, `4f60fbd8` e `fb798971`, cujas descrições se
  limitam ao que o arquivo alterado e o assunto afirmam.
- **Verificado:** os 36 PRs mesclados foram lidos por `pulls?state=closed&sort=updated`, filtrando
  `merged_at > 2026-11-28T19:39:39Z`; os dois lotes de horário (`00:24:47Z`, `02:13:36Z`) batem com a
  contagem de `merge_commit_sha` na faixa.
- **NÃO VERIFICADO:** 105 dos 145 commits sem documento dentro da janela de 250, e 154 dos 404 (posições
  251–404, que o `compare` não devolve) **não foram lidos**. O cursor vai até `0b8b6a19`, não até o `head`.
- **NÃO VERIFICADO:** o efeito em runtime de qualquer commit. Nada foi compilado nem executado; as
  alegações de desempenho (`c9c53541` "texturas verdes/pretas em 8 GB", `3826f89f` "camada errada em textura
  de 257 camadas") vêm do corpo dos PRs e dos comentários do diff, não de reprodução.
- **NÃO VERIFICADO:** `#1894` tem corpo vazio e +6.613/−171 em 89 arquivos; a linha da tabela repete o
  título e diz que o corpo não explicita a proposta.
- **NÃO VERIFICADO:** o piso de PRs abertos. A janela traz `#1831`–`#1923`; como o cursor é `#1444`, o total
  real é ≥ 50 e não se sabe quantos ficaram abaixo de `#1831`.
- Nenhum 403 de rate limit; nenhum retry em laço.
