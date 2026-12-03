# californiaAlmonds/OpenScarlett — atualização de 2026-12-03 17:00

## Resumo

277 commits entre o cursor `48a98fcd` e o head `4029856e`, nenhum já documentado. Os 40 mais antigos
(2026-11-27T16:33Z a 2026-11-29T04:53Z) estão abaixo; o cursor avança até `abe37fe8`. O bloco é o
maior lote de **conformidade de ABI com o SDK do Xbox** já visto neste repositório — oito `fix(...)`
que alinham vtables, IIDs, assinaturas e layouts de DirectStorage, XG e XMem — mais ferramenta de
diagnóstico de hang/crash e dois merges de ramo local. Zero PRs mescladas na janela: o repositório
integra por merge local e push.

## Commits novos (40 de 277)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `6fe5276c` | californiaAlmonds | feat(diag): log PSO stand-in binds whose draws/dispatches are skipped | `command_list_x.cpp`: em `SetPipelineState`, quando o PSO ligado é um stand-in (`last_pso_is_standin_`), incrementa um contador e loga — um dispatch one-shot pulado pode travar o título, e antes a ligação era silenciosa. |
| `305e4a63` | californiaAlmonds | fix(xg): GFX10 smallest-first slice-major mip layout for tiled textures | `xg_layout.cpp` reescreve `LayoutPlane2D` para o layout real do GFX10 em texturas tiled: tail-block no offset 0 quando existe, depois os mips do menor para o maior, slice-major por plano; `XG_TILE_MODE_LINEAR` continua no caminho antigo. `xg_gpu_untile.cpp` usa `SizeBytes` (não `SlicePitchBytes`) para subrecurso não-tail; `xg_xs_shim.cpp` corrige o `MipTailStartLevel`/`TileSizeBytes` e o multiplicador de `ArraySize`. Testes de layout 2D e 3D ajustados. |
| `b77f7957` | californiaAlmonds | fix(d3d12_xs): keep FenceXProxy inline helpers free of DLL-internal symbols | `proxies_x.h/.cpp`: o ponteiro para `FlushCompletedDeferredCpuWrites` passa a ser guardado no proxy no construtor (`flush_deferred_writes_`) em vez de chamado inline, para que o helper inline não referencie símbolo interno da DLL importada (que não linka de fora). |
| `a270c842` | californiaAlmonds | feat(diag): always log the first XMemVirtualAlloc and scatter-map failures | `xmem_shim.cpp`: os primeiros 16 fracassos de `XMemMapPhysicalPagesScatter` (e de `XMemVirtualAlloc`) passam a ser logados com o motivo, sempre — antes só apareciam no log em modo verboso. |
| `a6959c90` | californiaAlmonds | fix(rdna2): support GFX10 VOP3 interpolation family (0x342/0x343/0x35A, 0x200..0x202) | Desassemblador e interpretador ganham a família VOP3 de interpolação: `DecodeVop3Opcode` mapeia `0x200..0x202` (`V_INTERP_P1_F32`, `V_INTERP_P2_F32`, …) e `0x342/0x343/0x35A` (f16), `rdna2_ir.cpp` e `rdna2_interpreter.cpp` tratam os casos, e o coverage tool sabe montá-los. Antes, shaders que interpolavam por VOP3 caíam em opcode desconhecido. Teste em `test_rdna2_core.cpp`. |
| `97af9bd1` | californiaAlmonds | perf(d3d12_xs): lift uncached graphics and mesh PSOs on the async worker | `AsyncComputeLiftEnabled()` vira `AsyncLiftEnabled(bool is_compute)` e `EnsureLiftedOnBind` passa a mandar para o worker também PSOs gráficos e de mesh quando o DXIL já está em cache — antes só compute saía da thread de draw. `proxies_x.cpp`/`device_x.h` acompanham. |
| `1abe8cdf` | californiaAlmonds | feat(diag): opt-in hardware data watchpoints for stray-write hunting | `hook_dll.cpp`: `OPENSCARLETT_HW_WATCH=0xADDR[:LEN][,…]` arma até quatro watchpoints de hardware (DR0–DR3), com validação de alinhamento e tamanho 1/2/4/8, e reporta o write que disparou. Só diagnóstico, opt-in. |
| `27101c61` | californiaAlmonds | feat(diag): attribute ExecuteIndirect GPU hangs to lifted shaders | `command_list_x.cpp`/`device_x.cpp`: registra os shaders levantados usados por um `ExecuteIndirect` e, num hang, cruza com uma lista de chaves (`s_skip_keys`) lida do ambiente para dizer qual shader levantado estava em execução. |
| `fd2ef837` | californiaAlmonds | fix(dstorage): snapshot physical page arrays at EnqueueRequest | `dstorage_shim.cpp`: no `EnqueueRequest`, quando a opção `DSTORAGE_REQUEST_OPTION_DEST_PHYSICAL_MASK` está ligada, copia a lista de tokens de página do título na hora — o título pode reusar `DestinationPageArray` assim que a chamada retorna. Teste 3B2 em `test_s14_dstorage_x2_iocp.cpp`. |
| `2aecafe4` | californiaAlmonds | fix(dstorage): key the shifted-zlib chunk cache by a unique file id | `DStorageFileImpl` ganha `unique_id_` (`NextUniqueId()`) e o cache de chunks deslocados do zlib passa a usar esse id em vez do caminho do arquivo: dois handles para o mesmo caminho (ou o mesmo caminho reaberto) deixam de compartilhar chunks de conteúdo diferente. |
| `33602c05` | californiaAlmonds | feat(d3d12_xs): implement placed raw UAV creation for retail slot 71 | `device_x.cpp` (+574): `CreatePlacedUnorderedAccessViewX` para o slot 71 do SDK retail, com `IsTypelessDxgiFormat` e mapeamento de formato tipeless para view tipada; header e teste novo em `test_s14_d3d12_barriers_residency.cpp`. Antes o slot devolvia `E_NOTIMPL` e o título abortava o passe. |
| `44e28a83` | californiaAlmonds | fix(d3d12_xs): match SDK 0x20004 queue, command list and device vtables | `d3d12_xs_shim.cpp` (+401/−80): o proxy de descriptor heap passa a expor 11 slots de PC **mais** o slot 11 `GetSamplerBorderColorTableX` do Xbox (`kPcVtblSlotCount`/`kVtblSlotCount` separados); `CommandListX` expõe `ParentDeviceX()` e `LastGuestIndexBufferView()`. Teste `RunRetailV4VtableSlotTest` confere cada slot do SDK 0x20004. |
| `6f848fa0` | californiaAlmonds | fix(dstorage): IDStorageFileX slot 4 is GetHandle per SDK | `dstorage_abi.h` insere `GetHandle()` no slot 4 (devolvendo um handle `GENERIC_READ` novo que o chamador fecha) e empurra a extensão da OpenScarlett para o slot 5; shim e header de compatibilidade acompanham. Antes o slot 4 era outra função e o título recebia lixo. |
| `a002e6ac` | californiaAlmonds | fix(dstorage): match SDK factory/queue vtable order | Reordena os slots de `IDStorageFactoryX`/`IDStorageQueueX`: o `EnqueueSetEvent` migra para `IDStorageQueueX1` (slot 12) e o slot equivalente em `IDStorageQueueX` vira `EnqueueSignal(fence, value)`; acrescenta `IID_IDStorageFactoryX1_Xbox`; ajusta sete testes e samples que instanciavam `IDStorageQueueX` direto. |
| `6527310d` | californiaAlmonds | fix(dstorage): cancelled requests complete with S_OK per SDK | Trabalhador privado ganha um sentinela de curto-circuito: request cancelado completa com `OS_DSTORAGE_S_OK` nos status arrays e **não** registra entrada em `DSTORAGE_ERROR_RECORD`. O teste de cancelamento por tag passa a exigir `S_OK`. |
| `e87f4fb8` | californiaAlmonds | fix(xmem): match SDK XMemTransferMemory and working-set stats ABI | `XMemShim_XMemTransferMemory` passa a receber o enum de orçamento do SDK (não dois ponteiros), `XMemGetWorkingSetStatistics` devolve a estrutura de 0x78 bytes documentada, e `kernelx_shim.cpp` ganha `AllocatedPhysicalPageCount64K()` para preencher os contadores. Teste novo de layout em `test_kernelx.cpp`. Ver Cruzamento (D-03). |
| `7e5682dc` | californiaAlmonds | fix(dstorage): return the SDK DSTORAGE_STATS layout from GetStats | `dstorage_abi.h` define `DSTORAGE_PRIORITY_STATS` e `DSTORAGE_STATS` no layout do SDK (256 bytes); `GetStats` (slot 9 de `IDStorageFactoryX1`) preenche com `memset` e reporta tudo como concluído, para que heurísticas de streaming do título não esperem contadores que este runtime não mantém por prioridade. |
| `f1a60991` | californiaAlmonds | fix(d3d12_xs): drop graphics-only barrier states on compute command lists | `command_list_x.cpp`: em `ResourceBarrier`, estados que só existem em lista gráfica (render target, depth, PS resource, index buffer, resolve, shading rate) são descartados quando a lista é compute; antes um único barrier desses fazia `Close()` devolver `E_INVALIDARG` e a lista inteira era jogada fora. Teste `RunComputeListGraphicsStateBarrierTest`. |
| `6ff84adf` | californiaAlmonds | fix(d3d12_xs): never pass null descriptor heaps to the host driver | `SetDescriptorHeaps` com `NumDescriptorHeaps == 0` passa `0, nullptr` ao driver de desktop em vez de repassar o par nulo do título, que o driver recusa. |
| `f059ba0b` | californiaAlmonds | feat(d3d12_xs): unwind fatal crash stacks with RtlVirtualUnwind | No handler de crash fatal, percorre a pilha com `RtlVirtualUnwind` sobre `.pdata` a partir do `CONTEXT` da exceção, para nomear os frames abaixo de uma falha de driver/UMD com endereço exato em vez de só o topo. |
| `075ea934` | californiaAlmonds | fix(lifter): wave-uniform scalar branches under wave64 emulation | `rdna2_ir.h` ganha `WaveAnyTrue` (OR-reduction uniforme sobre a wave emulada) e `SpvOpGroupNonUniformAny = 335` no lifter; `S_MOV_B32` com `raw_opcode` de `s_mov_b64` passa a tratar a máscara da wave do tamanho certo (64 lanes em wave64, senão `(1<<n)-1`), e `IsExtendedMovB64Sop1` aceita o opcode. Antes, um branch escalar uniforme em wave64 emulada divergia por lane. Teste em `test_rdna2_lifter_live.cpp`. |
| `b87533dd` | californiaAlmonds | fix(xg): match SDK XGTextureAddressComputer layout, vtable, and XGSuggestSwizzleMode | `xg_xs_shim.cpp` (+1.501/−715): o objeto `XGTextureAddressComputer` passa a ter o layout e a ordem de slots do SDK (incluindo `XGSuggestSwizzleMode`), com os campos internos movidos para o fim e os acessores atualizados; sem isso o título lia o vtable errado. |
| `67126774` | californiaAlmonds | test(xg): add SDK layout parity assertions and opt-in oracle test | `tests/test_xg_oracle_parity.cpp` (428 linhas, novo) comparando os `XG_RESOURCE_LAYOUT` da implementação com os da DLL oráculo quando `OPENSCARLETT_XG_ORACLE_DLL` está definida, e pulando limpo quando não; `test_ue5_dxc_xcrdapi_xg.cpp` ganha asserções de layout do descritor de view. |
| `fd139c11` | californiaAlmonds | feat(kernelx): report physical page aliases at crash time | Exporta `OpenScarlettDescribeVa(va, buf, len)` e `OpenScarlettGetPhysicalPageDiagStats` (noexcept, try-lock, zero alocação) e chama do handler de crash de `d3d12_xs_shim.cpp`: dado o VA da falha, diz se ele cai num mapeamento de página física emulado e quais aliases existem. Também entra no `.def` do MinGW. |
| `4ac336dc` | californiaAlmonds | feat(d3d12_xs): dump every thread's stack when PresentX stalls | `d3d12_xs_shim.cpp`: quando `PresentX` para por mais que o limite, enumera as threads do processo, suspende e imprime a pilha de cada uma, para achar quem segura o lock. |
| `319af7c3` | californiaAlmonds | fix(d3d12_xs): route Write*BitValueX on host GPU VAs to the GPU | `CommandListX::TryWriteHostGpuVa`: se o endereço de `Write32/64BitValueX` é um VA de GPU do host (o que `GetGPUVirtualAddress()` devolveu), a escrita vira um comando de GPU (`WriteBufferImmediate`) em vez de escrever na memória de CPU com o mesmo valor numérico — que era memória alheia. Teste `RunRetailHostGpuVaWriteTest`. |
| `3659b98d` | californiaAlmonds | feat(d3d12_xs): profile busy threads during a PresentX stall | Amostra todas as threads por ~5 s durante o stall e imprime as pilhas mais quentes, agregadas por início de função (módulo+RVA), para nomear depois por símbolo. |
| `ac5898f8` | californiaAlmonds | feat(d3d12_xs): optional periodic busy-thread profile | Torna o perfil periódico configurável (`OPENSCARLETT_HANG_DUMP_SEC` e o novo intervalo) em vez de um único dump de 40 s, com a variável lida uma vez por `call_once`. |
| `ee996796` | californiaAlmonds | fix(dstorage): re-read physical page tokens when a request executes | Corrige o commit anterior no mesmo dia: o título pode **comprometer** tokens de página depois do `EnqueueRequest`, então a leitura passa a ser no momento da execução, com `ReadPageTokensSafe` (`__try`, devolve `false` se a memória do título sumiu). O comentário do teste 3B2 é atualizado para a medição em título retail. |
| `57c15590` | californiaAlmonds | fix(d3d12_xs): make hang profiler unwinds and crash hooks fault-safe | Os hooks de crash passam a ser removidos no `DllMain` (um teste faz `FreeLibrary` e o handler pendurado falhava em toda exceção depois) e os unwinds do profiler ganham guarda de faixa. |
| `9bffe884` | californiaAlmonds | perf(loader): hot-patch MWAITX to PAUSE instead of trap-and-sleep | `HotPatchToNopsThreadSafe` ganha `first_byte` e o loader reescreve `MWAITX` como `PAUSE` em CPUs sem `MONITORX`, em vez de deixar o trap e dormir; teste novo em `test_minecraft_perf_hardening.cpp`. |
| `713702d9` | californiaAlmonds | perf(d3d12_xs): stop tile remaps from scanning every placed texture | `placed_tex_res_to_va_` passa a guardar `{va, footprint}` e o mapa a ser ordenado por VA: a invalidação por remap e a busca de janelas sub-256 B visitam só entradas vizinhas, sem chamar o driver por textura. |
| `1fdf92f4` | californiaAlmonds | perf(kernelx): export VA map generation counter and add VQ cache header | Header novo `include/openscarlett/core/va_query_cache.h` (397 linhas) e export `OpenScarlettGetVaMapGeneration()`: um contador monotônico incrementado (`acq_rel`) depois de qualquer operação que desmapeie, libere, descomprometa, remapeie ou reproteja VM do título, para invalidar caches de `VirtualQuery`. |
| `2b75e630` | californiaAlmonds | perf(d3d12_xs,dstorage): cache VirtualQuery hot paths and add try-lock deferred write flush | Substitui as chamadas diretas de `VirtualQuery` em `command_list_x`, `command_queue_x`, `device_x` e `dstorage_shim` pelo cache do header acima, e troca o flush de escritas diferidas por try-lock; saldo de −207/+111 linhas, ou seja, majoritariamente remoção. |
| `7925a7d0` | californiaAlmonds | test(kernelx,d3d12_xs): verify VA cache invalidation and deferred write flush | Testes: a geração de VA invalida a entrada do cache quando uma página é liberada/removida, e escritas de CPU diferidas continuam chegando via `FlushCompletedDeferredCpuWrites(false)` sob polling concorrente de fence. |
| `d923eb9a` | californiaAlmonds | Merge branch `perf/vq-hotpath` | Merge do ramo local acima; o conteúdo é `1fdf92f4` + `2b75e630` + `7925a7d0`, já descritos. |
| `d5ba5d63` | californiaAlmonds | fix(d3d12_xs): keep deferred CPU writes flushed under a blocking lock | Reverte parte do try-lock de `2b75e630`: remove `rescan_requested` e mantém o flush sob lock bloqueante, porque a variante try-lock perdia escritas quando o lock estava tomado. |
| `88dec390` | californiaAlmonds | fix(d3d12_xs): sanitize shim-injected barriers and illegal ops on compute/copy lists | Header novo `d3d12_barrier_sanitize.h` (220 linhas) com as regras por tipo de lista, usado por `command_list_x.cpp` (+390/−233): barriers injetados pelo shim e operações gráficas em lista compute/copy são convertidos ou descartados para que `Close()` nunca devolva `E_INVALIDARG`. Também remove o `RecordList` condicionado por `g_retail_fast_cmdlist` e passa a registrar sempre. |
| `aded2b0d` | californiaAlmonds | test(d3d12_xs): verify compute/copy shim-injected barriers and retail tracked state | Teste `RunComputeAndCopyInjectedBarrierTest` (283 linhas) para o commit anterior: lista compute e copy com barriers injetados fecham sem erro. |
| `abe37fe8` | californiaAlmonds | Merge branch `fix/compute-close` | Merge do ramo local; conteúdo é `88dec390` + `aded2b0d`. **É o último commit documentado desta execução** e vira o cursor. |

## Pull requests abertos (0 acima do cursor)

Duas abertas no total, ambas com número ≤ `#66`: a `#66` foi criada em 2026-11-27T16:52Z, três horas
depois do `last_run` (13:05Z), mas tem número igual ao cursor e por isso não entra como "acima".
Nenhuma PR nova de número maior foi aberta na janela.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| — | — | — | nenhuma acima de `#66` |

## Pull requests mescladas (0)

O repositório integra por merge local e push direto: os 42 merge commits da janela
(`d923eb9a`, `abe37fe8`, `49b75ee8`, `7393415c`, …) são merges de ramo local, não de PR. A API
`pulls?state=closed` devolveu zero PRs com `merged_at` na janela.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| — | — | — | nenhuma |

## Cruzamento com o catálogo

- **Nenhum hash coincide.** Os 250 hashes devolvidos pelo `compare` foram conferidos contra as 270
  linhas de hash de `catalogo/defeitos.csv` (24 delas do próprio OpenScarlett): zero interseção.
- **D-03 (`OpenScarlett`), por mecanismo, em `e87f4fb8`.** O catálogo registra
  "`XMemGetWorkingSetStatistics` com assinatura de um argumento e detecção por `VirtualQuery`"
  (introduzido `669f0b9`, corrigido `675d9f4`). `e87f4fb8` mexe de novo **na mesma função**: passa a
  devolver a estrutura de 0x78 bytes e ajusta a assinatura de `XMemTransferMemory` ao enum de
  orçamento do SDK. É a mesma classe de erro de ABI, não o hash do catálogo.
- **D-01 (`OpenScarlett`), por mecanismo, em `44e28a83`, `6f848fa0`, `a002e6ac` e `7e5682dc`.** D-01 é
  "DirectStorage lê o pedido do título no layout de desktop, não no layout Xbox". Os quatro commits
  alinham vtables, IIDs, a ordem de slots de `IDStorageQueueX`/`X1` e o layout de `DSTORAGE_STATS`
  com o SDK. D-01 foi corrigido em `76adeff`; estes são outras quatro divergências de layout na
  mesma família.
- **D-14 (`OpenScarlett`), por mecanismo, em `f1a60991` e `88dec390`.** D-14 é "listas com `Close()`
  falho eram descartadas sem honrar as escritas de CPU diferidas" (`f7566aa` → `022a8b2`). Os dois
  commits atacam a causa do `Close()` falho (`E_INVALIDARG` por barrier/estado gráfico em lista
  compute/copy), com o sanitizador e o descarte por tipo de lista.
- **D-12 (`OpenScarlett`), por mecanismo, em `d5ba5d63`.** D-12 é espera síncrona de fence no caminho
  de submissão. `d5ba5d63` reverte um try-lock que **perdia** escritas diferidas e mantém o flush sob
  lock bloqueante — decisão oposta à de D-12, tomada com o custo medido; não é o mesmo defeito.
- **Abre defeito novo?** `d5ba5d63` desfaz parte de `2b75e630` no mesmo dia — os dois estão
  documentados acima, e a reversão é explícita no diff (remove `rescan_requested` e o caminho
  try-lock). Fora isso, nada nos 40 indica defeito novo. **NAO VERIFICADO** por execução.

## Confiança

- **Verificado:** os 40 diffs lidos de `commits/{sha}`. Os hashes vêm do
  `compare 48a98fcd...4029856e`. Dois deles são merge commits de ramo local (`d923eb9a`,
  `abe37fe8`) e o conteúdo já está descrito nos commits que trazem — não foram contados duas vezes na
  contagem de "commits novos com conteúdo próprio", mas ocupam linha na tabela porque estão na faixa.
- **Divergência registrada:** o `compare` acusa **277** commits e a API devolve **250**; os 27 mais
  antigos da faixa não foram lidos. Zero PRs mescladas na janela contra 42 merge commits de ramo
  local é coerente com o fluxo do repositório, mas não foi possível confirmar por PR: não há PR.
- **Não verificado:** nenhum `ctest`, nenhuma GPU, nenhum título. Os números de layout
  (`0x78` bytes de working set, 256 bytes de `DSTORAGE_STATS`, 11 slots de vtable) são os que o
  próprio diff declara; não foram conferidos contra o SDK por esta rotina.
