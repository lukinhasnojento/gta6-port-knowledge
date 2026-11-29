# brcly/TuxBox — atualização de 2026-11-29 15:00

## Resumo

**217 commits** à frente do cursor `e1e21c1a`, dos quais **121 são posteriores ao `last_run`** (`01:45:02Z`) e
nenhum tinha documento; 40 foram descritos aqui (teto), de `03:03` a `06:37Z`. **38 PRs mesclados** na janela
(`08:56Z`–`15:13Z`, em quatro lotes) e **6 PRs abertos** acima do cursor `#436`. A hora é de duas frentes: o
**tradutor `xshader` fechando lacunas da ISA RDNA 2** (dot/`log_f16`/permlane/movrel, DS-LDS 32/64, MIMG e
MUBUF D16, MTBUF, FP64 por software, Tier 1 de controle de fluxo) e a **publicação de texturas do D3D12**
(corrida de descritor, XMem, readback compartilhado, BLAS de memória do título). O repositório mede o próprio
progresso: as lacunas sem tradução caem de **209 para 29 encodings** entre `docs/INSTRUCTIONS.md` de `98234446`
e `cdc86243`.

## Commits novos (40)

Janela real: data posterior a `2026-11-29T01:45:02Z`, sem hash em `docs/updates`, ordem cronológica.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `dc036aa2` | Jeffrey C | tools: share check_float.py's native runner | Extrai `native(host, code, work, op, lanes, env)` e `mode_bits(per_mode)` de `main()` em `tools/native_rdna2/check_float.py`: escreve o arquivo de entradas `.in` (`<QQII`), roda o kernel para todos os `ALL_MODES` e devolve o *receipt* por modo; `mode_bits` devolve a máscara dos bits de MODE que mudam algum resultado e todas as combinações. `+24/−14`. |
| `800988b6` | Jeffrey C | tests: hold the modifier model to the recorded forms | Novo `tests/test_native_rdna2_float_forms.py` (187 linhas): recomputa os hashes do receipt de `rdna2_float.form()`, exige cada regra de modificador e roda os modelos de `check_float_forms_gpu.py` nos casos gravados, sem GPU. |
| `3731e24d` | Jeffrey C | docs: describe what CLAMP and OMOD do under each MODE value | `docs/CONSOLE_REFERENCE.md` ganha as regras medidas de CLAMP/OMOD, qual candidato das formas flutuantes cada valor de DX10 clamp e IEEE escolhe, e o que o repositório mostra sobre os bits 8 e 9 do MODE. `+73/−2`. |
| `33b45265` | Jeffrey C | evidence: record the VOP3 modifier forms under every MODE value on an RX 6700 XT | `evidence/native-rdna2-float-forms.json`: 3.503.296 comparações contra `rdna2_float.form()`, **sem divergência**, e três gravações idênticas. `+1.713` (só dado). |
| `9cd35fe6` | Jeffrey C | tools: model VOP3 CLAMP, OMOD and source modifiers in the float reference | `form()` em `rdna2_float.py` aplica abs/neg às fontes, roda a instrução de `rdna2()`, depois OMOD e depois CLAMP, com quatro regras tiradas da placa: OMOD não faz nada com `MODE.IEEE` ou denormal f32 preservado; zera resultado zero/denormal para `+0`; CLAMP só transforma NaN em `+0` com `DX10_CLAMP`; CLAMP faz `−0` virar `+0`. `+94/−3`. |
| `7660ce38` | Jeffrey C | tools: run the VOP3 modifier forms natively under every MODE value | `float_forms.hip` (64 kernels, só o texto da instrução difere) + `check_float_forms.py`: roda as formas sob **1024 valores de MODE** e compara com o modelo; o receipt guarda os bits que importam e os casos sob `MODE 0xc0` com cada valor de DX10 clamp e IEEE. `+274/−1`. |
| `6e9d98e9` | Jeffrey C | docs: list ROCm and Mesa RADV among the references | Duas linhas em `docs/REFERENCES.md` declarando ROCm (HIP/HSA) e RADV (ACO e *shader dump*) como referências, com a nota de que nada delas é incluído. `+2/−0`. |
| `6073aae4` | Jeffrey C | evidence: check results on an RX 6700 XT and a Radeon 890M | `tuxbox.py verify` com todas as suítes em `main` @ `2871726`, em duas máquinas CachyOS com Mesa RADV 26.3.1 e GE-Proton11-14: **119 gates passam em cada**; `RESULTS.md` e o mapa de progresso regenerados, dois receipts novos de 2.573 linhas. `+5.270/−89`. |
| `1bce4028` | Pavel Kirilin | xshader: allow spare SRC2 v_fmac_f32 against a mesh root address | O campo SRC2 *spare* de `v_fmac_f32` decodifica como `s0`; o emissor deixa de tratá-lo como uso de dado do endereço raiz de mesh. Teste com `0xd52b0017 / 0x20022b16` e `mesh_bindings.raw = [(0, (1,0))]`. `+24/−0`. |
| `4a1b450c` | Nick Stallman | d3d12: leave a publication alone when neither side changed | Guarda o digest das linhas lidas junto da linha de base que a publicação deixou; se a leitura seguinte tem as mesmas linhas **e** a memória do título, digerida no lugar, ainda as tem, o mip não é publicado. `TUXBOX_READBACK_*`/`submit_profile` acompanham; teste novo de 361 linhas em `publication_compare.rs`. `+512/−12` em 7 arquivos. |
| `984a53a6` | Nick Stallman | d3d12: publish into XMem's pages with a store | Resolve as páginas XMem do mip **uma vez** e grava com store nas que são dados read-write comuns, com cópia guardada que reporta falta; páginas de reserva do próprio título com *write watch*, e store que falta, continuam no caminho nativo (`WriteProcessMemory`). Recupera o ganho do `#290`, que o caminho de XMem do `#258` desfazia. `+155/−4`. |
| `962a1cee` | Nick Stallman | d3d12: share one readback buffer between a queue's publications in flight | `Parts.buffer` vira `Arc<ID3D12Resource>` e `Spares` passa a ter `lists` (gravações sem buffer) e `live`; as publicações de uma fila copiam para **um buffer por tamanho**, sem espera nova, porque a fila já aguarda a publicação anterior. `TUXBOX_READBACK_SHARE=0` volta ao buffer por publicação. `+358/−47`. |
| `91e6f381` | Nick Stallman | d3d12: let an update in place take no more than the structure there | Uma atualização **no lugar** passa a reservar apenas o que a estrutura já ocupa no endereço, não o tamanho de um build completo — antes ela liberava o vizinho empacotado ao lado e a cena perdia as instâncias dele. Sem estrutura no endereço, o build é completo e a reserva é a antiga. Teste `ray_tracing_packed_update` em `selftest.cpp`. `+214/−5`. |
| `91548e62` | Nick Stallman | d3d12: do not follow a record into a slot being written | Ao preservar uma view substituída, a versão sai do slot **antes** de o host escrevê-lo, então o registro resolve para a view guardada; uma cópia que começou antes resolve o registro de novo ao terminar e copia outra vez se a view mudou. Fecha a janela em que a thread lia o slot e guardava uma view meio escrita. `+117/−17`, teste `a_record_never_resolves_to_a_slot_being_written`. |
| `e1d335b6` | Lawrence Beckwith | xshader: lower heap image stores in every UAV dimension | `image_store`/`image_store_mip` de heap direto passam a cobrir 1D, 2D, 3D e *array* (incluindo dado D16 e mip A16 provado zero): `ncoord` sai de `dim` (`0→1`, `1|4→2`, `2|5→3`) e `image_store_mip` exige mip relativo estaticamente zero. Samplers inline guardados de wave32 igualam os estáticos de vertex/amplification, e stores/atômicos `IDXEN` crus tomam o *stride* em bytes da tabela. `+551/−41` em 9 arquivos. |
| `033c9e14` | ReverendOzmund | d3d12: leave named compute shaders out with TUXBOX_SKIP_SHADERS | `fallback::skipped(source)` lê uma lista de prefixos de digest (`TUXBOX_SKIP_SHADERS`) e dá a esses compute shaders o pipeline vazio que os recusados recebem, para isolar um suspeito de travar a GPU. Mira os *hangs* Xid 109 do `#232`, onde o `VIctory-NVIDIA` deixa de fora uma tradução de 32 lanes cujas ondas se encontram girando. `+56/−1`. |
| `2c9e8bd9` | Lawrence Beckwith | xshader: query texture sizes for every image dimension | `image_get_resinfo` de heap deixa de ser um `GetDimensions` 2D fixo e consulta 1D, 2D, 3D, cube, 1D *array* e 2D *array*, continuando a recusar componente que a view não tem. `check_image_ops.py` cria essas views e compara os tamanhos. `+122/−25`. |
| `fdfcfeb5` | Nick Stallman | scarlett: optimise once-slow compute programs after --prepare-only | `scarlett_prep.py` chama `optimise_slow_shaders(...)` depois de preparar as requisições gravadas, do maior para o menor, com os mesmos `jobs` e 4 GiB livres por programa; não começa nada depois de 30 min e deixa o resto para a próxima preparação. `TUXBOX_OPTIMISE_SECONDS=0` desliga. `+6/−0`. |
| `fce1ae9a` | Nick Stallman | shaders: compile once-slow compute programs again with a longer limit | Programa `cs_6_6` marcado `.slow` (compilou acima de 60 s e foi para `-O0` definitivo) volta a ser compilado com as flags normais e um limite maior: **100 marcados do ProjectScarlett compilam em 8–142 s, 92 abaixo de 60 s**, e 85 deles usavam saída maior. O resultado substitui DXIL de runtime e de store e o marcador; timeout grava o limite usado, então só um limite maior tenta de novo. `+687/−9`, com 391 linhas de teste. |
| `0c8ad0a0` | Lawrence Beckwith | xshader: add RDNA 2 dot, log_f16, permlane16, movrel, and mad_i64 carry | Emite `v_dot*`, `v_log_f16`/`v_log_legacy_f16` (entram em `half_alu` junto de `rcp/sqrt/rsq/exp`) e trata o *carry* de `v_mad_i64_i32`/`v_mad_u64_u32` escrito em `null`; `s_movrels*`/`s_movreld*` viram índice em array de registradores. `+380/−58` em 14 arquivos. |
| `a965a3e4` | Lawrence Beckwith | xshader: add RDNA 2 DS/LDS 32-bit/64-bit atomics, D16, permute, and waveid | `lds64.rs` novo (161 linhas) para os atômicos DS/LDS de 64 bits; `ds_read_b96`/`b128` e `ds_write_b96`/`b128` entram no caminho de snapshot de endereço antes da escrita; D16, `ds_permute` e `s_get_waveid_in_workgroup` cobertos. `+488/−56` em 10 arquivos, 116 linhas de teste em `rdna2_lds_gaps.rs`. |
| `b1a6b66b` | Jeffrey C | tools: model the approximate float instructions in the float reference | `approx()` dá a palavra que a placa computa para `v_rcp`, `v_rsq`, `v_sqrt`, `v_log`, `v_exp`, `v_sin`, `v_cos` em f32/f16, `v_rcp_iflag_f32` e `v_ldexp_f32` sob um MODE: exato para as formas f16 (corretamente arredondadas, exceto nove ângulos de seno/cosseno) e para `ldexp`; para f32, palavra só quando a fonte a fixa (NaN, infinito, zero, fonte *flushed*, resultado exato) e `None` fora disso. `within()` limita ao medido: um dos dois floats vizinhos, ou `2^-22` para seno/cosseno. `+225/−1`. |
| `4f298e08` | Jeffrey C | tools: run the approximate float instructions natively under every MODE value | `approx.hip` com o corpo de `float.hip`; `check_approx.py` roda as 16 instruções sob os 1024 valores de MODE, com todas as 65.536 metades nas formas f16 e varreduras densas por combinação de bits, comparando `approx()` e seu limite. `+473/−7`. |
| `cfc01d11` | Lawrence Beckwith | xshader: add soft-FP64 arithmetic, v_div_*, and v_trig_preop_f64 | `float64_arith.rs` (371 linhas) e `float64_div.rs` (313) implementam add/mul/fma/rcp/sqrt/rsq e divisão em `uint2`/`uint4` puro, para alvos SM 6.0 sem double de hardware; `v_trig_preop_f64` e `v_div_*` entram no emissor. `+817/−7`. |
| `8c593841` | Jeffrey C | tests: hold the approximate-instruction model to the recorded words | `tests/test_native_rdna2_approx.py` recomputa todo hash das formas f16 e de `v_ldexp_f32`, confere as palavras f32 do subconjunto fixo e a tabela de casos especiais contra o modelo ou seu limite, e roda os modelos de `check_basic_alu_gpu.py` nas palavras da placa (que só recusam fontes denormais, lidas como zero). `+167/−0`. |
| `bf2553b0` | Jeffrey C | docs: describe what the approximate float instructions compute | `CONSOLE_REFERENCE.md` ganha os bits de MODE que cada instrução aproximada lê, a distância até o resultado corretamente arredondado, casos especiais, unidade e faixa de seno/cosseno e onde o HLSL do tradutor precisa dar outra palavra; `ROADMAP.md` acompanha. `+95/−1`. |
| `60801d6f` | Lawrence Beckwith | xshader: add RDNA 2 MIMG, MUBUF 64-bit/D16, MTBUF, and proven FLAT/GLOBAL ops | `buffer_ext.rs` (247 linhas) e `flat_ext.rs` (245) trazem atômicos de 64 bits em `RWByteAddressBuffer`, `MUBUF` 64/D16 e `MTBUF`, e só emitem as operações `FLAT`/`GLOBAL` que a análise provou. `+863/−40` em 13 arquivos, 172 linhas de teste. |
| `2810bb35` | Lawrence Beckwith | xshader: bless instruction_inventory for new RDNA 2 coverage | `instruction_inventory.txt` passa a marcar `s_movrels_b32/b64`, `s_movreld_b32/b64` e `s_movrelsd_2_b32` como traduzidas (`165/−165`, só o inventário). |
| `e4066f6c` | Jeffrey C | evidence: record the approximate float instructions under every MODE value on an RX 6700 XT | `check_approx.py` em gfx1031 com `HSA_OVERRIDE_GFX_VERSION=10.3.0`: **16 instruções × 1024 MODE, 3.237.696 comparações de modelo e 109.051.904 lanes de varredura, sem falha**; duas gravações adicionais idênticas byte a byte. `+1.012` (dado). |
| `44517d37` | Lawrence Beckwith | xshader: rename tb_f64_qnan helper to avoid colliding with float64 | `tb_f64_quiet` → `tb_f64_qnan` em `float64_arith.rs` para não colidir com o helper homônimo de `float64`. `+11/−11`. |
| `60be8aa4` | Lawrence Beckwith | tools: add GPU translator check for RDNA 2 gap closures | `tools/check_rdna2_gaps_gpu.py` (335 linhas) monta com LLVM e roda na GPU os programas de ALU, dot, DS/LDS 32/64, FP64, divisão e `trig_preop` que fecham as lacunas, comparando tradução contra referência; `check_translator_gpu.py` passa a chamá-lo. `+336/−0`. |
| `98234446` | Lawrence Beckwith | docs: update DXIL inventory and instruction progress for RDNA 2 gap closures | `docs/INSTRUCTIONS.md` regenerado: **de 209 para 44 encodings sem tradução** (e 238 não provados), com o SVG e o `dxil.json` acompanhando. `+297/−180`. |
| `5bfe8cbf` | Lawrence Beckwith | xshader: add Tier 1 no-op/cache/hint ops, s_call_b64, and s_subvector_loop | `ds_nop`, `v_pipeflush`, `v_clrexcp`, `s_gl1_inv`, `s_dcache_inv`, `s_sleep`, `s_setprio`, `s_icache_inv`, `s_wait_idle` e `s_endpgm_ordered_ps_done` passam a traduzir (com `DeviceMemoryBarrier`/`AllMemoryBarrier` onde cabe); `s_call_b64` e `s_subvector_loop_*` entram no reescritor de lanes. `+113/−14`, 46 linhas de teste. |
| `ba2101c9` | Lawrence Beckwith | xshader: bless instruction inventory for Tier 1 and call/subvector ops | Inventário atualizado: `s_call_b64` e `s_subvector_loop_*` deixam de ser "unsupported" e passam a "targets outside the decoded instructions"; `s_sleep`/`s_setprio` viram "nothing". `+15/−15`. |
| `cdc86243` | Lawrence Beckwith | docs: regenerate DXIL inventory and progress for Tier 1 and call/subvector ops | `INSTRUCTIONS.md` de novo: **de 44 para 29 encodings sem tradução** e 241 não provados. `+33/−29`. |
| `6f5c300b` | Lawrence Beckwith | tools: fix structured buffer group count and f16/f32 ref matching in rdna2-gaps check | `GROUPS` de 8 para 6 no check de lacunas, `v_cndmask_b32_e64` no lugar do `_e32` (o `_e32` não é o que o programa usa), e a constante `2/π` passa a `Decimal(1 << 1216)` em vez de `Decimal(2^1216)` — a referência do `v_trig_preop_f64` estava errada. `+27/−9`. |
| `e10a72a4` | Nick Stallman | dxbc: trace image stores past 32-lane comparisons and over paths that differ | Duas regras do rastreador de `image_writes` davam por perdido o que o código resolve: uma comparação era tomada como escrita de **par** de escalares (máscara de 32 lanes é **um** registro — comparar com `s91` era tido como escrever `s92`, onde esses programas guardam o endereço da tabela) e máscara de 64 lanes começa em registro par. Antes, programas do mundo do ProjectScarlett marcavam **504 texturas** como escritas e cada uma era copiada de volta por *batch*. `+233/−35`. |
| `aa10f922` | Nick Stallman | d3d12: check the textures a batch is taken not to write, under TUXBOX_CHECK_NARROWED | Com `TUXBOX_CHECK_NARROWED=1`, as texturas com view gravável no que o *batch* só lê são copiadas de volta como se escritas e o *worker* de publicação compara com o que tinha na submissão: nada é armazenado, nada espera, e a diferença é registrada. `+295/−0` em 8 arquivos, `narrowed.rs` de 150 linhas. |
| `d1849f9c` | Lawrence Beckwith | tools: update sad-mad64 negative control now that v_mad_i64_i32 carry-out is supported | O controle negativo de `check_sad_mad64_gpu.py` troca `carry_destination` (`v_mad_i64_i32 ..., vcc_lo, ...`) por `mad64_clamp` com `null`, porque o carry de 64 bits passou a ser suportado. `+1/−1`. |
| `f2524d16` | Jeffrey C | tests: reproduce the f16 tables under the console's MODE by default | A suíte comum passa a reproduzir cada tabela f16 sob `MODE 0xc0` (mais `v_ldexp_f32` com nenhum, um e todos os bits), mantendo o custo de mais de um minuto fora do caminho normal; `--exhaustive` continua reproduzindo tudo sob todos os valores, e um teste novo exige a tabela de casos especiais para todo valor que tem hash. `+43/−7`. |

## Pull requests abertos (6)

Acima do cursor `#436`. Nenhum por hash no catálogo; a coluna de catálogo marca **área**, sem confirmação no diff.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| #441 | d3d12: map title memory far past root SRVs and UAVs | mapeia memória do título muito além dos SRVs/UAVs de raiz | não verificado (área de `D-17`) |
| #446 | tools: hold the ALU check's float results to the native RDNA 2 reference (draft) | liga o check de ALU à referência nativa | não — é ferramenta |
| #468 | d3d12: give the narrowed-write check a readback buffer of its own (draft) | buffer de readback próprio para o check estreitado de `aa10f922` | não — é ferramenta |
| #476 | xg: compare the layout calculators and extend the ABI surface | compara os calculadores de layout e amplia a ABI de XG | não |
| #480 | xshader: pack typed integer D16 image loads correctly | empacota corretamente carga D16 de inteiro tipado | não verificado (área de `D-24`) |
| #483 | d3d12: bound in-memory shader caches and serialize heavy pipeline stage compiles | limita caches de shader em memória e serializa compilações pesadas | não |

## Pull requests mesclados (38)

`merged_at` entre `08:56:27Z` e `15:13:36Z`, em quatro lotes (`08:56`–`09:03`, `11:25`–`12:00`, `14:36`–`14:44`,
`15:07`–`15:13`). Nenhum `merge_commit_sha` desta tabela está entre os 40 commits descritos acima — a faixa
documentada é anterior (`03:03`–`06:37Z`); onde o assunto casa com um commit direto lido, a linha diz isso.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| #444 | xshader: lower heap image stores in every UAV dimension | `513f34d4` | mesmo conteúdo de `e1d335b6` (commit direto lido) |
| #454 | docs: build on immutable distributions with the compilers in a Distrobox | `6fa1d776` | não lido no diff |
| #453 | d3d12: skip the memory-wait GPU tests when no device can be made | `55d4eb87` | não lido no diff |
| #452 | docs: list two runtime variables and test that ENVIRONMENT.md keeps up | `1106a626` | não lido no diff |
| #438 | evidence: check results on an RX 6700 XT and a Radeon 890M | `839e1385` | mesmo conteúdo de `6073aae4` |
| #437 | tools: record what CLAMP and OMOD do on an RDNA 2 card under every MODE value (T5) | `83ddec1e` | mesmo conteúdo de `7660ce38`/`33b45265` |
| #447 | xshader: query texture sizes for every image dimension | `30c8cbc7` | mesmo conteúdo de `2c9e8bd9` |
| #451 | xshader: close RDNA 2 ALU, LDS, soft-FP64, memory, and control-flow instruction gaps | `ddd7d71a` | agrupa `0c8ad0a0`, `a965a3e4`, `cfc01d11`, `60801d6f`, `5bfe8cbf` (lidos) |
| #448 | d3d12: do not follow a record into a slot being written | `0eb52037` | mesmo conteúdo de `91548e62` |
| #449 | shaders: compile once-slow compute programs again with a longer limit | `f58d03a5` | mesmo conteúdo de `fce1ae9a` |
| #436 | d3d12: do not copy a structure that title memory never held | `62373772` | não lido no diff (é o cursor `#436`) |
| #442 | d3d12: make scene instances of refused title-memory builds inactive | `9bcf068e` | não lido no diff |
| #450 | d3d12: leave named compute shaders out with TUXBOX_SKIP_SHADERS | `b4d65158` | mesmo conteúdo de `033c9e14` |
| #445 | d3d12: let an update in place take no more than the structure there | `f0c13402` | mesmo conteúdo de `91e6f381` |
| #443 | d3d12: build with private scratch where the host cannot reach a title's | `75453953` | não lido no diff |
| #439 | d3d12: skip unchanged texture publications, store into XMem pages, share in-flight readback buffers | `e2a1b964` | agrupa `4a1b450c`, `984a53a6`, `962a1cee` (lidos) |
| #460 | dxbc: trace more image stores, so fewer batches copy back a whole heap | `13ceb11b` | mesmo conteúdo de `e10a72a4` |
| #465 | xcrdapi: prefer live non-zero page tokens when TO_PAGES reads run | `88e8af57` | não lido no diff |
| #464 | xmem: back physical pages with their section from the start | `df67a64f` | não lido no diff |
| #440 | xshader: allow spare SRC2 v_fmac_f32 against a mesh root address | `d2eb99ed` | mesmo conteúdo de `1bce4028` |
| #462 | d3d12: publish only the textures a heap write bitmap names | `20a45192` | não lido no diff |
| #467 | d3d12: show the pipeline compiles still pending on both panels | `04afbff6` | não lido no diff |
| #466 | evidence: record an RTX 3080 Ti run that reached the opening scene | `273b3c8b` | não lido no diff |
| #455 | d3d12: pin guest-memory BLAS storage per TLAS and normalize prebuild geometry | `6e2c5dab` | não lido no diff |
| #461 | d3d12: do not copy a structure whose build was refused | `920c3d5b` | não lido no diff |
| #479 | launcher: run DXC -O0 fallback through helper with simplifycfg and warm-cache fast paths | `efdff1d0` | não lido no diff |
| #463 | d3d12: skip the work that reads a refused paged descriptor table instead of failing its list | `4d53f06b` | não lido no diff |
| #471 | xshader: translate s_incperflevel/s_decperflevel as no-ops | `2dc7e245` | não lido no diff |
| #470 | d3d12: let TUXBOX_SKIP_SHADERS leave out graphics draws too | `03aeb2a7` | não lido no diff |
| #469 | tools: record the approximate float instructions on an RDNA 2 card | `abf39045` | mesmo conteúdo de `b1a6b66b`/`4f298e08` |
| #473 | xshader: hide the lane number of mesh programs that vote (workaround) | `8e1276ce` | não lido no diff |
| #474 | d3d12: parallelize in-place placement checks without XMem lock contention | `676e1a1c` | não lido no diff |
| #475 | xmem, d3d12: cut write-watch rearm, scan-run, and arena slab overhead | `0891d81f` | não lido no diff |
| #478 | d3d12: split partial-mips "inside" images in the overlap ledger | `62fc10c1` | não lido no diff; é o `head` no momento da coleta |
| #477 | xshader: lower inline BVH32 ray-query loops to native TraceRayInline | `090cf6ce` | não lido no diff |
| #481 | xshader: resolve local PC jumps formed by subtraction with borrow | `73a4210a` | não lido no diff |
| #482 | xshader: predicate guarded ALU blocks with select() and elide large-shader ISA comments | `d58ecf0b` | não lido no diff |
| #236 | d3d12: adapt large shader compile concurrency to available memory | `ec1254ff` | não lido no diff; é o `head` da coleta |

**Divergência de contagem, registrada e não escondida:** 38 PRs mesclados para **121 commits** na janela. Não
é erro de janela: o repositório entrega quase tudo por PR e o `merged_at` de cada um cai em um dos quatro
lotes, mas os commits de merge desses lotes estão **depois** dos 40 documentados (o teto cortou em `06:37Z`).

## Cruzamento com o catálogo

- **Nenhum hash do catálogo.** Os 262 hashes de `introduzido`/`corrigido` de `catalogo/defeitos.csv` foram
  conferidos contra os **121** hashes de commit candidatos e contra os 38 `merge_commit_sha`: **zero
  interseção**. O critério 1 não acionou.
- **Corrige D-xx?** Não por hash. Por área, `91e6f381` (reserva de atualização no lugar liberando o vizinho)
  é a mesma janela de uso-após-liberar de **`D-17`** do `TuxBox` (hold de backing de heap importado), e
  `e10a72a4` (comparação de 32 lanes tida como escrita de dois escalares) é a família de **`D-24`** do
  `VIctory`/`xcl` (máscara por lane). Ambos ficam como **hipótese**.
- **Abre defeito novo?** Nada verificado. Dois candidatos a acompanhamento: `aa10f922` põe um modo de
  verificação (`TUXBOX_CHECK_NARROWED`) que **só mede o que a execução faz**, e o próprio texto do arquivo
  admite que não cobre textura coberta por publicação inacabada nem memória que mudou no meio; e `033c9e14`
  aplica o pipeline vazio a shaders que **traduzem**, o que troca correção por diagnóstico.

## Confiança

**Verificado:** os 40 hashes existem em `brcly/TuxBox` com o assunto, a data e o autor citados
(`gh api repos/brcly/TuxBox/commits/<sha>`); as contagens `+A/−B`, o número de arquivos e os nomes de arquivo
saem de `stats`/`files` da API. Os 38 `merged_at`/`merge_commit_sha` vêm de
`repos/brcly/TuxBox/pulls?state=closed&sort=updated` filtrados por `merged_at > 2026-11-29T01:45:02Z`; os 6
abertos vêm de `gh pr list --state open` e continuam `state=open`. `default_branch` conferido (`main`) e igual
ao estado.

**Não verificado:** (a) os **26** merges marcados "não lido no diff" — a linha diz o que o título promete; (b)
o efeito em runtime de qualquer commit; (c) os números do próprio repositório (119 gates, 3,2 M comparações,
16 instruções × 1024 MODE, 209→29 encodings) são **medidas do autor** registradas nos arquivos de evidência,
não reproduzidas aqui; (d) o `head` andou durante a coleta: `ec1254ff` era o topo às `15:13:33Z` e a listagem
paginada já via `fa1b9cf6` (`15:21:46Z`), que não está documentado nem no cursor.

**Fila que fica:** 81 commits da janela sem documento (121 − 40), além dos 96 commits de `compare` anteriores
ao `last_run` que o cursor `e1e21c1a` não cobre.
