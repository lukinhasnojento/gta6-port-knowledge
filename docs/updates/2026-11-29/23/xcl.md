# ivall/xcl — atualização de 2026-11-29 23:00

## Resumo

A hora é a **drenagem da fila de PRs**: 19 merges entre `22:10:02Z` e `22:58:29Z`, quase todos de
conserto no tradutor direto e de recursos de runtime. Os 40 commits da janela são 22 commits de ramo (21
deles já mesclados nesta mesma hora) mais 18 merge commits; um dos PRs (`#3261`) entrou por rebase e o
`merge_commit_sha` é o próprio commit de ramo (`16f2f5c1`). Entram também dois commits diretos de README
de `ivall` e uma leva de D3D12.X (barreiras enhanced, twins de depth UAV por padrão, heartbeat de GPU AMD,
teto de RAM). Seis PRs abertas novas acima do cursor `#3462`.

## Commits novos (40)

`compare/1bd9cee1...53e85fb1` → `ahead_by: 40`, `behind_by: 0`, `status: ahead`. Ordem do mais antigo ao
head.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `6376287f` | philip-roy-jones | Recompiler: avoid repeated sine calls when signing direct DXIL | `dxil/container.rs` +26/−9: `hash()` passa a usar `as_chunks::<64>()` em vez de fatiar à mão, `md5_block` recebe `&[u8; 64]` e monta as 16 palavras num array fixo (sem `Vec` por bloco), e o restante é dimensionado por `rest.len()` — o digest do container deixa de alocar por bloco |
| `19333246` | Decodere | Direct DXIL: reject image_gather4h/8h instead of translating as 2x2 Gather | `dxil/lower_image.rs` +30: antes do caminho de `Gather` 2×2, recusa por nome `image_gather4h`/`gather4h_pck`/`gather8h_pck`, que buscam uma **linha** de texels e não a pegada 2×2; teste novo no mesmo arquivo |
| `a7f059b9` | Decodere | Recompiler: fix trivial phi collapse, 0-pred phis, and chains in recomp::ssa | `gpu/recomp/ssa.rs` +180/−28: `read()` reescrito para resolver o valor antes de criar phi; novo `simplify/collapse` que substitui phi cujas entradas são só ele mesmo e um valor (repetindo até estabilizar, inclusive em backedge de laço) e trata bloco sem predecessor; `HashSet` importado para o conjunto de visitados |
| `e9d7aefc` | Decodere | DXIL: saturate 16-bit integer valu16 ops when CLAMP=1 | `dxil/lower_wide.rs` +128: `v_add[_nc]_u16`, `v_sub[_nc]_u16`, `v_subrev[_nc]_u16` e `v_mad_u16` com `m.clamp` calculam em 32 bits e saturam — soma/mad com `umin(t, 0xFFFF)`, subtração com `cmp(ULt)` e `select 0` |
| `0738c30f` | Decodere | D3D12.X: deduplicate concurrent stand-in creation and harden shell COM methods | `hle/d3d12x/standin.rs` +160/−29: a criação do objeto substituto sai do lock e vira single-flight com rechecagem; os métodos COM do shell ganham `QueryInterface`/`SetPrivateData`/`SetName` (`WKPDID_D3DDebugObjectNameW`) e `E_NOINTERFACE` em vez de sucesso sem trabalho |
| `45dbd47c` | zondy1i | recomp: cap per-lane compute size so giant shaders use compact DXIL (#2203) | `gpu/recomp/lower_dxil.rs` +44: `MAX_INSTS = 20_000` e `MAX_DXIL_BYTES = 1 MiB` com `check_dxil_size`; acima disso o programa em per-lane cai para a forma compacta (`#1426`), porque a per-lane não tem o lowering de laço/switch e expandia para DXIL de vários MB |
| `e13ccd7f` | Foniass | Recompiler: encode direct DXIL with bitcode abbreviations | `dxil/bitstream.rs` +128/−13 (abre `DEFINE_ABBREV`: pilha de blocos passa a `(offset, largura, próximo id)`, ops `Literal/Fixed/Vbr/ArrayFixed/ArrayVbr`), `dxil/module.rs` +142/−42 (emissão abreviada e `CST_CODE_DATA`), `bitreader_tests.rs` +129 (leitor entende abreviações), `compact.rs` +1/−2 |
| `16f2f5c1` | Foniass | Recompiler: compact form splits out repeated memory ops and dead SGPR stores | `dxil/compact.rs` +746/−58: máscaras conservadoras de uso/definição de SGPR (`ALL_SGPRS_MASK`, bit de SCC), lista de NOPs puros (`S_NOP`, `V_NOP`, `S_WAITCNT*`, `S_INST_PREFETCH`, `S_CLAUSE`), separação de cargas repetidas em micro-blocos e tabela de literais por bloco; `kernel.rs`/`lower.rs` ganham `compact_blk_pc`/`compact_lit`; teste novo `loads_and_literals` |
| `e618b742` | Saksukella | Recompiler: compact form also for branch-heavy programs of 2000+ blocks | `dxil/compact.rs` +11/−2: `large()` deixa de olhar só 20.000 instruções e passa a considerar `LARGE_INSTS = 10_000` **ou** `LARGE_BLOCKS = 2_000` blocos alcançáveis; teste muda `(2000,false)` para `(500,true)` e `(400,false)` |
| `4a20b256` | raylitebull | Recompiler: fix Direct DXIL live double-ext scan and movrel VGPR range | `kernel.rs` +9 calcula `max_vgpr` varrendo `rdna2::vgpr_uses` do programa; `lower_wide.rs` faz `top_vgpr()` = máximo entre tocados e `max_vgpr` e mascara `m0 & 0xFF` nos três `v_movrel*`; `module.rs` faz `uses_double_extensions()` varrer só instruções de blocos alcançáveis; testes em `core_tests.rs` |
| `2b75212d` | Kalmarv | D3D12.X: translate list #146 enhanced barrier groups into legacy texture transitions | `hle/d3d12x/barrier_groups.rs` novo (+628): mapeia *layouts* de barreira enhanced para estados legados (`state_of`) e emite transições por subrecurso; `uav_barrier_x` passa a rotear para lá; `depth_uav::kept` e `real.rs` (limpeza no release) acompanham |
| `bc73da19` | Foniass | D3D12.X: keep AMD GPUs awake between a title's submits (XCL_GPU_AWAKE) | `hle/d3d12x/gpu_awake.rs` novo (+412): thread de fundo mantém no máximo dois despachos async-compute pequenos numa fila `COMPUTE` enquanto houver submissão nos últimos 250 ms; liga sozinho em `VendorId == 0x1002`; `q_execute_command_lists` chama `note_activity()` |
| `7d52779e` | Foniass | Shaders: capture hashes and copies a shader outside the capture lock | `gpu/shader.rs` +23/−14: a checagem `readable()` e a cópia dos bytes acontecem **antes** de pegar `STATE`; só a contabilidade e a inserção no `HashSet` ficam sob o lock |
| `bd5ee498` | Kalmarv | D3D12.X: keep large partial barrier ranges exact instead of widening to ALL_SUBRESOURCES | `barrier_groups.rs` +5/−5: faixa parcial grande deixa de ser alargada para `ALL_SUBRESOURCES`; a transição usa os subrecursos nomeados |
| `cbb821ba` | (sem login) | kernelx: PAGE_GRAPHICS_NOACCESS memory is not GPU-visible title memory | `hle/kernelx.rs` +19/−12: só trata a alocação como heap de GPU do título (janela coerente) quando a proteção `PAGE_GRAPHICS_*` é **visível à GPU**; `PAGE_GRAPHICS_NOACCESS` fica de fora |
| `f8c01769` | raylitebull | Recompiler: implement early-exit-safe multi-wave s_barrier in Direct DXIL | `dxil/lanes.rs` +161/−17 e `lower.rs`: dois words de groupshared para a barreira segura (`safe_bar`), `VAR_BAR_ALIVE` iniciado em 1; `kernel.rs` chama `safe_barrier_init()`/`exit()` na entrada e na cauda; teste `a_group_barrier_of_several_hardware_waves_uses_safe_barrier_directly` substitui o que exigia o caminho HLSL |
| `04df5904` | raylitebull | Recompiler: fold constant CFG terminators and recompute live DXIL flags | `dxil/module/opt.rs` +460/−78 (novo `simplify_phis`, dobra de terminadores constantes), `module.rs` +43 (`live_feature_scan`: double-FMA, heaps, atômicos i64, UAV de textura), `shader.rs` +33/−8 (`infer_type_features` reconcilia flags com as instruções que sobreviveram ao DCE) |
| `4dd049f6` | Foniass | D3D12.X: depth UAV twins on by default, stencil twins copied with the plane | `depth_uav.rs` +182/−13: `DEFAULT_ON` passa de `false` para `true`; `list_x.rs` +49 acrescenta `stencil_copies_on` antes/depois das barreiras, copiando o plano de stencil junto com o de profundidade |
| `db9a8f09` | Foniass | xcl run: XCL_RAM_MB caps the RAM the process holds | `ram_budget.rs` novo (+194): teto de working set por `XCL_RAM_MB` (ou `auto`, mantendo `XCL_RAM_FREE_MB`, 6144 por padrão); `host.rs` chama `ram_budget::start()`; README +3 |
| `50f29611` | andrewDoing | Scripts: apply smoke overrides to the same child environment | `scripts/smoke.ps1` +6/−6 e `test-smoke-artifacts.tests.ps1` +31/−8: as variáveis do smoke (`XCL_PREPARE`, `XCL_NETWORK`, `XCL_RUN_SECONDS`, `XCL_ACTIVITY`) passam a ser aplicadas no mesmo ambiente que o processo filho herda, e o teste guarda/restaura o ambiente do chamador |
| `22d04549` | ivall | README: update the newer retail game's status, what works and limits | `README.md` +1/−1 na linha do jogo retail mais novo (status/limites) |
| `b94adbe4` | ivall | Update README.md | `README.md` +1/−1 na mesma linha |
| `b38197ae` | raylitebull | Merge pull request #3460 from andrewDoing/fix/smoke-child-env-main | Merge (+2 pais) de `50f29611`; conteúdo idêntico ao commit de ramo |
| `efcc2855` | raylitebull | Merge pull request #3295 from Foniass/shaders-capture-lock | Merge de `7d52779e` |
| `bcd8b26a` | raylitebull | Merge pull request #3301 from Foniass/kernelx-noaccess-not-gpu-visible | Merge de `cbb821ba` |
| `4dec235c` | raylitebull | Merge pull request #3303 from Foniass/d3d12x-gpu-awake | Merge de `bc73da19` |
| `ad366641` | raylitebull | Merge pull request #3304 from Foniass/ram-budget | Merge de `db9a8f09` |
| `e58042aa` | raylitebull | Merge pull request #3287 from Kalmarv/fix/enhanced-barrier-groups | Merge de `2b75212d` + `bd5ee498` (os dois commits do ramo), 5 arquivos |
| `702c2d9d` | raylitebull | Merge pull request #3290 from Foniass/d3d12x-depth-twins-stencil | Merge de `4dd049f6` |
| `b129968a` | raylitebull | Merge pull request #3250 from Foniass/dxil-bitcode-abbrevs | Merge de `e13ccd7f` |
| `5dd0bdb3` | raylitebull | Merge pull request #3264 from Foniass/dxil-multiwave-barrier | Merge de `f8c01769` |
| `702fd1ff` | raylitebull | Merge pull request #3266 from Foniass/dxil-double-ext-movrel | Merge de `4a20b256` |
| `5b0d5fa3` | raylitebull | Merge pull request #3268 from Foniass/dxil-cfg-fold-live-flags | Merge de `04df5904` |
| `8c9e83fe` | Prime1997 | Merge pull request #3263 from Foniass/dxil-compact-branch-heavy | Merge de `e618b742`, com `compact.rs` em +757/−60 (inclui a base de `16f2f5c1`, que entrou separado em `#3261`) |
| `c9b03784` | Prime1997 | Merge pull request #2148 from Decodere/fix-1269-recomp-ssa-braun-bugs | Merge de `a7f059b9` |
| `640a8e0e` | Prime1997 | Merge pull request #2341 from zondy1i/recomp/per-lane-size-cap | Merge de `45dbd47c` |
| `873cdef1` | Prime1997 | Merge pull request #2398 from Decodere/fix-valu16-int-clamp | Merge de `e9d7aefc` |
| `7b8e20e6` | Prime1997 | Merge pull request #2369 from Decodere/fix-625a0f3-standin-race-com | Merge de `0738c30f` |
| `3db0ee4e` | Prime1997 | Merge pull request #2060 from Decodere/fix-1269-dxil-reject-gather4h | Merge de `19333246` |
| `53e85fb1` | Prime1997 | Merge pull request #1878 from philip-roy-jones/recompiler-dxbc-digest-rounds-1269 | Merge de `6376287f`; **é o head** |

## Pull requests abertas (6 acima do cursor `#3462`; 300 devolvidas pela API)

| # | Autor | Título | Proposta | Arquivos (API) |
|---|---|---|---|---|
| `#3471` | romeawayfromhome-rgb | README: document XCL_GPU_AWAKE (draft) | Documenta a chave recém-mesclada `XCL_GPU_AWAKE` no README; só `README.md` (+4/−0) | 1 |
| `#3470` | bmjask | Shaders: fail safe on unknown cache settings | O hash de identidade do cache preparado (`#3447`) usa uma allowlist de chaves semânticas; o PR falha fechado quando uma chave `XCL_*` nova não está na lista, para não reutilizar biblioteca nativa obsoleta (+25/−22) | 1 |
| `#3468` | Foniass | Recompiler: direct DXIL LDS accesses stop below the safe barrier's words | Follow-up de `#3264`: a barreira segura guarda contadores em `xcl_lds[8189..8190]` com `lds_top = 8188`, mas só a forma dividida limitava os índices de LDS do programa; passa a limitar também wave64/wave32 nativos (+27/−3) | 3 |
| `#3467` | bmjask | Shaders: keep cache activation failures off the null renderer | Desde `#3448`, uma biblioteca preparada que passa recibo/tamanho mas é recusada ao abrir no device real propagava como falha de init e selecionava o renderizador nulo; o erro passa a ser tratado como cache miss (+81/−11) | 5 |
| `#3466` | andrewDoing | D3D12.X: recheck the primary ABI root signature under the cache lock (draft) | Correção de `#3465`: dois chamadores concorrentes do device primário erram o fast path; recheca a primária publicada sob o lock do map para o segundo reutilizar a assinatura (+5/−0) | 1 |
| `#3464` | andrewDoing | D3D12.X: sample address trace counts together (draft) | Correção de `#3463`: lê contadores *inside*/*outside* do trace de endereço sob um único mutex e solta antes de logar (+6/−3) | 1 |

## Pull requests mescladas (19)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3460` | Scripts: apply smoke overrides to the same child environment | `b38197ae` (`22:10:02Z`) | `smoke.ps1` aplica as substituições no ambiente herdado pelo filho; teste restaura o ambiente do chamador |
| `#3295` | Shaders: capture hashes and copies a shader outside the capture lock | `efcc2855` (`22:18:46Z`) | Cópia/hash fora do lock global de captura |
| `#3301` | kernelx: PAGE_GRAPHICS_NOACCESS memory is not GPU-visible title memory | `bcd8b26a` (`22:18:51Z`) | `PAGE_GRAPHICS_NOACCESS` deixa de entrar na janela coerente |
| `#3303` | D3D12.X: keep AMD GPUs awake between a title's submits | `4dec235c` (`22:18:56Z`) | `gpu_awake.rs`, heartbeat async-compute em AMD |
| `#3304` | xcl run: XCL_RAM_MB caps the RAM the process holds | `ad366641` (`22:19:00Z`) | `ram_budget.rs`, teto de working set |
| `#3287` | D3D12.X: translate list #146 enhanced barrier groups | `e58042aa` (`22:19:23Z`) | `barrier_groups.rs` + 4 arquivos de integração; dois commits de ramo |
| `#3290` | D3D12.X: depth UAV twins on by default, stencil twins copied with the plane | `702c2d9d` (`22:19:29Z`) | `DEFAULT_ON = true` e cópia do plano de stencil |
| `#3250` | Recompiler: encode direct DXIL with bitcode abbreviations | `b129968a` (`22:19:57Z`) | `DEFINE_ABBREV` no escritor, `CST_CODE_DATA` no módulo, leitor de teste |
| `#3264` | Recompiler: early-exit-safe multi-wave s_barrier | `5dd0bdb3` (`22:20:04Z`) | Barreira segura no DXIL direto, antes só no caminho HLSL |
| `#3266` | Recompiler: fix Direct DXIL live double-ext scan and movrel VGPR range | `702fd1ff` (`22:20:11Z`) | `max_vgpr`, `m0 & 0xFF`, varredura só de blocos alcançáveis |
| `#3268` | Recompiler: fold constant CFG terminators and recompute live DXIL flags | `5b0d5fa3` (`22:20:18Z`) | `live_feature_scan` + `infer_type_features` reconciliando flags |
| `#3263` | Recompiler: compact form also for branch-heavy programs of 2000+ blocks | `8c9e83fe` (`22:50:32Z`) | Limiares `LARGE_INSTS`/`LARGE_BLOCKS` |
| `#3261` | Recompiler: compact form splits out repeated memory ops and dead SGPR stores | `16f2f5c1` (`22:50:34Z`) | Mesclado por rebase: o `merge_commit_sha` **é** o commit de ramo, com um pai |
| `#2148` | Recompiler: fix trivial phi collapse, 0-pred phis, and chains | `c9b03784` (`22:50:46Z`) | `ssa.rs` +180/−28 |
| `#2341` | recomp: cap per-lane compute size so giant shaders use compact DXIL | `640a8e0e` (`22:51:05Z`) | `MAX_INSTS`/`MAX_DXIL_BYTES` e fallback para a forma compacta |
| `#2398` | DXIL: saturate 16-bit integer valu16 ops when CLAMP=1 | `873cdef1` (`22:51:53Z`) | Saturação em 32 bits dos `*_u16` com clamp |
| `#2369` | D3D12.X: deduplicate concurrent stand-in creation and harden shell COM | `7b8e20e6` (`22:52:41Z`) | Single-flight do substituto e métodos COM com `E_NOINTERFACE` |
| `#2060` | Direct DXIL: reject image_gather4h/8h instead of translating as 2x2 Gather | `3db0ee4e` (`22:55:02Z`) | Recusa nomeada dos gather horizontais |
| `#1878` | Recompiler: avoid repeated sine calls when signing direct DXIL | `53e85fb1` (`22:58:29Z`) | Digest MD5 sem alocação por bloco |

Nenhuma PR mesclada depois de `22:58:29Z`.

## Cruzamento com o catálogo

- **Corrige `D-xx`? Não por hash.** Os 40 hashes de commit e os 19 `merge_commit_sha` foram conferidos
  contra os 262 tokens de `introduzido`/`corrigido` de `catalogo/defeitos.csv`: zero interseção, inclusive
  por prefixo de 7.
- **Abre defeito novo? Nenhum identificado.** Duas mudanças de comportamento merecem registro, sem linha
  nova: `#3290` (`4dd049f6`) **liga por padrão** um recurso que antes era opt-in (`XCL_DEPTH_UAV_TWIN`), o
  que muda o consumo de memória de todo título sem pedir nada; e `#3303` (`bc73da19`) passa a submeter
  trabalho de GPU em segundo plano por conta própria quando o adaptador é AMD.
- **Por área, hipótese e não catálogo:** `a7f059b9` mexe em `recomp/ssa.rs`, onde o catálogo registra os
  consertos de `D-15` (`a23b6ff`) e `D-16` (`13ac196`) — mesma família (forma SSA/máscaras), defeitos
  distintos; `19333246` recusa um opcode em vez de traduzir errado, que é o padrão de defesa descrito em
  `D-02` (não derrubar o `amdxc64`), mas por outro caminho.

## Confiança

**Verificado por API:** `compare` `ahead_by` 40 e `behind_by` 0; os 40 hashes, autores, datas de autor e
committer, número de pais e `stats`; a lista de arquivos e o patch de cada um dos 22 commits de ramo
(inclusive os limites exatos dos testes); as 19 PRs mescladas com `merged_at`, `merge_commit_sha`,
`additions`/`deletions`/`changed_files`; o estado `closed`/`merged` e o `merged_at` de cada uma; as seis
PRs abertas acima de `#3462` com corpo e contagem de arquivos.

**Não verificado:** nada foi compilado nem executado. As afirmações de comportamento vêm do patch e das
mensagens de commit/teste, não de execução. Não conferi se a `main` compila depois dos 19 merges, nem se
`#3290` (recurso ligado por padrão) regride memória em algum título — o procedimento não roda build.
O commit `cbb821ba` aparece com `author.login` vazio na API (autor sem conta associada no momento da
consulta); o e-mail do commit não foi usado para inferir identidade.
