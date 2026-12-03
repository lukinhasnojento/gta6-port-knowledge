# ivall/xcl — atualização de 2026-12-03 17:00

## Resumo

292 commits entre o cursor `9335bc0d` e o head `a815de93`, nenhum deles já documentado. Os 40 mais
antigos da faixa foram descritos abaixo; o cursor avança até `86e96d09` e os 252 restantes ficam para
os próximos ciclos (`commit_cursor` gravado no estado). Nenhum merge commit caiu dentro dos 40 — os
125 PRs mescladas na janela entraram por merges posteriores a `86e96d09` (ver Confiança). O trabalho
descrito é quase todo de tradução RDNA2→DXIL/HLSL e de ABI de D3D12.X, com seis correções que tocam
classes de defeito do catálogo.

## Commits novos (40 de 292)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `99e95f27` | upipibi | VOP3 abs/neg on `v_lshl_add_u32` and `v_add_lshl_u32` act on the sign bit | Em `dxil/lower_valu.rs` e `recomp/emit.rs`, os dois opcodes passam a aplicar `abs` (`& 0x7FFF_FFFF`) e `neg` (`^ 0x8000_0000`) a **cada** uma das três fontes antes de deslocar/somar, nos dois caminhos (DXIL direto e HLSL). Antes o modificador era ignorado. Teste de GPU `gpu_shift_add_abs_neg_act_on_the_sign_bit` espera `0x8000_0015` para `(5 << 2) + neg(1)` e `4` para `abs(0x8000_0003) + 1`. |
| `30457b21` | upipibi | VOP3 abs/neg on `v_alignbit_b32` and `v_alignbyte_b32` act on the sign bit | Mesmo tratamento para a família `alignbit`/`alignbyte`, nos mesmos dois arquivos: as fontes são mascaradas/xoradas antes de entrar em `alignbit`. O teste cobre `neg` em src1 com deslocamento 31 (bit de sinal chega ao resultado) e `abs` que o zera. |
| `b81d47c3` | upipibi | A V# with ADD_TID_ENABLE indexes buffers by lane | Em `dxil/lower_mem.rs` (dois sítios) e `recomp/emit.rs`, quando `IDXEN` está claro e o bit 23 da palavra 3 da V# (`ADD_TID_ENABLE`) está ligado, o índice do buffer passa a ser `lane_id` em vez de `0`. Teste `gpu_buffer_add_tid_indexes_by_lane` monta stride 4 e confere que a lane `l` lê `0xA000 + l`. |
| `36e1c899` | Decodere | Direct DXIL: convert integer PS inputs to float in `v_interp_p2_*` | `GfxCtx::ps_in` deixa de guardar um `bool` "é float" e passa a guardar o `component_type` do elemento; `lower_gfx.rs` insere a conversão inteiro→float exigida por `v_interp_p2_*` em vez de assumir que a entrada já é f32 (185 linhas, um arquivo). |
| `a477b388` | mokkamokacaffe | Tests: isolate the default data folder per process | `state.rs` troca o diretório fixo `xcl_unit_data` por um `DEFAULT_DATA_DIR` com pid + nonce em nanossegundos, e apaga diretórios `xcl_unit_data*` órfãos no primeiro uso. Evita que dois processos de teste compartilhem `xcl.toml`/caches. |
| `54387a46` | HumanlyDev | Tests: verify direct DXIL vs HLSL parity for FLAT, GLOBAL, SCRATCH ops | Arquivo novo `tests/gpu_dxil_flat_global_scratch_parity.rs` (397 linhas): monta programas com `encode`, traduz pelos dois caminhos (`dxil::kernel::translate_full` e `recomp::translate`), valida o DXIL e compara resultados em wave32 e wave64 (split-wave64 incluído). |
| `fa26aa78` | Hedi Trigui | Tests: expand `low_va` integration tests for PE header and directory invariants | `tests/low_va.rs` ganha checagens do cabeçalho COFF do próprio `xcl.exe`: `IMAGE_FILE_LARGE_ADDRESS_AWARE` presente, subsystem `WINDOWS_CUI`, machine `AMD64` (`0x8664`) e magic PE32+ — antes só se verificava a ausência de `HIGH_ENTROPY_VA`. |
| `c3015b19` | xpatfussy69x | Recompiler: the per-lane form takes f16 converts and products from #1426 | Remove de `recomp/lower.rs` a lista `DIFFERS_ON_1426` que recusava `V_CVT_F16_F32`, `V_MUL_F16` e `V_PK_MUL_F16` no caminho per-lane: as três instruções passam a ser traduzidas ali em vez de cair para o caminho HLSL. Só remoção (13 linhas). Ver Cruzamento (D-06/D-07). |
| `e616da2a` | Hedi Trigui | Tests: expand `pls_quota` integration tests for disk free space and file attributes hooks | `tests/pls_quota.rs` passa a exercitar `GetDiskFreeSpaceA/W`, `GetFileAttributesA/W`, `GetFileAttributesExW` e `AreFileApisANSI` sobre o alias `P:\` e sobre o diretório do host, com o quota de PLS aplicado; inclui os códigos de erro esperados para caminho inexistente. |
| `b4484bc8` | hajduzsolt | fix: retain incomplete XMA frame continuations | Em `hle/xma2/mod.rs`, calcula `continuation_complete = num_bits_prev_frame <= remaining_packet_bits` e só decodifica o frame quando a continuação coube inteira no pacote; caso contrário os bits ficam no reservoir para o pacote seguinte. Teste `incomplete_continuation_remains_buffered_for_the_next_packet`. |
| `e5c2bc6e` | emirduran707 | VFS: ReadFileEx, WriteFile and scatter/gather commit lazy pages first | `kernelx::lazy::mark` passa a `pub` e `vfs_hooks.rs` ganha hooks novos para `ReadFileEx`, `ReadFileScatter`, `WriteFile`, `WriteFileEx` e `WriteFileGather` que comprometem as páginas lazy do título antes da chamada (o kernel devolve `ERROR_NOACCESS`/`ERROR_INVALID_USER_BUFFER` em página só reservada). Arquivo de teste novo `tests/lazy_file_io.rs` (251 linhas). |
| `e07d03bf` | MacieGx | D3D12.X: a 3-D texture XG cannot size is taken at its texels' bytes | `device_x.rs` ganha `console_bytes`, que usa o tamanho do XG e, quando ele não existe (volume render target, ex. LUT RGBA16F 33³), cai para `volume_texel_bytes`. Sem tamanho, `vram` dava todas as tiles da textura de PC como páginas no endereço, e LUTs vizinhas (512 KiB de distância) compartilhavam 10 páginas e se sobrescreviam. `owned_pages` vira `pub(super)`. |
| `61920f94` | luckyteagirl | Scripts: match smoke report headers on their own lines | Em `scripts/pr_check.py`, o cabeçalho `xcl-smoke v1` passa a ser casado ancorado por linha (`^[ \t]*…$`, flags `M`) em vez de em qualquer posição, para que um `title: … xcl-smoke v1` não encerre o bloco. Teste novo em `test_pr_check.py`. |
| `6acae83a` | joeypercia | Tests: f32 VOP1 math and bit scans against the CPU on random inputs | Teste de GPU que compara `floor/ceil/trunc/rndne/fract`, as três conversões i32, `frexp` e as varreduras de bits contra a CPU em entradas aleatórias, com 4 ulps de folga para `rcp/sqrt/rsq` e tolerância de fórmula para `exp/log/sin/cos`; lanes com denormal f32 são contadas e não checadas. |
| `f2644f0a` | luckyteagirl | Clarify required GPU skip modes in README | Só documentação: explica que `XCL_REQUIRE_GPU=wave64` permite apenas skips "no mesh shaders" e `=mesh` apenas "no wave64", e que `wave64,mesh` transforma todo skip do helper em falha. |
| `72e160e0` | luckyteagirl | Ignore whitespace in RDNA2 instruction flags | `scripts/gen_rdna2.py` aplica `.strip()` ao texto de `InstructionFlags` antes de comparar com `TRUE`; sem isso, `TRUE\n` vindo do XML não ligava o bit. Teste novo `test_rdna2_instruction_flags.py`. |
| `a9d11d6c` | luckyteagirl | Resolve relative game path in smoke runs | `scripts/smoke.ps1` converte `-Game` relativo em absoluto com `GetUnresolvedProviderPathFromPSPath` antes de iniciar o host (o filho nativo pode ter outro diretório corrente). Teste Pester `test-smoke-relative-game.tests.ps1`. |
| `3b8f26dd` | luckyteagirl | Accept spaced tiling table terminators | `scripts/gen_tiling.py` aceita `} ;` (espaço entre `}` e `;`) no fim das tabelas, que antes não casavam; teste `test_tiling_table_spacing.py`. |
| `568d085d` | luckyteagirl | Ignore rotated runtime reports | Uma linha em `.gitignore`: `report.prev.json`. |
| `0a288734` | amazedturnip | Tests: cover D3D12.X frame clock events, handles, and statistics | Arquivo novo `tests/frame_clock.rs` (320 linhas) cobrindo `schedule_frame_event_x`, `wait_frame_event_x`, `set_frame_interval_x`, `mark_flipped`, `activity`, `qpc` e `frame_statistics_x`, com os HRESULTs `S_FALSE`/`STARTED_CLOCK` e handles de evento reais. |
| `7876a7f6` | andrew-ai | Tests: report skipped GPU comparisons in DXIL fuzzing | `dxil/fuzz_tests.rs`: hoista `runner::wave32_supported()` para uma variável e conta as comparações puladas por não haver GPU, em vez de só omiti-las silenciosamente. |
| `2c50cc71` | andrew-ai | Tests: select the requested adapter for heap probes | `tests/heap_probe.rs` cria o device via `Selector::from_env_or("auto")` e `CreateDXGIFactory2::<IDXGIFactory6>`, para que `XCL_ADAPTER=radeon` realmente escolha o adaptador nos testes de heap. |
| `c6c14a15` | LUIS LARIOS | tests: when the test title does not finish, print why | `tests/e2e.rs` ganha `tail(&str, 40)` e inclui as últimas 40 linhas da saída do título nas mensagens de asserção, em vez de só o código de saída. |
| `5c883c11` | CryingLaughing | XGameRuntime: separate XUser COM lookup ID namespaces | `hle/xgameruntime/api.rs`: `XUserFindUserByLocalId` e `XUserFindUserById` saem da extensão `v.extend` e entram na tabela de slots `xuser()`, cada um com a sua entrada — antes os dois nomes apontavam para a mesma função `find_user`. README atualizado. |
| `9915c8b3` | RavenCurseBurg | Scripts: bound tiling rows to their own initializer | `scripts/gen_tiling.py` remove comentários com uma regex que preserva literais entre aspas e limita `table()` a um inicializador externo, para que uma tabela seguinte não seja absorvida pela anterior. Teste ampliado em `test_tiling_table_spacing.py`. |
| `36c542ad` | Gevroska | Launcher: resolve relative data paths before starting the host | `launcher.rs` resolve `data_dir` com `std::path::absolute` antes de lançar o host (que roda com o diretório do jogo); erro de resolução devolve 2. O teste e2e passa a usar `XCL_DATA_ROOT=data` relativo com `current_dir` diferente. README documenta. |
| `4070c4ef` | gefydev | Tests: verify the finest timer request without timing Sleep | Extrai `request_finest_timer(query, set)` de `hle/kernelx.rs` e testa a sequência `NtQueryTimerResolution`/`NtSetTimerResolution` com closures falsas, sem medir `Sleep` — verifica o período efetivamente pedido e o restaurado. |
| `0dffe8a0` | Kalmarv | d3d12x: clear illegal PC split-barrier flags on UAV and aliasing barriers | `list_x.rs`: `PC_FLAGS` (`BEGIN_ONLY|END_ONLY`) só é permitido em barreira de transição (`ty == 0`); em UAV e aliasing os flags são zerados, porque o D3D12 de desktop recusa split flags fora de `TRANSITION`. A mensagem de log passa a citar os bits descartados. |
| `60ee4e99` | Prime1997 | D3D12.X: count Wait32/64BitValueX waits made on the CPU, by reason | `list_x.rs` ganha o enum `CpuWaitWhy` (`Width32`, `NotGreaterEqual`, máscara ≠ all-ones, …) e contadores por motivo em volta de `try_gpu_wait`, para medir quanto tempo de thread de submissão cada tipo de espera custa. |
| `d783592c` | Pipodi | D3D12.X: leave releases made inside a list Reset to the late-release thread | Introduz `late_release::InListReset::enter()` e o envolve em `reset_list` (`alloc_pool.rs`) e no `Reset` real (`real.rs`); `late_release.rs` ganha o campo `sealing` e reescreve `Held` para que liberações feitas durante o `Reset` não sejam drenadas na thread de reset. |
| `3ba7da0f` | Kalmarv | Recompiler: preserve wave32 graphics v_writelane spill slots in partial waves | `upper_lanes::analyze_for(&insts, wave64)` substitui `analyze` e mascara o seletor de lane a 0..31 em wave32 e 0..63 em wave64; `kernel.rs`/`mod.rs` passam a analisar também VS/PS wave32, e `upper_const()` decide quando o helper `xcl_hw32` é necessário. Dois testes novos de spill em wave32. |
| `2e09e72f` | Kalmarv | D3D12.X: strip console-only fence flags on CreateFence | `real.rs`: `pc_fence_flags()` mascara os flags de `CreateFence` com `SHARED｜SHARED_CROSS_ADAPTER｜NON_MONITORED` e descarta o dword alto que o título passa, evitando `E_INVALIDARG` no fence de desktop. |
| `d65aa896` | Kalmarv | D3D12.X: track exact per-query byte sizes in ResolveQueryData | `query_result_bytes(ty)` mapeia cada `D3D12_QUERY_TYPE` ao tamanho real (`PIPELINE_STATISTICS`, `SO_STATISTICS_STREAM0..3`, video decode…), e `ResolveQueryData` usa esse tamanho em vez de um valor fixo ao calcular o destino. |
| `c586fbba` | Kalmarv | D3D12.X: clamp single-adapter NodeMask and guard null riid in CreateCommandSignature | `pc_command_signature_node_mask()` reduz qualquer máscara multi-bit a `1` em adapter único; `create_command_signature_x` passa a validar `riid` nulo antes de escrever `ppv`. Antes uma máscara de console chegava intacta ao D3D12 de desktop. |
| `a04dcd5c` | CharlyRien | Tests: XCL_REQUIRE_GPU lets a part of a test skip for its own hardware reason | `runner::skip_test` aceita `"<parte>: <motivo>"` e `XCL_REQUIRE_GPU` passa a julgar só a cobertura que aquela parte deixaria de exercer, em vez de reprovar o teste inteiro. Documentação do helper reescrita. |
| `63836843` | Kalmarv | Recompiler: export SV_Coverage from `exp mrtz` in direct DXIL pixel shaders | `dxil/lower_gfx.rs` ganha `has_coverage`, `ps_writes_mask` e `mask_var`: quando algum `exp mrtz` escreve o canal 2 (VSRC2 não comprimido ou VSRC1[15:0]), a saída declara `SV_Coverage` no `finish`; sem escrita, a semântica é omitida. Teste compara com o caminho HLSL mascarando com 0 e `0xFFFFFFFF`. |
| `fb594f15` | Kalmarv | D3D12.X: encode BGRA8, BGRX8, and A8 typed buffer V# formats and swizzles | `gpu/desc.rs` ganha `buffer_words_swizzled(..., dst_sel)` e `dxgi_buffer_format()` devolve também o `DST_SEL` (`[4,5,6,7]` para identidade, troca para BGRA); `real.rs` usa o par na criação da V# de buffer, o que faz loads tipados de BGRA/BGRX/A8 lerem os canais certos. |
| `de59bee5` | Tiago Leal | XCL_NETWORK=0: a bind to a network address binds to loopback | `hle/netoff.rs` passa a interceptar `bind` (além de `connect`/`sendto`/WinHttp): um bind a `0.0.0.0`/endereço de rede é reescrito para loopback na mesma porta, para que o título (que faz bind UDP 3074) funcione sem rede e sem o aviso do firewall. |
| `ddcf5394` | Tiago Leal | Tests: netoff bind covers the IPv6 forms and a dual-stack socket on `::` | Testes do hook `bind`: formas IPv4/IPv6, socket dual-stack (`IPV6_V6ONLY=0`) em `::` termina em `::1` e deixa de aceitar conexões IPv4 de loopback; `sockaddr_in6` de 24 bytes falha com `WSAEFAULT` como sem o hook. |
| `86e96d09` | Nico | Shaders: offline pipeline builds use the runtime workers' 64 MB stack | `pso_async::WORKER_STACK` (64 MiB) vira constante pública e `shaders.rs` passa a lançar a preparação e o `pso_corpus` em `worker_thread(...)` com essa pilha; `present/preparation.rs` também. A tradução recursa fundo em programas grandes e estourava a pilha padrão da thread de build offline. |

## Pull requests abertos (221 acima do cursor; 45 catalogadas)

A lista de 100 mais novas esconderia PRs acima do cursor, então foram paginadas até 300. As **221**
acima de `#3487` são todas de 2026-11-30T02:07Z em diante. Catalogadas aqui as **45** mais recentes
(`#3734`–`#3791`); as 176 anteriores (`#3491`–`#3733`) seguem acima do cursor e **não** foram
catalogadas — o cursor de PRs fica parado em `3487` para não perdê-las.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| 3734 | D3D12.X: retain reserved backing through the final tile mapping | Segura o backing reservado até o último mapeamento de tile | Não por hash |
| 3735 | Shaders: preparation workers take the pack's records largest first | Ordena os registros do pack por tamanho antes de distribuir aos workers | Não |
| 3736 | Shaders: the log says when each preparation worker ends and why one failed | Instrumentação do fim/falha de cada worker de preparação | Não |
| 3737 | Shaders: earlier-use preparation builds used split programs' chain-root whole | Prepara o "whole" da cadeia em vez do pedaço, nos usos anteriores | Não |
| 3738 | XG: CopyFromSubresource refuses a destination span it cannot write | Recusa destino que não cabe no span em vez de escrever truncado | Não |
| 3739 | GameInput: XCL_INPUT_LOCK=1 gives the title the scripted presses only | Trava a entrada no script, ignorando o controle físico | Não |
| 3740 | D3D12.X: budget sampled L0 textures with a physical RAM floor | Orçamento de texturas L0 com piso de RAM física | Não |
| 3741 | README: document XCL_SYNC_TRACE | Documentação | Não |
| 3742 | D3D12.X: route sparse physical-page heaps through the L0 budget | Heaps de página física esparsos entram no orçamento L0 | Não |
| 3745 | D3D12.X: preserve live texture aliases during L0 promotion | Preserva aliases vivos ao promover para L0 | Não |
| 3746 | Tests: wave32 forms are compared with the RDNA2 reference | Compara wave32 contra a referência RDNA2 | Não |
| 3747 | D3D12.X: plain physical page homes, residency trim, lazy level pages, async texture upload | Quatro mudanças de residência/upload num PR | Não |
| 3748 | Recompiler: split wave64 exchanges every mask by default | Passa a dividir toda máscara nas trocas wave64 | Não |
| 3749 | README: document XCL_TEXTURE_STREAM_RECHECK | Documentação | Não |
| 3750 | Recompiler: route FSPX compute containers through direct DXIL | Containers FSPX de compute pelo caminho DXIL direto | Não |
| 3751 | Recompiler: drop unused attributes in depth-only mesh passthrough and skip culled loads | Remove atributos não usados e pula loads de triângulos culled | Não |
| 3752 | Recompiler: tighten split-wave64 `S_SENDMSG`, tail skip, and MUBUF guards | Guardas mais estritas nos três pontos | Não |
| 3753 | D3D12.X: fix two-pass batch cap starvation, wait-backoff stampede, and chain deferral | Corrige inanição do cap de batches, stampede de backoff e adiamento de cadeia | **Sim, por mecanismo** (classe de D-18/D-21: fila/root errada em indirect) |
| 3754 | D3D12.X: fast-lane cached whole PSOs and warm indirect split chains | Cache de PSO inteiro e aquecimento de cadeias split indiretas | Não |
| 3755 | D3D12.X: fast region-skipping non-zero scan for lazy texture levels | Varredura que pula regiões zero nos níveis lazy | Não |
| 3756 | Recompiler: clamp flat-heap descriptor slots on window bounds alone | Clampa slot de descritor só pelos limites da janela | Não |
| 3757 | Recompiler: lay out two-pass mesh record vertices as SoA attribute planes | Layout SoA para os vértices de record do mesh de duas passadas | Não |
| 3759 | D3D12.X: write a mapped texture's download where each page is kept | Grava o download na página onde o dado mora | Não |
| 3761 | README: document XCL_TEXTURE_PARTS | Documentação | Não |
| 3762 | D3D12.X: drain walk-promoted write-watch blocks in delta mode | Drena blocos promovidos pela varredura em modo delta | Não |
| 3763 | D3D12.X: predicate empty split indirect rounds and add whole-PSO pool | Predicado para rodadas indiretas vazias + pool de PSO inteiro | Não |
| 3764 | D3D12.X: keep two-pass batch deferral active across cap shrinks and tight budgets | Mantém o adiamento de batches quando o cap encolhe | Não |
| 3766 | dxil/mask_exchange: unfold eager reductions and fix RMW/swap VGPR tracking | Desdobra reduções "eager" e corrige o rastreio de VGPR em RMW/swap | Não |
| 3769 | README: document XCL_LOOK_SKIP | Documentação | Não |
| 3770 | D3D12.X: replay dirty sparse holes from owned page snapshots | Reaplica buracos sujos a partir dos snapshots de página | Não |
| 3773 | Recompiler: emit native 16-bit and wave-coalesced `st_bytes` stores | Stores de 16 bits nativos e `st_bytes` coalescidos por wave | Não |
| 3774 | D3D12.X: promote direct split chains to whole and vectorize LDS scratch | Promove cadeias split diretas a "whole" e vetoriza o scratch LDS | Não |
| 3775 | Recompiler: use per-inst `globallycoherent` on direct DXIL heap windows | `globallycoherent` por instrução nas janelas de heap | Não |
| 3777 | README: document XCL_DS_KNOWN_WRITES | Documentação | Não |
| 3778 | Recompiler: compile translated HLSL with strict IEEE float rules | Compila o HLSL traduzido com regras IEEE estritas | Não |
| 3781 | Tests: aim the failed page map and move at an address above user mode | Move o alvo do teste para endereço acima do user mode | Não |
| 3782 | README: document XCL_WATCH_HOT | Documentação | Não |
| 3783 | README: document XCL_PLACE_MAP_WAIT_MS | Documentação | Não |
| 3784 | Recompiler: split wave64 bit tests read the mask word from the first lane | Teste de bit da metade wave64 lê a palavra de máscara da primeira lane | **Sim, por mecanismo** (classe de D-16: máscara wave64 só na metade baixa) |
| 3785 | Recompiler: run through execz skips over regions that only narrow EXEC | Atravessa skips `execz` sobre regiões que só estreitam EXEC | Não |
| 3786 | Recompiler: a PS export after leaving WQM tests no ballot word | Export de PS após sair de WQM não testa palavra de ballot | Não |
| 3787 | README: document XCL_RESERVED_SPARES | Documentação | Não |
| 3789 | DirectStorage: report file bytes before decompression | Reporta bytes do arquivo antes da descompressão | Não |
| 3790 | D3D12.X: refresh staged texture states before submission | Atualiza os estados das texturas staged antes da submissão | Não |
| 3791 | D3D12.X: remember only accepted private upload waits | Só guarda esperas de upload privado aceitas | Não |

## Pull requests mesclados (125 na janela; 0 dentro dos 40 documentados)

Nenhuma PR foi mesclada dentro dos 40 commits descritos: a faixa documentada vai de `99e95f27`
(2026-11-25T02:17Z) a `86e96d09` (2026-11-29T20:30Z) e todos os 40 são de linha principal (nenhum
commit de merge). As **125** PRs com `merged_at > 2026-11-30T02:07Z` entram na faixa ainda não
documentada (os 252 commits restantes) e serão catalogadas quando o cursor chegar lá. Coleta feita
pela API REST (`pulls?state=closed&sort=updated`, 7 páginas), filtrando `merged_at`.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| — | — | — | nenhuma dentro da faixa documentada |

## Cruzamento com o catálogo

- **Nenhum hash novo coincide com `catalogo/defeitos.csv`.** Os 250 commits devolvidos pelo
  `compare` (e os 40 descritos) foram conferidos contra as 270 linhas de hash do catálogo: zero
  interseção.
- **D-06 / D-07 (`XCL`), por mecanismo, em `c3015b19`.** O catálogo registra que os produtos f16 do
  tradutor direto arredondavam para zero (D-06, introduzido `746f7dd`) e que `V_CVT_F16_F32` devolvia
  0 abaixo do menor denormal f16 (D-07, `746f7dd`), ambos sem hash de correção. `c3015b19` **remove a
  recusa** que mantinha `V_CVT_F16_F32`, `V_MUL_F16` e `V_PK_MUL_F16` fora do caminho per-lane,
  citando o PR #1426 como origem da semântica correta. Ou seja: o per-lane deixa de desviar essas
  três instruções para o HLSL. **Isto não prova que D-06/D-07 estão corrigidos** — o hash do catálogo
  é outro (`746f7dd`) e não houve execução de GPU aqui (ver Confiança).
- **D-23 (`XCL`), por mecanismo, em `a04dcd5c` e `7876a7f6`.** D-23 é "testes de GPU falhavam em vez
  de pular sem waves de 32 lanes". `a04dcd5c` faz `XCL_REQUIRE_GPU` julgar só a cobertura da parte
  pulada e `7876a7f6` passa a **contar** as comparações puladas no fuzzing DXIL. Mesma classe, hashes
  diferentes do `9e27370` do catálogo.
- **D-16 (`XCL`), por mecanismo, em `3ba7da0f`.** Máscara wave64 obsoleta só na metade baixa (D-16,
  `13ac196`) tem a mesma família de erro que este commit corrige em spill de `v_writelane` em wave32
  parcial; não é o mesmo defeito.
- **Abre defeito novo?** Nada no diff dos 40 sugere defeito novo: nenhum muda formato de arquivo, ABI
  pública ou cursor de cache sem teste correspondente. **NAO VERIFICADO** por execução — nenhum teste
  foi rodado nesta rotina.

## Confiança

- **Verificado:** os 40 diffs foram lidos do `commits/{sha}` da API (arquivos, hunks e mensagem). Os
  hashes da tabela são os do `compare 9335bc0d...a815de93`, conferidos um a um contra o cursor do
  estado. Nenhum dos 40 aparece em `docs/updates/2026-11-30/02/xcl.md`.
- **Divergência registrada:** o `compare` devolve **292** commits e a API só entrega **250** por
  resposta. Os 42 restantes são os mais antigos da faixa e **não** foram lidos nesta execução; não há
  número inventado para eles. O mesmo vale para os 125 merges: a contagem de PRs mescladas (125) não
  bate com a de commits de merge dentro dos 40 documentados (0) porque a faixa documentada é anterior
  aos merges — a divergência está aqui declarada, como o procedimento exige.
- **Não verificado:** sem `cargo test`, sem GPU, sem título. Todos os números de aceleração e de
  contagem de lanes citados nas linhas de `99e95f27`/`30457b21`/`b81d47c3` são os dos testes que os
  acompanham no diff, não medições desta rotina.
- **161 PRs abertas acima do cursor não catalogadas** (`#3491`–`#3733`); o cursor `last_pr_number`
  fica em `3487` de propósito.
