# R0Y00/Xbox2Windows — atualização de 2026-12-03 15:00

## Resumo

A hora tem **três commits novos** no head (`adfc0d94`→`4b2c8343`): os descritores de mesh57 passam a ser
materializados a partir do V# do título (`b78e10df`), o relatório de triagem ganha o censo de refuses
de draw direto e a comparação pareada (`2e0a7690`) e o compute nativo passa a baixar
`ds_write_*_d16_hi`/`ds_read_{u8,i8}_d16*` (`4b2c8343`). O resto do documento é a **dívida de 339
commits** atrás do cursor: 37 descritos abaixo (limite de 40 nesta execução, contando os três novos).
Nenhum PR aberto acima de `#3940`; **zero PRs mescladas depois de `15:06Z`** (as três desta hora
entraram antes e vêm identificadas pelo squash commit).

## Commits novos desde a execução anterior (3)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `b78e10df` | lambirou | shader: supply mesh57 descriptor words from the guest V# (#3801) | Cria `mesh57_descriptor_entry()` em `src/startup_stubs/native_mesh57.inl`: se a entrada da tabela é um token de view (`view_token_magic`) cujo `record.slot == 18` e cujo descritor é `TEXTURE1D`/`TEXTURE2D`/`TEXTURE2DARRAY`, materializa as palavras do V# a partir do descritor real — `words[1] = (width & 3) << 30`, `words[2] = (width >> 2) \| (height << 14)`, `words[3] = (last & 15) << 16` — em vez de devolver a tabela zerada; bytes crus do título (já um V#) passam intactos. `IndirectGraphicsPipeline` ganha `mesh57_descriptor_word_parameter`/`_guest`, `DesktopAllocator` ganha páginas de SRV `R32_UINT` (um SRV no índice 0 por página), `compile_dxil` publica `requires_mesh_descriptor_words root=1 t0,space2 entries=1024 words=8`, e `mesh57_revision` sobe de `x2w-startup-mesh-57-4` para `-5` com o magic de perfil `X2WM575` (perfil de heap grava também o SGPR 23). Teste novo em `native_direct_mesh_check.py`: as palavras 1 e 5 viram valores numéricos (`bufferLoad.i32`), enquanto um fetch tipado de quatro palavras — que não é entrada de V# — continua recusado como número (`unbound numeric SGPR s33`). |
| `2e0a7690` | lambirou | tooling: report paired draw and compute paths (#3939) | `tools/startup/triage_run.py` (+350/−17) passa a renderizar o censo `x2w-d3d12 direct-draw` (motivo fixo, chave de pipeline opcional, chamadas acumuladas, primeiro frame) e ganha `--compare <segundo log>`, que imprime os dois relatórios e uma tabela pareada de draw direto, `ExecuteIndirect` por tipo e totais de compute. Só copia motivo que esteja na lista fechada `DIRECT_DRAW_REASONS` (18 códigos); qualquer outro texto vira `other (text omitted)` — o teste `startup_triage_run_check.py` verifica que `new_private_reason` **não** aparece na saída. Traz `docs/experiments/amd-draw-path-pair.md` (par A/B de 300 s com `X2W_INDIRECT_PIPELINE_KEYS`), o fixture `direct-draw-census` em `tests/startup_indirect_draw_indexed.cpp` e registra o teste `startup_draw_path_report_warp` no preset de PR. |
| `4b2c8343` | R0D4X | shader: lower ds_write_*_d16_hi and ds_read_{u8,i8}_d16* in native compute (#3784) | `decode_local_data` cobre `0xa0`/`0xa1` (`write_b8/b16_d16_hi`, com `store_d16_hi`) e `0xa2`–`0xa5` (`u8_d16`, `u8_d16_hi`, `i8_d16`, `i8_d16_hi`, com `read_destination_shift` 0 ou 16). O lowering desloca a **metade alta** antes da máscara no store (`lshr data, 16`) e, na leitura d16, mascara `field &= 65535` quando é assinada e preserva o destino com `~(0xffff << bit)` em vez de `~(mask << bit)` — antes a preservação usava a máscara do campo (8 bits) e apagava o vizinho. Testes: `native_lds_subword_store_check.py` cobre 0xa0/0xa1, `native_lds_subword_read_check.py` cobre 0xa2–0xa5 e o controle de opcode não suportado sobe de 0xa1 para 0xa8. |

## Faixa em atraso documentada (37 de 339)

Recorte dos 37 commits **mais antigos ainda não documentados** entre o cursor `4257a909` e o head. O
critério é o hash: os 250 devolvidos pelo `compare` foram filtrados contra todos os documentos do
acervo, e estes 37 são os primeiros sem documento.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `938d01de` | timbot103 | shader: fix GFX10.13 TG_SIZE_EN wave-base bits and wave count | Empacota o wave ID do título nos bits `[11:6]` do `TG_SIZE_EN` e arredonda a contagem de ondas para cima pelo **wave width do título** (não pelo do host); documenta o formato em `docs/experiments/native-compute-tg-size.md` e valida com leitura por thread no WARP e numa RTX 5080. |
| `816ab821` | lambirou | shader: lower v_and_or_b32 and v_cvt_f16_f32 in the mesh frontend | `v_and_or_b32` (VOP3 `0x371`) entra na lista vetorial do frontend de mesh que já tratava `v_or3_b32`/`v_add3_u32`; `v_cvt_f16_f32` entra na mesma família. O censo do próprio commit mede 331 e 357 requisições recusadas antes. |
| `63f63251` | R0D4X | tests: probe SM 6.6/Tier 3 before sampler-heap fixture and exercise runtime span guard via pack | O fixture de sampler heap passa a sondar SM 6.6/Tier 3 antes de rodar; um helper novo reescreve o binding `heap_sampler` de um pacote de compute preparado e **refaz o digest**, para exercitar o guard de span do runtime com um pacote real. |
| `8c66a082` | Holastor | startup: accept wave-level if/else s_branch out of execz block | O tradutor `tools/startup/gfx2hlsl.py` reconhece a forma `s_and_saveexec_b32` + `s_cbranch_execz L_else` + `s_branch L_join` no fim do *then* + `s_mov_b32 exec_lo, sN` em `L_else` (com `s_andn2_b32` opcional no *then*) e a traduz como if/else de onda. |
| `7bf77972` | R0D4X | tests: add in-process 3D R32_UINT slice atomic dispatch and bad-w refusal | Teste de atomic de imagem 3D `R32_UINT` pelo caminho nativo in-process: `FirstWSlice=1` com `z=1` escreve a fatia física 2 em (5,6) e deixa as fatias 0,1,3,4,5 intactas; cobre também a recusa de `w` inválido. |
| `a9917fcf` | Holastor | startup: accept scalar-only else arm restoring EXEC at join | Aceita *else* só escalar (movimentos de phi, por exemplo) com EXEC restaurado em `L_join`; o teste monta a sequência com `s_branch 1` (`010082bf`). |
| `37b04396` | Holastor | tests: update float literal suffix to 1.0f/2.0f in readfirstlane_uniform_check | Corrige o literal esperado no teste (`1.0`→`1.0f`, `2`→`2.0f`); sem mudança de comportamento. |
| `76130159` | Holastor | startup: allow external scalar s_cbranch_scc0/1 entry into execz else arm | Permite que um `s_cbranch_scc0`/`scc1` **externo** — antes do guard — salte para o braço *else* do bloco execz (e não só para o *then*), com EXEC restaurado no join. |
| `c026e833` | Leyukaka | tests: add a 64-bit SALU SCC witness on numeric pairs | Teste de 285 linhas: `s_and_b64` sobre pares SGPR numéricos tem de pôr SCC a partir dos 64 bits (ou ser recusado), enquanto uma máscara de lane de verdade conserva a máscara na metade baixa. |
| `9962639e` | Leyukaka | shader: compute both words of 64-bit SALU logic on numeric pairs | `gfx2hlsl.py` (+46/−2): uma cópia de 64 bits de dado comum (root constants `s[4:5]`) copia as **duas** palavras em vez de ler o bit de máscara de lane; o teste afirma `v5 = s20` no grupo multi-thread. |
| `12c7ad10` | timbot103 | runtime: bind indexed raw table SRVs in Mesh86 | Loads crus indexados, em qualquer estágio, usam SRV de tabela refletida com stride alinhado a dword de até 2.048 bytes; o runtime compara o stride do buffer vivo com o refletido e liga o range completo de registros como raw SRV. |
| `4d69582a` | R0Y00 | Merge pull request #3764 — mask primitive edge flags in staged mesh exports | `triangle[c] = (packed >> 10*c) & 511`: o décimo bit de cada índice empacotado é flag de aresta e deixa de entrar no índice. |
| `259b9a48` | R0Y00 | Merge pull request #3786 — fence_completion/wait_for_submission unit and mutation tests | Teste C++ de 221 linhas para `src/startup_stubs/fence_completion.h` e `presenter_fence.h`, com controles de mutação. |
| `abf69c7d` | R0Y00 | Merge pull request #3788 — d3d12_teardown helpers unit and mutation tests | Teste de 124 linhas para `src/startup_stubs/d3d12_teardown.h`. |
| `0e5fa4d6` | R0Y00 | Merge pull request #3785 — count a 32-bit SALU write in a mesh SAVEEXEC arm as one SGPR | Um resultado SALU de 32 bits escreve **um** SGPR no braço SAVEEXEC do mesh; máscaras de lane (compares, formas b64) continuam contando como par — antes o braço reservava dois e o registro seguinte era lido errado. |
| `6dade96d` | R0Y00 | Merge pull request #3743 — mesh vector ALU | Mesmo conteúdo de `816ab821` (o squash do PR é o commit anterior na cadeia); o merge traz `docs/experiments/native-mesh-vector-alu.md`. |
| `aa76f3ae` | R0Y00 | Merge pull request #3794 — raise MSVC warnings for the shader compiler | `CMakeLists.txt`: `x2w_shader_compiler` e `compile_dxil` passam a C++20, com `/W4 /permissive-`; 38 linhas de ajuste em `gfx1013_compute_ir.h`, `gfx1013_compute_native.h`, `gfx1013_direct_compute.inl` e outros para zerar os avisos. |
| `e0db3121` | R0Y00 | Merge pull request #3796 — TG_SIZE_EN wave-base bits | Squash de `938d01de`. |
| `b89a22a1` | R0Y00 | Merge pull request #3807 — indexed_raw_srv table buffers in native Mesh86 | Squash de `12c7ad10`. |
| `0dcf9331` | R0Y00 | Merge pull request #3804 — py-salu64 | Squash de `9962639e` + `c026e833` (com o `add_test` do witness). |
| `0d6832ea` | R0Y00 | Merge pull request #3783 — lower global_load_*_d16 in native compute | Loads de subdword d16 passam a ser aceitos no compute nativo: `subdword_load` reconhece `op` 8–11 e `0x20`–`0x25` e a lista de nomes ganha `global_load_ubyte_d16`, `_sbyte_d16`, `_ushort_d16`, `_sshort_d16` e as variantes `_hi`; teste de 230 linhas com o controle de opcode não suportado ajustado. |
| `a15ff9b4` | R0Y00 | Merge pull request #3775 — bind 1D, 2D-array, 3D and cube texture SRVs in native compute | `d3d12_compute_dispatch.inl` escolhe a `D3D12_SRV_DIMENSION` pela view (1D, 2D, 2D-array, 3D, 2D/2D-array de comparação, D16 sample) e liga cube como `TextureCubeArray`, as mesmas dimensões que o manifesto publica. |
| `3ecfbad7` | R0Y00 | Merge pull request #3789 — readfirstlane from proven uniform sources | `gfx2hlsl.py` aceita VALU float componente a componente cujas fontes são comprovadamente uniformes na análise de `v_readfirstlane_b32` (conversão `v_cvt_f32_i32`, cadeia de add/sub com clamp). |
| `fcd86dfb` | timbot103 | compute: bind fixed UAV strides for descriptor SCC | Slots fixos de buffer SRV e raw UAV têm de pertencer a um range de tabela declarado e visível ao compute; o compilador anexa uma palavra de stride por slot aos root constants e o dispatch liga `stride` (entrada) e `uav_stride` (saída). Documentado em `docs/experiments/native-descriptor-stride-scc.md`. |
| `ac3f1d5c` | timbot103 | shader: support partial final waves in native compute | Grupos finais parciais de guest wave32 e wave64 rodam com EXEC de entrada exato (antes a última onda era tratada como cheia); traz `docs/experiments/native-compute-partial-final-wave.md` e teste `native_partial_final_wave`. |
| `77439e3d` | timbot103 | runtime: bind native compute root buffer UAVs | O dispatcher nativo liga `root_buffer_uav` pelo parâmetro de root (`uav <reg> root <param>` no manifesto) em `d3d12_compute_dispatch.inl` e `d3d12_xs_device.cpp`; teste de 148 linhas. |
| `601ee87d` | R0Y00 | Merge pull request #3765 — merge mesh writes under one CMPX inside a lane skip | Introduz `SkipNarrowing`: um CMPX que estreita o guard de um skip aberto sem EXECZ guarda os registros do momento (exatos para as lanes do guard) e o valor mesclado por lane desde então; um valor mesclado só é exato no registro em que foi mesclado, não numa cópia. |
| `dd41aa0b` | R0Y00 | Merge pull request #3757 — list_copy_texture alignment, partial MSAA, footprint bounds | 869 linhas de teste C++ + 342 de meta-check para as checagens de argumento de `x2w_list_copy_texture`, com controles de mutação. |
| `fd7468f9` | R0Y00 | Merge pull request #3759 — x2w_inflate blocks, Huffman errors, Adler-32, zlib framing | 1.008 linhas cobrindo blocos, erros de Huffman, Adler-32 e enquadramento zlib. |
| `f198285f` | R0Y00 | Merge pull request #3733 — DxilModule resource handles, ViewID matrix, loop dependencies | 814 linhas para `x2w::DxilModule` (handles de recurso, descriptor/sampler heap, matriz de ViewID, dependências de laço). |
| `55b7cf4f` | R0Y00 | Merge pull request #3699 — guest shader container parser and identifiers | 1.438 linhas para `read_guest_shader_container` e `native_shader_identifier`, incluindo recusas. |
| `14b6f8b6` | R0Y00 | Merge pull request #3656 — CI regression guard for startup_stubs coverage | Guarda de CI (454 linhas de Python) que falha quando um stand-in de `startup_stubs` deixa de ter teste correspondente. |
| `0b14fcf1` | R0Y00 | Merge pull request #3681 — D3D12 and xmem lease tests for xmem_section_buffer.h | 552 linhas de teste para `x2w_startup::XMemSectionBuffer` (lease D3D12 e xmem). |
| `2423b699` | R0Y00 | Merge pull request #3649 — open vm_copy_queue heaps from mapped address | `SectionPage::init` passa a abrir os heaps pelo endereço mapeado (issue #2234); 206 linhas de checagem. |
| `de1bb5aa` | R0Y00 | Merge pull request #3698 — isolate flat vertex attribute to interp-mov fixture | Separa o atributo flat do VS num fixture próprio (`pixel_aot_vs_flat.hlsl` compilado com `-D PIXEL_FLAT_ATTR`), para o teste de pixel AOT não depender do caminho plano. |
| `251fe2bd` | R0Y00 | Merge pull request #3708 — lower s_not_b32, s_brev_b32 and s_bfe_i32 in the mesh frontend | As três formas entram na ALU escalar compartilhada do mesh (com SCC; `s_brev_b32` deixa SCC intacto). |
| `8cf94729` | R0Y00 | Merge pull request #3709 — lower v_rcp_iflag_f32 and v_ashrrev_i32 in the mesh frontend | As duas formas entram na mesma lista que já tinha `v_rsq_f32`, `v_rcp_f32`, `v_sqrt_f32` e as `v_fma_mix*`. |

## Pull requests abertos (0)

Nenhuma PR aberta acima do cursor `#3940` (o maior número aberto é o próprio `#3940`). A coleta
devolveu 0 PRs abertas na primeira página de 100, então o repositório está sem PRs abertas neste
momento.

## Pull requests mescladas (0 na janela)

Zero `merged_at > 2026-12-03T15:06Z`. As três PRs identificadas nos commits desta hora — `#3801`,
`#3939` e `#3784` — foram mescladas às `14:57Z`, `15:03Z` e `15:03Z`, **antes** do cursor corrigido, e
por isso aparecem aqui pelo squash commit (o assunto carrega o número) e não pela lista de mescladas.

## Cruzamento com o catálogo

- **Não corrige nenhum D-xx por hash.** Os 40 hashes (incluindo os três do head) foram conferidos
  contra os 270 tokens de `catalogo/defeitos.csv`, inclusive por prefixo de 7: zero interseção.
- **Abre defeito novo?** Não identificado. `4b2c8343` mexe exatamente na preservação de vizinho em
  store/read d16, que é a classe de erro que o catálogo registra em outros emuladores (`TuxBox D-13`,
  `xbox-emulator D-…` de d16), mas no sentido de **corrigir**: a preservação passa de `~(mask << bit)`
  para `~(0xffff << bit)`.
- **Por mecanismo**, `938d01de` toca a contagem de ondas do `TG_SIZE_EN`, que é a família de
  `catalogo` `Xbox2Windows D-27`/`D-18` (layout e constantes por título), mas em outro campo.

## Confiança

- **Verificado**: os três commits novos e os 37 do atraso foram lidos **pelo diff** (`gh api
  repos/.../commits/<sha>` com `files[].patch`), não pelo assunto. Todos os hashes e números de linha
  vêm dessas respostas. Contagens de PR vêm de `pulls?state=open` e `pulls?state=closed` paginados.
- **Verificado**: `compare/4257a909...4b2c8343` devolve `status=ahead`, `ahead_by=339`, `behind_by=0`.
  O 37º commit documentado é `8cf94729`, que passa a ser o cursor.
- **Não verificado**: nada foi compilado nem executado. Os números de requisição recusada (331, 357),
  de tempo de compilação e de FPS citados nos documentos de origem são dos autores.
- **Divergência aberta**: a execução de 17:00 registrou `ahead_by=655` a partir de `47c30feb`; hoje a
  mesma consulta devolve 658, e a partir do cursor dela (`4257a909`) devolve 336+3. A soma não fecha
  (658 − 40 ≠ 339). Registrado em `_triagem.md` e `_falhas.md`; os cursores foram conferidos por hash.
- **Limite**: o `compare` devolve 250 commits no máximo (não pagina) e a faixa tem 339 — 89 commits
  desta janela não foram lidos nesta execução.
