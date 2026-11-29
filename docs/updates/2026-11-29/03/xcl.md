# ivall/xcl — atualização de 2026-11-29 03:00

## Resumo

Vinte e cinco commits novos e dez PRs mesclados entre `20:41Z` e `00:18Z`. Boa parte da hora é
**automação de triagem de PR** (`scripts/triage_pr.py`, 723 linhas, mais dois workflows) e não runtime; o
código de verdade está em quatro pontos: a reciclagem de texturas reservadas liberadas (#2436, +682/−37), a
retirada dos flags de root signature só de Xbox antes de chamar o `CreateRootSignature` do PC (#3244), o
tradutor direto de DXIL passando a ser o padrão para **todos** os estágios (#3243) e o dump de thread
desenrolando uma cópia da pilha em vez de ler a pilha do thread parado (#253).

O cursor estava em `f0409021` e o `compare` devolve **836** posições à frente — mas **811 delas já estavam
documentadas** e só 25 não estavam. As 836 incluem commits antigos que chegaram por merge e nunca tiveram
documento: são **449** commits anteriores a `2026-11-28T19:48Z` que continuam sem documento (registrados em
`state/watch.json`). Esta execução documenta a janela real da hora e avança o cursor para o `head`.

## Commits novos (25)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `c5980984` | bmjask | Tests: verify worker whole-form cache artifacts | +9/−11 em `crates/xcl/tests/gpu_compute_e2e.rs`: o teste do worker de preparação deixava de contar `split compute programs: 1 (N pieces)` no texto e passa a conferir os artefatos no diretório `driver/` do cache, porque a preparação obrigatória agora constrói as peças e a forma inteira direto. |
| `beeb81be` | Prime1997 | Merge pull request #3213 from bmjask/tests/worker-whole-form-output | O mesmo diff de `c5980984` (squash do PR). |
| `954cd698` | raylitebull | Scripts: add deterministic PR auto-triage and testing-feed workflows | +1.030/−2: `scripts/triage_pr.py` (723 linhas, só biblioteca padrão) mais `.github/workflows/auto-triage.yml` (41) e `testing-feed.yml` (106). O primeiro aplica rótulos `area:*`, `gpu:*`, `needs-rebase`, `needs-pr-check` e o estado do `merge-check` (#3041) por API, sem fazer checkout do código do PR; o segundo publica `queue.json` num ramo órfão `testing-feed` a cada 15 min. `stale.yml` ganha `ready-to-merge` entre os isentos e sobe `operations-per-run` de 300 para 500. |
| `d0390bbf` | raylitebull | Docs: add TESTING.md playbook and link #1833, #1607, #3041 | +127/−15: `TESTING.md` novo (79 linhas) com o passo a passo de teste e o veredito compatível com #3041; `AGENTS.md`, `CLAUDE.md` e `CONTRIBUTING.md` passam a apontar para ele; `ISSUE_TEMPLATE/config.yml` troca o link de resultados de GPU por três (roadmap #1833, fila #3041, GPU #42). |
| `47ccaf40` | raylitebull | Merge pull request #3218 from raylitebull/docs/triage-testing-automation | +1.157/−17 em 11 arquivos: squash de `954cd698` + `d0390bbf`. |
| `7db2f391` | raylitebull | Scripts: set git identity inside testing-feed work repo | +2/−3 em `testing-feed.yml`: o `git config user.name/email` sai do começo do passo e passa para dentro do repositório de trabalho (`/tmp/feed-branch`), onde o commit é feito. |
| `cd1c1d8d` | saintwolf | D3D12.X: recycle released reserved sampled textures by description and state | +682/−37: pool por dispositivo de 512 entradas ociosas (FIFO, desligável com `XCL_RESERVED_POOL=0`) de texturas reservadas amostradas já liberadas, indexado por `(D3D12_RESOURCE_DESC, D3D12_RESOURCE_STATES)`; quando `late_release` drena todas as filas vivas além do lote, `vram::recycle_ready` desmapeia tiles ainda mapeados na thread de fundo e estaciona o `ID3D12Resource`, e o `place_pages` seguinte reaproveita o objeto e a contagem de tiles em cache em vez de chamar `CreateReservedResource` + `GetResourceTiling`. Textura que recebeu `SetPrivateData`/`SetPrivateDataInterface`/`SetName` fica fora do pool (`PRIVATE_DATA`) para não vazar payload nem referência COM. |
| `6d0c83bc` | Kalmarv | D3D12.X: strip Xbox root signature flags for PC and honor FORCE_MEMORY_BASED_ABI | +173/−4: `FORCE_MEMORY_BASED_ABI`/`RAYTRACING` (`0x0100_0000`) e `FORCE_COMPUTE_2_SPILL_AREA` (`0x0200_0000`) são mascarados do blob antes do `CreateRootSignature` do PC; nova `console_list::pc_root_signature_blob` localiza o payload `RTS0` dentro do contêiner DXBC ou do blob cru; quando o flag de ABI por memória está posto, o runtime passa a montar os argumentos na tabela de memória em vez de registradores raiz. |
| `75ae2dff` | raylitebull | Scripts: refresh testing-feed every 5 minutes and on PR/check events | +17/−3: o cron do `testing-feed.yml` passa de `*/15` para `*/5` e o workflow ganha gatilhos em evento de PR (fechado/reaberto/pronto para revisão/convertido para draft), comentário e `workflow_run` de "CI"/"PR checks", porque o cron do Actions atrasa ou pula em repositório movimentado. |
| `cd08930e` | raylitebull | Scripts: avoid dropping PRs when GitHub transiently reports mergeable=UNKNOWN | +5/−3: `fetch_details_batch` passa a pedir `mergeable` no GraphQL e o estágio A só descarta PR `CONFLICTING` confirmado; antes, o `UNKNOWN` que o GitHub devolve logo depois de um push esvaziava o `queue.json`. |
| `898abecd` | Prime1997 | Merge pull request #253 from Kalmarv/fix/thread-dump-stack-copy | +95/−11 em `crates/xcl/src/eh.rs`: `copy_stack(rsp, buf)` copia até `DUMP_STACK = 0x4_0000` bytes da pilha para cima com `ReadProcessMemory` + `VirtualQuery`, só chamadas de sistema, porque o dump anterior lia a pilha do thread **parado** e podia travar num lock que ele próprio segurava. |
| `3ee12819` | raylitebull | Scripts: add optional cached Claude Haiku 5.5 triage to testing-feed | +302/−25: com `ANTHROPIC_API_KEY`, `triage_pr.py` enriquece os itens que passam do portão com `claude-haiku-5-5` (`gpu_targets`, `test_tier`, `testing_hint`, `red_flags`), com cache por `(pr_number, head_sha)` no ramo `testing-feed`; sem a chave, cai nas regras determinísticas. |
| `de672a2d` | raylitebull | Merge pull request #3228 from raylitebull/scripts/haiku-triage-support | O mesmo diff de `3ee12819`. |
| `10373744` | raylitebull | Scripts: log Anthropic HTTP error body and fail-fast after 2 consecutive LLM errors | +9/−1: `except urllib.error.HTTPError` lê 300 bytes do corpo e imprime `LLM triage fallback (HTTP <código>: …)`; dois erros consecutivos desligam a chamada em vez de repetir por PR. |
| `5f0bfdbc` | raylitebull | Scripts: omit deprecated temperature parameter for claude-haiku-5-5 | +0/−1: remove `"temperature": 0` do payload. |
| `535a5ea3` | raylitebull | Scripts: increase Haiku triage max_tokens to 1024 and log parse misses | +10/−2: `max_tokens` 350 → 1.024 e registro quando o JSON devolvido não valida. |
| `227d2cb3` | raylitebull | Scripts: set max_tokens=2048 for claude-haiku-5-5 thinking + JSON output | +2/−2: `max_tokens` 1.024 → 2.048, porque o modelo emite um bloco de *thinking* antes do JSON e 1.024 truncava diffs longos no meio. |
| `ab375836` | Foniass | Recompiler: route every shader stage through direct DXIL by default | +35/−11: `XCL_DIRECT_DXIL` não definido passa a significar `all` — compute, vertex e pixel de console vão ao tradutor direto de DXIL, cada estágio caindo para HLSL+DXC no que ele ainda não traduz; `=1` mantém vertex/pixel em HLSL; `kernel::enabled()` passa a ler `routing(...)`; `TRANSLATOR_VERSION` 12. README ganha o parágrafo. |
| `851bf7f9` | Prime1997 | Merge pull request #612 from Kalmarv/fix/netoff-wsasendmsg | +55/−1 em `crates/xcl/src/hle/netoff.rs`: com `XCL_NETWORK=0`, `WSASendMsg` também é recusado; o import `real_wsa_send_msg` entra na tabela de símbolos originais. |
| `56dccf7b` | ivall | Merge pull request #3243 from Foniass/direct-dxil-all-default | O mesmo diff de `ab375836`. |
| `cad0164a` | Prime1997 | Merge pull request #2476 from Decodere/fix-dxil-ops-feature-flags | +64/−5: `ops.rs` passa a carregar `ncomp` no descritor de textura e corrige os flags de feature (`SFI0`) para `heap_structured_buffer`, `texture_load` e `wave_all_equal`; `ops_tests.rs` ganha um leitor de `SFI0` (`sfi0`) e 59 linhas de teste sobre o disassembly emitido. |
| `7d96cad2` | Prime1997 | Merge pull request #2436 from saintwolf/vram/recycle-reserved-textures | O mesmo diff de `cd1c1d8d`. |
| `b10cc4c6` | Prime1997 | Merge pull request #3244 from Kalmarv/samplers/rootsig-xbox-flags | O mesmo diff de `6d0c83bc`. |
| `92985481` | Prime1997 | Merge pull request #1351 from emirduran707/recomp-ps-sample-index | +54/−0 em 2 arquivos: `SPI_PS_INPUT_ENA` bit 13 (`ANCILLARY` → `(SV_SampleIndex & 0xF) << 8`, para `system_value == 10`) e bit 15 (`POS_FIXED_PT` → `((uint)pos.x & 0xFFFF) \| ((uint)pos.y << 16)`) passam a dar valor aos VGPRs no backend direto (o PR #3259 em aberto leva o mesmo ao caminho DXIL direto). |
| `fa204595` | ivall | Scripts: drop lagging status:success search filter so new green PRs appear immediately | +? em `scripts/triage_pr.py`: remove o filtro de busca `status:success`, que o índice de busca do GitHub entrega atrasado e escondia PR recém-verde da fila. É o `head` da branch. |

## Pull requests abertos (50 lidos)

A janela `state=open&sort=created&per_page=50` devolve `#3210`–`#3270`, **todas acima do cursor `#3208`**;
como o menor número da janela (3210) é maior que o cursor, o total real é ≥ 50 e pode haver `#3209` fora da
lista. Corpos lidos por API; 15 dos 50 são *draft*.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3270` | D3D12.X: hook Write32/64BitValueBottomOfPipe2X (#137/#138) and ResourceBarrierX (#140) | Religar três métodos da lista de console que ficaram sem hook no layout novo. | Não; área de superfície de API. |
| `#3269` | Recompiler: direct DXIL optimizer runs to a fixed point with new passes | Otimizador do DXIL direto até ponto fixo; empilhado em #3268/#3266. | Não; porte de `f089a9df` (redução de tamanho). |
| `#3268` | Recompiler: fold constant CFG terminators and recompute live DXIL flags | Dobra terminadores de CFG constantes e recalcula flags; declara sobreposição com #1818. | Não. |
| `#3266` | Recompiler: fix Direct DXIL live double-ext scan and movrel VGPR range | Conserta varredura de double-ext e faixa VGPR de `movrel`; sobrepõe #2037/#2227. | Área de `D-04`/`D-12` (faixa de VGPR/máscara), sem hash. |
| `#3265` | Recompiler: guard 32-bit raw-buffer OOB wraparound in Direct DXIL | Protege `buffer_load`/`buffer_atomic` com stride 0 contra wrap de `off + OFFSET`; sobrepõe #1933. | Área de `D-01` (carry de 32 bits), sem hash. |
| `#3264` | Recompiler: early-exit-safe multi-wave s_barrier in direct DXIL | `s_barrier` em programa multi-wave com saída antecipada. | Não. |
| `#3263` | Recompiler: compact form also for branch-heavy programs of 2000+ blocks | `compact::large()` deixa de exigir 20.000 instruções. | Não. |
| `#3262` | Recompiler: lift literals that differ inside a family (XCL_LIFT_LITERALS) | Literais que diferem viram `io`, uma família → um blob. | Não. |
| `#3261` | Recompiler: compact form splits out repeated memory ops and dead SGPR stores | Segunda parte do porte de tamanho; micro-blocos e vivacidade de SGPR. | Não. |
| `#3260` | D3D12.X: fix RegisterPagePoolX 64-bit HANDLE write and CreateCommandQueueX (#48) desc layout | Escreve os 64 bits do HANDLE e traduz `D3D12XBOX_COMMAND_QUEUE_DESC`. | Não. |
| `#3259` | Recompiler: initialize PS ancillary SV_SampleIndex and POS_FIXED_PT VGPRs in direct DXIL | Leva ao caminho direto o que #1351 fez no HLSL. | Não. |
| `#3258` | D3D12.X: encode T# MIN_LOD, resolve wildcard SRV/3D-UAV counts, validate CreateUnorderedAccessViewAt | Três bugs de view: `MIN_LOD`, contagens com `u32::MAX`, validação. | Área de `D-16` (máscara/metadados obsoletos), não. |
| `#3257` | D3D12.X: reuse offline compute blobs on single-node devices | Blobs gravados com node mask 0 passam a ser achados por quem pede mask 1. | Não. |
| `#3256` | D3D12.X: Add opt-in BC3 backing for private sampled textures | Draft; backing BC3 para uma classe estreita de texturas por endereço (issue #1773). | Não. |
| `#3255` | D3D12.X: check lazy texture level texels without detiling | Evita alocar `Vec<u8>` por sub-recurso em `upload_all` com `XCL_TEXTURE_LEVEL_PAGES=1`. | Não. |
| `#3254` | Recompiler: honor S# FORCE_UNORMALIZED and scale unnormalized image_sample_d gradients | `S#` bit 15 e escala de gradientes por dimensão de mip. | Não. |
| `#3253` | D3D12.X: sanitize ResourceBarrier entries during console_list replay | Aplica a sanitização de barreira que já existia nas listas envolvidas. | Área de `D-22` (roots/barreiras), não. |
| `#3252` | Recompiler: export SV_Coverage from exp mrtz in direct DXIL pixel shaders | `SemKind::Coverage` (system value 66) a partir do canal 2 de `exp mrtz`. | Não. |
| `#3251` | D3D12.X: hook OMSetDepthBounds (#107/#109) and enable depth bounds by default | Encaminha ao `ID3D12GraphicsCommandList1::OMSetDepthBounds` e liga o teste por padrão. | Não. |
| `#3250` | Recompiler: encode direct DXIL with bitcode abbreviations | Primeira parte do porte de tamanho: abreviações LLVM na escrita. | Não. |
| `#3249` | D3D12.X: ignore console DCC-only ClearRenderTargetView sentinel | Ignora `NumRects == u32::MAX` com `pRects == NULL`. | Não. |
| `#3248` | D3D12.X: encode full RDNA2 S# words in dev_create_sampler_x | Antes escrevia `[0,0,0,index]`; gather com L precisa dos campos. | Área de `D-06`/`D-07` (arredondamento/denormal em sampler), não. |
| `#3247` | D3D12.X: honor XCL_FRAME_DUMP=0 to disable periodic frame dumps | `0`/`false`/`off` era mapeado para 120. | Não. |
| `#3245` | HLE/Bink: neutralize skipped movie frame buffers to YUV black | Com `XCL_SKIP_BINK`, os planos YUV ficavam em zero e o YUV(0,0,0) vira verde. | Não. |
| `#3242` | D3D12.X: port @Saksukella's write-watch changes #2754 and #2891 to main | Porte declarado de dois PRs de terceiro. | Área de write-watch. |
| `#3241` | Recompiler: the DXIL cache key leaves out comments and indentation | 16.152 arquivos DXIL com 9.271 conteúdos distintos numa preparação fria (43 % de compilações redundantes). | Não. |
| `#3240` | Recompiler: dispatch integer formats for non-comparison image_gather4 | Gather de textura UINT/SINT era forçado a `float4`. | Não. |
| `#3239` | D3D12.X: sync placed PC textures on FillMemoryWith*BitValueX | Texturas posicionadas ficavam com conteúdo velho depois do fill. | Área de `D-17`/`D-18`. |
| `#3238` | D3D12.X: map full D3D12_BARRIER_LAYOUT set and mask console modifiers in layout_state | `1..=10` e bits `[30:22]` de modificador de console. | Área de `D-14` (tabela de slots), não. |
| `#3237` | D3D12.X: coalesce contiguous WriteProcessMemory runs in write_changed_pages | Junta corridas contíguas em vez de `VirtualQuery` + `WriteProcessMemory` por página. | Não. |
| `#3236` | D3D12.X: clear illegal PC split-barrier flags on UAV and aliasing barriers | `BEGIN_ONLY`/`END_ONLY` só em `Transition`. | Não. |
| `#3235` | D3D12.X: fix AllocateFromCommandAllocatorX (#148) 32-bit UINT x64 ABI | `u32` em vez de `usize` para ignorar os 32 bits altos. | Não. |
| `#3234` | D3D12.X: map newer-layout RSSetShadingRate/Image (#126/#127) and stop #127 misrouting to DispatchMesh | `#127` do layout novo caía em `bind::dispatch_mesh`. | Não. |
| `#3233` | D3D12.X: forward DrawIndexedX IndexOffset as BaseVertexLocation | O 4º parâmetro era descartado como 0. | Não. |
| `#3232` | xcl run: XCL_THREAD_SAMPLE samples every thread's CPU time and stacks | Perfilador sem ETW nem debugger. | Não. |
| `#3231` | Tests: XCL_REQUIRE_GPU lets a part of a test skip for its own hardware reason | Draft; skip só para a razão declarada. | Não. |
| `#3230` | Recompiler: an enormous program's HLSL fallback follows the direct translator in the translated cache | Draft; depois de #3243, a identidade de cache já segue o tradutor direto. | Não. |
| `#3229` | D3D12.X: report UMA DXGI backing and D3D12 heap commit without allocating UMA | `memory_report::snapshot()` chamava `uma::get()` e comprometia a janela UMA. | Não. |
| `#3227` | README: document XCL_PSO_AHEAD | Draft; só documentação. | Não. |
| `#3226` | D3D12.X: let independent submits bypass a busy copy pool | Quem chama prepara o próprio lote na thread de submissão. | Não. |
| `#3225` | Recompiler: avoid AMD Bfrev.i32 miscompile | Driver RDNA4 pode computar `Bfrev.i32(x)` como `x \| bfrev(x)`; rota por shift-and-mask. | Não (é bug de driver, semente 1599). |
| `#3223` | D3D12.X: fix RSSetDepthBiasX x64 ABI (INT depth bias and DepthClipEnable) | `DepthBias` é `INT` de 32 bits em `EDX`. | Não. |
| `#3221` | Tests: serialise the pipeline tests that store into the library builder | Falha aleatória em `builder_deduplicates_names_and_atomically_replaces_output`. | Não. |
| `#3219` | Tests: verify each split worker PSO by its translated DXIL key | Draft; o teste de #3213 podia passar perdendo uma peça. | Não. |
| `#3217` | D3D12.X: skip clean sparse Map readbacks and track buffer copies/clears | Issue #2952 entrada 5: evita `readback_now` síncrono. | Não. |
| `#3216` | Follow-ups to the nvidia-dev merge (#3203): lost diagnostics, stale tests, dead code | Conserta o que o merge do nvidia-dev deixou. | Não. |
| `#3215` | README: document XCL_PSO_PRELOAD | Draft; documentação. | Não. |
| `#3214` | D3D12.X: name persisted compute driver blobs for NodeMask 1 as node 0 | Blob nomeado com `-n<mask>` não era achado pela pré-compilação. | Não. |
| `#3212` | Shaders: XCL_PREP_QUEUE_MB bounds the translated DXIL --precompile --pipelines holds | Draft; mede memória do `Vec<PipelineJob>`. | Não. |
| `#3210` | Shaders: defer unavailable graphics history | Draft; receita indisponível deixa de abortar a entrada do título (#3197/#3198). | Não. |

## Pull requests mesclados (10)

Todos com `merged_at` entre `2026-11-28T20:41:19Z` e `2026-11-29T00:16:18Z`; em todos os casos o
`merge_commit_sha` está dentro da faixa documentada.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3213` | Tests: verify worker whole-form cache artifacts | `beeb81be` | Troca a contagem por texto por verificação dos artefatos no cache do driver. |
| `#3218` | Docs & Scripts: add TESTING.md, deterministic auto-triage, and live testing feed | `47ccaf40` | `triage_pr.py` (723), dois workflows e `TESTING.md`. |
| `#3228` | Scripts: add optional cached Claude Haiku 5.5 triage to testing-feed | `de672a2d` | Enriquecimento opcional por LLM com cache por `(pr, head_sha)`. |
| `#612` | XCL_NETWORK=0: the system's WSASendMsg refuses too | `851bf7f9` | Fecha a última porta de envio que ainda passava com rede desligada. |
| `#253` | xcl run: thread dumps unwind a copy of each stopped thread's stack | `898abecd` | `copy_stack` com `ReadProcessMemory`/`VirtualQuery`, sem lock. |
| `#2436` | D3D12.X: recycle released reserved sampled textures by description and state | `7d96cad2` | Pool de 512 texturas reservadas + `recycle_ready`/`place_pages`; mede 0,6–1,7 ms por textura economizados no driver AMD e ~111–140 µs na NVIDIA (número do autor). |
| `#2476` | DXIL: fix heap_structured_buffer, texture_load, and wave_all_equal feature flags | `cad0164a` | Flags `SFI0` corretos e `ncomp` no descritor de textura. |
| `#3243` | Recompiler: route every shader stage through direct DXIL by default | `56dccf7b` | Padrão `XCL_DIRECT_DXIL=all`; `=0` volta tudo para HLSL. |
| `#3244` | D3D12.X: strip Xbox root signature flags for PC and honor FORCE_MEMORY_BASED_ABI | `b10cc4c6` | Flags `0x0300_0000` mascarados e payload `RTS0` localizado. |
| `#1351` | Recompiler: PS sample index and fixed-point position VGPRs get values | `92985481` | `SV_SampleIndex` e `POS_FIXED_PT` no backend HLSL; o caminho direto fica para `#3259`. |

## Cruzamento com o catálogo

- **Nenhum hash do catálogo na janela.** Os 25 hashes e os 10 `merge_commit_sha` foram conferidos contra os
  262 valores de `introduzido`/`corrigido` de `catalogo/defeitos.csv`: zero interseção.
- **Nenhum commit afirma fechar defeito do catálogo.** `#2476` (`cad0164a`) mexe nos flags de feature do
  `texture_load` e do `heap_structured_buffer` — área de `D-23`/`D-24` (recusas e crashes do `amdxc64`), mas
  o diff corrige declaração de feature, não a ordem `getDimensions` → `textureLoad` de `D-24`.
- `#3244` (`6d0c83bc`) mexe em root signature, área de **`D-22`** (`Failed to remap` em roots raster com
  várias tabelas de descritor); o diff mascara flags de console e localiza o `RTS0`, sem tocar em remapeamento
  de tabelas.
- `#2436` (`7d96cad2`) é ciclo de vida de memória de vídeo, território não catalogado no `XCL` (o catálogo
  tem `D-01` de janela UMA, que é outro caminho).
- **Nenhum defeito novo é aberto** pelos commits lidos: os dois de runtime acrescentam hooks/pools, e os de
  script não tocam o runtime.

## Confiança

- **Verificado:** `compare f0409021...fa204595` devolve `status=ahead`, `behind_by 0`, `ahead_by **836**`,
  com 250 commits no JSON. Desses 250, **225 já tinham documento** e 25 não; os 25 estão na tabela, cada um
  com diff completo lido (arquivos, contagens e hunks).
- **Verificado:** a contagem de 25 é a janela real `>= 2026-11-28T19:48Z`. Para chegar a ela a listagem foi
  paginada por `repos/ivall/xcl/commits?sha=main` (900 commits no ramo, 9 páginas) e comparada por hash
  contra `docs/updates` — o `compare` sozinho não bastava, porque 811 das 836 posições já estavam
  documentadas.
- **Desvio registrado, não resolvido:** **449 commits** do `main` — de `2026-11-23T18:55Z` a
  `2026-11-28T19:48Z` — não aparecem em `docs/updates` **nem** em `docs/analises`. É a consequência direta de
  o cursor não ser ancestral de tudo o que foi documentado, já anotada em `state/watch.json`. Não foram
  documentados nesta hora (o teto de 40 e a prioridade da janela não comportam) e ficam registrados no
  estado como dívida, com data e contagem.
- **Verificado:** os 10 PRs mesclados foram lidos por `pulls?state=closed&sort=updated`, filtrando
  `merged_at > 2026-11-28T19:48:23Z`; o `merge_commit_sha` de cada um coincide com um commit da faixa.
- **NÃO VERIFICADO:** o piso real de PRs abertos. A janela traz 50 com menor número `#3210`; como o cursor é
  `#3208`, pode existir `#3209` aberto fora da janela. Os 50 corpos foram lidos; nenhum foi testado.
- **NÃO VERIFICADO:** o efeito em runtime de `cd1c1d8d` (pool de texturas reservadas). Os ganhos de tempo
  citados (0,6–1,7 ms no AMD, ~111–140 µs na NVIDIA) são do corpo do PR e da issue #1268, não medidos aqui;
  também não há teste de hardware no diff, só a lógica de pool e as guardas de `PRIVATE_DATA`.
- **NÃO VERIFICADO:** se `ab375836` (tradutor direto como padrão para todos os estágios) mantém a taxa de
  acerto em shader real. O diff só troca o roteamento e deixa o fallback por estágio; nenhuma matriz de
  testes de título acompanha o commit.
- Nenhum 403 de rate limit nesta execução; nenhum retry em laço.
