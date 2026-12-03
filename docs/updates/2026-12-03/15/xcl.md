# ivall/xcl — atualização de 2026-12-03 15:00

## Resumo

Nenhum commit novo no head (`a815de93` é o mesmo da execução anterior), **zero PRs mescladas** na
janela e **224 PRs abertas** acima do cursor `#3487` — três delas criadas nesta hora. O documento é
a dívida de **342 commits** atrás do cursor: os 40 mais antigos ainda sem documento, de `30122062`
(29/11 17:25Z) a `9dacd607` (30/11 00:34Z). A faixa é a da **dívida de PRs antigos do recompilador**:
tradução de ISA (`abs`/`neg` do VOP3, `ADD_TID_ENABLE`), ABI de D3D12.X (`NodeMask`, samplers
estáticos, `ResolveQueryData`), XAudio2/XGameRuntime (XMA, task queue, `XNetworking`) e o cache de
pipeline (compilações largas limitadas pelo commit livre).

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `30122062` | KOLESNiii | Shaders: startup preparation builds a split program's whole, not its chain | A preparação obrigatória (`prepare_compiled_compute`, usada por `xcl run`, pelo corpus de PSO e pelos milestones) construía cada programa split de compute **três vezes**: o DXIL inteiro sob a raiz ABI (`.pso`), cada peça sob a raiz de cadeia (`.chain.pso`) e o inteiro de novo. Passa a construir o blob inteiro e só constrói as peças quando o inteiro não compila ou não pode ser mantido. |
| `2aeec61c` | thisguyStan | D3D12.X: with XCL_LOOK_STATS=2 split a present's time on the submitter | Numa placa NVIDIA de 16 GB os presents tomavam 93 % do tempo da thread de submissão (#2688) e o perfil só tinha uma entrada. Com `XCL_LOOK_STATS=2`, `Present`/`Submit` ganham quatro entradas novas (`api_cost.rs` +41) — espera do lock do presenter, espera da cópia do frame anterior, etc. |
| `a899ec90` | Foniass | Recompiler: direct DXIL optimizer runs to a fixed point with new passes | `optimize()` repete as passagens até 4 vezes enquanto alguma muda a função, e ganha forwarding store→load intra-bloco, eliminação de store morto para allocas escalares que não escapam (os slots de registro da forma compacta) e remoção de código morto associado. +906/−259, quase tudo em `module/opt.rs`. |
| `54544682` | Foniass | Tests: the stand-in race test keeps the let-go pipeline on its thread | O teste de corrida do stand-in (#2369) esperava que o pipeline do vencedor fosse liberado com a última shell; na `main` ele sai por `late_release` (fica retido até as filas passarem as listas que podem ligá-lo). O teste passa a soltar a referência explicitamente. |
| `75b65db6` | Prime1997 | Merge PR #1387 — decode RDNA2 instructions without hashing or scratch Vecs | `gpu/rdna2.rs` (+297/−19): o decodificador troca hash e `Vec` temporários por tabelas indexadas por encoding→opcode, guardando as codificações primárias em ordem de prioridade da especificação. |
| `9b7e5e5b` | Prime1997 | Merge PR #1872 — isolate the default data folder per process | `state.rs`: `DEFAULT_DATA_DIR` vira `OnceLock` inicializado sob demanda num diretório temporário por processo, em vez de um caminho fixo compartilhado entre execuções/testes. |
| `75093adf` | Prime1997 | Merge PR #1681 — XTaskQueueIsEmpty counts delayed callbacks not yet due | `XTaskQueueIsEmpty` passa a considerar callback atrasado ainda não vencido como **pendente** (o `libHttpClient` conta com isso); a ordem de lock é documentada como timer→items→state. |
| `d2067bef` | Prime1997 | Merge PR #1753 — unregistering an association callback cancels it | O callback de associação enfileirado ganha estado (`Done`/`Running`): desregistrar antes de rodar impede que ele chame o contexto do título, e o `wait` do unregister espera só o que está rodando — fecha o use-after-free do contexto. |
| `cb802468` | Prime1997 | Merge PR #1844 — resolve deep DXIL SSA joins without recursion | `dxil/ssa.rs` (+116/−63): joins selados passam a ser resolvidos por uma fila iterativa (`ReadJoin { block, preds }`) em vez de recursão, o que estourava a pilha em CFG profundo. |
| `fdc00d25` | Prime1997 | Merge PR #1287 — an XMA voice keeps the decoder's channels beyond 8 | `xaudio2.rs`: o formato PCM16 da voz usa o número de canais da voz (clamp 1..64, o `XAUDIO2_MAX_AUDIO_CHANNELS`) em vez dos 8 do decodificador XMA — o buffer de silêncio para áudio indecodificável era dimensionado pelo valor errado. |
| `7f77c442` | Prime1997 | Merge PR #1154 — a task queue's termination callback runs on its completion port | O callback de término pendente passa a ser empurrado para `PORT_COMPLETION` (`termination_cb_pending` no estado da fila), em vez de rodar na thread que chamou `Terminate`. |
| `2bfb6d1a` | Prime1997 | Merge PR #1684 — GetThreadName/SetThreadName set the Win32 error of NT failures | Falha de `Set/GetThreadDescription` (HRESULT_FROM_NT) passa a virar o erro Win32 correspondente via `RtlNtStatusToDosError`, em vez de deixar `GetLastError` intacto. |
| `1c5acde4` | Prime1997 | Merge PR #1728 — retain incomplete XMA frame continuations | Quando a continuação de um frame XMA não cabe no pacote, os bits restantes ficam bufferizados para o pacote seguinte (`continuation_complete` calculado por `num_bits_prev_frame <= remaining_packet_bits`), em vez de serem descartados. |
| `22a5895c` | Prime1997 | Merge PR #1119 — thread callbacks wait for a DLL to be initialised | `loader.rs`: `DLL_THREAD_ATTACH`/`DETACH` só são chamados para módulos **prontos** (o executável e DLLs cujo `PROCESS_ATTACH` já rodou), como o loader do Windows — antes uma DLL ainda sendo mapeada por outra thread podia receber callback antes de ser executável. |
| `a2b4c7c1` | Prime1997 | Merge PR #1350 — a VS's layer and viewport index reach the rasteriser | O VS que exporta `SV_RenderTargetArrayIndex`/`SV_ViewportArrayIndex` (system values 4/5) passa a emitir o vetor misc logo depois da posição: layer em `z[10:0]`, viewport index em `z[19:16]`. |
| `0ac79318` | Prime1997 | Merge PR #1292 — XNetworkingVerifyServerCertificate reads URLs of any length | `request_url()` consulta `WINHTTP_OPTION_URL` em duas passadas: se o buffer for pequeno, a chamada devolve o tamanho necessário e a segunda leitura traz a URL inteira, em vez de truncar. |
| `686c7dbe` | Prime1997 | Merge PR #1682 — an executable loaded as a library does not run its entry point | `loader.rs`: um `.exe` carregado como biblioteca é mapeado mas **não** tem o entry point chamado como `DllMain` (antes `mainCRTStartup` rodava com os argumentos de DllMain e o load devolvia 0). |
| `8ccca2a4` | Prime1997 | Merge PR #2058 — VOP3 abs/neg on shift-add and align ops act on the sign bit | `v_lshl_add_u32`/`v_add_lshl_u32` (e as formas de align) passam a aplicar `abs`/`neg` no **bit de sinal** da fonte, como uma operação float faria (RDNA2, referência AnyPS5#25964); o emissor e o lowering direto foram alinhados. |
| `91244db9` | Prime1997 | Merge PR #1030 — vectorize XMA2 ImdctPlan::imdct_half with runtime AVX2+FMA | A IMDCT meia-tamanho do XMA2 ganha caminho AVX2+FMA escolhido em runtime, com twiddles por estágio pré-calculadas (`exp_r`/`exp_i`, `W_M^{+k}`) e queda para o caminho escalar. |
| `a41c75af` | Prime1997 | Merge PR #3474 — the stand-in race test keeps the let-go pipeline on its thread | Mesmo conteúdo de `54544682` (rebase do teste). |
| `953764d9` | Prime1997 | Merge PR #2197 — expand pls_quota integration tests for disk free space and file attributes hooks | `tests/pls_quota.rs` passa a cobrir `GetDiskFreeSpaceA/ExA/ExW`, `AreFileApisANSI` e os hooks de atributos de arquivo, com `GetLastError`/`SetLastError` preservados. |
| `07eec51e` | Prime1997 | Merge PR #2167 — expand low_va integration tests for PE header and directory invariants | Testa que o `xcl.exe` abre mão de ASLR de alta entropia (memória do título abaixo de 2^40, #585) e valida `IMAGE_FILE_LARGE_ADDRESS_AWARE` (`0x0020`) e os diretórios do PE. |
| `38ead5c7` | Prime1997 | Merge PR #349 — pixel comparison samples apply their LOD bias | SM 6.6 não tem sample de comparação com gradiente: para cada pixel do quad o emissor monta uma pegada centrada na sua coordenada, avalia as **quatro** amostras (para as derivadas verem o quad inteiro) e só então seleciona, aplicando o bias de LOD. |
| `45ebed10` | Prime1997 | Merge PR #1170 — a `..` in a console path stops at its mount's root | `vfs.rs`: `below_mount()` resolve `.`/`..` dentro do alvo do mount — um `..` para no root do mount, como no root de um drive no Windows —, então nenhum caminho de console nomeia arquivo fora da pasta montada. |
| `730fccd1` | Prime1997 | Merge PR #2066 — a V# with ADD_TID_ENABLE indexes buffers by lane | `ADD_TID_ENABLE` (palavra 3 do V#, bit 23) sem `IDXEN`: a lane vira o índice do buffer (RDNA2, AnyPS5#21970), em vez de o offset sair só do `vaddr`. |
| `56ac81e2` | Prime1997 | Merge PR #1149 — an XMA voice reports no bytes required | Para voz XMA (não Opus), `BytesRequired` é sempre 0, como manda a documentação de `IXAudio2VoiceCallback::OnVoiceProcessingPassStart`; Opus mantém a contagem. |
| `b2fd5f36` | Prime1997 | Merge PR #2112 — convert integer PS inputs to float in v_interp_p2_* | O DXIL direto passa a converter entradas inteiras de pixel shader para float nas interpolações `v_interp_p2_*`, carregando o `component_type` do input na assinatura (`ps_in`) e escolhendo o `CastOp` certo. |
| `7ed11d02` | Prime1997 | Merge PR #1083 — harden take_slot_zero against TEB UAF and stale MOVED entries | `tls.rs` (+186/−30) e um teste novo de 247 linhas: o slot zero de TLS guarda um `ThreadHandle` que confere a geração do TEB antes de escrever, e entradas `MOVED` obsoletas são descartadas. |
| `9ad265a6` | Prime1997 | Merge PR #2182 — the per-lane form takes f16 converts and products from #1426 | Remove 13 linhas de `recomp/lower.rs`: o caminho per-lane deixa de desviar os conversores e produtos f16 e passa a usar a implementação de `#1426`. |
| `a7980178` | Prime1997 | Merge PR #2753 — a 3-D texture XG cannot size is taken at its texels' bytes | Para textura 3D que o XG não diagrama (render targets: LUTs RGBA16F 33×33×33 de um título retail, 512 KiB de distância), o tamanho em memória do título passa a ser `texels × bytes por texel` em vez de 0 — sem tamanho, o `vram` dava ao recurso todas as tiles da textura do PC como páginas no endereço (18 páginas no caso). |
| `52f02888` | Kalmarv | D3D12.X: canonicalize single-node NodeMask 1 to 0 so precompiled driver blobs hit at runtime | Em adaptador single-GPU, `NodeMask` 1 e 0 significam o nó 0; o `canonical_node_mask()` converte 1→0 para que blobs de driver pré-compilados offline (`NodeMask = 0`) acertem o cache quando o título passa 1 — e a chave de build segue a mesma canonicalização. |
| `2308e9dc` | Kalmarv | Shaders: accept driver-cache gfx and compute filenames in warm mesh receipts | O recibo de aquecimento de mesh aceita o par de arquivos do cache de driver (`gfx-*`/`tp-ms-*` mais um `*.pso`), além do formato antigo. |
| `281f32ea` | Kalmarv | D3D12.X: build split pieces as wide as the commit left allows | Um build de worker de preload/backlog que ninguém espera construía todas as peças da cadeia de dispatch na própria thread, em série, e a preparação de startup fazia o mesmo — num programa split isso é a soma das compilações. Passa a abrir até `memory_reserve()` (reserva de commit em GB) de compilações simultâneas. |
| `c110ed8d` | Kalmarv | D3D12.X: big driver compiles go as wide as the commit left allows | Pipelines gráficas, de mesh e de compute entre `huge_pso_bytes` (256 KB) e a classe gigante de 4 MiB tomavam **um** slot de background (dois com um bind esperando), independentemente do commit livre; com 20+ GiB livres o semáforo `big_compiles_at_once` sobe conforme a memória disponível, para pipelines de 2,5–3,6 s não serializarem. |
| `1a5d6b38` | Kalmarv | DXIL: enable DispatchChain scratch slot reuse by default | Liga por padrão o reuso de slots de scratch da cadeia de dispatch: valores SSA transportados reusam slots entre peças de tempo de vida disjunto (`end < start`), e o slot zero continua sendo a tag. |
| `ada50ec5` | Kalmarv | Recompiler: keep guest LDS accesses below the native barrier counters | Limita o topo do LDS do título a 8191 (`lds_top < 8191`), deixando o topo da faixa para os contadores de barreira nativos. |
| `ea16db8b` | Kalmarv | Tests: query distinct texture dimensions within one wave | Teste em `msaa_tests.rs`: lanes alternadas consultam duas SRVs de tamanhos diferentes; se o índice de descritor fosse escalarizado, a onda inteira devolveria a largura de uma textura só. |
| `69f704ee` | Kalmarv | Shaders: precompile mesh producer compute passes directly into translated and driver caches | As passagens de compute produtoras de mesh passam a ser pré-compiladas direto nos caches traduzido e de driver (antes só o resultado DXC do caminho HLSL era cacheado), via `console_mesh_cs_with()` em `recomp/pso.rs`. |
| `3da46354` | Kalmarv | Shaders: cache GS pipelines' compute pass and precompile recorded pairs | A passagem de compute de um pipeline VS+GS legado (`console_geometry`) era traduzida (e compilada) de novo a cada pipeline e a cada execução; passa a ser cacheada pela chave dos dois containers (`geometry_key_blob`), com precompilação dos pares gravados. +214/−21. |
| `9dacd607` | Kalmarv | D3D12.X: a PS's static samplers start at register 0 whatever its VS | Um PS de console era traduzido com `sampler_base` = número de samplers estáticos do VS com que foi linkado, então a tradução (e o nome do arquivo traduzido/v2) dependia do VS. Agora os samplers estáticos do PS começam em 0 e `xcl shaders --precompile` traduz cada PS sozinho, com o mesmo nome. |

## Pull requests abertos (224 acima do cursor)

O cursor `last_pr_number` continua em **`#3487`** e **não avança**: há 224 PRs abertas acima dele e só
as mais recentes foram lidas. Total aberto no repositório hoje: **300** (três páginas de 100 cheias).
As três criadas nesta hora estão marcadas com ★.

| # | Título | Proposta (do corpo) | Cobre defeito conhecido? |
|---|---|---|---|
| ★ `#3794` | README: document XCL_LIVE_RESERVED | Documenta `XCL_LIVE_RESERVED`, lido em `hle/d3d12x/vram.rs` e ausente da lista de switches do README. | Não |
| ★ `#3793` | Recompiler: read VS / PS spill slots from their shadows in direct DXIL | O tradutor direto recusava qualquer VS/PS em que `v_readlane` lê um slot de spill de `v_writelane` a partir da **sombra escalar** (`upper_lanes::Read::Shadow`). | Não por hash; classe de D-06 (leitura por lane) |
| ★ `#3792` | Recompiler: split wave64 half-local masks read their words from the first lane | Contorno do grupo 6 do fuzzer de #3716: na forma split (wave64 rodando como duas ondas de 32 lanes), a leitura da palavra de máscara usava a lane errada. | Não por hash |
| `#3791` | D3D12.X: remember only accepted private upload waits | Uma espera falha no fence de upload privado podia ser gravada como satisfeita e submits seguintes pulavam a espera. | Não por hash |
| `#3790` | D3D12.X: refresh staged texture states before submission | O título pode mudar o estado de uma textura enquanto o XCL enche o staging de CPU; a PR re-lê os estados sob o turno da fila nativa antes de gravar a transição. | Não |
| `#3789` | DirectStorage: report file bytes before decompression | Atribuição opt-in dos bytes lidos por arquivo antes da decodificação, incluindo o que o Windows devolve do cache de arquivo. | Não |
| `#3787` | README: document XCL_RESERVED_SPARES | Documenta switch lido em `vram.rs`. | Não |
| `#3786` | Recompiler: a PS export after leaving WQM tests no ballot word | Corrige #3772: PS que salva EXEC, alarga com `s_wqm`, roda laço com saída por lane e exporta sob `EXEC = wqm(entrada) & entrada` testava a lane errada. | Não |
| `#3785` | Recompiler: run through execz skips over regions that only narrow EXEC | Continuação de #3591: atravessa skips `execz` por regiões que só estreitam EXEC. | Não |
| `#3784` | Recompiler: split wave64 bit tests read the mask word from the first lane | Contorno de #3779: `Lw::lanebit` testava o bit da lane com a palavra de máscara da metade errada. | Não |
| `#3783` | README: document XCL_PLACE_MAP_WAIT_MS | Documenta switch lido em `vram.rs`. | Não |
| `#3782` | README: document XCL_WATCH_HOT | Documenta switch lido em `title_textures.rs`. | Não |

As 212 restantes acima do cursor (`#3488`–`#3781`) foram **contadas, não lidas** nesta execução.

## Pull requests mescladas (0)

Zero `merged_at > 2026-12-03T15:06Z`. A lista fechada do repositório foi paginada até o `updated_at`
cair abaixo do cursor e nenhuma PR mesclada apareceu na janela.

## Cruzamento com o catálogo

- **Não corrige nenhum D-xx por hash.** Os 40 hashes contra os 270 tokens de `catalogo/defeitos.csv`
  (inclusive por prefixo de 7): zero interseção.
- **Por mecanismo**, `9ad265a6` mexe exatamente na classe de **D-06/D-07** daquele repositório
  (produtos/conversores f16 do caminho per-lane voltam a usar a implementação de `#1426`), e
  `8ccca2a4` (abs/neg no bit de sinal) é a mesma família de **D-04** (`carry-ins`/máscara lidos do bit
  errado). `730fccd1` (`ADD_TID_ENABLE` por lane) é a classe de **D-06** (leitura por lane).
- **Abre defeito novo?** Não identificado nos diffs. `1a5d6b38` liga por padrão o reuso de slots de
  scratch da cadeia, com a garantia de que o slot zero é a tag e que o reuso só ocorre com tempos de
  vida disjuntos — é mudança de comportamento sem caso de título citado.

## Confiança

- **Verificado**: os 40 commits foram lidos **pelo diff** (`files[].patch` da API de commit), e o
  recorte foi por hash: os 250 devolvidos pelo `compare` foram filtrados contra todos os documentos de
  `docs/updates/` e `docs/analises/`, sobrando estes 40 sem documento anterior.
- **Verificado**: `compare/86e96d09...a815de93` devolve `status=ahead`, `ahead_by=342`, `behind_by=0`.
  O 40º commit documentado é `9dacd607`, que passa a ser o cursor.
- **Não verificado**: nenhuma PR foi mesclada nem testada; nada foi compilado. Números de tempo
  (2,5–3,6 s por pipeline, 93 % do present) são dos autores.
- **Divergência aberta**: a execução de 17:00 mediu 292 commits a partir de `9335bc0d`; hoje a mesma
  consulta devolve 292, mas a partir do cursor dela (`86e96d09`) devolve 342 — mais do que os 292
  menos os 40 documentados. A soma não fecha; registrado em `_triagem.md` e `_falhas.md`. O cursor
  está confirmado por hash (é o 40º commit da faixa anterior).
- **Limite**: `compare` entrega 250 commits por chamada e não pagina; 92 commits desta faixa não
  foram lidos nesta execução.
- **Cursor de PRs**: mantido em `#3487` de propósito, porque 212 PRs acima dele não foram catalogadas.
