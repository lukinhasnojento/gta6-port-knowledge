# R0Y00/Xbox2Windows — atualização de 2026-11-29 15:00

## Resumo

**280 commits** à frente do cursor `8ecd30fe`, dos quais **224 são posteriores ao `last_run`**
(`2026-11-28T19:54:16Z`) e nenhum tinha documento; 40 foram descritos aqui (teto), de `19:57Z` a `02:49Z`.
**81 PRs mesclados** na janela (`21:57Z`–`14:39Z`) e **11 PRs abertos** acima do cursor `#3397`. A hora é
quase toda do **compute direto**: aceitar VCC/EXEC como fonte e destino nos opcodes escalares de 64 bits
(bitscan, shift, compare, bitset, `brev`/`bfe`, `quadmask`, `wrexec`), fechar as **recusas de token de view
de entrada/saída** com uma sentença por motivo, e tornar o *manifesto* de runtime explícito para UAV tipado e
`packed_d16_x`. Duas correções de runtime com sintoma: `v_readfirstlane_b32` devolvia **lane 32** com `EXEC`
vazio na metade alta de uma onda 64 dividida, e o token de view de conteúdo lia **16 bytes** de um descritor de
32.

## Commits novos (40)

Janela real: data posterior a `2026-11-28T19:54:16Z`, sem hash em `docs/updates`, ordem cronológica.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `3d93cffa` | saii | docs: note the published typed buffer output contract and measurements | `docs/experiments/compute-typed-buffer-inputs.md` ganha a seção de **saída** tipada: `buffer_store_format_x..xyzw` vira `RWBuffer<uint4>` (`typed_buffer_uav`), publicado como `uav <registro> typed table <parâmetro> <byte> bytes <n>` com 4 bytes por componente; um slot tem uma largura de store e o compilador recusa larguras misturadas. `+50/−0`. |
| `da4fe59c` | saii | tests: cover typed input offsets, integer FORMATs and word 1 swizzle bits | Quatro mutações da view tipada de entrada passavam no teste; agora cada largura também é lida pelos FORMATs `UINT` e `SINT` (`INTEGER_FORMATS = {1:(20,21), 2:(62,63), 3:(72,73), 4:(75,76)}`) e por um descritor uma posição dentro do buffer, e são recusados `base 4 bytes in` com 2+ componentes e `stride` com bit 30. `+24/−7`. |
| `31417719` | saii | tests: cover typed output offsets, integer FORMATs and word 1 swizzle bits | O mesmo para a **saída**: cada largura grava pelos FORMATs `UINT`/`SINT` e por um descritor 8 bytes dentro do buffer (deslocado para 1 e 2 componentes, recusado por não alinhado ao elemento em 3 e 4), e `stride` com bit 30 da palavra 1 é recusado. `+20/−4`. |
| `c4ca3707` | Cursor Agent | compute: record the sampler input token on a sampler heap | `CreateSampler` na tabela CBV/SRV/UAV de compute **falha** no runtime de desktop antes de o dispatch ser registrado; a fixture passa a criar o sampler num heap de uma entrada e copiar aquele token para o slot de entrada, para o censo ainda recusá-lo como sampler. `+29/−4`. |
| `3b5679f7` | saii | Merge the #3386 review cases into the typed output branch | Merge de branch que traz os casos de revisão do `#3386` para a branch de saída tipada (mesmo conteúdo de `da4fe59c`). `+24/−7`. |
| `184ef09f` | Cursor Agent | compute: record a buffer view that runs past its resource | `CreateShaderResourceView` de desktop **remove o device** quando a view passa do recurso, então o dispatch nunca chegava à recusa de faixa; a view passa a ser registrada e não criada, e a fixture usa um buffer de heap customizado cuja faixa é comparada com a largura do desktop. `+57/−6`. |
| `bb023e5c` | Cursor Agent | compute: refuse a past-the-end view for its range before its heap | Uma view registrada sem memória do título era recusada por heap não ser default/upload **antes** de a largura ser comparada; a checagem de faixa passa a vir primeiro, e uma view que cabe daquele heap mantém a sentença de heap. `+58/−7`, com controle que falha se a checagem for removida. |
| `214ebfa6` | Leyukaka | docs, tests: describe the single-heap compute forms and refuse a root with no user SGPR left for the heap | A forma de heap único em compute por root signature: `0x400` liga o heap de recursos em `next`, `0x800` liga o de samplers, `0xc00` liga os dois (recursos primeiro), e só ligam quando `next + heap_count == user`; a entrada `n` do heap de samplers é o byte `16*n` do título. `+20/−9`. |
| `647db688` | Royoo | runtime: distinguish copied output UAV refusals | `compute_token_output` separa os motivos: colocação não-`copied_buffer` mantém "does not uniquely alias"; colocação copiada com offset, tamanho diferente ou largura diferente devolve **"an output UAV covers only part of a copied placement"**. `+20/−8`. |
| `94ce06a3` | JB2WIN | Merge main 8ecd30fe into the MTBUF byte-window port | Merge de 98 arquivos (+9.176/−517) que traz a `main` para a branch de janela de bytes MTBUF, com três conflitos resolvidos declarados: `indirect_table_buffer` recebe `D3D12_RAW_UAV_SRV_BYTE_ALIGNMENT` como sexto parâmetro e mantém o fallback de janela escalar; `formatted_byte_load` usa a janela já ligada pelo caminho gráfico; `native_mtbuf_check.py` fica com o operando escalar 137 e o prefixo de janela. Traz `gfx1013_direct_mesh.inl` (1.122 linhas). |
| `c901a1f2` | Leyukaka | tooling: translate requests written during a compile_dxil watch pass first | `compile_dxil --watch` ordenava por caminho do marcador e compilava a lista inteira antes de reescanear; agora pedidos com marcador mais novo que o início da varredura vão primeiro, do mais novo para o mais antigo, em lotes de até quatro chaves por worker, com revarredura no máximo uma vez por segundo. `+84/−23`. |
| `414874b6` | Ammar Abdelfattah | compute: accept VCC as source in 64-bit scalar bit-count and bit-scan | `s_bcnt0/1_b64`, `s_ff0/1_b64` e `s_flbit_b64/i64` aceitam `VCC` como fonte de 64 bits no compute direto; 241 linhas de teste em `native_salu_bitscan64_vcc_check.py` com pares `VCC_LO`/`VCC_HI` literais. `+267/−5`. |
| `b1fca1f0` | Ammar Abdelfattah | compute: accept VCC and EXEC as sources in 64-bit scalar shifts | `s_lshl_b64`, `s_lshr_b64` e `s_ashr_b64` aceitam `VCC` e `EXEC` como fonte de 64 bits, com SCC conferido por caso. `+283/−5`. |
| `d578e06d` | Ammar Abdelfattah | compute: accept VCC destination and VCC/EXEC sources in s_quadmask_b64 | `s_quadmask_b64` aceita `VCC` como **destino** e `VCC`/`EXEC` como fontes; o teste fixa `out_lo` empacotando `quadmask32(lo)` em bits 0..7 e `quadmask32(hi)` em 8..15, `out_hi = 0` e `SCC = (out_lo != 0)`. `+216/−2`. |
| `b6431bf5` | Ammar Abdelfattah | compute: accept VCC destination and VCC/EXEC sources in s_brev_b64 and s_bfe_i64/u64 | `s_brev_b64`, `s_bfe_u64` e `s_bfe_i64` aceitam destino `VCC` e fontes `VCC`/`EXEC`; o oráculo de `bfe` fixa `off = ctrl & 63`, `wd = min((ctrl>>16)&127, 64−off)` e a extensão de sinal quando o bit de topo do campo está posto. `+312/−6`. |
| `19bf3cab` | JB2WIN | startup: name a committed buffer behind a refused input view token | A sentença "an input buffer view token's resource does not hold its range" cobria três casos e é dividida: sem dono e recurso nunca colocado → "names a committed buffer"; sem dono mas colocado → "its placed buffer is not indexed at its range"; outro buffer colocado → texto antigo. Nada que era recusado passa a ser aceito. `+50/−3`. |
| `769472e9` | Leyukaka | docs: describe a mutation check for PR reviews | `CONTRIBUTING.md` ganha o procedimento de mutação de uma linha (inverter comparação, mudar constante, tirar ramo) e a regra de que erro de build **não** conta como captura. `+2/−0`. |
| `7098258e` | Cursor Agent | compute: test each input view token reason without nulling slot 18 | Tabela sem device (`tests/startup_input_view_token_check.cpp`, 190 linhas) cobre **cada** recusa e as duas views que ligam, com `--mutate <nome>` esperando um guarda removido (short-srv, short-cbv, wrapper, placement, depth, wrong-kind, bind); o slot 18 volta a encaminhar toda view de recurso. `+287/−43` em 8 arquivos. |
| `d4d9af41` | JB2WIN | tests: pin the typed heap load offset refusals; fix the heap replay doc | O contrato `typed_dword` entra no documento do replay de heap e três casos negativos fixam que `offen`, offset imediato e `soffset` não-zero são recusados pelo decodificador ("formatted load requires zero or a single linear index"). `+11/−4`. |
| `d21e2f93` | Ammar Abdelfattah | compute: accept VCC and EXEC as sources in 64-bit scalar comparisons | `s_bitcmp0_b64`/`s_bitcmp1_b64`/`s_cmp_eq_u64`/`s_cmp_lg_u64` aceitam `VCC`/`EXEC` como fonte; 300 linhas de teste com `SCC` por caso e o índice de bit vindo de SGPR. `+326/−6`. |
| `667145e8` | Ammar Abdelfattah | compute: prime M0 in cmp64 refusal programs so pair_high refusal is reached | Os programas de recusa do teste de `cmp64` **não chegavam** à recusa desejada: SGPR/M0 não inicializado era recusado antes como "unbound numeric" por `require_numeric`. A fixture passa a gravar `s[22:25]` e `M0` com zero, e cada caso de recusa é então exercido. `+19/−11`. |
| `9efc1be6` | Ammar Abdelfattah | compute: accept VCC as destination in 64-bit scalar bitset | `s_bitset0_b64`/`s_bitset1_b64` aceitam `VCC` como destino; 257 linhas de teste. `+272/−1`. |
| `f045a37f` | JB2WIN | docs: give the heap replay assertion counts for main | Documento do replay de heap com as contagens por etapa e o total na `main` (234 naquele ponto). `+3/−2`. |
| `664db4ca` | Leyukaka | tooling: count slot 57 mesh requests in compile_dxil --refusals | `compile_dxil --refusals` passa a ler o layout de mesh (`mesh1 <threads> <vertices> <primitives> <topology> <group_stride> <wave>`, com `packed_parameters`, `validate_uint_heap_reads` e `resource_heap`) e a contar as requisições de slot 57 do mesh em vez de tratá-las como recusa genérica. `+198/−63`. |
| `9895ec1c` | Ammar Abdelfattah | runtime: bind indexed atomic UAVs in the direct compute runtime path | Publica `ComputeViewKind::indexed_atomic_uav` como `uav <registro> atomic table <parâmetro> <byte>` para uma view de 4 bytes e liga pela view de token do slot 19, com `{stride, count}` da view como constantes de raiz em `b(registro+1)`; atômicos por descritor de hardware e formas de token não suportadas continuam recusados por nome. `+401/−6`. |
| `fa269a85` | Ammar Abdelfattah | runtime: keep indexed atomic UAV negative views creatable, run warp without wave32 | Na rodada WIN-VERIFY, três descritores negativos eram inválidos para `CreateUnorderedAccessView` (stride estruturado 4096, view `R32_UINT` com flag RAW, view de 1.284 bytes) e o slot 19 **removia o device** antes da recusa; a view de 4096 passa a rodar no buffer de 16 MiB + 64 KiB, a desalinhada usa `WORDS−1` elementos e as duas impossíveis de criar ficam fora. `+73/−25`. |
| `d4d353d2` | Ammar Abdelfattah | compute: accept VCC as destination and source in s_andn2_wrexec_b64 and s_andn1_wrexec_b64 | Os dois `wrexec` de 64 bits aceitam `VCC` como destino e fonte; 262 linhas de teste com `EXEC` de máscara e sentinelas de plano. `+309/−6`. |
| `297f260e` | Cursor Agent | compute: publish the packed_d16_x manifest line | Um store D16 de **um** componente continua `packed_d16_x_uav` com store inteiro (`value & 65535`, depois `bufferStore.i32`), e o manifesto passa a publicar `uav N packed_d16_x table R B`; o leitor liga `R16_FLOAT` e `R16_UINT` como `R16_UINT` e deixa `R32_UINT`. `+114/−66` em 8 arquivos. |
| `7aa09ec0` | lukaslw-lab | startup: read content view tokens whole in the compute and mesh buffer readers | Os leitores de buffer de compute copiavam 16 bytes do descritor, então a view de um token de conteúdo (palavras 4–7) lia zero e o CBV era recusado com "zero records"; `read_buffer_words` passa a ler os **32 bytes** quando começam um token de conteúdo, e as duas checagens de SRV do mesh57 resolvem token em vez de id de registro. `+48/−10`. |
| `10d7d41b` | Ammar Abdelfattah | startup: restore wave32 probe and correct native entry count in indexed atomic UAV check | O check de UAV atômico indexado volta a sondar `--shader-wave32` e sai 77 em adaptador sem ondas de 32 (o DXIL publicado declara `WaveSize(32)`), e a contagem de entradas nativas é corrigida. `+14/−8`. |
| `4ab2464d` | Leyukaka | shader: derive mesh entry root inputs from the creation root signature | O frontend de mesh deriva as entradas de raiz da **root signature de criação** em vez do layout capturado: `gfx1013_compute_native.cpp` lê o blob, `compile_dxil` o repassa e o teste grava um `.root` real com `RootConstants(num32BitConstants=1,b0)` + `DescriptorTable(SRV(t0))`. `+171/−36`. |
| `9d49b8c5` | lukaslw-lab | startup: opt-in inline descriptors (X2W_D3D12_INLINE_DESCRIPTORS) | Com o switch, o stand-in deixa o byte `+0x18` do device convidado em zero e o título escreve as views de constant buffer e copia descritores sozinho em vez de chamar os slots 17 e 24; cópias em memória do título não contam em `retire_view_refs`, então com `X2W_D3D12_RELEASE_RETIRED=1` o recurso aposentado é liberado quando suas fences passam. Wrappers nunca são liberados, então token velho liga nulo e nunca outro recurso. `+470/−4`, teste de 363 linhas. |
| `cdd62741` | Leyukaka | tests: cover five untested mesh frontend refusals | Cinco recusas do frontend de mesh que não tinham caso: alvo de desvio dentro de um literal, desvio em `VCC` sem máscara de onda inteira provada, base de carga escalar fora de faixa, saídas `EXECZ` sobrepostas e tabela de raiz indexada sem contrato de ligação. Cada caso falha se a sentença mudar. `+21/−0`. |
| `a9101ed7` | saii | compute: return lane 0 for an empty EXEC in split-halves v_readfirstlane_b32 | Uma onda 64 convidada que roda em metades tomava a primeira lane ativa da **metade alta** sempre que a palavra baixa de `EXEC` era zero, então `v_readfirstlane_b32` com `EXEC` vazio devolvia **lane 32**; agora só toma a metade alta quando a palavra alta não é zero, e `EXEC` vazio devolve lane 0. Cobre também grupos de onda virtual (128 threads). `+224/−1`. |
| `30de88b6` | JB2WIN | runtime: keep the MTBUF identity check on the in-process route; pin the contract checks | Revisão do `#3409`: `translate_compute_natively` empilhava um slot de janela de bytes **sem** `requires_identity_dst_sel`, então com `X2W_NATIVE_SHADERS` um `DST_SEL` trocado, um mapeamento de slot 18 não padrão ou um token CBV do slot 17 ligavam sem a checagem; o slot passa a levar a flag, e o caso `SWAPPED_ZW` (`0x0103edec`, X/Y identidade) entra para pegar checagem só dos campos baixos. `+28/−2`. |
| `594b2626` | JB2WIN | Merge branch 'native/main-typed-heap-port' into native/main-heap-mixed-raw-typed | Merge de branch empilhada, mesmo conteúdo de `30de88b6`. `+28/−2`. |
| `e232e475` | JB2WIN | docs: heap replay count on main after the #3409 review controls | Atualiza a contagem de asserções do replay de heap na `main` de 234 para **242** depois dos controles de revisão. `+1/−1`. |
| `2b2f2390` | Leyukaka | mesh: accept v_readfirstlane_b32 of a proven wave-uniform VGPR | O frontend de mesh recusava todo `v_readfirstlane_b32` cuja fonte não fosse uma lane/grupo rastreado, o que bloqueava a expansão de divisão inteira de 32 bits sobre constantes de raiz. Uma escrita VALU passa a ser registrada como **uniforme na onda** quando roda sob `EXEC` cheio, lê só fontes uniformes (nunca `VCC`/`EXEC`, DPP ou SDWA) e, para acumulador e pares de 64 bits, também prova o acumulador e o registrador alto; `s_sub_i32` e `s_mul_hi_u32` entram na lista escalar. `+96/−1`. |
| `0f84c3ac` | Leyukaka | mesh: admit s_max_u32 and v_mul_hi_u32 in the native frontend | Os dois já eram baixados pelo tradutor de compute compartilhado e eram recusados como não suportados pelo frontend de mesh: `s_max_u32` entra na lista escalar (SCC = `S0 > S1`) e `v_mul_hi_u32` na VALU, com os testes fixando o resultado chegando a `POS0.x`. `+24/−2`. |
| `938fa72a` | JB2WIN | docs: the committed-buffer reason covers every never-placed record with title memory | Correção de revisão do `#3431`: a sentença de "committed buffer" não é só para o recurso sem registro, cobre **todo** registro nunca colocado que tem memória do título. `+1/−1`. |

## Pull requests abertos (11)

Acima do cursor `#3397`. Nenhum por hash no catálogo; a coluna marca **área** quando o título toca uma seção D.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| #3401 | shader: lower pixel compare masks composed with VCC in a whole-quad tail (Part of #3309) | baixa máscaras de comparação de pixel compostas com VCC no final de quad inteiro | não verificado (área de `D-24`) |
| #3410 | startup: translate .ps57in requests and reuse cached plain-key translations | traduz `.ps57in` e reusa tradução de chave simples | não |
| #3411 | startup: name ExecuteIndirect pipeline refusal causes per pipeline key | nomeia a causa de recusa de pipeline por chave | não |
| #3413 | startup: opt-in derived Mesh57 state for immediate-allocation DispatchMesh ExecuteIndirect (draft) | estado Mesh57 derivado para `DispatchMesh` indireto | não |
| #3427 | compute: publish d16_sample_srv runtime manifests for direct compute | publica manifesto de `d16_sample_srv` | não |
| #3430 | compute: lower ds_append in wave32 and converged wave64 compute shaders | baixa `ds_append` nas duas formas de onda | não verificado (área de `D-24`) |
| #3435 | shader: clear gfx2hlsl scalar min/max SCC on ties | limpa SCC de min/max escalar em empate | não |
| #3459 | tests: pin refusals and diagnostics in seven more test files | mais casos de recusa | não — é teste |
| #3460 | runtime: bind typed buffer views on the in-process compute route | liga views de buffer tipado na rota in-process | não |
| #3463 | tools: skip the step window for ntdll stub hooks and last returns | pula a janela de passo em hooks de stub | não |
| #3464 | startup: select an Agility SDK runtime before the first device (X2W_D3D12_AGILITY) | seleciona runtime do Agility SDK antes do primeiro device | não |

## Pull requests mesclados (81)

`merged_at` entre `2026-11-28T21:57:42Z` e `2026-11-29T14:39:24Z`. Onde o assunto casa com um commit direto
lido acima, a linha diz isso; os demais estão marcados como não lidos no diff.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| #3396 | tooling: translate requests written during a watch pass first | `6747721c` | mesmo conteúdo de `c901a1f2` |
| #3329 | compute: copy descriptor words through VCC as a scalar temporary, wave64 SMEM loads and lane spills | `0614f68c` | não lido no diff |
| #3353 | shader: lower direct MTBUF packed half stores | `51472392` | não lido no diff |
| #3154 | runtime: bind constant static samplers on the in-process compute route | `212d4b5f` | não lido no diff |
| #3429 | startup: opt-in inline descriptors (X2W_D3D12_INLINE_DESCRIPTORS) | `eab7180c` | mesmo conteúdo de `9d49b8c5` |
| #3194 | startup: map the optimized clear value of console-only formats to the desktop format | `ae45c4ff` | não lido no diff |
| #3432 | compute: give the virtual-wave scheduler loop one back edge | `6cc1c456` | não lido no diff |
| #3198 | tools: rank first shader refusals by the draws and dispatches they block | `7c123092` | não lido no diff |
| #3377 | startup: opt-in content view tokens so view records can be freed | `7dc168a3` | não lido no diff |
| #3433 | startup: list the shader cache once and skip absent mesh57 profiles | `1a44cee5` | não lido no diff |
| #3425 | compute: lower binary16 VOP1 v_log_f16 in the direct compute path | `2397aad3` | não lido no diff |
| #3423 | shader: branch on VCC from a wave-uniform mesh compare | `d58a9f63` | não lido no diff |
| #3419 | compute: accept VCC and EXEC as sources in s_cmov_b64 | `8d2ccdc3` | não lido no diff |
| #3409 | native: carry byte-window formatted loads and typed heap loads to main | `70813f02` | não lido no diff |
| #3232 | Carry formatted buffer loads through byte-address windows to main | `94ce06a3` | mesmo conteúdo de `94ce06a3` (merge de 98 arquivos) |
| #3424 | tests: compare resolved temp paths in the LDS request CLI check | `740ffdf1` | não lido no diff |
| #3415 | native: carry raw and typed heap reads in one program to main | `1341bd6b` | não lido no diff |
| #3374 | docs: use a neutral GDK root placeholder | `40c90d6b` | não lido no diff |
| #3408 | docs: describe a mutation check for PR reviews | `ad01b5b6` | mesmo conteúdo de `769472e9` |
| #3372 | compute: lower 2D a16 image_store with 32-bit data in direct compute | `d4fa16da` | não lido no diff |
| #3330 | compute: lower sub-dword LDS stores and loads | `24cb374d` | não lido no diff |
| #3393 | runtime: assert that physical page tokens fit the caller's 21-bit entry | `47745aed` | não lido no diff |
| #3336 | compute: lower 3D and NSA typed image atomics | `aff3b1ad` | não lido no diff |
| #3394 | tests: expect the output-token refusal for a texture token in the output check | `fa1589d8` | não lido no diff |
| #3422 | shader: refuse mesh VGPRs written under a narrowed EXEC and read after the count exchange | `b8c68ee9` | não lido no diff |
| #3420 | shader: name the mesh exchange shapes the frontend does not match | `41babe6e` | não lido no diff |
| #3404 | compute: accept VCC and EXEC as sources in 64-bit scalar shifts | `e05e509f` | mesmo conteúdo de `b1fca1f0` |
| #3406 | compute: accept VCC destination and VCC/EXEC sources in s_quadmask_b64 | `64fc71c5` | mesmo conteúdo de `d578e06d` |
| #3407 | compute: accept VCC destination and VCC/EXEC sources in s_brev_b64 and s_bfe_i64/u64 | `1cd07194` | mesmo conteúdo de `b6431bf5` |
| #3412 | compute: accept VCC and EXEC as sources in 64-bit scalar comparisons | `3407455c` | mesmo conteúdo de `d21e2f93` |
| #3414 | compute: accept VCC as destination in 64-bit scalar bitset | `57d61531` | mesmo conteúdo de `9efc1be6` |
| #3421 | compute: accept VCC as destination and source in s_andn2_wrexec_b64 and s_andn1_wrexec_b64 | `5381c812` | mesmo conteúdo de `d4d353d2` |
| #3391 | startup: opt-in table lock so resource and heap lookups stop queueing on note_lock | `a99e05f4` | não lido no diff |
| #3380 | Log skipped DrawInstanced when SRV not bound | `6054a2b0` | não lido no diff |
| #3354 | compute: return lane 0 for an empty EXEC in split-halves v_readfirstlane_b32 | `184b15db` | mesmo conteúdo de `a9101ed7` |
| #3399 | runtime: distinguish copied output UAV refusals | `0b90fa3a` | mesmo conteúdo de `647db688` |
| #3431 | startup: name a committed buffer behind a refused input view token | `a1648d3d` | mesmo conteúdo de `19bf3cab` |
| #3403 | tooling: compile requests written during a compile_dxil watch pass first | `e6f2b3ed` | mesmo conteúdo de `c901a1f2` |
| #3418 | tooling: count slot 57 mesh requests in compile_dxil --refusals | `1a0120ba` | mesmo conteúdo de `664db4ca` |
| #3436 | startup: leave a cache listing with no entries to the disk | `36fc27bd` | não lido no diff |
| #3437 | startup: debug switch X2W_PIPELINE_COLOUR marks each draw that draws nothing with a pipeline-key colour tile | `f1236fd3` | não lido no diff |
| #3438 | shader: test six untested mesh frontend refusal paths | `d1a1cb1b` | não lido no diff |
| #3440 | gpu: name the failing part when a fixed mesh profile does not match | `a63e1429` | não lido no diff |
| #3441 | tests: pin SCC of scalar min/max with equal operands on the direct compute path | `16b87031` | não lido no diff |
| #3442 | shader: bind a single directly indexed heap flag as a descriptor table | `c3259f27` | não lido no diff |
| #3443 | shader: refuse EXEC widening inside an open mesh lane-skip block | `6ac59bec` | não lido no diff |
| #3444 | shader: accept the mesh group exchange without the EXEC save | `a649e38d` | não lido no diff |
| #3445 | shader: admit s_max_u32 and v_mul_hi_u32 in the mesh frontend | `badc9a49` | mesmo conteúdo de `0f84c3ac` |
| #3379 | runtime: add the input clock to input trace state lines | `e358cf5f` | não lido no diff |
| #3317 | shader: lower v_cvt_pknorm_i16_f16 and v_cvt_pknorm_u16_f16 in the direct compute path | `8af7eca7` | não lido no diff |
| #3324 | shader: lower v_div_fixup_f32 in the direct compute path | `4c05b25e` | não lido no diff |
| #3326 | shader: lower v_div_fixup_f16 in the direct compute path | `2ade9e93` | não lido no diff |
| #3328 | shader: lower v_div_fmas_f32 in direct compute path | `99940828` | não lido no diff |
| #3360 | shader: lower v_qsad_pk_u16_u8 and v_mqsad_pk_u16_u8 in direct compute path | `03f17bc4` | não lido no diff |
| #3369 | shader: lower v_cvt_f64_f32 in direct compute path | `46226004` | não lido no diff |
| #3448 | startup: hash slot 57 pixel entry records in gfx2hlsl request keys | `20bd1553` | não lido no diff |
| #3449 | runtime: default to native shaders and Opus decoding | `1990fead` | não lido no diff |
| #3439 | shader: accept readfirstlane of a proven wave-uniform VGPR in the mesh frontend | `a30437f7` | mesmo conteúdo de `2b2f2390` |
| #3446 | shader: derive mesh entry root inputs from the creation root signature | `f4e2e5c6` | mesmo conteúdo de `4ab2464d` |
| #3447 | docs: native mesh frontend refusal and acceptance rules | `fe1c1d31` | não lido no diff |
| #3450 | shader: fail closed on stale mesh lane masks and partial VGPRs | `8b668c40` | não lido no diff |
| #3378 | startup: run a package with shared presets (console, OS, GPU) | `77d1ba4d` | não lido no diff |
| #3389 | compute: publish packed_d16_x_uav runtime manifest (Part of #3224) | `af1cab5c` | mesmo conteúdo de `297f260e` |
| #3338 | tooling: add bad-pointer fault-equivalence area (fault_reads) to fuzz_cpu | `94b679e7` | não lido no diff |
| #3340 | runtime: harden atomic report writes and output path guards in ui_regression_matrix with CLI suite | `5d8ae927` | não lido no diff |
| #3388 | Clean replacement for #2853 | `c04e0dd6` | não lido no diff |
| #3452 | shader: lower v_min3_f16, v_max3_f16, and v_med3_f16 in direct Compute and Pixel DXIL (#3266 merged with main) | `17b662a2` | não lido no diff |
| #3266 | shader: lower v_min3_f16, v_max3_f16, and v_med3_f16 in direct Compute and Pixel DXIL | `5b06bab7` | não lido no diff |
| #3398 | runtime: bind four-channel and half4 texture UAVs on the native compute route | `dc936253` | não lido no diff |
| #3400 | compute: name each input view token a dispatch will not bind (Part of #3224) | `4b0586d4` | não lido no diff |
| #3456 | compute: accept VCC as source in 64-bit scalar bit-count and bit-scan | `c3cae611` | mesmo conteúdo de `414874b6` |
| #3402 | compute: accept VCC as source in 64-bit scalar bit-count and bit-scan | `863e9549` | mesmo conteúdo de `414874b6` |
| #3453 | tests: pin refusal and diagnostic paths in eight areas | `e3f9a64f` | não lido no diff |
| #3351 | runtime: bind cube texture SRVs for published native compute | `0ed385dc` | não lido no diff |
| #3454 | compute: indexed atomic UAV dispatch (takeover of #3417) | `c3385469` | mesmo conteúdo de `9895ec1c` |
| #3417 | runtime: bind indexed atomic UAVs in the direct compute runtime path | `e1143678` | mesmo conteúdo de `9895ec1c` |
| #3455 | tools: report static stand-in export coverage in compat_report | `6a323db9` | não lido no diff |
| #3457 | gpu: wait for every queue before settling the in-flight retire stage | `c252ff04` | não lido no diff |
| #3458 | runtime: keep new thread stacks out of the 2^40 boundary window | `8a30428a` | não lido no diff |
| #3397 | runtime: bind published typed buffer outputs with 32-bit components | `5de0b114` | mesmo conteúdo de `3d93cffa` (doc) e `31417719` (teste); é o `head` |
| #3386 | runtime: bind published typed buffer inputs with 32-bit components | `4932e061` | mesmo conteúdo de `da4fe59c` |

**Contagem contra commits:** 81 merges para 224 commits na janela; vários PRs aparecem **duas vezes** na faixa
(commit direto na `main` + merge do PR: `#3404`/`b1fca1f0`, `#3407`/`b6431bf5`, `#3412`/`d21e2f93`,
`#3421`/`d4d353d2`, `#3414`/`9efc1be6`, `#3406`/`d578e06d`, `#3439`/`2b2f2390`, `#3445`/`0f84c3ac`,
`#3403`/`c901a1f2`, `#3418`/`664db4ca`), o que explica parte da diferença.

## Cruzamento com o catálogo

- **Nenhum hash do catálogo.** Os 262 hashes de `introduzido`/`corrigido` de `catalogo/defeitos.csv` foram
  conferidos contra os **224** hashes candidatos e contra os 81 `merge_commit_sha`: **zero interseção**. O
  critério 1 não acionou.
- **Corrige D-xx?** Não por hash. Por área, `a9101ed7` (`v_readfirstlane_b32` com `EXEC` vazio devolvendo lane
  32) é a mesma classe de **`D-24`** (`VIctory`/`xcl`: máscara/lane por engano em onda dividida) e `30de88b6`
  (checagem de identidade `DST_SEL` que faltava na rota in-process) é a família de **`D-02`** (tradução
  envenenada por configuração). Ambos ficam como **hipótese**.
- **Abre defeito novo?** Nada verificado. O candidato a acompanhamento é `9d49b8c5`
  (`X2W_D3D12_INLINE_DESCRIPTORS`): com o switch, descritores copiados à mão pelo título **não** entram em
  `retire_view_refs`, então a garantia de que "token velho liga nulo" depende de os wrappers nunca serem
  liberados — o que o próprio texto do teste declara como premissa, não como prova.

## Confiança

**Verificado:** os 40 hashes existem em `R0Y00/Xbox2Windows` com assunto, data e autor citados
(`gh api repos/R0Y00/Xbox2Windows/commits/<sha>`); contagens `+A/−B`, número de arquivos e nomes de arquivo
vêm de `stats`/`files`. Os 81 `merged_at`/`merge_commit_sha` vêm de
`repos/R0Y00/Xbox2Windows/pulls?state=closed&sort=updated` filtrados por `merged_at > 2026-11-28T19:54:16Z`;
os 11 abertos vêm de `gh pr list --state open` e continuam `state=open`. `default_branch` conferido (`main`).

**Não verificado:** (a) os **44** merges marcados "não lido no diff" — a linha diz o que o título promete; (b)
o efeito em runtime; (c) o merge `94ce06a3`, de 98 arquivos, foi lido só pelo cabeçalho do conflito e pelo
início de `gfx1013_direct_mesh.inl` — as 9.176 linhas de adição não foram revisadas; (d) o `compare` devolve
250 dos 280 commits à frente do cursor, então 30 posições da faixa não foram lidas.

**Fila que fica:** 184 commits da janela sem documento (224 − 40), mais as 30 posições que o `compare` não
devolve.
