# R0Y00/Xbox2Windows — atualização de 2026-11-29 16:00

## Resumo

Cursor `938fa72a` → head `cf0c30af`, `ahead 302` mas o `compare` devolve só **250** commits (teto da API);
**40 documentados** (o teto por repositório), de `9a414d1735` (2026-11-28T17:58Z) a `08cf44c842`
(2026-11-29T09:05Z). A faixa é dominada por três frentes: o **roteiro de compute nativo** (buffers tipados na
entrada e na saída, heap selecionado pela GPU, UAVs de textura 4 canais e half4), o **retire hold de textura
inline** (#3429) e uma sequência de **correções de precisão e de forma de instrução** (`v_div_fmas_f32`,
`v_cvt_pknorm_f16`, `v_div_fixup_f16/f32`, troca de grupo em mesh). A PR `#3319` foi mesclada às 15:33Z e **é o
head atual** — o commit de merge dela (`cf0c30af`) não aparece na lista de 250 do `compare`, então não está
descrito como commit; está descrito na seção de mescladas, com o diff lido pela API da PR.

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `9a414d1735` | Not-Saii | tests: put the typed buffer fixture's output at table byte 32 | `startup_compute_typed_buffer_srv_check.py` +4/-4 e `startup_stream_consumer.cpp` +2/-1: o descritor de saída do fixture passa do byte 16 para o byte 32 da tabela (`s[32:35]`), alinhando com o contrato publicado; o caso `dispatch-srv-token-typed` entra na condição de "saída no byte 32" |
| `4a2720e0ee` | Not-Saii | docs: note the published typed buffer input contract and measurements | `docs/experiments/compute-typed-buffer-inputs.md` novo (+56): documenta que `buffer_load_format_x..xyzw` (MUBUF, só índice) é lido como `Buffer<uint4>` (`typed_buffer_srv`) e que o manifesto publica essa entrada |
| `008720e4a3` | lukaslw-lab | startup: opt-in table lock so resource and heap lookups stop queueing on note_lock | 7 arquivos, +407/-23: com `X2W_D3D12_TABLE_LOCK=1`, `resource_infos`, o índice de placement da slot 133 e `heap_infos` ganham lock próprio; as quatro buscas que só leem essas tabelas tomam `TableReadLock`, e todo escritor toma `note_lock` **antes** de `table_lock` (ordem fixa, documentada e testada em `startup_table_lock.cpp`, +222) |
| `0c3e0eff35` | kelbo | Docs: add RTX 4070 Ti SUPER driver retest row | `README.md` +1: linha de reteste da RTX 4070 Ti SUPER com driver 32.0.16.2101, build fonte em `3174eb3`, camada de debug ligada, 408 consultas passando |
| `3ec83c1f3b` | Not-Saii | tests: expect the output-token refusal for a texture token in the output check | +6/-4: o caso `dispatch-output-texture-token` passa a esperar `an output token does not identify a slot-19 UAV` (o caminho de token de saída roda antes das checagens de descritor desde `#3094`); a doc registra que a razão antiga não é mais alcançável |
| `4a5daf67f1` | Leyukaka | runtime: assert that physical page tokens fit the caller's 21-bit entry | `xmem_mapped_pages.cpp` +2 (`static_assert(era_physical::capacity_pages <= 0x1FFFFF)`) e `era_physical_check.cpp` +33: `page_tokens_check()` percorre reuso de números de página mantendo um grant vivo e verifica que todo número cabe em 21 bits |
| `4598d597a9` | Not-Saii | runtime: bind published typed buffer outputs with 32-bit components | 5 arquivos, +268/-24: `direct_compute_cache.cpp` publica `uav <i> typed table <param> <byte> bytes <n>` para `typed_buffer_uav` com `required_bytes <= 16` e múltiplo de 4; o stand-in liga como UAV UINT de 32 bits com as mesmas checagens de FORMAT das entradas tipadas. Fixture e teste novos (`startup_compute_typed_buffer_uav_check.py`, +174) |
| `c24ea56882` | JB2WIN | native: read single-channel typed buffers from GPU-selected heap slots (#3042) | 8 arquivos, +246/-41: novo `HeapViewContract::typed_dword` e `ComputeViewKind::heap_typed_srv`: `buffer_load_format_x` de um slot de heap selecionado pela GPU é lido como `R32_UINT`; leituras cruas e janelas de bytes ficam recusadas sob esse contrato. Cherry-pick declarado de `a0f67731` |
| `1222366d67` | JB2WIN | native: read GPU-selected heap slots raw and typed in one program | 9 arquivos, +389/-85: `HeapViewContract::raw_and_typed_dword` — cada carga de heap escolhe o caminho pelo próprio tipo (`buffer_load_format_*` vai para o tipado, o resto para o cru); `GlobalSrvSelection` passa a carregar slot + tipo por palavra de seletor, com `--also` no fixture |
| `fb7d324ce6` | JB2WIN | native: accept a repeated heap selection with the same view type | +81/-23: o decodificador aceita a mesma slot nomeada de novo **com o mesmo tipo** (duas palavras de seletor podem apontar para o mesmo slot) e recusa só slot nomeada com dois tipos; linha `also` com campo sobrando vira "unreadable"; `--also` inválido devolve 2 |
| `0fab0121e9` | JB2WIN | native: say the heap slot type check is necessary but not sufficient for mixed reads | `native_global_srv.h` +3/-1, comentário apenas: sob `raw_and_typed_dword` o tipo de cada seleção vem da captura (`need`/`also`), não do shader, então a checagem de tipo é necessária mas não suficiente |
| `bef9299967` | Leyukaka | runtime: bind four-channel and half4 texture UAVs on the native compute route | 9 arquivos, +409/-114: a rota nativa passa a ligar UAVs de textura float de 4 canais em 1D/2D/2D-array e half4 empacotado em 1D/2D/2D-array/3D; larguras "exatas" fora de 2D/2D-array/3D são **recusadas** em vez de ligadas. Assume `#3049`, `#2975`, `#2993` |
| `2130dcec2b` | lukaslw-lab | startup: hold inline-descriptor textures before first use (#3429 review) | 8 arquivos, +237/-23: com `X2W_D3D12_INLINE_DESCRIPTORS=1` o descritor não segura mais a textura, então draw/mesh/compute tomam o `retire_hold` **logo depois** de ler `own().real` e antes de qualquer uso; se o drain já liberou, o draw liga nulo e mesh/compute recusam, com contador `N reads found their texture already freed; bound null`. Stamp por gravação evita repetir o lock |
| `740659ece8` | lukaslw-lab | startup: keep content view tokens whole in the compute input_word3 path | `d3d12_compute_dispatch.inl` +4/-2: `View::words` e a cópia `input_word3` passam de 4 para 8 palavras, porque `token_view` decodifica 8 num token de conteúdo — antes `formatted_buffer_word3` lia 16 bytes além da cópia. `static_assert` amarra o tamanho |
| `603228b9ee` | lukaslw-lab | Merge remote-tracking branch 'upstream/main' into runtime/view-content-tokens | Merge (`parents=2`), 54 arquivos, +3471/-131: sincroniza a branch de tokens de conteúdo com `upstream/main` (traz as notas de SDWA VOP1/VOP2, `native-cvt-f64-int`, `native-minmax-f16`, samplers constantes) |
| `66c3aec035` | tedin7 | native: bind a single directly indexed heap flag as a descriptor table | `gfx1013_compute_native.cpp` +12/-5 e dois testes: passa a ligar o heap diretamente indexado quando **um** flag está presente e ele explica todos os SGPRs de usuário restantes, em vez de exigir os dois flags (`CBV_SRV_UAV_HEAP_DIRECTLY_INDEXED` **e** `SAMPLER_HEAP_DIRECTLY_INDEXED`) e exatamente dois SGPRs. Cherry-pick de `3114bb15` |
| `b465aff1e5` | JohnConnorNPC | compute: route the virtual-wave scheduler's outer loop through one latch block | `gfx1013_direct_compute.inl` +7/-2: `checkCycle` e `rendezvous` passam a saltar para um bloco `%latch` que salta para `%cycle`, deixando **uma** aresta de retorno; com duas e um `waveReadLaneAt` no corpo, `CreateComputePipelineState` do vkd3d-proton estourava a pilha da thread. Teste `native_virtual_wave_latch` novo |
| `7fa07f67b7` | lukaslw-lab | startup: table lock test times all four writers, finds a placed buffer, runs in the pr preset | `startup_table_lock.cpp` +64/-19 e `CMakePresets.json`: a parte 4 mede os quatro escritores (`note_heap`, `note_resource` slot 76, `publish_placed_buffer` slot 133, `retire_placement`) esperando cada um o `table_lock` mantido por 2 s; buffer posicionado é achado no endereço e no último byte, e não depois do `Release` |
| `bf18c942e4` | lukaslw-lab | Merge remote-tracking branch 'upstream/main' into runtime/table-lock | Merge (`parents=2`), 47 arquivos, +3067/-125: sincroniza a branch do table lock com `upstream/main` |
| `31c0e42bc7` | lukaslw-lab | Merge upstream/main (#3429) into runtime/view-content-tokens | Merge (`parents=2`), 10 arquivos, +700/-26: traz `#3429` (retire hold) para a branch; `x2w_d3d12_token_texture` passa a decodificar por `token_view`; mantém os exports de fixture das duas branches |
| `b2140b6560` | lukaslw-lab | Merge upstream/main (#3429) into runtime/table-lock | Merge (`parents=2`), 10 arquivos, +706/-26: mesmo conteúdo do anterior na branch do table lock, preservando as entradas de preset dos dois PRs |
| `a306c285a2` | lukaslw-lab | Merge upstream/main (#3377) into runtime/table-lock | Merge (`parents=2`), 21 arquivos, +1584/-132: traz `#3377` (formato de clear, `refusal_census.py`) e faz `d3d12_draw.inl`/`native_mesh57.inl` decodificarem por `token_view` em vez de ler `view_records()` sob `note_lock` |
| `fa46de0068` | Leyukaka | mesh57: name the part when a fixed mesh profile does not match | `native_mesh57.inl` +15/-8: o lambda `match` recebe o nome da parte e a mensagem passa a dizer **qual** das seis partes difere (`profile input bytes differ: <parte> length X != Y` ou conteúdo), em vez de um único "profile input bytes differ" |
| `af406982af` | Leyukaka | tests: check the slot-57 descriptor content refusal text | `startup_indirect_draw_indexed.cpp` +20/-2: o fixture captura o log em `X2W_TRAP_LOG` e exige a linha de recusa exata do estado de mesh fixo não revisado |
| `0969302a14` | R0D4X | Merge upstream/main and close test gaps (+Inf, qNaN, separate abs/neg) | Merge (`parents=2`), 87 arquivos, +6504/-316: sincroniza e acrescenta cobertura de `+Inf`, qNaN, `abs` e `neg` separados; traz `startup_cache_index_check` |
| `628ff3564b` | JohnConnorNPC | startup: leave a cache listing with no entries to the disk | `cache_index.h` +8/-5: `FindFirstFileExW` devolve `.` e `..` para diretório vazio, então `ERROR_FILE_NOT_FOUND` só vem de diretório sem entrada alguma; esse caso volta a consultar o disco em vez de ser tratado como listagem vazia |
| `f9871be8dc` | R0D4X | Merge upstream/main and refuse unverified clamp on v_qsad/v_mqsad_pk_u16_u8 | Merge (`parents=2`), 135 arquivos, +12947/-793: sincronização grande; acrescenta a recusa de `clamp` não verificado em `v_qsad`/`v_mqsad_pk_u16_u8` e `native-fixed-mesh57.md` (+88) |
| `1bb1c8596b` | Leyukaka | Merge main into native-compute-bindings | Merge (`parents=2`), 58 arquivos, +3900/-269: traz `main` para a branch dos bindings de compute nativo (heap tipado, `requires_identity_dst_sel` no cache) |
| `fc0c4c3f44` | R0D4X | shader: refuse wave64 and pin post-scale S2 guard in v_div_fmas_f32 | `gfx1013_direct_compute.inl` +2/-3: `v_div_fmas_f32` passa a **recusar** wave64 (o `VCC` por lane só é lido de `vcc_lo`) e o caso de teste muda para fixar a guarda de pós-escala `\|s2\| < 2^95` (2^94·-4 + (2^96+2^73) = 2^73) |
| `b9fdb5ae6e` | R0D4X | tests: close op_sel, inline, refusal, and abs/neg coverage gaps for v_cvt_pknorm_f16 | `native_cvt_pknorm_f16_check.py` +36/-17: 7 pares empacotados × 4 ops + 4 slots de modificador/`op_sel`/inline = 32 palavras por lane, com `vop3_binary` capaz de codificar `abs_m`/`neg_m`/`clamp`/`omod`/`op_sel` |
| `d56547fad8` | R0D4X | tests: close 0/y, Inf/y, clamp, -150/-151 boundary, and S2 neg gaps for v_div_fixup_f32 | `native_div_fixup_f32_check.py` +30/-22: 15 casos × 2 (puro e `clamp`) + 2 slots de modificador, incluindo `D=-0.0 → -Inf` e `D=+Inf → -0.0` |
| `0feac9c2b5` | Leyukaka | tests: cover the s_branch form of a split mesh branch target | `native_direct_mesh_check.py` +3: caso `split-unconditional-branch-target` com `s_branch +1` alcançando a recusa "mesh branch target splits instruction", que só tinha cobertura para o branch por SCC |
| `98130b9b5b` | R0D4X | tests: close 0/y, Inf/y, clamp, inline 242, and S2 neg gaps for v_div_fixup_f16 | `native_div_fixup_f16_check.py` +42/-23: 13 casos × 2 + 4 slots de inline/modificador, com as mesmas bordas de `±0`/`±Inf` em f16 |
| `ae3031bdc4` | JohnConnorNPC | startup: draw a stable-colour tile for each draw that draws nothing (X2W_PIPELINE_COLOUR) | 5 arquivos, +494/-2: `pipeline_colour.h` novo (+80) e `d3d12_draw.inl` +180 — com `X2W_PIPELINE_COLOUR=1` em modo render, `DrawInstanced`/`DrawIndexedInstanced`/`ExecuteIndirect` sem nada gravado desenha um tile chapado na cor derivada da chave do pipeline, logando `x2w-draw colour #rrggbb for <key> <reason>` uma vez por chave |
| `beda073ffc` | JohnConnorNPC | docs: document X2W_PIPELINE_COLOUR and run its check in the Linux Python job | +94 em 4 arquivos: `docs/experiments/pipeline-colour-fallback.md` novo (+90), linha em `startup-runtime.md`/README e `tests/checks/python-linux/pipeline_colour.txt` para o job de Python no Linux |
| `50900f6014` | Leyukaka | tests: check the slot-57 length and trailing-bytes refusal texts | `startup_indirect_draw_indexed.cpp` +41: `expect_profile_refusal` monta a linha esperada (`x2w-render native slot57 mesh %016llx refused: profile input bytes differ: %s`) e verifica as recusas de tamanho e de bytes sobrando |
| `aa62aa81a1` | Leyukaka | tests: pin SCC of scalar min/max with equal operands on the direct compute path | `native_descriptor_scc_check.py` +30/-4: `MINMAX_CASES` cobre `s_min_u32`/`s_max_u32` com operandos iguais e desiguais (root constant s5 = 3 e inline -1), fixando o SCC observado |
| `9965a0c9b4` | Leyukaka | mesh: accept the group exchange without the EXEC save | `gfx1013_direct_mesh.inl` +19/-9: o casador da troca de group-id aceita também a forma **sem** o `s_mov_b64 s[saved], exec` (60 bytes em vez de 64, resto idêntico), deslocando a máscara para o offset certo (`mask_offset = has_save ? 8 : 4`) |
| `958d341e1c` | Leyukaka | mesh: refuse EXEC widening inside an open lane-skip block | `gfx1013_direct_mesh.inl` +22/-4: `restores_exec` e `closed_nested_skip` passam a rastrear o `Skip`; um `s_or_b64 exec, exec, s[x:y]` (ou restore de EXEC) **aberto** dentro de um bloco `s_cbranch_execz` é recusado, porque o DXIL continuaria rodando só nas lanes estreitadas |
| `08cf44c842` | Leyukaka | tests: refuse near-miss 60-byte mesh exchange windows | `native_direct_mesh_check.py` +7: inverte um bit da máscara AND e do primeiro word fixo da cauda na janela de 60 bytes; o casador não pode aceitar nenhum dos dois e o opener cai em "mesh group-index exchange shape or entry state is not covered" |

## Pull requests abertos (3)

Cursor de abertos `#3464`; abertas acima dele: `#3465`–`#3467`. O `gh pr list --state open --limit 50` devolveu
50, então o total real de abertas é ≥ 50.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `3467` | startup: translate native compute programs on a worker thread (#3451) | 5 arquivos, +228/-6 (`runtime/native-compute-worker`, lukaslw-lab): tradução do compute nativo numa thread de trabalho, com `docs/startup-runtime.md` e dois testes de check | NÃO |
| `3466` | runtime: probe an unreadable memory SRV range once per refusal | 3 arquivos, +69/-16 (`runtime-probe-unreadable-once`, Leyukaka): sonda a faixa de memória SRV ilegível uma vez por recusa, em vez de repetir | NÃO — vizinho de D-09 (`startup_view_heap` lendo o trap log sem compartilhamento), sem casar |
| `3465` | pe_map: unwind mapped longjmp chains without the CFG long-jump target | 8 arquivos, +453/-16 (`pe-map/mapped-longjmp-cfg`, Not-Saii): desenrola cadeias de `longjmp` mapeadas sem o alvo de salto longo do CFG, com `tests/cpu/mapped_longjmp.c` | NÃO |

## Pull requests mesclados (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `3319` | compute: lower 2D `image_gather4_lz_o` | `cf0c30af` (15:33:16Z, `compute-gather4-lz-offset`, por JohnConnorNPC) | 3 arquivos, +158/-5: `src/gfx1013_direct_compute.inl` (+17/-5) baixa `image_gather4_lz_o` — gather em LOD 0 cujo primeiro VGPR de endereço empacota offset por lane assinado de 6 bits em x (`[5:0]`) e y (`[13:8]`) —, mais `tests/cmake/native_gather_lz_offset.cmake` (+16) e `tests/native_gather_lz_offset_check.py` (+125). Confere com o que o corpo da PR descreve |

O `merge_commit_sha` é **o head atual** (`cf0c30af`). Ele não aparece na lista de 250 do `compare` — a faixa tem
`ahead 302` e a API devolve 250 —, por isso esta é a única linha de merge desta hora em que o diff foi lido pela
API da PR e não pelo commit.

## Cruzamento com o catálogo

- **Nenhum** dos 40 hashes de commit desta faixa e o `merge_commit_sha` `cf0c30af` aparecem nas colunas
  `introduzido`/`corrigido` de `catalogo/defeitos.csv` (29 linhas de Xbox2Windows, 262 hashes no arquivo).
- **Corrige D-xx?** Nenhum pelo hash. Três sobreposições de área, registradas sem afirmar correção:
  - `2130dcec2b` (retire hold antes do primeiro uso da textura alcançada por descritor) é a **mesma classe** de
    **D-01** ("superfície apresentada liberada durante a cópia da assinatura", corrigido em `2a898640`): liberar
    enquanto alguém ainda nomeia o recurso. A correção aqui é outro caminho (inline descriptors, #3429) e tem
    contador próprio de "binds null". **Não reaplica** `2a898640`.
  - `958d341e1c` (recusa de alargamento de EXEC dentro de bloco de skip aberto) e `9965a0c9b4` (troca de grupo sem
    salvar EXEC) são a família de **D-05** ("loads pendentes não unidos nas fronteiras dos braços mascarados").
    Área comum (máscaras de lane em braço mascarado), defeito distinto e em outro backend (mesh direto).
  - `628ff3564b` (listagem de cache vazia) fica na área de **D-19** ("documentação do ciclo de `.fail`"), que já foi
    corrigido em `5b29fe0f` e depois marcado obsoleto. Não há relação de correção.
- **Abre defeito novo?** Nada verificado. Dois pontos de atenção:
  - `ae3031bdc4` pinta um tile de cor por draw não traduzido. É diagnóstico opt-in (`X2W_PIPELINE_COLOUR=1`), mas
    escreve em render target 0: se a flag for ligada em um run que se quer comparar com baseline, o resultado muda.
    O teste `pipeline_colour_check.py` verifica a fórmula de cor, não a interação com alvos do título —
    **NÃO VERIFICADO**.
  - `008720e4a3` introduz uma segunda lock com ordem fixa `note_lock → table_lock`. A ordem está documentada e
    testada com os quatro escritores, mas o teste mede espera, não inversão de ordem em caminho de título —
    **NÃO VERIFICADO**.

## Confiança

- **Verificado por API**: `default_branch` = `main` (igual ao estado); head `cf0c30af`; `compare`
  `938fa72a...cf0c30af` com `status=ahead`, `ahead_by=302`, **250 commits no JSON** (teto da API); 40
  documentados, todos sem documento por prefixo de hash; 1 PR mesclada com `merged_at > 2026-11-29T14:39:24Z`;
  3 PRs abertas acima de `#3464`.
- **Verificado pelo diff**: as 40 linhas da tabela de commits vêm do patch de
  `repos/R0Y00/Xbox2Windows/commits/<sha>`. Os quatro merges de sincronização (`603228b9ee`, `bf18c942e4`,
  `a096302a14`, `f9871be8dc`, `1bb1c8596b`) têm 3,4 mil a 13,8 mil linhas: a descrição diz o que **trazem**, não
  que cada linha foi lida.
- **NÃO VERIFICADO**: (1) o conteúdo linha a linha dos merges de sincronização; (2) se os testes novos passam em
  WARP e em hardware — nenhum CI consultado; (3) a interação de `X2W_PIPELINE_COLOUR` com um run real; (4) a
  ordem de lock em caminho de título sob carga; (5) o fechamento de qualquer defeito do catálogo — nenhum foi
  afirmado.
- **Dívida medida**: restam **262 commits** entre o novo cursor (`08cf44c842`) e o head, mais as posições que o
  `compare` não devolve (302 − 250 = 52 no pior caso). O cursor não é ancestral limpo de tudo o que já foi
  documentado neste repositório — o `compare` devolveu commits de 28/11 depois de um cursor datado de 29/11
  02:49Z —, então o próximo ciclo deve continuar pulando por hash, nunca por data.
