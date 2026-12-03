# californiaAlmonds/OpenScarlett — atualização de 2026-12-03 15:00

## Resumo

Nenhum commit novo no head (`4029856e` é o mesmo da execução anterior), zero PRs abertas acima do
cursor `#66` e zero mescladas na janela. O documento é a dívida de **210 commits** atrás do cursor: os
40 mais antigos sem documento, de `ce0d9aae` (29/11 04:55Z) a `d80be221` (30/11 07:44Z). A faixa é a
da **virada para UMA de verdade**: buffers de título em arenas L0 `WRITE_BACK` mapeadas
permanentemente, serviço de write-watch com journal fatiado e VEH, anel de histórico de VA, readback
mesclado em três vias para não perder escrita de CPU — e, no começo, o *clamp* GPU-side dos argumentos
de `ExecuteIndirect` e o relicenciamento para GPL-3.0-or-later.

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `ce0d9aae` | californiaAlmonds | perf(d3d12_xs): make barrier-sanitize log throttling lock-free | `ConsumeBarrierLogSlot` roda em toda barreira reescrita e em todo comando ignorado por ilegal em lista — muito depois do teto por site — e tomava um mutex de processo. Passa a usar `std::atomic<const char*> s_keys[96]`, `s_counts[96]` e `s_overflow`, sem lock. |
| `d400676b` | californiaAlmonds | fix(dstorage): snapshot page tokens at Submit, not at execution | Os page tokens físicos passam a ser relidos no **Submit** (o ponto de entrega do título) e outra vez na execução, onde só entradas ainda 0 tomam o valor vivo. `auto_v29..v32` contaram ~2.000 tokens que mudaram entre enfileirar e executar; se o título trocou o array depois do Submit, já o reusou — escrever nas páginas novas sobrescrevia memória alheia (o `v32` morreu numa vtable zerada em memória mapeada do título). |
| `b4cbae8a` | californiaAlmonds | fix(d3d12_xs): only skip draw/mesh ExecuteIndirect on compute lists | O gate de lista de compute pulava **toda** assinatura que não fosse `DISPATCH`, inclusive `DISPATCH_RAYS`, que lista de compute aceita. Passa a pular só `DRAW`, `DRAW_INDEXED` e `DISPATCH_MESH`, e registra o tipo de ação e o stride dos primeiros pulos. |
| `128dbc53` | californiaAlmonds | feat(d3d12_xs): richer device-removed and crash diagnostics | DRED passa a listar **todos** os nós de auto-breadcrumb (nome da fila/lista, completos/total, operações em volta do cursor) e diz quando nenhum está pendente — o que aponta para espera entre filas, não lista travada. Filas do host ganham nome `OSQ<n>_<tipo>`. O dump de crash fatal passa a informar quanto dos 4 KiB/64 KiB em volta de cada alvo está zerado (distingue página descartada/remapada de sobrescrita pontual). |
| `3652c360` | californiaAlmonds | fix(d3d12_xs): clamp GPU ExecuteIndirect DISPATCH args and log EI-ARGS | Guarda de compute SM 5.0 no lado da GPU (`OPENSCARLETT_EI_CLAMP`, ligado por padrão em GPU real) antes do `ExecuteIndirect` nativo para assinaturas `DISPATCH` em listas DIRECT e COMPUTE: copia `[effective count]` registros de argumento para um anel sombra de 8 slots por lista preservando os campos não-dispatch, limita cada dimensão a ≤ 65.535 e zera (X,Y,Z) quando `X*Y*Z` passa de `OPENSCARLETT_EI_MAX_…`; grava contagem clampada, acertos de clamp, o registro 0 cru e os primeiros 64 bytes em offsets fixos para o log `EI-ARGS`. +1.250/−24 em 5 arquivos. |
| `92c4f676` | californiaAlmonds | test(d3d12_xs): verify ExecuteIndirect DISPATCH clamp guard on HW GPU and WARP | Teste de 359 linhas com buffers de argumento em heap DEFAULT residente na GPU: `(4,1,1)` normal, contagem+root constant com stride 16, dimensão absurda `0xFFFFFFFF`, produto absurdo e dispatch em lista COMPUTE, conferindo contadores atômicos de UAV e término sem remoção de device. |
| `09390d05` | californiaAlmonds | Merge branch 'fix/ei-dispatch-args' | Merge do ramo acima (mesmos arquivos, +1.609/−24 no total). |
| `67d07375` | californiaAlmonds | fix(d3d12_xs): walk every DRED breadcrumb node on device removal | O dump parava em 32 nós, todos listas internas de barreira já terminadas, e a lista pendente mais adiante nunca aparecia (`auto_v36`). Passa a percorrer a lista inteira (até 65.536), imprimindo **todo** nó pendente e os primeiros concluídos. |
| `9a70c8bc` | californiaAlmonds | fix(d3d12_xs): execute retail indirect args from title memory | Em título retail UMA, os argumentos indiretos que a CPU escreveu existem só na memória do título; o buffer de argumentos do host guarda o que foi enviado na criação. `auto_v38` registrou o primeiro dispatch indireto lendo um ponteiro de CPU como contagens (859.056.064 × 32.759 × 18.432 grupos — o `DEVICE_HUNG` da execução). Agora a origem é registrada (`EI-SRC`) e o range não escrito pela GPU é lido da memória do título. |
| `7b849215` | californiaAlmonds | test(d3d12_xs): add retail ExecuteIndirect title-memory args regression test | Teste de 268 linhas: buffer de argumento guest-backed em página de `VirtualAlloc` via `CreatePlacedResourceX` (slot 44), `DISPATCH (3,1,1)` escrito pela CPU na memória do título; exige que range não escrito pela GPU use a memória do título e range escrito pela GPU use o buffer do host, em HW e WARP. |
| `3d3bd918` | californiaAlmonds | chore(license): relicense OpenScarlett from MIT to GPL-3.0-or-later | Troca a licença para GPL-3.0-or-later (texto verbatim da gnu.org, +674 no `LICENSE`), para poder adaptar código de VIctory, xcl e mandy e para o trabalho já creditado de projetos GPL-3.0 (omonkeyz/xbox-emulator, xcl-dev/xcl) ficar sob licença compatível. Traz `THIRD_PARTY_NOTICES.md` (+97) e ajusta cabeçalhos. |
| `67159e04` | californiaAlmonds | perf(loader): hot-patch CLZERO sites to nearby stubs and profile SSE4a traps | `src/loader/hook_dll.cpp` (+953): adapta de `ProjectLeonida/mandy` o hot-patch de sítios `CLZERO` (loop de zeragem de linha de cache AMD) para stubs executáveis próximos em CPUs sem `CLZERO`, com perfil por sítio dos traps SSE4a. |
| `2059c5a2` | californiaAlmonds | test(loader): add CLZERO hot-patch stub, flags, and fallback regression tests | 223 linhas no teste de hardening: caso 7 cobre o hot-patch de `CLZERO`, as flags e o fallback. |
| `bea2414f` | californiaAlmonds | feat(d3d12_xs): add independent GPU breadcrumbs and fix DRED diagnostics | Sistema de breadcrumbs próprio, legível depois de TDR, independente do DRED: 128 KiB de memória de sistema página-alinhada via `VirtualAlloc` + `OpenExistingHeapFromAddress` + `CreatePlacedResource` (com `ALLOW_CROSS_ADAPTER`, exigido pelo heap `SHARED_CROSS_ADAPTER`), tabela de operações na CPU e marcadores por lista. +1.627/−34 em 8 arquivos, incluindo `gpu_breadcrumbs.cpp` novo. |
| `30cbd20d` | californiaAlmonds | test(d3d12_xs): verify GPU breadcrumbs live on HW/WARP and report formatter | 672 linhas: teste vivo em HW e WARP (DIRECT com CopyBuffer+Dispatch+Draw, COMPUTE, COPY), atribuição por tabela de operações (tipo, PSO, dimensões, nome da fila), medida de ns por marcador e teste do formatador de relatório (limite de 40 linhas). |
| `8843a355` | californiaAlmonds | feat(d3d12_xs): allocate retail title buffers in persistently mapped L0 WRITE_BACK arenas | Estágio 1 dos buffers UMA (`OPENSCARLETT_L0_BUFFERS`, padrão 1): buffers de título ≤ 4 MiB são sub-alocados de arenas `CUSTOM L0 WRITE_BACK` de 64 MiB (placed, `ALLOW_UNORDERED_ACCESS`, `COMMON`) e maiores viram recursos `CUSTOM L0 WRITE_BACK` comprometidos; o preenchimento inicial vem da memória do título tolerando páginas parcialmente não mapeadas, e `OpenScarlettD3D12RefreshTitleBufferShadow` atualiza a sombra a partir da VA de CPU viva. +979/−154. |
| `a436bd0a` | californiaAlmonds | test(d3d12_xs): validate retail L0 WRITE_BACK title buffers on HW GPU and WARP | 263 linhas: propriedades do heap `CUSTOM L0 WRITE_BACK`, preenchimento SEH-safe em páginas comprometidas e não comprometidas, sub-alocação não sobreposta em arena de 64 MiB, caminho comprometido grande, leitura por compute, refresh de sombra e escrita por UAV visível no ponteiro mapeado. |
| `09343119` | californiaAlmonds | feat(kernelx): add UMA write-watch service with sharded journal, guards, VEH, and alias tracking | `src/shims/uma_watch.cpp` novo (2.237 linhas, adaptado de `watch.rs` de mandy e VIctory): journal de geração fatiado em 64 KiB com máscaras de sub-página de 4 KiB, poller único de `MEM_WRITE_WATCH`, guards `PAGE_READONLY` e VEH sem alocação com lock por folha; rastreia aliases de `MapViewOfFile3`. +2.669/−14. |
| `97ac6e7f` | californiaAlmonds | feat(dstorage): wrap title-memory writes with UMA BeginKernelWrite/EndKernelWrite | `dstorage_shim.cpp` resolve `OpenScarlettUmaWatchBeginKernelWrite`/`EndKernelWrite` de `kernelx.dll` e envolve validação/escrita de destino virtual e direto (`ExecuteXboxRequest`, `ExecuteRequest`, `DecompressWithIntermediate` e o caminho `TitleVAMirror` de transferência de páginas) para o bloco guardado ficar aberto durante a escrita do kernel. |
| `b9777b85` | californiaAlmonds | test(kernelx): add UMA write-watch, aliasing, ReadFile, remap, and env-toggle tests | 617 linhas: assinantes sobrepostos de `MEM_WRITE_WATCH` em 4 KiB, alias de dois VAs com `MapViewOfFile3` (+ `views_mapped`, transferência física, regra de >64 views), `BeginKernelWrite` com `ReadFile` do Win32 em bloco guardado, remap por scatter/`MapPhysicalPages`, DirectStorage em bloco guardado e o toggle de ambiente. |
| `56e10d66` | californiaAlmonds | Merge branch 'feat/uma-l0-buffers' | Merge do ramo L0 (conflitos resolvidos em `command_list_x.cpp`, `device_x.h` e no teste). |
| `e647ea99` | californiaAlmonds | Merge branch 'feat/uma-watch' | Merge do write-watch (+3.355/−15). |
| `4b73e5ba` | californiaAlmonds | docs(license): credit VIctory and mandy for UMA buffers and write watch | `THIRD_PARTY_NOTICES.md`: credita o hot-patch de `CLZERO` e o write-watch de memória do título, com o arquivo de origem de cada adaptação. |
| `31c136bc` | californiaAlmonds | feat(kernelx): add always-on lock-free VA operation history ring | Anel de histórico de VA de 128 K entradas, com carimbo de sequência e sem lock (48 B por slot, ~6 MiB), gravando alloc/commit/reset/decommit/discard/release, split/coalesce de placeholder, map/unmap/scatter/tile-batch/free/transfer físico, protect e os eventos de guard/unguard/kernel-write do write-watch; exporta o layout para decodificadores externos. |
| `5ba4c4dc` | californiaAlmonds | feat(d3d12_xs,dstorage): wire VA history producers and fatal-crash dump | Grava no anel: escritas de destino do DirectStorage, readbacks e sincronizações de alias do `TitleVAMirror`/L0-WB e escritas de CPU diferidas do d3d12_xs. No dump de crash, resolve `OpenScarlettVaHistoryDescribe` e imprime o histórico deduplicado por página de 4 KiB em volta dos registradores. |
| `6d20e5b4` | californiaAlmonds | fix(kernelx): harden MEM_DECOMMIT, MEM_RESET, placeholder commit, and partial unmap | Quatro riscos de página zerada/memória viva achados na auditoria: (1) `MEM_DECOMMIT` interno de file mapping com `size==0` ou maior que o span vira `ERROR_INVALID_ADDRESS` em vez de descartar até o fim da alocação, com guarda de sobreposição de alias físico e aviso ao write-watch; (2) `MEM_RESET` recebe o tamanho exato; (3) re-commit de placeholder preserva os dados; (4) unmap parcial não deixa span órfão. |
| `280ab544` | californiaAlmonds | fix(xmemory): handle freed split spans and stale overlaps in placeholder tracker | `ReleaseVirtualPlaceholder` pula spans já `MEM_FREE` (sub-placeholders substituídos por `MEM_REPLACE_PLACEHOLDER` e liberados à parte) e apaga entradas sobrepostas obsoletas quando `VirtualAlloc2` devolve uma base de VA reciclada. |
| `3b37be05` | californiaAlmonds | test(kernelx): add VA history ring and zero-page audit regression tests | 294 linhas: anel de histórico (filtro por sobreposição, ordem do mais novo, teto de 12 entradas, truncamento, estresse multi-thread) e as quatro correções da auditoria (rejeição de `MEM_DECOMMIT` interno, `MEM_RESET` com tamanho exato, preservação de dados no re-commit, unmap parcial). |
| `37a8fa8c` | californiaAlmonds | Merge diag/zero-page-history | Merge do anel de VA e das correções de auditoria (+1.313/−33). |
| `2c85d204` | californiaAlmonds | feat(d3d12_xs): add L0 title buffer size bisect knobs | `OPENSCARLETT_L0_BUFFERS_MIN_BYTES`/`_MAX_BYTES` limitam **quais** buffers de título vão para sombra L0, para isolar a classe de buffer cuja colocação em L0 interrompe o streaming de páginas do DirectStorage durante o carregamento. |
| `45434f49` | californiaAlmonds | fix(d3d12_xs): re-upload L0 title buffer shadows from the live CPU VA after remaps | `InvalidateVirtualRangeOnTileRemap` zera `TrackedBufferVa::cpu_va` em buffers remapeados, e o ramo L0 de `FlushDirtyUnifiedTextures` passava a falhar para sempre depois de um remap de página física enquanto os buffers DEFAULT continuavam reenviando pela VA do mapeamento unificado. Passa a VA de CPU viva explicitamente (`src_cpu_va_override`). |
| `7d1573a7` | californiaAlmonds | fix(kernel): snapshot L0 title buffer readbacks in GPU order | `CompleteReadbacksOnFence` lia as sombras L0 `WRITE_BACK` direto no fence, depois de refreshes CPU→sombra posteriores (`RefreshTitleBufferShadow` roda na linha de tempo da CPU) já terem sobrescrito bytes escritos pela GPU que dividiam a página suja — o resultado da GPU nunca chegava à memória do título. Passa a tirar o retrato das sombras por staging na ordem da GPU. |
| `0e1d4e0b` | californiaAlmonds | feat(d3d12_xs): enrich GPU copy breadcrumbs, resource probe & internal queue fence dump | `BreadcrumbOpRecord` e `D3D12XBOX_GPU_BREADCRUMB_OP_INFO` ganham metadados de cópia/resolve (recurso, tipos de localização de origem/destino e sub-recursos, offset/formato/dimensões/rowPitch de footprint colocado, `SrcBox` empacotado, offsets de 64 bits, flag de staging, tipo de `CopyTiles`), preenchidos com os valores finais pós-reescrita; soma sonda de recurso e dump de fences das filas internas. +1.686/−92. |
| `11d3abfe` | californiaAlmonds | Merge diag/copy-breadcrumbs | Merge do ramo acima. |
| `e75be2da` | californiaAlmonds | chore(d3d12_xs): log TitleVAMirror region and readback counters | A linha de estatística passa a trazer regiões de staging legado, bytes, registros ativos e readbacks concluídos. |
| `2fc56f51` | californiaAlmonds | fix(kernelx): ignore title MEM_RESET by default | O Xbox não tem pagefile: títulos observam que páginas com `MEM_RESET` mantêm o conteúdo. Repassar ao Windows deixa o gerenciador reaproveitar as páginas sob pressão de RAM e devolver página zerada — que é o padrão de objetos de título nulos/zerados visto só quando a RAM livre do host cai abaixo de ~350 MB (`v…`). Agora `MEM_RESET` do título é ignorado por padrão (com escape por ambiente). |
| `20eb708b` | californiaAlmonds | fix(kernel): add GPU-ordered 3-way readback to TitleVAMirror | Cria staging `readback_before` por região e `ScheduleGpuReadbackMerge`, que tira retrato das sombras (DEFAULT **e** L0 `WRITE_BACK`) antes e depois das submissões do título. No `CompleteReadbacksOnFence`, mescla só os bytes em que `after[i] != before[i]` (skip por `memcmp` de 4 KiB, varredura por palavra de 8 bytes e byte a byte), preservando a escrita de CPU na mesma página/word. +470/−30. |
| `e181e02c` | californiaAlmonds | fix(d3d12_xs): wire pre/post 3-way readback merge in CommandQueueX | Registra os retratos pré-submissão num anel paralelo executado imediatamente antes das listas do título nas filas Direct, casado com a lista de readback pós-submissão; cai para o `ScheduleGpuReadback` legado se a alocação falhar ou se `OPENSCARLETT_…_MERGE=0`. |
| `ba9f9a95` | californiaAlmonds | test(unified_mem): verify 3-way readback merge vs legacy overwrite on HW and WARP | 238 linhas: escrita concorrente da GPU (A) e da CPU (B) na mesma página de 4 KiB e na mesma palavra de 8 bytes, conferindo preservação byte a byte, reset seletivo do write-watch, contadores de merge e o revert para o caminho legado, em D3D12 real e WARP. |
| `d80be221` | californiaAlmonds | Merge fix/readback-merge | Merge do readback em três vias (+969/−66). |

## Pull requests abertos (0)

Nenhuma PR aberta acima do cursor `#66`. A lista de abertas voltou vazia nas primeiras 100 posições.

## Pull requests mescladas (0)

Zero `merged_at > 2026-12-03T15:06Z`. O repositório integra por merge local de ramo: a faixa documentada
tem 13 commits de merge (`09390d05`, `56e10d66`, `e647ea99`, `37a8fa8c`, `11d3abfe`, `d80be221` e
outros) e **nenhum** deles corresponde a PR do GitHub.

## Cruzamento com o catálogo

- **Não corrige nenhum D-xx por hash.** Os 40 hashes contra os 270 tokens de `catalogo/defeitos.csv`
  (inclusive por prefixo de 7): zero interseção.
- **Por mecanismo**, três pontos tocam classes que o catálogo registra naquele repositório:
  `d400676b` (page tokens relidos no Submit) é a mesma classe de **D-01** — pedido do título lido com
  layout/estado errado, com risco de escrita em memória alheia; `2fc56f51` (`MEM_RESET` ignorado)
  ataca a família de **D-03** (memória do título devolvida zerada, objeto nulo); e `20eb708b`/
  `e181e02c`/`7d1573a7` (readback mesclado e retratado na ordem da GPU) são a classe de **D-14** —
  escritas de CPU diferidas que se perdiam quando a lista fechava.
- **Abre defeito novo?** Não identificado. `8843a355` (buffers de título em L0) é opt-in e
  `2c85d204` já traz os botões de bisseção para o caso em que ele quebra o streaming de páginas —
  ou seja, o próprio autor registra o risco e a forma de isolar.

## Confiança

- **Verificado**: os 40 commits foram lidos **pelo diff** (`files[].patch`), e o recorte é por hash
  contra todo o acervo — nenhum destes 40 tinha documento anterior.
- **Verificado**: `compare/abe37fe8...4029856e` devolve `status=ahead`, `ahead_by=210`,
  `behind_by=0`, com os 210 commits devolvidos (cabe no teto de 250). O 40º documentado é `d80be221`,
  que passa a ser o cursor.
- **Não verificado**: nada foi compilado nem executado; os testes citados (`ctest`, WARP, GPU real)
  não rodaram aqui. Contagens de linhas vêm do `stats` da API.
- **Divergência aberta**: a execução de 17:00 mediu 277 commits a partir de `48a98fcd`; hoje a mesma
  consulta devolve 277, mas a partir do cursor dela (`abe37fe8`) devolve 210 — 277 − 40 = 237 ≠ 210.
  Registrado em `_triagem.md` e `_falhas.md`; o cursor está confirmado por hash.
- **Limite**: 170 commits desta faixa (de 210) ainda não foram lidos.
