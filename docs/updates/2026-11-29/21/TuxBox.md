# brcly/TuxBox — atualização de 2026-11-29 21:00

## Resumo

Quarenta e dois commits na `main` (head `39463ea5`), de `13:24Z` a `21:07Z`, e sete PRs mescladas na
janela. A hora é a do **ABI 26100**: a calculadora de layout XG passa a ser comparada byte a byte contra
a biblioteca do console por um oráculo novo (`tools/xg-layout-oracle`) e essa comparação produz correções
reais — swizzle de mip tail, microtiles BC, `MipTailOffsetElements`, `XG_SWIZZLE_PATTERN_INFO`, o
descritor de buffer de 24 bytes e a regra de swizzle de profundidade —, enquanto `acphal` e
`xgameruntime` ganham heaps padrão, montagem de pacote e a API de pasta de save. O último terço da faixa
é integração: o ramo `26100 XG` e quatro PRs entram em `batch3` por merges, e um commit tira nomes de
ferramentas externas dos comentários do provedor.

## Commits novos (42)

40 descritos um a um (teto da execução). Os dois restantes — `409ffd3f` e `39463ea5` — são merges cujo
conteúdo já está descrito por `d4c6d358` e `81d7efab` e aparecem com o sha na tabela de PRs mesclados.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `edf498f0` | csj0oe | xg-layout: compare the calculators with the console and fix two results | 11 arquivos, +719/−19. Cria `tools/xg-layout-oracle` (`src/main.rs` novo): carrega `xg_xs.dll` por `LoadLibraryA`/`GetProcAddress`, monta 132 casos (`XG_TEXTURE2D_DESC`/`3D` com layout tiled `0x105`, linear `0x100`, microtile `0x101/0x102`, volumes, sparse 64 KiB, depth e BC staging) e compara o `XG_RESOURCE_LAYOUT` inteiro (`0x1b40` bytes, plano em `0x18`/`0x6c8`), nomeando o primeiro byte diferente; sem `TUXBOX_XG_DLL_DIR` sai com 0. Duas correções medidas: `Plane::into_abi` traduz o marcador interno `1` de mip tail para o `5` do console, e `compute_microtile` deixa de recusar todo formato BC (extensões passam a ser em elementos de armazenamento 4×4 em vez de texels, o que resolve os 12 casos BC). Em `runtime/xg/src/textures.rs` o recurso BC row-major com `usage != 3` passa a devolver `E_INVALIDARG` como o console. O README do oráculo publica a tabela (100 idênticos, 20 a um campo, 12 recusados pelo console). |
| `55274872` | csj0oe | xg-layout: fill the mip tail element offsets | +113/−10. `tail_offset_bits(x,y,z)` empacota 11/11/10 bits e `tail_offset_4k`/`tail_offset_64k` dão a posição de elemento de cada imagem dentro do tail compartilhado (7 posições no 4 KiB, 9 no 64 KiB); `mip.padding[0]` passa a receber isso. Teste com valores medidos do console (`0x10, 0x8008, 0xc000, …`) e README de 100 para 120 idênticos, 0 a um campo. |
| `99167395` | csj0oe | xg: accept pitched descriptors and report swizzle pattern info | +251/−4. Novo `runtime/xg-layout/src/pattern.rs`: `SwizzlePatternInfo { equation, block_width, block_height, block_slices }` com `flat_tile_shape` (256/4096/65536 bytes × tamanho de elemento) e índices de equação por modo (linear `0xffffffff`, 4 KiB base 10, sparse 64 KiB base 20/25/30/35/65, volume 4 KiB base `0x50`); a entrada `swizzle_pattern` do computer devolve `E_INVALIDARG` para plano ≠ 0 ou depth e `E_NOTIMPL` quando não há info. Em `textures.rs` o pitch passa a ser aceito quando `pitch == 0 || pitch >= width` (antes qualquer pitch ≠ 0 era recusado), com teste para 1D/2D/3D contra o comportamento medido e `runtime/xg/src/tests/lib.rs` novo. |
| `c8334519` | csj0oe | xg: align the guest receipts with the 26100 SDK | +16/−15. `XGComputeOptimalDepthStencilSwizzleMode` passa a `VOID` no `library_control.cpp` (era `UINT`), e o teste compara as duas larguras em vez de comparar com o retorno; `swizzle.rs` deixa de recusar stencil: a 26100 devolve **24 para todo formato e combinação de flag** que os guests exercitam (a 19041 recusava stencil com compressão/tiling), e `_format`/`_flag_a`/`_flag_b` ficam não usados. Dois hashes de recibo de guest atualizados (`0x58f82e9aa98437a7`, `0x5c5b25713074b21f`). |
| `0f57650a` | csj0oe | xg: capture and update the 26100 guest receipts | +52/−19. `verify(sample, capture)` e `verify_addresses(test, checked, capture)` ganham modo de captura que imprime o recibo em vez de comparar, atrás de `--hashes`, incluindo os 14 `AddressCase` nomeados; nove hashes de layout e um de endereço atualizados, mais o hash da biblioteca (`0x91c28273c3161610`). |
| `0526fa6c` | csj0oe | xg: test the 26100 depth swizzle result | +18/−0. Teste que fixa `mode == 24` e `out == 24` em 10 formatos de profundidade × 4 combinações de compressão/tiling. |
| `95a016c6` | csj0oe | xg-layout: keep the 64 KiB bank marker on packed tail mips | +93/−3. O mip que entra no tail 64 KiB mantém o marcador próprio `3` (não o `27` do ABI) e a máscara/estratégia de banco continuam valendo: `matches!(mip.swizzle, 3 \| 27)` e a condição de banco deixa de exigir `!tail`. |
| `99876934` | csj0oe | xg: follow the 26100 depth, metadata and UAV image rules | +35/−19. Aceita `flags == 4` com formatos 1..=4 no 64 KiB e na escolha de layout; `allocate_computer` ganha o argumento `flags` e todas as chamadas de `textures.rs` passam `misc_flags`; o "sample word" do descritor passa a cobrir MSAA de cor (`samples > 1`) e depth, e a view tipada de 64 KiB é suprimida quando há flag UAV. |
| `2a77830a` | csj0oe | xg: move the provider to the 26100 export and buffer ABI | +127/−50. `XG_BUFFER_DESC` de 20 para **24 bytes** (`byte_width`, `usage`, `bind_flags`, `cpu_access`, `misc_flags`, `structure_byte_stride`), com `static_assert(sizeof(Desc) == 24)`; o teste do buffer_control muda de `flags`/`options` para `bind_flags`/`misc_flags`. O `.def` do provedor e o do proxy de referência perdem a lista nominal de exportações por ordinal (o 26100 tem outra ordem). |
| `babdeb30` | csj0oe | xg: report the 26100 UAV view swizzle and keep BGRX | +8/−1. Uma view UAV de 4 KiB reporta o swizzle **21** (variante X) em vez de 5, e os formatos 88/90/92/93 com a flag `0x00100000` mantêm o formato X na view de mip único. |
| `c9be9fdc` | Jan Wieferich | workspace: declare Apache-2.0 for every crate | +44/−0. `license = "Apache-2.0"` no workspace e `license.workspace = true` em 14 crates; `tests/test_crate_licenses.py` novo. Nenhum código. |
| `1f95758f` | csj0oe | xg: report the BGRX 64 KiB view the reference stores | +158/−6. Substitui o `keep_x` de `babdeb30` por uma regra medida: para 64 KiB, uma flag de render/metadados em `0x100000..0x800000` faz 88 e 92 reportarem a variante com alfa armazenado (88); 90 reporta 87 de qualquer forma e o par de 16 bits usa 93 ou 91, e a flag UAV não suprime a view tipada nesses quatro formatos. Novo `evidence/providers/xg-bgrx-views.json` e job de CI "XG entry point tests" (`cargo test -p tuxbox-xg`). |
| `5e4a0a0e` | csj0oe | xg: place a UAV-only color texture by its mip-0 bank count | +206/−31. `format_class` mapeia formato → (borda de bloco, bytes do elemento, forma de tile 4 KiB) para RGBA32/RGBA16/RG8/R8/packed/BC; `uav_64k_format` e a regra nova em `computer.rs` (regra 3) só usam o 64 KiB quando a textura é UAV-only (`flags & 4`, sem `flags & 1`), o formato está na lista e **o mip 0 passa de 65.536 bytes**; abaixo disso fica no caminho 4 KiB. Novo `evidence/providers/xg-uav-64k-extent.json`. |
| `803af803` | csj0oe | xg: keep the 4 KiB placement when the 64 KiB profile refuses a UAV shape | +67/−28. Extrai `uav_64k(desc)` para o `xg-layout` e acrescenta `color_4k(desc)` no `computer.rs`: força `layout = 261` e limpa `flags & 0x0030_0004` — inclusive para BC — em vez de recusar a forma quando o perfil 64 KiB não serve. |
| `9a76906a` | MathiewMay | lanes: cover consumption-time descriptor spans and refused-work labels | +256/−7. `examples/lanes/descriptor_tail.h` novo: duas `D3D12_DESCRIPTOR_RANGE1` voláteis (UAV 1 e SRV 4) e a variante "original" (UAV 10), três cenários (`descriptor-tail`, `-original`, `-stream`) registrados no `selftest.cpp`; `shader_fixture.py` ganha `descriptor_tail_shader(offset, register)` com store cru em UAV de tabela 1, e `verify.py` ganha o portão `lanes-descriptor-tail` com `heap_limit` 4 e 16 e checagem de que o slot 7 envenenado falha por validação, não por pin. |
| `81d7efab` | MathiewMay | d3d12: materialize descriptor tables at their actual consumers | 16 arquivos, +300/−161. Move a materialização da tabela de descritores do momento da declaração para o consumidor real: `commands/descriptors.rs`, `compute_bindings.rs`, `ray_dispatch.rs`, `recording.rs`, `standard.rs`, `device/compute_table.rs`, `descriptor_paging.rs`, `mesh_table.rs` e `stream.rs`; `paging` passa a usar `try_update` em vez de `fetch_update` no decremento de pins (não bloqueia em contenção) e falha de pin passa a ser nomeada. |
| `c211e340` | csj0oe | xg: report the colour-metadata plane and every MSAA sample | +114/−12. `xg-layout/src/depth.rs` e `lib.rs` passam a descrever o plano de metadados de cor e um plano por amostra MSAA; novo `evidence/providers/xg-metadata-samples.json`. |
| `f3cd05b5` | csj0oe | xg: place a 4 KiB UAV surface in the X swizzle | +117/−3. `element.rs` calcula a posição do elemento na variante X do swizzle para superfície UAV de 4 KiB; `computer.rs` usa a regra; evidência nova `xg-uav-x-variant.json`. |
| `0b5b439d` | csj0oe | xg: leave the bit output untouched on a failed address query | +72/−5. `addressing.rs` devolve erro **sem** escrever no `out` quando a consulta de endereço falha (antes gravava um valor parcial); teste e evidência `xg-failed-query-bit.json`. |
| `e7cc1806` | csj0oe | xg: fold the X bank into the slice-local offset | +125/−24. `element.rs` soma o banco X ao offset local da fatia em vez de tratá-lo como deslocamento separado; duas evidências atualizadas. |
| `1742c8cc` | csj0oe | Merge origin/main into the 26100 XG branch | 257 arquivos, +31.847/−1.493. É integração, não trabalho novo: traz o que a `main` já tinha (rework de `placement` com `check_pool.rs` paralelo e `InsidePartial`, diagnósticos de frame (`frame_breakdown.rs`, `tools/frame_report.py`), localização do overlay (`locale.rs`, `TUXBOX_OVERLAY_LANG`), gravação/replay de PSO (`pso_replay_guest.cpp`, `device/pso_record.rs`, `dxbc/pso_recipe.rs`), BC6H no `xcrdapi`, *arena slabs* de 16 MiB no `xmem`, `structured_cfg` e `ray_query/bvh32` no shader-compiler, e 30+ testes novos). O diff desta commit é o resultado do merge, não uma alteração própria. |
| `4564db59` | Nick Stallman | xshader: keep no local arrays in the console node test | +80/−18. `tools/reference/bvh-node/node.hlsl` troca a indexação dinâmica de vetor (`direction[x]`) por `tb_bvh_component(v, i)` com `?:` encadeado, porque indexação dinâmica vira array local por cópia inlined e conta no scratch; `hlsl/bvh_node.rs` preenche o nó com `nodes.Load4` em índices constantes (`[unroll] i < 4`) em vez de `[loop] i < 32` com índice variável. Teste novo `tests/test_bvh_node_scratch.py`. |
| `a7f2d2e9` | Jan Wieferich | tests: read the crate licences without tomllib | +30/−12. `tests/test_crate_licenses.py` deixa de importar `tomllib` (3.11+) e lê as licenças com o que existe no runner. |
| `55a6f4fd` | csj0oe | acphal: follow the 26100 apu.h heap, flag and alignment rules | +395/−74. `APU_E_HEAP_ALREADY_ALLOCATED` passa a `0x8ACA_0001` (o `static_assert` do `apu.h` põe a facility em bits 16–27, não em `0x800ACA01`), entram `APU_ALLOC_CACHED = 1`, `APU_ALLOC_NONCACHED = 2` e o padrão de ~1 MiB para `nonCachedSizeInBytes == 0`; `MIN_HEAP_SIZE` de `0x1000` sai. CI e `check.py` ganham o teste do crate. |
| `fa548ac1` | csj0oe | acphal: allocate the default heaps and report a heap that is not there | +221/−34. Uma chamada antes de `ApuCreateHeap` passa a alocar os heaps padrão do `apu.h` (64 MiB cached e ~1 MiB noncached) em vez de devolver nada, e `APU_E_HEAP_NOT_ALLOCATED = 0x8ACA_0002` é devolvido quando o heap pedido não existe. |
| `948e8232` | csj0oe | xgameruntime: packaged launches, content mounts and the folder save API | 10 arquivos, +707/−10. `guest.cpp` ganha as classes `users`/`package`/`storage`/`save` (GUIDs declarados) e o `XPackageIsPackagedProcess` responde a partir de `TUXBOX_PACKAGED` (que o `host.py` põe quando o executável resolve dentro de um pacote); `probe.rs` mapeia montagem (slots 24–26 e 37/38) e `XGameSaveFiles` (30–32); `save.rs` implementa a pasta de save com a mesma cota do contêiner, um sistema por processo (`PROVIDER_MISMATCH`). `services.rs` passa a documentar que os slots vêm das interfaces pedidas pelos wrappers, não da ordem do header. |
| `39eb1f1f` | csj0oe | xgameruntime: gate the mount root on the claimed drive, harden the save folder | +124/−27. `TUXBOX_PACKAGED` deixa de autorizar a montagem em `G:\`: quem autoriza é `TUXBOX_WINE_PACKAGE_DRIVE`, gravado só depois que o lançador toma a unidade (`package_drive_mounted()`), e o buffer da variável cresce de 4 para 8 bytes; `QUOTA` vira `u64` (256 MiB) com a conversão explícita na escrita; pasta de save vazia recebe um nome reservado que o escape não produz. |
| `5a2d8704` | csj0oe | xgameruntime: serve the analytics class XSystemGetAnalyticsInfo asks for | +240/−14. Novo `analytics.rs` com o `XSystemAnalyticsInfo` de 144 bytes (`static_assert`), versões de SO/hospedeiro e as strings `family`/`form`, servido pelo slot 3 devolvendo por valor pelo ponteiro oculto; `probe.rs` deixa de ser só sondagem e passa a ter um vtable por classe. |
| `661c9c62` | csj0oe | build: name the local console reference without a vendor | +4/−4. Só renomeia o que o `CONTRIBUTING.md` e `tests/test_console_abi.py` chamavam de referência "GDK" para "console". |
| `ba7abcf1` | brcly | docs: ask contributors to claim work, keep PRs to one change and say whether the game ran | +12/−0, só `CONTRIBUTING.md`. |
| `4083822a` | brcly | Merge branch 'pr505' (#505: declare Apache-2.0 for every crate) | 16 arquivos, +62/−0. O mesmo conteúdo de `c9be9fdc` (o merge ainda acrescenta o cabeçalho onde faltava). |
| `4198b48c` | brcly | xshader: count the structured loop watchdog inside the loop body | +26/−15. `structured_cfg/emit.rs`: o contador `tb_g<id>` deixa de ir no cabeçalho `[loop] for (uint tb_g = 0; tb_g < LOOP_CAP; ++tb_g)` e passa para o topo do corpo de um `[loop] while (true)`; o comentário mede ~3% de tempo de compilação nos maiores programas, porque o `for` dá aos passes de DXC um trip count por laço (`continue` continua contando). `check_lockstep_gpu.py` passa a reconhecer a nova forma. |
| `4ccfcc9b` | brcly | lanes: check a title's XG texture upload in the self-test | +156/−7. `examples/lanes/selftest.cpp` declara o `XG_TEXTURE2D_DESC` e o computer do XG (como `runtime/xg/guest.cpp`), acrescenta o cenário `xg-texture` e o `build.py` passa a construir e distribuir `xg_xs.dll` para as lanes; `verify.py` inclui `xg_xs.dll` no conjunto de provedores e o cenário na lista. |
| `0506f5f5` | brcly | Merge branch 'pr520' into batch3 | 3 arquivos, +80/−18. O conteúdo de `4564db59`. |
| `e70639fc` | brcly | Merge branch 'pr476' into batch3 | 33 arquivos, +2.226/−185. O ramo `26100 XG` inteiro: `xg-layout` (`pattern.rs`, `element.rs`, `tiled.rs`, `depth.rs`), `runtime/xg` (`buffer_control.cpp`, `guest.cpp`, `src/*`, `xg_xs.def`), o oráculo, seis evidências novas e um teste novo do crate. É merges de commits já descritos acima. |
| `95751fe8` | brcly | Merge branch 'pr526' into batch3 | 7 arquivos, +240/−14. O conteúdo de `5a2d8704`. |
| `2d3a03c4` | brcly | Merge branch 'pr527' into batch3 | 6 arquivos, +594/−86. O conteúdo de `55a6f4fd` mais `fa548ac1`. |
| `23221df8` | brcly | Merge branch 'pr530' into batch3 | 11 arquivos, +807/−13. O conteúdo de `948e8232` e `39eb1f1f`. |
| `02031e34` | brcly | xg-layout-oracle: declare the workspace licence | +1/−0. `license.workspace = true` no `Cargo.toml` do oráculo. |
| `d4c6d358` | csj0oe | xgameruntime: keep external tool names out of the provider | 8 arquivos, +11/−186. Troca "GDK" por "runtime"/"console" em comentários e no `host.py`, **apaga** `tests/test_console_abi.py` (o teste que fixava nomes de ferramenta) e ajusta `tests/test_host.py`: é limpeza de superfície pública, sem mudança de comportamento declarada. |

## Pull requests abertos (14)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#531` | dxbc: record console container fixtures for the shader reader | 4 arquivos, +180/−2, `csj0oe`. `tools/check_console_container.py` compila HLSL pequeno com referência local e grava a saída para comparar o leitor de contêiner do console. | Não. |
| `#532` | d3d12: add opt-in GPU timing and AS compaction handshake trace | 14 arquivos, +756/−18, `glovepost`. `TUXBOX_GPU_TIMING=1` para atribuição de tempo por pipeline e `TUXBOX_TRACE_AS_COMPACTION=1` para rastrear o handshake de compactação de estruturas de aceleração. | Não. |
| `#534` | xshader: find a scene the root numbers differently | 2 arquivos, +45/−0, `NickStallman`, **draft**, para `#382`. Raiz embutida num request pode numerar as faixas independentemente do shader; a caminhada usava o número da raiz, errava o scene e lia o buffer no offset 0, com todos os raios errando. Passa a usar o número do shader. | Não. |
| `#535` | launcher: give each -O0 loop one block that returns to its header | 3 arquivos, +68/−5, `NickStallman`, **draft**, "game run pending". O `-simplifycfg` depois do `-O0` (#479) pode deixar vários blocos voltando para um mesmo cabeçalho de laço, e o `dxil-spirv` assume um. | Não. |
| `#536` | d3d12: expand the packed bottom-level structures a title ships | 4 arquivos, +1.048/−0, `3kynox`, **draft**, para `#382`. `packed_structure::unpack` expande no lugar as BLAS compactadas que o título entrega à biblioteca construtora do console. | Não. |
| `#537` | xg: refresh the 4 KiB UAV X receipt after the ABI fold | 1 arquivo, +2/−2, `csj0oe`. Re-mede `evidence/providers/xg-uav-x-variant.json`, que ainda tinha os números anteriores à dobra de layout (`differing_bytes_after: 16`) enquanto a prosa já descrevia resultado byte-idêntico. | Não. |
| `#538` | verify: refuse to stage a build that predates its sources | 2 arquivos, +97/−2, `csj0oe`. O `verify` distribui binário Windows pré-construído sem conferir contra as fontes; depois de um merge que só muda `runtime/xg-layout/`, `check --no-gpu` não roda `build.py` e um DLL velho fica em `build/`. | Não. É a causa provável de resultados de portão não corresponderem ao código. |
| `#539` | dxbc: check the decoder's per-format instruction counts | 16 arquivos, +341/−0, `csj0oe`. Classifica cada instrução decodificada em baldes (SOP1, SOP2, SOPK, SOPP, SMEM, MUBUF, MTBUF, FLAT, VOP1/2/3/3P, DPP, SDWA) e compara o total do programa com o esperado em seis programas gravados. | Não. |
| `#540` | rdna2: record an ISA conformance corpus for the decoder | 125 arquivos, +2.847/−1, `csj0oe`. 115 casos (344 linhas de instrução) com palavras codificadas e a decodificação esperada, cobrindo classes × contextos de fluxo × estágios × modos de operando. | Não. |
| `#541` | d3d12: answer the console marker and capture entries | 6 arquivos, +472/−6, `csj0oe`. As tabelas de comando passam a responder marcador e captura em vez de cair no stub de falha: lista 59/60 (`InsertGpuMarker`, `InsertTimingMarker`) e fila 11–15 (marcadores, *begin/end event*). | Não. |
| `#542` | xshader: keep first-lane elections out of the per-quad admission | 7 arquivos, +183/−24, `csj0oe`. A admissão por quad passa a recusar também `v_readfirstlane_b32` (que emite ballot mais `WaveReadLaneAt` fora do caminho de heap e precisa de onda completa); `DPP_REDUCE` passa a ser chaveado por opcode. | Não. |
| `#543` | xshader: check the guest mode on its real encoding before lowering extrema | 6 arquivos, +512/−54, `csj0oe`. Redução divergente de extremos f32 virava `WaveActiveMin`/`Max` mesmo com o modo de ponto flutuante trocado pelo guest: a checagem só reconhecia `s_round_mode`/`s_denorm_mode` (Sopp 0x24/0x25), mas o decodificador representa `s_setreg_b32`/`s_setreg_imm32_b32` de outra forma. | Não. |
| `#544` | xshader: accept any equivalent mesh launch calculation | 4 arquivos, +636/−76, `csj0oe`. O validador de lançamento de mesh aceitava uma única cadeia literal de instruções; passa a replicar o programa até o primeiro desvio com o modelo por instrução do emissor e a exigir que alguma instrução produza o valor de threads. | Não. |
| `#545` | tree: describe fixtures by their contract, not their origin | 17 arquivos, +24/−24, `csj0oe`. Renomeia três funções de teste que descreviam a origem da fixture para descreverem o que afirmam. Só nomes. | Não. |

## Pull requests mesclados (7)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#505` | workspace: declare Apache-2.0 for every crate | `4083822a` (`20:20:02Z`) | Licença em 14 crates e o teste `test_crate_licenses.py`; já descrito em `c9be9fdc`. |
| `#520` | xshader: keep no local arrays in the console node test | `0506f5f5` (`21:04:36Z`) | `4564db59`: nó BVH preenchido em índices constantes e `tb_bvh_component` no HLSL de referência. |
| `#526` | xgameruntime: serve the analytics class XSystemGetAnalyticsInfo asks for | `95751fe8` (`21:04:36Z`) | `5a2d8704`: classe de analytics com o registro de 144 bytes. |
| `#527` | acphal: follow the 26100 apu.h heap, flag and alignment rules | `2d3a03c4` (`21:04:36Z`) | `55a6f4fd` + `fa548ac1`: heaps padrão, códigos `0x8ACA0001`/`0x8ACA0002`. |
| `#476` | xg: move the provider to the 26100 export and buffer ABI (ramo `26100 XG`) | `e70639fc` (`21:04:37Z`) | Os 14 commits de `edf498f0` a `e7cc1806` mais o merge `1742c8cc`, num único merge de integração. |
| `#530` | xgameruntime: keep external tool names out of the provider | `409ffd3f` (`21:06:32Z`) | `d4c6d358`: renomeia "GDK" para "runtime"/"console" e apaga `tests/test_console_abi.py`. |
| `#512` | d3d12: consume descriptor tables at draws and dispatches | `39463ea5` (`21:07:48Z`) | `81d7efab` mais `9a76906a`: materialização no consumidor e os três cenários `descriptor-tail` nas lanes. |

Sete merges na janela (`merged_at > 2026-11-29T20:15:00Z`). A contagem bate com a de commits de merge na
faixa: `4083822a`, `0506f5f5`, `95751fe8`, `2d3a03c4`, `e70639fc`, `409ffd3f`, `39463ea5` — sete.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash: os 42 hashes da janela e os 7 shas de merge foram conferidos contra os
  32 tokens de `corrigido`/`introduzido` da seção `TuxBox` do `catalogo/defeitos.csv`, zero interseção.
  Tematicamente a hora mexe em **layout de recurso XG** (forma de tile, swizzle, mip tail), que é área
  vizinha de entradas de catálogo do repositório sobre colocação e endereço — nenhuma fechada aqui.
- **Abre defeito novo?** Nenhum verificado. Duas coisas ficam registradas para o próximo ciclo, ambas
  visíveis no próprio diff e não como falha: (1) `2a77830a` muda o `.def` e o descritor de buffer para
  24 bytes, o que invalida qualquer leitor externo do ABI antigo de 20 bytes — o `buffer_control.cpp`
  tem `static_assert` novo, mas o proxy `tools/reference/xg-proxy` só teve o `.def` ajustado; (2)
  `d4c6d358` apaga um teste (`tests/test_console_abi.py`) em vez de ajustá-lo, então a cobertura de ABI
  de console fica só com `tests/test_host.py`.

## Confiança

Verificado: as 40 faixas de patch lidas por `repos/brcly/TuxBox/commits/<sha>` (integrais para os
commits de `xg`, `xg-layout`, `acphal`, `xgameruntime` e `lanes`; por lista de arquivos mais `+`/`−`
filtrado para o merge `1742c8cc`, cujo diff de 257 arquivos é integração), o `compare` de
`2d6dc338...main` (`ahead_by` 42, `status` `ahead`, sem `diverged`), os sete merges por
`merged_at > 2026-11-29T20:15:00Z` com o `merge_commit_sha` conferido contra a faixa, e as 14 PRs
abertas por `repos/.../pulls/<n>`.

Não verificado: nada foi compilado nem rodado; as tabelas do oráculo (`120 idênticos`, `12 recusados
pelo console`) são as que o próprio README do commit publica, não medições desta execução. O head mudou
durante a coleta (`409ffd3f` às `21:05:19Z`, `39463ea5` às `21:07:48Z`): a leitura final é `39463ea5` e
os dois estão documentados. O `#533` não existe na lista de PRs abertas — a numeração pula.
