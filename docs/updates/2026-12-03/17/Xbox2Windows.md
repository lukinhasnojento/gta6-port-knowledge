# R0Y00/Xbox2Windows — atualização de 2026-12-03 17:00

## Resumo

655 commits entre o cursor `47c30feb` e o head `adfc0d94` — o maior atraso já medido neste
repositório. Os 40 mais antigos da faixa (2026-12-01T17:05Z a 2026-12-01T22:41Z) estão descritos
abaixo; o cursor avança até `4257a909`. O bloco é dominado por **oito merges de PRs só de testes**
(`tools/` e headers `x2w_*`) seguidos de trabalho real no frontend de mesh de slot 57/86, no backend
nativo de compute e na publicação assíncrona de requests de pipeline.

## Commits novos (40 de 655)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `e30e0b37` | Royoo | Merge pull request #3756 from Ammmae0x/tests/logical-view-table-unit | Merge de `#3756`. Traz 1.241 linhas **só de teste**: `tests/logical_view_table_unit_check.cpp` (601) exercita `ViewTable::record` (endereço zero, offset além do fim, registro exatamente no fim, `SIZE_MAX`), `sampled_table_neighbor` (incremento 0, underflow, overflow) e `resolve_view_table`; `tests/cmake/logical_view_table_unit.cmake` registra o alvo e quatro mutantes de cabeçalho; `logical_view_table_unit_meta_check.py` audita o contrato no CI Linux. Nenhum arquivo de `src/` muda. |
| `66513d80` | Royoo | Align the primitive export change with the surrounding code | Uma linha em `src/gfx1013_direct_mesh.inl`: reindenta o `triangle[c] = ir.binary("and", lshr(packed, 10*c), "511")` para o nível do bloco, sem mudança semântica (o `diff` é +1/−1). |
| `88728419` | Royoo | Merge pull request #3735 from Ammmae0x/tests/standin-exports | Merge de `#3735`. 1.040 linhas de teste para `tools/standin_exports.py`: `tests/standin_exports_check.py` (804) roda os construtores de catálogo contra o repositório real e árvores sintéticas, classifica `implemented/trap/absent/unmeasured` e executa seis mutações de cópia; `tests/cmake/standin_exports.cmake` e `python-linux/standin_exports.txt` registram no CI. |
| `4469011a` | Royoo | Merge pull request #3737 from Ammmae0x/tests/bcpack-recover-constants | Merge de `#3737`. Testes de `tools/bcpack_recover_constants.py`: parser dos descritores BC6H do `BC6HBC7.cpp` fixado por SHA-256, recuperação de constantes BC1/BC2/BC6H via oráculo, emissores de tabela e sete mutações. Só teste. |
| `c7344c33` | Royoo | Merge pull request #3739 from Ammmae0x/tests/ffx-provider-loop | Merge de `#3739`. `tests/ffx_provider_loop_check.py` (677) roda `generate_loop(pe)` sobre uma imagem PE32+ sintética em memória (135 casos: tabelas `uint32`, nomes UTF-16, `scratch_size`, lowering de `build/reserve/schedule/run_loop`) e as recusas de nome de recurso e de faixa. |
| `c4175327` | Royoo | Merge pull request #3740 from Ammmae0x/tests/ffx-recurrent-py | Merge de `#3740`. Testes de `tools/ffx_recurrent.py`: nome UTF-16 `FSR4UPSCALER_Recurrent` em `0x4d928`, UUID em `0x48310`, resolução das tabelas de salto de formato/estado (`format_code = 10`, `state_code = 2`) e as recusas de identidade/truncamento. |
| `92c083dc` | Royoo | Merge pull request #3741 from Ammmae0x/tests/console-mode-unit | Merge de `#3741`. Testes de `x2w_console_mode` (`src/startup_stubs/console_mode.h`): dobra de caixa, comparação wide case-insensitive, subchave OEM, nome `ConsoleMode`, resposta de tipo de device e regras de `RegQueryValueExW`/`RegGetValueW` para um `REG_DWORD`. |
| `f59508a5` | Royoo | Merge pull request #3742 from Ammmae0x/tests/frozen-compute-requests | Merge de `#3742`. Testes de `x2w::FrozenComputeRequests` (cache pré-dispatch do slot 67): orçamento exato de bytes, evicção FIFO e por bytes, chave duplicada, isolamento de mutação do chamador, contabilidade de `stats()` e concorrência. |
| `503a0594` | Royoo | Merge pull request #3744 from Ammmae0x/tests/indirect-cross-list-unit | Merge de `#3744`. Testes de `x2w_startup::IndirectCrossListCopy`: `record()` com recurso/bytes zero e faixa que transborda, coalescência de intervalos adjacentes/sobrepostos/contidos/em ordem reversa, `reset()` por lista, `submit()` e `recording_covers()`. |
| `158ef794` | Royoo | Merge pull request #3762 from lambirou/codex/mesh-f16-mix | Merge de `#3762`, o único merge da faixa que muda `src/`: em `gfx1013_direct_mesh.inl`, `alu.graphics_half_writes` deixa de ser `layout.texture_heap_slot_map` e passa a `true`, para que o frontend de mesh rastreie **qual metade** de um VGPR um write f16 definiu — um `fma` f16 misto escreve só uma metade e a leitura da palavra inteira só é permitida quando as duas foram escritas. `tests/native_direct_mesh_check.py` ganha 25 linhas conferindo a coluna de export via `uitofp`+`bitcast`. |
| `5625b205` | Luuk Motz | shader: merge mesh writes under one CMPX inside a lane skip and restore the guard | Em `gfx1013_direct_mesh.inl` (+49), introduz `SkipNarrowing`: quando um `CMPX` estreita o guard de um lane-skip aberto sem `EXECZ`, guarda os registradores do momento e passa a **mesclar por lane** os valores escritos sob a máscara estreitada; o restore do EXEC mantém o resultado mesclado. Antes, o write sob CMPX era perdido no restore. Teste novo no `native_direct_mesh_check.py` (`bounded-export-*`). |
| `85779052` | Leyukaka | shader: admit depth-only slot 57 mesh pipelines without a pixel stage | `native_mesh57.inl`: aceita perfil de mesh **só com profundidade** (zero color targets, depth write, DSV tipado, PS de comprimento zero) e recusa com motivo próprio quando o perfil não bate; `mesh86_hardware_depth()` vira `mesh_hardware_depth()` e passa a valer para os dois caminhos. Fixture novo `native_fixed_mesh57_depth_only_{warp,hardware}` confere os oito texels D32 após o slot 61. Documentado em `docs/experiments/native-fixed-mesh57.md`. |
| `043b7bae` | Leyukaka | tests: cover the remaining slot 57 preparation outcomes | `tests/startup_indirect_draw_indexed.cpp`: o `expect_outcomes` passa a exigir a linha de totais completa de preparação (contagem por desfecho) nos fixtures de slot 57, e não só `profile_absent`. |
| `99defe7a` | Leyukaka | startup: name the slot 57 uncaptured pixel outcome | Renomeia o desfecho `ps_absent` para `ps_uncaptured` e documenta o critério: descritor com ponteiro de PS não nulo e comprimento zero. Descritores mesh-only têm os dois campos zero e seguem para o lookup de perfil. |
| `8f769c7e` | Luuk Motz | shader, runtime: lower and bind mesh format loads from a descriptor-table V# | Em `gfx1013_direct_mesh.inl`, `buffer_load_format` cujo V# vem inteiro de uma tabela de descritores ligada (`(i.a & 0x3ffff)` em `{0, 0x2000}`) passa pelo caminho compartilhado de SRV tipada (`alu.memory`), em vez de ser recusado. Runtime: header novo `src/startup_stubs/mesh86_typed_vsharp.h` valida as quatro palavras do V# e `native_mesh86.inl` aceita `typed_buffer_srv` de 4 bytes como view `R32_UINT`; testes de mutação em `mesh86_typed_vsharp_check.cpp`. |
| `5aff1bf6` | R0D4X | runtime: bind 1D, 2D-array, 3D and cube texture SRVs in native compute | `d3d12_compute_dispatch.inl`: `srv_dimension` é calculado por `view.image_dimension` — 1D, 2D, 2D-array, 3D, comparação 2D/2D-array, D16 e cube como `TextureCubeArray` — em vez de só `image_dimension == 1`. Antes, qualquer textura que não fosse 2D caía fora do bind nativo. Fixtures `startup_compute_dispatch_{cube,texture_dims}_native_*`. |
| `4be65468` | R0D4X | tests: match `d3d12_compute_dispatch.inl` path without hardcoded line in `standin_exports_check` | `tests/standin_exports_check.py` ganha `_direct_export_source(rel_path, symbol)`, que localiza a linha do `__declspec(dllexport)` lendo o arquivo, em vez de comparar com um número de linha fixo que quebrava a cada edição. |
| `9e5a0947` | R0D4X | runtime: bind directly indexed sampler heap in native compute | `d3d12_compute_dispatch.inl`: novo `tr.sampler_heap_bytes`, zerado na recusa; quando o programa lê o sampler heap indexado diretamente, o heap do título é ligado ao dispatch nativo. Fixture `startup_compute_dispatch_sampler_heap_native_{warp,hardware}` (heap byte `0x430`, entrada 67, amostra fora de `[0,1]`). |
| `7f7e0a3e` | R0D4X | runtime: bind `root_buffer_srv` in native compute | `d3d12_compute_dispatch.inl`: adiciona `root_srv` (`root_buffer_srv` com `byte_offset == 0`, sem `requires_identity_dst_sel`, e que não seja CBV declarado/refletido) ao conjunto de binds aceitos; CBV de root continua recusado. Fixture `startup_compute_root_srv_live_native_*`. |
| `de321a36` | Luuk Motz | shader: track lane-skip narrowing merges per register | `SkipNarrowing::merged` deixa de ser `std::set<string>` e passa a `std::map<unsigned,string>`: um valor mesclado só é exato **no registrador em que foi mesclado**, não numa cópia. Dois casos novos no teste (`skip-narrow-merged-copy` deve recusar com "graphics register undefined"; `skip-narrow-merge-twice` deve passar). |
| `8ba7b471` | R0D4X | runtime: bind `uint_texture_uav` in native compute | `d3d12_compute_dispatch.inl`: `uint_texture_output = view.kind == Kind::uint_texture_uav` entra em `texture_output`, ligando o UAV de textura inteira no dispatch nativo; fixture `native_image_atomic_runtime_native_hardware`. |
| `c59fddae` | R0D4X | shader: lower `global_load_*_d16` in native compute | `gfx1013_compute_native.cpp` inclui os opcodes `0x20..0x25` (ubyte/sbyte/short `_d16`, `_d16_hi`) em `subdword_load`; `gfx1013_direct_compute.inl` implementa os seis em `global_subdword_load`, inclusive o halfword que atravessa dois DWORDs. Teste novo `native_global_subdword_d16_load_check.py` (230 linhas) e o teste antigo deixa de tratar `0x20`/`0x24` como negativos. |
| `d654ad80` | Leyukaka | build: raise MSVC warnings for the shader compiler | `CMakeLists.txt`: `/W4 /permissive-` para `x2w_shader_compiler` e `compile_dxil`; o resto são renomeações para calar os avisos novos (`pixel`→`pixel_coord`, `address`→`vertex_address`, parâmetro `code`→`reason_code`, `#pragma warning(suppress: 4996)` num `getenv`, `<cstdlib>` incluído). |
| `eecfdf7c` | Leyukaka | build: compile shader compiler targets as C++20 | `target_compile_features(... cxx_std_17 PRIVATE cxx_std_20)` e o `assign` de `mesh_layout_display` passa a `reinterpret_cast<const char*>(utf8.data())` com `size()`, porque `u8string()` devolve `char8_t`. |
| `11bf403e` | Leyukaka | shader: default-initialize translator aggregate members | `gfx1013_compute_ir.h` e `gfx1013_compute_native.h`: os agregados `LocalDataAccess`/`ComputeViewBinding` ganham inicializadores (`= 0`, `= nullptr`, `= false`) para que membros não escritos não carreguem lixo — exigência do `/W4` acima. |
| `b445b8cd` | Luuk Motz | startup: refuse swizzled or thread-ID typed mesh86 V#s | `mesh86_typed_vsharp.h` ganha `mesh86_typed_linear(word1, word3)`: recusa V# com `SWIZZLE_ENABLE` (palavra 1 bit 31) ou `ADD_TID_ENABLE` (palavra 3 bit 23), porque uma view linear de desktop não reproduz o endereçamento. `native_mesh86.inl` aplica antes de montar a view; caso `linear_addressing` no teste. |
| `49ec2911` | Luuk Motz | build: build the `mesh86_typed_vsharp` checks in the pr preset | `CMakePresets.json`: adiciona `mesh86_typed_vsharp_check` e os quatro mutantes à lista de alvos do preset de PR. |
| `30311518` | Jess-Doit | startup: write mesh pipeline requests on a background thread | Header novo `src/startup_stubs/request_publisher.h` (217 linhas): `RequestPublisher` copia as partes de um request (`.ms/.ps/.root/.stream/.m57`) e devolve; uma thread escreve cada parte (probe, arquivo temporário, rename) em ordem. `d3d12_draw.inl` passa slot 57/86 por ele, com teto de bytes (`mesh_request_publish_limit`); `X2W_SYNC_MESH_REQUESTS=1` é o controle negativo. Antes, cada criação de mesh esperava o I/O do arquivo. |
| `e0080a36` | Jess-Doit | startup: drain mesh requests at unload without locks; stop and join the writer | O diretório de cache passa a ser copiado uma vez na construção (`mesh_request_dir[MAX_PATH]`), `drain()` escreve a fila na thread chamadora sem pegar lock (o unload pode rodar depois dos statics) e `stop()` encerra e faz join da thread. |
| `3cc63af9` | Jess-Doit | tests: queue one-part requests through a helper instead of `std::begin` on a brace list | Só teste: `one_part(...)` substitui `std::begin({part})`, que não compila de forma portátil. |
| `0a3d65de` | Jess-Doit | startup: forget a mesh request key when queuing its copy runs out of memory | Se a cópia para a fila falha por OOM, a chave é esquecida para que o título possa pedir o mesmo request de novo; teste injeta falha de alocação em cada alocação e exige que o retry funcione. |
| `534b3ee9` | Jess-Doit | tests: wait for both complete slot 57 requests before checking the cache | `startup_indirect_draw_indexed.cpp`: espera limitada até que os dois requests completos existam e nenhuma parte reste em nome temporário, porque a escrita agora é assíncrona (`.m57` é o marcador de "pronto"). |
| `7e997a37` | Luuk Motz | shader: lower a mesh CMPX region inside a SAVEEXEC then arm | `SaveExecShape` ganha o campo `cmpx`: dentro do braço `then` de um `SAVEEXEC`, a sequência cópia-de-EXEC → `CMPX` → `EXECZ` → restore é reconhecida como região if-only sobre o compare, e as lanes que falham no compare mantêm o valor anterior em vez de sair do braço. Teste `saveexec-cmpx-region-*`. |
| `d1c76a61` | Luuk Motz | shader: let a mesh CMPX region run to the end of an if-only SAVEEXEC arm | Extensão do anterior: o `EXECZ` pode pular direto para o fim do braço if-only, deixando a cópia sem restore — o resto do braço é a região e o restore do `SAVEEXEC` encerra as duas. Só é aceito quando o braço não tem `else` (com `else`, o braço inverso leria o EXEC estreitado). |
| `1319a11f` | Jess-Doit | tests: leave debug iterator proxies out of the publisher allocation failures | No teste do publisher, alocações feitas por proxies de iterador em builds de debug (`_ITERATOR_DEBUG_LEVEL != 0`) não são mais contadas nem falhadas, porque o `throw` ali termina em `std::terminate`. |
| `ad583121` | Luuk Motz | shader: count a 32-bit SALU write in a mesh SAVEEXEC arm as one SGPR | Em `gfx1013_direct_mesh.inl`, um write escalar de 32 bits (`SOP1`/`SOP2`/`SOPK`) dentro do braço `then` passa a marcar **um** SGPR como escrito; antes marcava dois, e o braço `else` era recusado ao ler o vizinho. Teste `saveexec-then-b32-neighbour`. |
| `9d1fd78e` | R0D4X | tests: cover `fence_completion` and `wait_for_submission` with unit and mutation tests | Arquivos novos `tests/presenter_fence_check.cpp` (221) e `tests/cmake/presenter_fence.cmake` (38): exercita `src/startup_stubs/fence_completion.h` e `presenter_fence.h` sem device e roda quatro mutantes de cabeçalho. |
| `5e82dbd9` | R0D4X | tests: cover `d3d12_teardown` helpers with unit and mutation tests | `tests/d3d12_teardown_check.cpp` (124) e `tests/cmake/d3d12_teardown.cmake` (40): unidade e mutação para `src/startup_stubs/d3d12_teardown.h`. |
| `8e4a5332` | Rachel Amber | shader: track uniformity through component-wise float VALU ops | `tools/startup/gfx2hlsl.py`: `v_cvt_f32_i32` entra em `UNIFORM_VALU`, então uma cadeia `v_cvt_f32_i32` → `v_add_f32` → `v_sub_f32` de escalar continua uniforme e pode usar `v_readfirstlane`/`s2` em vez de materializar por lane. Teste `startup_gfx2hlsl_readfirstlane_uniform_check.py` ganha os três casos. |
| `4257a909` | timbot103 | tests: require `offset_mismatch` in `--offset-control` mode | `tests/existing_heap_shared_buffer_check.cpp`: no modo de controle, o teste agora **exige** o resultado `offset_mismatch` e imprime `FAIL … expected mismatch (%d), got %d` quando o controle passa — antes qualquer retorno era aceito, então o controle não provava nada. |

## Pull requests abertos (54 acima do cursor)

Paginadas até 300; 111 abertas no total, 54 acima de `#3521`. Todas as 54 estão listadas.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| 3522 | startup: use cached native compute frontend results before translating live | Usa o resultado cacheado do frontend antes de traduzir ao vivo | Não |
| 3528 | startup: create translated graphics PSOs outside `draw_lock` | Cria PSOs gráficos traduzidos fora do `draw_lock` | Não |
| 3600 | startup: sanitize tracked resource states for compute and copy command lists | Sanitiza estados de recurso rastreados em listas de compute/copy | **Sim, por mecanismo** (classe de D-20: topologia console-only travando pushbuffer; aqui, estado inválido na lista) |
| 3604 | compute: lower the MIMG gather4 variants | Lowering das variantes `gather4` de MIMG | Não |
| 3608 | tooling: prove bounded DXIL heap-index expressions in `mesh86_cache` | Prova limite de expressões de índice de heap | Não |
| 3611 | shader: lower the binary16 interpolation forms | Lowering das formas de interpolação binary16 | Não |
| 3614 | compute: lower the MIMG sample CL variants | Lowering das variantes `sample` CL de MIMG | Não |
| 3617 | compute: lower the depth sample CL variants | Lowering das variantes de sample de profundidade | Não |
| 3647 | shader: lower `v_dot2c_f32_f16_dpp` in the pixel AOT path | `v_dot2c_f32_f16_dpp` no AOT de pixel | Não |
| 3660 | experimental: derived slot 57 mesh walk with multiple/zero render targets and an opt-in group stride (draft, do not merge) | Draft de caminhada de mesh derivada com 0..N render targets | Não |
| 3666 | shader: lower half conversions and three CMPX compares in the mesh frontend (Part of #2413) | Conversões f16 e três CMPX no frontend de mesh | Não |
| 3672 | shader: lower VOP3 binary64 frexp in pixel AOT | `frexp` binary64 no caminho AOT de pixel | Não |
| 3673 | shader: lower `v_div_fixup_f64` | Lowering de `v_div_fixup_f64` | Não |
| 3711 | shader: lower pass-through NGG vertex shaders on the native graphics path | VS NGG de passagem no caminho gráfico nativo | Não |
| 3717 | runtime: bind heap view tokens for translated compute (#3023 stage 3, opt-in) | Heap view tokens no compute traduzido | Não |
| 3736 | runtime: capture slot 57 attachment formats for profiles | Captura os formatos de anexo do slot 57 no perfil | Não |
| 3761 | startup: record bound slot 57 targets with the creation capture | Grava os alvos ligados junto da captura de criação | Não |
| 3766 | runtime: publish narrow half-float texture UAV stores | Publica stores de UAV de textura f16 estreita | Não |
| 3767 | startup: stop probing unmapped guest memory from the texture and no-op paths | Deixa de sondar memória guest não mapeada | Não |
| 3768 | startup-d3d12: run compute pipelines that are already desktop DXIL | Executa pipelines de compute que já são DXIL de desktop | Não |
| 3771 | runtime: track queued and CPU fence rewinds via monotonic queue order fence | Fence monotônica para rewinds de fila/CPU | Não |
| 3772 | gpu: add targeted descriptor history filtering | Filtro dirigido no histórico de descritores | Não |
| 3774 | d3d12: pool unaligned `not_aliased` buffers into shared L1/L0 heaps | Agrupa buffers não alinhados em heaps L1/L0 compartilhados | Não |
| 3784 | shader: lower `ds_write_*_d16_hi` and `ds_read_{u8,i8}_d16*` in native compute | Lowering de stores/loads D16 em LDS no compute nativo | Não |
| 3787 | gfx10: align 4-byte display swizzle row with GFX10.3 RbPlus (x2y2) | Alinha a linha de swizzle de display de 4 bytes ao RbPlus | Não |
| 3801 | shader: supply mesh57 descriptor words from the guest V# | Fornece as palavras do descritor a partir da V# guest | Não |
| 3803 | mesh86: publish a PS-less mesh SRV table profile | Perfil de tabela SRV de mesh sem PS | Não |
| 3812 | runtime: bind empty Mesh86 input views as zeros | Views de entrada vazias viram zero | Não |
| 3813 | runtime: resolve readable guest Mesh86 root SRVs | Resolve root SRVs guest legíveis no Mesh86 | Não |
| 3820 | runtime: add an opt-in resource write trace and a targeted draw dump | Trace de escrita de recurso e dump de draw | Não |
| 3837 | startup: cache translated graphics pipelines | Cache de pipelines gráficos traduzidos | Não |
| 3873 | runtime: recover the published disk pair when native candidate PSO creation fails | Recupera o par em disco quando a criação de PSO candidata falha | **Sim, por mecanismo** (classe de D-18: compilação de shader não retomada) |
| 3875 | tooling: apply memory patches in `exe_aot` (Refs #3037) | Aplica patches de memória no `exe_aot` | Não |
| 3876 | tooling: stage shader patches from a patch manifest | Prepara patches de shader a partir de manifesto | Não |
| 3877 | shader: lower `v_div_fixup_f64` in the direct compute path (#3518) | `v_div_fixup_f64` no compute direto | Não |
| 3878 | runtime: trampoline `xgameruntime!QueryApiImpl` for pre-attach GPA caches | Trampolim do `QueryApiImpl` antes do attach do GPA | Não |
| 3880 | experimental: shader: accept a proven second vertex EXECZ into a scalar-tail join (draft, do not merge) | Draft de segundo `EXECZ` de vértice num join escalar | Não |
| 3881 | shader: clear `gfx2hlsl` scalar min/max SCC on ties | Zera SCC em empate no min/max escalar | Não |
| 3882 | shader: lower compute `v_ldexp_f32` | Lowering de `v_ldexp_f32` em compute | Não |
| 3886 | shader: lower `v_cvt_f32_f16` and `v_cmpx_eq_i32` in the mesh frontend | Conversão f16→f32 e CMPX inteiro no mesh | Não |
| 3888 | tooling: prove bounded DXIL heap-index expressions in `mesh86_cache` | Prova limite de expressões de índice de heap | Não |
| 3890 | runtime: mark UAV writes before refreshing coherent placed buffers | Marca escritas de UAV antes de refrescar buffers coerentes | Não |
| 3891 | gpu: opt-in descriptor history with heap-relative filtering (carries #3321 and #3772) | Histórico de descritores com filtro relativo ao heap | Não |
| 3895 | experimental: shader: lower wave32 compare-mask consumers (draft, do not merge) | Draft de consumidores de máscara de compare wave32 | Não |
| 3896 | experimental: shader: accept vertex scalar-tail joins, proved raw-store descriptors and dead EXEC saves (draft, do not merge) | Draft de joins escalares de vértice e saves de EXEC mortos | Não |
| 3915 | ci: give full Windows checks time to finish | Aumenta o limite do CI Windows | Não |
| 3928 | tests: preflight wave32 for native root UAV dispatch | Preflight wave32 no dispatch de root UAV | Não |
| 3929 | tests: give three WARP pixel fixtures a longer test limit | Aumenta o limite de três fixtures WARP | Não |
| 3930 | tests: invoke MULLIT coverage once | Invoca a cobertura de MULLIT uma vez | Não |
| 3931 | shader: avoid negated TGSM atomic add in the HLSL LDS subtract lowering | Evita `atomic add` negado em TGSM no lowering de `ds_sub` | **Sim, por mecanismo** (D-21 do catálogo: `ds_sub` emitido como `InterlockedAdd` negado; o catálogo dá `5d3809b` como correção) |
| 3934 | tests: wait for asynchronous mesh57 state archives | Espera os arquivos de estado assíncronos do mesh57 | Não |
| 3937 | startup: opt-in snapshot of an untracked indirect argument record | Snapshot opt-in de record de argumento indireto não rastreado | Não |
| 3939 | tooling: report paired draw and compute paths | Relata caminhos pareados de draw e compute | Não |
| 3940 | tooling: census Mesh86 and pixel refusals | Censo de recusas de Mesh86 e pixel | Não |

(As 54 estão todas listadas acima, de `#3522` a `#3940`.)

## Pull requests mescladas (362 na janela; 9 dentro dos 40 documentados)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| 3756 | tests: cover ViewTable bounds, `sampled_table_neighbor`, and `resolve_view_table` | `e30e0b37` | 1.241 linhas de teste e quatro mutantes de cabeçalho; `src/` intocado, como o PR prometia. |
| 3735 | tests: cover `standin_exports` catalog builders and validation | `88728419` | 1.040 linhas; o classificador de cobertura de export é exercitado contra o repositório real e seis cópias mutadas. |
| 3737 | tests: cover `bcpack_recover_constants` parsing, recovery, and SHA-256 refusal | `4469011a` | 1.133 linhas; parser BC6H com gate de SHA-256, recuperação via oráculo e sete mutações. |
| 3739 | tests: cover `ffx_provider_loop` generation and refusal paths | `c7344c33` | 1.127 linhas; 135 casos sobre PE32+ sintético e as recusas de nome/faixa. |
| 3740 | tests: cover `ffx_recurrent` generation and identity validation | `c4175327` | 886 linhas; identidade do recurso, resolução de tabela de salto e recusas de formato/view. |
| 3741 | tests: cover `x2w_console_mode` helpers, boundaries, and status codes | `92c083dc` | 1.388 linhas; dobra de caixa, subchave OEM, tipo de device e as duas APIs de registro. |
| 3742 | tests: cover `FrozenComputeRequests` eviction, capacity bounds, and concurrency | `f59508a5` | 1.056 linhas; orçamento de bytes exato, evicção FIFO e por bytes, chave duplicada, concorrência. |
| 3744 | tests: cover `IndirectCrossListCopy` coalescing, sweeps, and resets | `503a0594` | 1.298 linhas; coalescência de intervalos, `reset()` por lista e `submit()`. |
| 3762 | shader: combine mesh f16 mixlo/mixhi halves | `158ef794` | O único que muda `src/`: `graphics_half_writes = true` no frontend de mesh, mais 25 linhas de teste da coluna de export. O título fala em "combinar metades mixlo/mixhi"; o diff faz o rastreio de metade de VGPR por write f16. |

## Cruzamento com o catálogo

- **Nenhum hash coincide.** Os 250 commits devolvidos pelo `compare` foram conferidos contra as 270
  linhas de hash do catálogo: zero interseção.
- **D-21 (`Xbox2Windows`), por mecanismo, em PR aberto `#3931`.** O catálogo registra "`ds_sub` em LDS
  emitido como `InterlockedAdd` de valor negado — driver NVIDIA recusa o pipeline" (corrigido em
  `5d3809b`). O PR `#3931` ("avoid negated TGSM atomic add in the HLSL LDS subtract lowering") ataca
  exatamente essa emissão. É PR aberto, não merge, e não foi verificado neste ciclo.
- **D-18 (`Xbox2Windows`), por mecanismo, em PR aberto `#3873`.** D-18 é "compilação de shader não
  retomada depois de rodada manifest-only" (`b87a99a3`); o PR recupera o par em disco quando a
  criação do PSO candidato nativo falha. Classe próxima, hash diferente.
- **`158ef794`/`b445b8cd` tocam a mesma área de D-27/D-28?** Não: D-27 é coordenada `a16` de
  `image_sample` e D-28 é arredondamento UNORM/SNORM no store formatado. Nenhum dos 40 mexe nesses
  caminhos.
- **Abre defeito novo?** Nada no diff dos 40 indica defeito novo. `158ef794` troca um valor de campo
  (`layout.texture_heap_slot_map` → `true`) com efeito amplo no rastreio de meia-palavra; é o único
  candidato a regressão e **não foi verificado** por execução.

## Confiança

- **Verificado:** os 40 diffs lidos de `commits/{sha}` (arquivos, hunks, mensagem); os hashes vêm do
  `compare 47c30feb...adfc0d94`, todos posteriores ao cursor. Nove merges foram conferidos contra
  `pulls?state=closed` por `merge_commit_sha` — os nove batem.
- **Divergência registrada:** o `compare` acusa **655** commits e a API devolve **250**; os 405 mais
  antigos da faixa não foram lidos. As **362** PRs mescladas na janela (entre 2026-11-30T01:18Z e
  agora) contra **9** merges dentro dos 40 documentados é a mesma divergência de faixa: o cursor de
  commits está centenas de commits atrás do cursor de PRs. Nenhuma linha foi inventada para cobrir a
  diferença.
- **Não verificado:** nenhum `ctest`, nenhum device, nenhum título. As contagens de texels D32, os
  limites de bytes do publisher e os casos de mutação citados são os dos testes no diff.
- **Teto de 40 aplicado:** o cursor avança de `47c30feb` para `4257a909`; `commit_cursor` e
  `head_at_run` ficam gravados no estado, e o próximo ciclo começa em `4257a909`.
