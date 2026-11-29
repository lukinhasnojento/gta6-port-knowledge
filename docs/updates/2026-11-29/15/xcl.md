# ivall/xcl — atualização de 2026-11-29 15:00

## Resumo

Hora de **126 commits** à frente do cursor `fa204595`, dos quais **70 são posteriores ao `last_run`**
(`00:16:18Z`) e nenhum tinha documento; 40 foram descritos aqui (teto) até `0ecec4dc` (`13:31:32Z`).
**62 PRs mesclados** na janela, em três lotes (`07:59Z`, `12:17Z`–`12:21Z`, `13:31Z`–`15:04Z`), e **50 PRs
abertos** acima do cursor `#3270`. O conteúdo da hora é, na maior parte, **fechamento de recusas e consertos
do tradutor direto DXIL** (máscaras de lane, reload de SGPR, arredondamento dirigido, export de PS), mais
quatro correções de runtime do D3D12.X com sintoma descrito (registro de root signature perdido, blobs de
shader liberados pelo título, memória do título mapeada como *uncached* no PC, watchdog de espera de GPU
perdendo o *wake*). Nenhum hash do catálogo na janela.

## Commits novos (40)

Janela real: commits com data posterior a `2026-11-29T00:16:18Z` e sem hash em `docs/updates`. A ordem é
cronológica. Quatro pares abaixo são o **mesmo trabalho duas vezes** (commit direto na `main` e o merge do PR
que o publicou); estão marcados.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `1cd8d7fe` | nathan | Recompiler: patch console FP16 PS exports for 32-bit render targets | `patch_ps_32bit_exports` reescreve o epílogo de exportação do pixel shader de console (`v_cvt_pkrtz_f16_f32` + `exp mrtK ... compr`) em export **não comprimido de 32 bits** para todo MRT cujo formato DXGI tenha 32 bits por canal. `is_rt32_format` cobre `1..=8` (`R32*`), `15..=18`, `39` e `41..=43`; `rt32_mask_from_formats` monta a máscara de até 8 alvos e os dois backends (HLSL e DXIL direto) aplicam o patch logo após decodificar. `+428/−42` em 5 arquivos. |
| `da008306` | nathan | D3D12.X: check lazy texture level texels without detiling | Com `XCL_TEXTURE_LEVEL_PAGES=1`, `title_textures::upload_all` **detilava todo mip de toda textura** só para checar `!all_zero(&s.data)` e descartava o resultado antes de `texture_upload::submit` detilar de novo. Entram `Chain::level_has_nonzero`/`volume_has_nonzero` com varredura de palavra (`all_zero_bytes`, `chunks_exact(8)`): nível vazio sai na varredura, bloco cheio sai no primeiro não-zero, cauda de mip varre no lugar. `+185/−6`. |
| `8f075e85` | bmjask | Shaders: prepare post-present pipeline history | `HistoryCutoff` ganha a variante `Tail` (pipelines pedidos **depois** do último present) e `MAX_TAIL_PIPELINES = 4096`; `launch_options` aceita `XCL_PREPARE_HISTORY_PRESENT=tail`. O autor mede ~14% menos chamadas longas de driver na história da NVIDIA. `+192/−43` em 4 arquivos. |
| `ecf7e400` | bmjask | D3D12.X: prioritize ranked pipeline preloads | `ahead_room` passa a delegar em `ahead_room_for(enabled, commit_free, ranked_preloads_queued)`: *build-ahead* de pipeline nunca usado fica **adiado enquanto houver preload ranqueado na fila**. Números do autor numa RTX 4090: 814,3 contra 810,0 quadros em três pares de 35 s (+0,5%) e ~64% menos pipelines construídos. `+70/−1`. |
| `5f3e7250` | x | kernelx: title memory is not made uncached or write-combined on the PC | `STD_PROTECT_MASK` deixa de repassar `PAGE_NOCACHE` (0x200) e `PAGE_WRITECOMBINE` (0x400) — e os bits `PAGE_GRAPHICS_*` — ao Windows, mantendo `0xFF | PAGE_GUARD`. Os testes fixam `sanitize_protect(0x2404) == PAGE_READWRITE` e `0x1204 == PAGE_READWRITE`. Efeito declarado: as leituras de CPU das cargas de textura/buffer deixam de bater em memória não cacheada. `+8/−1`. |
| `7e242379` | Foniass | D3D12.X: base pipelines keep their own copy of their shaders, shared by content | `Base` troca `shaders: [u64; 5]` por `shader_blobs: [Option<Arc<[u8]>>; 5]`, com *pool* interno por `(fnv64, length)` e comparação byte a byte, entradas fracas varridas quando o pool cresce. Conserta a derivação de PSO (`RSSetDepthBiasX`, `CreateDerivedPipelineStateX`) que falhava com "the shaders of base pipeline ... are gone" depois que o título liberava os buffers de bytecode. `+116/−26`. |
| `036978af` | Foniass | Frame clock: a 24 Hz frame interval (41,667 µs) is a valid one | `interval_valid` aceita `41667 µs` (dentro de 42, como os outros), então `SetFrameIntervalX` deixa de devolver `E_INVALIDARG` para 24 Hz. `+10/−1`. |
| `696ff287` | throny | Merge pull request #1683 — DirectStorage: a memory queue that is not realtime gets its own error | `create_queue` separa os dois erros: prioridade fora de `−1..=2` continua `E_QUEUE_PRIORITY` (0x8924_0013); fonte `1` (fila de memória) com prioridade diferente de `2` passa a devolver `E_MEMORY_QUEUE_PRIORITY` (0x8924_0024). `+8/−2`. |
| `ffdcd331` | throny | Merge pull request #1599 — DirectStorage: a queue made with AutoSubmitDisabled waits for Submit | **NAO VERIFICADO no diff**: `gh api repos/ivall/xcl/commits/ffdcd331` devolve `0` arquivos (`+0/−0`), típico de merge *fast-forward* com o conteúdo já presente na `main`. A linha descreve o título do PR, não o diff. |
| `28bda920` | throny | Merge pull request #2019 — Memory: enforce placeholder replacement and region bounds | `placeholders::alloc` passa a exigir que `RESERVE_PLACEHOLDER` venha **sem** `MEM_COMMIT` **e sem** `REPLACE_PLACEHOLDER` (antes só testava reserva/comit e `PAGE_NOACCESS`), e o caminho de `REPLACE_PLACEHOLDER` ganha checagem de limites da região antes de trocar o *backing*. `+155/−11`. |
| `e5614bc9` | throny | Merge pull request #1151 — PE loader: load system DLLs by path as given and do not cache failures | `system_module`: nome com `\`, `/` ou `:` vai direto a `LoadLibraryW` sem cache (como o Windows faz); nome simples continua cacheado por `dll_key`, mas **falha não é mais gravada** no cache, então uma carga posterior pode ter sucesso. `+47/−7`. |
| `37daab76` | throny | Merge pull request #2499 — D3D12.X: the GPU wait watchdog does not miss the wake of an armed wait | O laço do `xcl-sync-watchdog` passa por `sync_watchdog_sleep_if_idle(pair, &ARMED_GPU_WAITS, ...)` em vez de reler o contador e dormir em dois passos: a espera armada entre a leitura e o `wait` deixa de perder o *wake*. `+66/−6` em `list_x.rs`. |
| `fdde2c17` | throny | Merge pull request #2698 — xcl run: the end of a run ends the process past XCL's own exit hook | Novo `eh::end_process_now` chama o `NtTerminateProcess` original (quando instalado) e, na falta dele, `TerminateProcess(GetCurrentProcess())` — o hook de saída aloca e podia travar com o heap preso por outra thread. `+53/−1`, com teste que termina o processo com o heap preso. |
| `d8bd9a38` | throny | Merge pull request #2530 — DirectStorage: reuse small sequential file input buffers | O caminho sequencial de arquivo pequeno reusa o *scratch* de entrada de alta marca em vez de alocar por requisição; teste `sequential_file_input_reuses_its_high_water_allocation` fixa ponteiro/len/capacidade. `+119/−14`. |
| `59fd4dde` | throny | Merge pull request #1507 — Shaders: reset branch targets per FSSM program and avoid merging across data blocks | `analyze_fssm` calcula `has_intervening_data` (bloco de dados entre o programa anterior e este) e zera `reached`/`jumps_back` nesse caso, de modo que dois programas separados por dados não são fundidos e os alvos de desvio voltam a ser por programa. `+59/−5`. |
| `5fc135af` | throny | Merge pull request #1870 — Direct DXIL: decode inline float constants as f32 for v_cvt_f16_u16 and v_cvt_f16_i16 | Constantes flutuantes inline (`240..=248`) passam a ser decodificadas como padrão de bits **f32** (não f16) nas duas conversões, alinhando com `emit.rs` e a ISA RDNA2. `+30/−1`, teste com `1.0`, `−1.0` e `1/(2π)`. |
| `a7dac488` | throny | Merge pull request #1920 — Direct DXIL: sign-extend D16 image_store halves for SINT textures | `image_store` com `D16` em textura SINT estende o sinal de cada metade: `−1` continua `−1` em vez de virar 65535 e ser grampeado em 32767 pelo store `R16 SINT`. `+38/−1`. |
| `64eb282f` | throny | Merge pull request #2035 — Recompiler: carry store address and control into direct DXIL signatures | A assinatura interna de store no DXIL direto passa a carregar **o endereço e o controle** junto do valor (novo `RmwOp` em `module.rs`), e `graphics.rs`/`graphics_tests.rs` fixam que a dependência do store inclui a entrada de índice. `+99/−24`. |
| `676f28cb` | throny | Merge pull request #2128 — Recompiler: fix per-lane cross-lane mask lowering bugs | Em `lower/wave.rs`, `words()` para `!wave64` com código `0..=106` passa a ler `word(code)`/`word(code+1)` em vez de tentar resolver como máscara; `V_READFIRSTLANE_B32` e `V_READLANE_B32` usam `word()` para o valor. É o conserto de `#1269` (bugs de máscara cross-lane na forma por lane). `+133/−9`. |
| `ce7aba5d` | throny | Merge pull request #2147 — Recompiler: close four mask-taint soundness holes in mesh_wave::transfer | Entram `reads_scc`, `writes_lane_mask` (SAVEEXEC/WREXEC, `V_CMP*`, `V_*_CO_U32`, `V_DIV_SCALE_*`, `V_MAD_*64*`) e `keeps_destination` (`S_CMOV*`): a transferência de máscara entre ondas deixa de propagar estado por instrução que lê SCC, escreve máscara de lane ou preserva o destino. `+231/−11`, quatro buracos fechados. |
| `2526fd72` | throny | Merge pull request #2451 — dxil: emit InnerCoverage, ShadingRate, MeshDerivatives, and 64UAVs flags in graphics shaders | `graphics.rs` passa a gravar em `SFI0` e nos metadados as flags `InnerCoverage`, `ShadingRate`, `MeshDerivatives` e `64UAVs`; `assert_flags` confere o valor de `SFI0` e, quando o DXC está presente, o metadado desmontado. `+145/−2`. |
| `65d33cdc` | throny | Merge pull request #2479 — dxil: track VOPC SDWA SDST and buffer/GWS cache barriers in reload::changes | `reload::changes` inclui o `SDST` de um VOPC com `SD=1` (lido da palavra de extensão, ignorando `r >= 128` e `125`) e trata `BUFFER_GL0_INV`, `BUFFER_GL1_INV` e `DS_GWS_BARRIER` como barreira de memória, além de `S_BARRIER`/`S_DCACHE_INV`/`S_GL1_INV`. `+78/−4`. |
| `c18a3b8d` | throny | Merge pull request #2501 — dxil: prefer live lanes in PS v_readfirstlane and lane-mask SCC tests | Novo `Lw::is_pixel()` e `Lw::live_lanes()` (`WaveActiveBallot(true)`, com a metade gráfica selecionada em wave32): `v_readfirstlane` e os testes de SCC por máscara de lane em pixel shader passam a considerar **as lanes vivas**, não as helper lanes de `s_wqm`. `+175/−5`. |
| `88c7c438` | throny | Merge pull request #2503 — Recompiler: mask bridged V_CMP_* results with EXEC in per-lane lowering | Na forma por lane, um `V_CMP_*` não-`CMPX` *bridged* passa a limpar o bit de destino nas lanes fora de `EXEC` (RDNA2/hardware e caminho HLSL). Teste com `EXEC = lanes 0..15` e predicado verdadeiro em 16..31. `+94/−2`. |
| `94134c73` | throny | Merge pull request #2504 — D3D12.X: the same root signature set again keeps the root arguments | `SetGraphicsRootSignature`/`SetComputeRootSignature` só zeram `args_gfx`/`args` quando `!console_list::same_layout(&s.layout_gfx, &layout)`; reenviar a **mesma** root signature preserva os argumentos ligados. `+67/−4`. |
| `805f9100` | throny | Merge pull request #2534 — DXIL: fix negative preserved denormal qNaN in rm_sqrt and route rm_mad via by_mode | `rm_sqrt` com denormal negativo e *preserve* devolve `0x7FC00000` (qNaN) em vez de `None`, e `rm_mad` passa pelo despacho `by_mode`. `+119/−22`, com quatro asserções novas em `round_tests.rs`. |
| `dc86c02e` | throny | Merge pull request #2587 — DXIL assemble: guard null/empty DXC blobs, null COM interfaces, and 32-bit IR length | `blob_bytes` distingue comprimento zero de ponteiro nulo, `blob_len` recusa IR acima de 4 GiB e `errors()` cai no texto do `HRESULT` quando `GetErrorBuffer` falha. `+116/−8`, todos no caminho de montagem DXC. |
| `24130608` | throny | Merge pull request #2597 — Recompiler: mark SRC_VCCZ/SRC_EXECZ whole-live in x64_masks S_MOVREL and VOP3 mask ops | `DynOp` ganha `is_per_lane_mask`; a regra que **pulava** `SRC2` por-lane foi removida e `SRC_VCCZ`/`SRC_EXECZ` passam a ser marcados *whole-live* em `S_MOVREL` e nas operações de máscara VOP3. `+115/−13`. |
| `0296bed6` | throny | Merge pull request #2761 — Recompiler: use u128 dependency masks for reload invalidation | A invalidação de reload passa a comparar contra uma máscara `u128` pré-calculada por chave de endereço; teste novo confere, para todas as formas de endereço rastreadas (incluindo o sentinela `SOFFSET = 125`), que a máscara coincide com a varredura registro a registro. `+89/−2`. |
| `2dc63f19` | throny | Merge pull request #2781 — Recompiler: Wave32 pixel mask writes kill one SGPR, not a pair | `liveness_uses` remove o vizinho do conjunto de escrita quando `!wave64` e a instrução é `V_*`/`SAVEEXEC`/`WREXEC`, porque nesse rebaixamento a escrita é de **um** dword e a tabela descreve pares de wave64. `+115/−12` em 4 arquivos. |
| `a936ab42` | throny | Merge pull request #2855 — Direct DXIL: saturate v_pk_*_i16 CLAMP with masked select (NVIDIA) | O `CLAMP` de `v_pk_*_i16` deixa de ser `IMax(IMin(t, 0x7FFF), −32768)` seguido de `& 0xFFFF` e passa a **selecionar entre padrões de 16 bits** (`cmpc`/`selc`), porque os drivers NVIDIA Ampere 610.88/616.56 descartam o `& 0xFFFF` e deixam a metade baixa com sinal estendido, corrompendo os bits 31:16. `+185/−4`. |
| `cd679bd1` | throny | Merge pull request #3237 — D3D12.X: coalesce contiguous WriteProcessMemory runs in write_changed_pages | `changed_page_runs` agrupa fatias contíguas de 4 KiB alteradas e `write_changed_pages` faz uma `WriteProcessMemory` por corrida em vez de uma por página, mantendo a escrita sólo em página comitada. `+132/−19`. |
| `780ea34d` | throny | Merge pull request #3247 — D3D12.X: honor XCL_FRAME_DUMP=0 to disable periodic frame dumps | `parse_frame_dump_every` trata vazio, `0`, `false` e `off` como desligado (antes `0` caía no padrão 120), e `n > 1` como período. `+22/−4`. |
| `64a0027e` | throny | Merge pull request #3255 — D3D12.X: check lazy texture level texels without detiling | **Mesmo trabalho de `da008306`** (commit direto da mesma alteração, publicado pelo PR). `+185/−6` nos mesmos dois arquivos. |
| `8d1519e7` | throny | Merge pull request #3288 — Recompiler: add BVH box-grow ULP, ray NaN/Inf inactivation, and triangle mode 0 | `desc.rs` guarda o modo de triângulo (0), `lower_image`/`emit` aplicam o crescimento de caixa em ULP e inativam raio NaN/Inf antes da travessia; os testes de BVH passam a gravar `1 << 24` no quarto dword do descritor. `+314/−40` em 5 arquivos. |
| `d2ec83de` | throny | Merge pull request #3292 — D3D12.X: base pipelines keep their own copy of their shaders, shared by content | **Mesmo trabalho de `7e242379`** (o merge do PR que o publicou). `+116/−26` no mesmo `device_x.rs`. |
| `063e5163` | throny | Merge pull request #3294 — Frame clock: a 24 Hz frame interval is a valid one | **Mesmo trabalho de `036978af`**. `+10/−1` em `frame.rs`, mesmo teste `interval_valid_accepts_24hz`. |
| `0b6363ea` | throny | Merge pull request #3300 — kernelx: title memory is not made uncached or write-combined on the PC | **Mesmo trabalho de `5f3e7250`**. `+8/−1` em `kernelx.rs`. |
| `7a649b0e` | throny | Merge pull request #936 — D3D12.X: register x64 .pdata unwind info for stub and guard thunks | `alloc_thunk` (48 bytes fixos) vira `alloc_code_with_unwind(code, unwind_end, prolog, unwind_codes)`: anexa `UNWIND_INFO` e `RUNTIME_FUNCTION` de 4 bytes alinhados cobrindo `[0, unwind_end)`, faz *flush* de icache e registra em `RtlAddFunctionTable`, de modo que SEH/C++ e `eh::unwind` atravessam o thunk. `+140/−51` em `stubs.rs` e `guard.rs`. |
| `0ecec4dc` | Ray | Merge pull request #3284 — D3D12.X: prioritize ranked pipeline preloads | **Mesmo trabalho de `ecf7e400`**. `+70/−1`. |

## Pull requests abertos (50)

Todos acima do cursor `#3270`; a janela de `gh pr list --limit 50` começa em `#3332` e termina em `#3422`,
então o total real é **≥ 50**. Nenhum casa por hash com o catálogo; a coluna de catálogo marca a **área**
quando o título toca uma seção D conhecida, sem confirmação no diff.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| #3422 | README: document XCL_CS_PSO_WAIT_MS (draft) | documentação de variável | não |
| #3421 | Recompiler: honor V# DST_SEL inverse swizzle on MUBUF buffer_store_format | aplica o swizzle inverso de `DST_SEL` do V# em store formatado | não verificado (área de formatos/`D-24` do `VIctory`) |
| #3419 | D3D12.X: encode BGRA8, BGRX8, and A8 typed buffer V# formats and swizzles | codifica três formatos tipados de buffer e seus swizzles | não verificado |
| #3418 | D3D12.X: sanitize optimized clear values against PC resource descriptors | sanea valor de clear otimizado contra o descritor do PC | não |
| #3416 | D3D12.X: do not transfer target supersession to same-view aliases on release | não propaga supersessão a alias da mesma view no release | não verificado (área de `D-17`) |
| #3414 | D3D12.X: sanitize PC resource flag invariants in pc_resource_desc | sanea invariantes de flag em `pc_resource_desc` | não |
| #3408 | DXIL: forward min_lod_clamp on cubemap sample, sample_bias, and sample_cmp | encaminha `min_lod_clamp` nos três caminhos de cubemap | não |
| #3405 | Direct DXIL: quad-read VGPR operands for 64-bit pixel-shader compares | lê operandos VGPR em *quad* nos compares de 64 bits do PS | não |
| #3403 | D3D12.X: clamp single-adapter nodeMask and console heap types in GetCustomHeapProperties | grampeia nodeMask e tipos de heap de console | não |
| #3401 | D3D12.X: clean up indirect_guard state on ExecuteIndirect skip paths | limpa estado do guard nos caminhos de *skip* | não |
| #3400 | D3D12.X: clamp single-adapter NodeMask and guard null riid in CreateCommandSignature | idem + guarda `riid` nulo | não |
| #3396 | README: document XCL_GFX_PSO_WAIT_MS (draft) | documentação | não |
| #3395 | D3D12.X: defer GPU-owned target pages until first use (draft) | adia páginas de alvo de GPU até o primeiro uso | não |
| #3393 | D3D12.X: track exact per-query byte sizes in ResolveQueryData | rastreia tamanho exato por query | não |
| #3390 | D3D12.X: extend CheckFeatureSupport sizes and sanitize NodeIndex and MSAA flags | amplia os tamanhos e sanea `NodeIndex`/flags de MSAA | não |
| #3389 | D3D12.X: flush tied texture downloads on SetEventOnCompletion and preserve u64::MAX removal | descarrega downloads presos no evento e preserva a remoção `u64::MAX` | não verificado (área de `D-01`) |
| #3387 | D3D12.X: clamp single-adapter NodeMask on CreateRootSignature | grampeia nodeMask | não |
| #3386 | D3D12.X: strip console-only fence flags on CreateFence | remove flags de fence exclusivas do console | não |
| #3385 | D3D12.X: sanitize descriptor heap flags and NodeMask on CreateDescriptorHeap | sanea flags e nodeMask | não |
| #3384 | D3D12.X: answer IDXGIDevice3 and IDXGIDevice4 on console device shim | responde as duas interfaces no *shim* | não |
| #3380 | Recompiler: preserve wave32 graphics v_writelane spill slots in partial waves | preserva slots de spill em ondas parciais | não verificado (área de `D-24`) |
| #3377 | D3D12.X: a buffers-only heap gets a 64 KiB PC heap, not one of its full size (draft) | heap só de buffers vira heap de 64 KiB | não |
| #3376 | D3D12.X: sanitize display target desc/clear/state and committed console heap flags | sanea descritor/clear/estado do alvo de display | não |
| #3374 | README: document XCL_PSO_WAIT_MS (draft) | documentação | não |
| #3371 | D3D12.X: sanitize PATCH without HS and console topology types in graphics PSO fallbacks | sanea topologia `PATCH` sem HS no fallback de PSO | não |
| #3368 | Recompiler: read shader rodata on sub-dword global/flat loads in HLSL and Direct DXIL | lê rodata em cargas sub-dword (`global`/`flat`) | não verificado (área de `D-19`) |
| #3366 | d3d12x: clear tracked viewports, scissors, and title index buffer on unbind | zera viewport/scissor/índice rastreados no unbind | não |
| #3365 | D3D12.X: free late_release's held set when GPU fences stall (draft) | libera o conjunto preso quando as fences travam | não |
| #3364 | DirectStorage: the decode workers read their requests, each on its own handle (draft) | cada worker lê a própria requisição no próprio handle | não |
| #3362 | Recompiler: pass spatial-only coords to CalculateLevelOfDetail for array textures | passa só as coordenadas espaciais em textura *array* | não |
| #3361 | Tests: make the Windows no-GPU CI job pass on amd-dev again (draft) | CI | não |
| #3357 | Recompiler: add HLSL parity for MSAA image load, msaa_load, and get_resinfo | paridade HLSL para MSAA | não |
| #3356 | D3D12.X: leave releases made inside a list Reset to the late-release thread | deixa os releases do `Reset` para a thread de release tardio | não |
| #3355 | change sub to use cas comparison let rather than direct interlockadd | troca `InterlockedAdd` por CAS | não |
| #3353 | kernelx: count XMemVirtualAlloc address-limit violations per run (draft) | conta violações de limite de endereço por execução | não |
| #3352 | kernelx: report the physical memory layout (XMemGetPhysicalMemoryLayout) | reporta o layout de memória física | não |
| #3351 | Recompiler: keep A16 MIMG bias in its own VGPR before packed coordinates | mantém o *bias* A16 em VGPR próprio | não verificado (área de `D-24`) |
| #3350 | Recompiler: two-pass mesh groups run in whole console waves | grupos de mesh de dois passes rodam em ondas inteiras | não verificado (área de `D-24`) |
| #3349 | D3D12.X: write MEM_NULL_LOAD/MEM_NULL_STORE raw UAVs after fill_nulls in shared_heap | escreve UAVs *raw* de nulo depois do `fill_nulls` | não |
| #3346 | D3D12.X: skip ClearUnorderedAccessView on null or GONE shared UAV descriptors | pula o clear em descritor nulo ou `GONE` | não |
| #3345 | D3D12.X: copy root constants without a temporary buffer (draft) | copia constantes de raiz sem buffer temporário | não |
| #3344 | D3D12.X: memory by owner counts the D3D12 heaps' charge to commit (draft) | memória por dono soma a carga dos heaps | não |
| #3343 | D3D12.X: a memory sample no longer makes the UMA window (draft) | amostra de memória não materializa a janela UMA | não |
| #3341 | Direct DXIL: clamp mip level and guard zero dims in image_sample_*_o offsets | grampeia mip e guarda dimensão zero nos offsets | não |
| #3340 | D3D12.X: XCL_CAST_LIST=1 shares one texture between R32_UINT and R9G9B9E5 | compartilha uma textura entre dois formatos sob switch | não |
| #3339 | Shaders: fix packed SV_ClipDistance/SV_CullDistance widths and channel offsets | conserta largura e deslocamento de canal das distâncias empacotadas | não verificado (área de `D-24`) |
| #3336 | D3D12.X: pipeline and DXC workers run below normal, raised while a title waits (draft) | prioridade de thread dos workers | não |
| #3335 | D3D12.X: port XCL_TEXTURE_SYSMEM (#3039) to amd-dev with L0 heap reclamation (draft) | porte para `amd-dev` | não |
| #3334 | README: document XCL_COPY_THREADS (draft) | documentação | não |
| #3332 | D3D12.X: keep a graphics pipeline's driver blob on disk from a 50 ms build (draft) | mantém o blob do driver em disco após build de 50 ms | não |

## Pull requests mesclados (62)

`merged_at` entre `07:59:14Z` e `15:04:19Z`. Onde o merge está na tabela de commits acima, a descrição vem do
diff lido; onde não está, a coluna diz o que o título declara e o diff **não foi lido**.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| #1683 | DirectStorage: a memory queue that is not realtime gets its own error | `696ff287` | erro próprio `E_MEMORY_QUEUE_PRIORITY` (diff lido) |
| #1599 | DirectStorage: a queue made with AutoSubmitDisabled waits for Submit | `ffdcd331` | NAO VERIFICADO: merge sem diff na API (0 arquivos) |
| #2019 | Memory: enforce placeholder replacement and region bounds | `28bda920` | exige reserva sem comit e checa limites de região (diff lido) |
| #1151 | PE loader: load system DLLs by path as given and do not cache failures | `e5614bc9` | caminho com diretório vai direto ao `LoadLibraryW`; falha não é cacheada (diff lido) |
| #2499 | D3D12.X: the GPU wait watchdog does not miss the wake of an armed wait | `37daab76` | espera armada não perde o wake (diff lido) |
| #2698 | xcl run: the end of a run ends the process past XCL's own exit hook | `fdde2c17` | `end_process_now` fora do hook que aloca (diff lido) |
| #2530 | DirectStorage: reuse small sequential file input buffers | `d8bd9a38` | scratch de entrada reusado por alta marca (diff lido) |
| #1507 | Shaders: reset branch targets per FSSM program and avoid merging across data blocks | `59fd4dde` | `has_intervening_data` impede fusão entre programas (diff lido) |
| #1870 | Direct DXIL: decode inline float constants as f32 for v_cvt_f16_u16 and v_cvt_f16_i16 | `5fc135af` | constantes 240..=248 como f32 (diff lido) |
| #1920 | Direct DXIL: sign-extend D16 image_store halves for SINT textures | `a7dac488` | extensão de sinal no store D16 SINT (diff lido) |
| #2035 | Recompiler: carry store address and control into direct DXIL signatures | `64eb282f` | endereço/controle na assinatura de store (diff lido) |
| #2128 | Recompiler: fix per-lane cross-lane mask lowering bugs | `676f28cb` | `words()` por dword e `v_readfirstlane` por `word()` (diff lido) |
| #2147 | Recompiler: close four mask-taint soundness holes in mesh_wave::transfer | `ce7aba5d` | quatro buracos de taint fechados (diff lido) |
| #2451 | dxil: emit InnerCoverage, ShadingRate, MeshDerivatives, and 64UAVs flags | `2526fd72` | quatro flags no `SFI0`/metadados (diff lido) |
| #2479 | dxil: track VOPC SDWA SDST and buffer/GWS cache barriers in reload::changes | `65d33cdc` | `SDST` do SDWA e três barreiras novas (diff lido) |
| #2501 | dxil: prefer live lanes in PS v_readfirstlane and lane-mask SCC tests | `c18a3b8d` | `live_lanes()` no lugar das helper lanes (diff lido) |
| #2503 | Recompiler: mask bridged V_CMP_* results with EXEC in per-lane lowering | `88c7c438` | máscara por `EXEC` no V_CMP bridged (diff lido) |
| #2504 | D3D12.X: the same root signature set again keeps the root arguments | `94134c73` | `same_layout` evita zerar os argumentos (diff lido) |
| #2534 | DXIL: fix negative preserved denormal qNaN in rm_sqrt and route rm_mad via by_mode | `805f9100` | `0x7FC00000` e `rm_mad` por modo (diff lido) |
| #2587 | DXIL assemble: guard null/empty DXC blobs, null COM interfaces, and 32-bit IR length | `dc86c02e` | guardas de blob/comprimento na montagem (diff lido) |
| #2597 | Recompiler: mark SRC_VCCZ/SRC_EXECZ whole-live in x64_masks S_MOVREL and VOP3 mask ops | `24130608` | `is_per_lane_mask` e fim do pulo de `SRC2` (diff lido) |
| #2761 | Recompiler: use u128 dependency masks for reload invalidation | `0296bed6` | máscara `u128` com teste de equivalência (diff lido) |
| #2781 | Recompiler: Wave32 pixel mask writes kill one SGPR, not a pair | `2dc63f19` | morte de um dword em wave32 (diff lido) |
| #2855 | Direct DXIL: saturate v_pk_*_i16 CLAMP with masked select (NVIDIA) | `a936ab42` | seleção mascarada no lugar de `IMin/IMax` (diff lido) |
| #3237 | D3D12.X: coalesce contiguous WriteProcessMemory runs in write_changed_pages | `cd679bd1` | corridas contíguas de página (diff lido) |
| #3247 | D3D12.X: honor XCL_FRAME_DUMP=0 to disable periodic frame dumps | `780ea34d` | `0`/`false`/`off` desligam (diff lido) |
| #3255 | D3D12.X: check lazy texture level texels without detiling | `64a0027e` | mesmo diff de `da008306` |
| #3288 | Recompiler: add BVH box-grow ULP, ray NaN/Inf inactivation, and triangle mode 0 | `8d1519e7` | ULP de caixa, raio NaN/Inf, modo 0 (diff lido) |
| #3292 | D3D12.X: base pipelines keep their own copy of their shaders, shared by content | `d2ec83de` | mesmo diff de `7e242379` |
| #3294 | Frame clock: a 24 Hz frame interval is a valid one | `063e5163` | mesmo diff de `036978af` |
| #3300 | kernelx: title memory is not made uncached or write-combined on the PC | `0b6363ea` | mesmo diff de `5f3e7250` |
| #936 | D3D12.X: register x64 .pdata unwind info for stub and guard thunks | `7a649b0e` | `UNWIND_INFO`/`RUNTIME_FUNCTION` nos thunks (diff lido) |
| #3369 | D3D12.X: XMemVirtualAlloc GPU heaps go to the coherent window again | `10582c42` | não lido no diff |
| #3284 | D3D12.X: prioritize ranked pipeline preloads | `0ecec4dc` | mesmo diff de `ecf7e400` |
| #3271 | Shaders: prepare post-present pipeline history | `7a572ab2` | não lido no diff (o commit direto `8f075e85` é o mesmo trabalho) |
| #1919 | Recompiler: LDS ds_sub_u32 hides its negation from the driver (RTX 50 refuses it) | `a26b5d7b` | não lido no diff |
| #2418 | D3D12.X: harden PresentX compositor and single-plane sub-rect scaling | `38432914` | não lido no diff |
| #1631 | D3D12.X: fix null device allocation info null-deref, overflow, and RowPitch truncation | `c59c9cf1` | não lido no diff |
| #3229 | D3D12.X: report UMA DXGI backing and D3D12 heap commit without allocating UMA | `961a5f1a` | não lido no diff |
| #3226 | D3D12.X: let independent submits bypass a busy copy pool | `e5786baa` | não lido no diff |
| #3407 | CI: add deterministic issue spam and malware filter | `70c4f9f0` | não lido no diff |
| #619 | XCL_NETWORK=0: IPv4-mapped loopback (::ffff:127.x.x.x) goes through | `aa7ba26a` | não lido no diff |
| #672 | Recompiler: v_ldexp_f16 keeps ±0 and ±inf for any exponent (#658) | `b76563b9` | não lido no diff |
| #2447 | D3D12.X: strip console-only root-signature flags in D3D12SerializeRootSignature | `da421e0d` | não lido no diff |
| #2856 | D3D12.X: keep logic ops on pipelines whose render targets are all UINT | `b5b5800c` | não lido no diff |
| #2873 | D3D12.X: copy texture regions with unaligned footprints through scratch | `3f0875cf` | não lido no diff |
| #2925 | D3D12.X: a split whose Close fails leaves that list out and goes on | `0ae5be47` | não lido no diff |
| #3179 | D3D12.X: remap superseded targets bound through descriptor tables | `b0b61696` | não lido no diff |
| #3200 | Recompiler: patch console FP16 PS exports for 32-bit render targets | `0b6217bd` | mesmo diff de `1cd8d7fe` |
| #3265 | Recompiler: guard 32-bit raw-buffer OOB wraparound in Direct DXIL | `9996c7bc` | não lido no diff |
| #1845 | Recompiler: bridge non-native DPP16/DPP8 VALU ops in the per-lane form | `209ff9f9` | não lido no diff |
| #1946 | Direct DXIL: lower i64 min/max as compare/select | `2be6c01b` | não lido no diff |
| #2082 | Recompiler: direct DXIL makes a pointer to storage again in each block | `1c70f3f7` | não lido no diff |
| #2419 | DXIL: filter OOB triangles, gate no-store emits, and clamp LDS in lower_geom | `e872f23d` | não lido no diff |
| #2485 | Recompiler: honor MSG_GS_DONE emit and cut ops in Direct DXIL and HLSL | `ca9baa63` | não lido no diff |
| #2027 | Recompiler: D16 format loads of UNORM / SNORM data round once to nearest | `f409867a` | não lido no diff |
| #2051 | Recompiler: a 2-bit SNORM store component rounds a half away from zero | `8da3a64f` | não lido no diff |
| #2102 | Direct DXIL: reject invalid stage exports and graphics LDS ops | `848be4c4` | não lido no diff |
| #2183 | Recompiler: preserve zero sign in HLSL f16 multiplies | `60abfb4c` | não lido no diff |
| #2222 | Recompiler: translate ds_permute_b32 as RDNA2 runs it | `1904ec8d` | não lido no diff |
| #2241 | Recompiler: translate v_mullit_f32 and v_cvt_off_f32_i4 as RDNA2 runs them | `3b6a91ed` | não lido no diff |
| #3411 | Tests: fix 4 geometry tests broken on main by split-ES safe-barrier and no-store epilogue merges | `24d21a41` | não lido no diff; é o próprio `head` |

**Contagem contra commits:** 62 merges contra 126 commits de `compare` (dos quais 70 são a janela real). Os
merges `#3200`, `#3255`, `#3284`, `#3292`, `#3294` e `#3300` aparecem **duas vezes** na faixa (commit direto
+ merge), o que explica parte da diferença; o resto é o lote de 1 commit por PR de `12:17`–`12:21Z`.

## Cruzamento com o catálogo

- **Nenhum hash do catálogo na janela.** Os 262 hashes de `introduzido`/`corrigido` de
  `catalogo/defeitos.csv` foram conferidos contra os **126** hashes de commit do `compare` (por prefixo de 7 e
  por hash completo) e contra os 62 `merge_commit_sha`: **zero interseção**. O critério 1 não acionou.
- **Corrige D-xx?** Não por hash. Por área, os candidatos mais próximos são `#2128` (`676f28cb`, máscaras
  cross-lane — mesma família de `D-20`/`D-24` do `VIctory`), `#2479` (barreiras de cache no reload) e
  `#2855` (`a936ab42`, `v_pk_*_i16` — o `CATALOGO` registra `v_dot8_i32_i4` como `D-15` no `VItoriaBr`, não
  este opcode). Ficam como **hipótese**, não como confirmação.
- **Abre defeito novo?** Nada verificado. O caso que merece acompanhamento é `#936` (`7a649b0e`): registrar
  `UNWIND_INFO` para thunks gerados em tempo de execução muda o caminho de exceção, e o teste cobre só o
  encerramento com heap preso.

## Confiança

**Verificado:** os 40 hashes existem na `main` de `ivall/xcl`, com o assunto, a data e o autor citados
(`gh api repos/ivall/xcl/commits/<sha>`); todas as contagens `+A/−B`, o número de arquivos e os nomes de
arquivo das linhas de commit vêm de `stats`/`files` da API. Os 62 `merged_at` e `merge_commit_sha` vêm de
`repos/ivall/xcl/pulls?state=closed` filtrados por `merged_at > 2026-11-29T00:16:18Z`; os 50 PRs abertos vêm de
`gh pr list --state open --limit 50` e continuam `state=open`. `default_branch` conferido (`main`) e igual ao
estado.

**Não verificado:** (a) o diff de `ffdcd331` (#1599), que a API devolve vazio; (b) o diff dos 29 merges
marcados "não lido no diff" — a linha diz o que o título promete; (c) o efeito em runtime de qualquer commit:
os números de ganho (14% menos chamadas de driver em `8f075e85`, 814,3 × 810,0 quadros em `ecf7e400`) são
**medidas do autor**, não reproduzidas aqui; (d) a janela de PRs abertos: `--limit 50` devolve os 50 mais
novos, então o total real é ≥ 50 e não há como afirmar o número exato pelo endpoint usado.

**Dívida antiga intacta:** o `compare` a partir de `fa204595` devolve 126 commits com o mais antigo em
`2026-11-24T01:52:22Z` — ou seja, o cursor continua não sendo ancestral de tudo o que já foi documentado. Os
**449 commits de `2026-11-23T18:55Z` a `2026-11-28T19:48Z`** registrados como `pendencia` no estado seguem
sem documento; esta hora filtrou por data (`> last_run`) e não os tocou.
