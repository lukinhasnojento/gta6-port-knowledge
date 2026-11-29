# brcly/TuxBox — atualização de 2026-11-29 19:00

## Resumo

A hora trouxe **35 commits** entre `0ff12459` (15:07:30Z) e `2d6dc338` (18:17:58Z), todos posteriores
ao cursor `4dc7b6aa`, e **11 pull requests mescladas em lote** (`merged_at` 18:28:36Z–18:28:37Z).
O corpo do trabalho é tradução de shader (`xshader`), o ABI 26100 de `xcrdapi`, cache de *backing* de
placement e instrumentação de frame; o `TuxBox` publicou ainda uma receita de verificação nova (RX 6600
em GE-Proton11-14, 123/123). Onze PRs novas (`#510`–`#520`) abriram na mesma janela.

## Commits novos (35)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `0ff12459` | MathiewMay | xshader: pack typed integer D16 image loads without losing the high half | `emitter/image.rs`: o caminho `write_d16_int` (que só copiava a metade baixa) é trocado por `write_integer_d16(vd, chans, signed)`, que satura para o domínio de 16 bits antes de empacotar e preserva a metade alta do registrador de destino no canal ímpar; `check_image_ops.py` ganha `d16-uint`/`d16-sint` (2D e 3D) e dimensão `TEXTURE3D`; teste renomeado para `..._saturate_and_preserve_the_odd_high_half`. |
| `981f62cd` | csj0oe | d3d12: accept the 80-byte SDK 2.4 create-device record | Todos os perfis de criação do guest passam de `std::array<UINT,18>` para `<UINT,20>` (`address_uav_guest.cpp`, `buffer_import_guest.cpp`, `copy_resource_guest.cpp`, `factory_guest.cpp`, `graphics_guest.cpp`, `heap_guest.cpp`, `indirect_guest.cpp`, `mesh_fixture.h`, `placement_guest.cpp`, `root_cbv_guest.cpp`, `table_guest.cpp`); `runtime/d3d12/src/lib.rs` fixa `RECORD_20004_DWORDS = 20` e lê só os 72 bytes comuns aos dois SDKs; `tests/factory_profile.rs` (110 linhas) exercita 72 e 80 bytes. |
| `ba2892e2` | Lawrence Beckwith | xshader: support 32-bit heap image/buffer atomics and all-dim integer loads | `emitter/image.rs` ganha `emit_uint_image_atomic` (lê `glc` do bit 13, devolve o valor anterior); `emitter/buffer.rs` deixa de recusar `_atomic_` quando a fonte é `HeapRaw`; `resource_block.rs` aceita atômicos em `dim` 0/1/2/4/5 sob `compute_heap`; novos testes `tests/hlsl/heap_atomics.rs` (183 linhas) e variantes `Tex1DUint`, `Tex1DInt`, `Tex2DInt`, `Tex3DUint`. |
| `d4ec835d` | MathiewMay | xshader: execute proven nonuniform readlane loops as paired waves | `paired_wave64.rs`: `whole_wave_safe` passa a aceitar a recusa `v_readlane_b32 ... inside non-uniform loop` quando `threads` prova a forma; `control_flow.rs` deixa de emitir `tb_guard` no modo pareado; `check_paired_wave64.py` ganha `readlane_loop_program`; três entradas novas em `host_profiles.txt` com hash `0cd2dc04…`; `key_counts.rs` mantém o controle negativo pela rota antiga. |
| `f1ad1a41` | Lawrence Beckwith | dxbc, d3d12, xshader: port full inline-sampler decoding, EXEC-guarded literal recovery, and Xbox root sanitization | `runtime/dxbc/src/inline_sampler.rs` (+367/−84): faixa de opcodes ganha `106`, novo `same_state` e decodificação de `MaxLOD` ilimitado/redução `MAX`; `compute.rs` ganha `sanitize_static_sampler_address` (6→`BORDER`, 7/8→`MIRROR_ONCE`, resto→`CLAMP`); `emitter/setup.rs` usa a visibilidade do stage e recupera só os sítios literais. |
| `cfe9193b` | Lawrence Beckwith | d3d12: harden view lifetimes, worker fence waits, integer RT blend, and address copy ordering | `diagnostics.rs` (+114): `WorkerFenceWait` e `wait_until_fence_reached` reesperam quando um evento reaproveitado acorda cedo; `device/format.rs`: `integer_target()` desliga blend em formatos UINT/SINT e `graphics.rs` aplica isso ao `BlendState`; `views.rs` mantém `ID3D12Resource`/contador vivos em `DescriptorBacking::Resource`; `copy_memory.rs` rastreia `address_copy_writes` e emite barreira em leitura sobreposta. |
| `66a2977d` | MathiewMay | xshader: retain high runaway watchdogs for paired execution | Reverte parte de `d4ec835d`: `tb_guard` volta sempre, mas no modo pareado com `PAIRED_ITERATION_LIMIT = 1 << 24`; `host_profiles.txt` muda os hashes de `readlane-loop-*` para `fa2eda26…`; teste renomeado para `paired_loops_keep_a_high_runaway_watchdog`. |
| `38894edc` | DrArroway | xmem, d3d12: cache placement backing runs across clean section-backed textures | `device/placement.rs` guarda `CachedRuns` (mapa, `not_xmem`, estado de mapeamento); `xmem/src/physical_pages/backing.rs` cria um *seqlock* `MAPPING_STATE` (16 bits baixos = mutações ativas, 48 altos = meias-transições) exportado como `TuxBoxPhysicalMappingState`; `tracking.rs` ganha o bit `UNMONITORED`; `check_queue` passa de chunks de 128 para 1024; testes em `xmem` e `d3d12` cobrem invalidação. |
| `9a16ea04` | MathiewMay | xshader: select exact paired execution for split-EXEC wave64 row scans | `paired_wave64.rs` ganha `row_scan_safe` para a recusa `unrecognized DPP reduction shuffle`; `check_paired_wave64.py` monta `row_scan64_program` com `exec_lo/exec_hi` divididos; novo `paired_row_scan.rs` e `tests/test_row_scan_reference.py`; perfil `split-exec-row-scan-two-waves` (`cfa484dc…`). |
| `caaa1d29` | MathiewMay | xshader: retain each binary16 rounding in paired wave64 reduction trees | `half_reduction_safe` recusa somar a árvore em float32 e mantém os `v_add_f16` originais; teste `test_half_reduction_reference.py` verifica *ties-to-even* por nível; perfil `binary16-tree-two-waves` (`f350fcf4…`). |
| `f04df92b` | csj0oe | d3d12: prove the 72-byte 0x20004 record is not read past | `factory_guest.cpp`: `check_seventy_two_byte_record` aloca duas páginas, deixa a segunda `PAGE_NOACCESS` e põe o registro de 72 bytes colado nela, de modo que ler 72..80 falha; o recibo da factory passa a imprimir `records=72,80` e `verify.py` casa essa linha. |
| `5835d1f6` | DrArroway | d3d12: parallelize shadow page sync with guarded 64 KiB digests and surface Stage::Shadow | `device/heap/shadow.rs` (+347/−54): blocos de 64 KiB em 8 faixas com `Condvar`, digest por bloco e `guarded_copy_read`; `submit.rs` só chama `sync_shadow_imports` quando `has_shadow_imports()`; `submit_profile.rs` passa de 8 para 9 estágios com `shadow`. |
| `fe7e6338` | Jan Wieferich | evidence: an RX 6600 on GE-Proton11-14 | `evidence/endeavouros-rx6600-ge-amd.json` (2.844 linhas) com 123 de 123 verificações em `6e2c5dab`; `RESULTS.md` regenerado e `progress.svg` de "810 de 823 em 15 hosts" para "933 de 946 em 16 hosts". |
| `43eb6c64` | Manuel Smith Lazarte Alcocer | host: bind /tmp/.wine-<uid> to disk when /tmp is tmpfs | `project_tuxbox/host.py`: `path_is_tmpfs` lê `/proc/self/mounts`, `wrap_wine_server_dir` monta `<prefix>/wine-server` (0700) sobre `/tmp/.wine-$UID` via `bwrap`; testes `WineServerDiskMount` com tabelas de mount tmpfs e já montado. |
| `8177c793` | brcly | shaders: give every profile's once-slow programs the longer compile | `slow_shaders.py`/`runtime_shaders.py`: o limite de 15 s e o novo compilado deixa de valer só para `cs_6_6` e passa a valer para qualquer profile; testes parametrizam `profile`/`stage` em vez de fixar `cs_6_6`/5. |
| `e7d7f455` | Lawrence Beckwith | xcrdapi: add BC6H codec, zlib continuation cache, overlapped I/O and ABI chain fixes | Novo `codec/src/bc6h.rs` (361 linhas, porte MIT de `bcpack-rs`) e `tables/bc6h.rs` (268); `record.rs` aceita modo 6; `decode.rs` ganha cache de zlib (16 entradas, 64 MiB) com `decompress_to_vec_zlib_with_limit`; `queue.rs` (+270/−79) usa `FILE_FLAG_OVERLAPPED`/`GetOverlappedResult`; `abi.rs` acrescenta `IFactory1` (GUID `c74c2a5b…`) e mantém `IFactory2`. |
| `6038c40a` | brcly | pipeline prep: look the translator up at the first record that needs it | `pipeline_prep.py`: `compiler_tools()` embrulhado em `lru_cache(maxsize=1)` e chamado só quando `_rebuild_graphics` roda, para uma pasta só de registros descartados não falhar a preparação. |
| `8123feb7` | brcly | Merge branch 'pr493' into compile-speed | Merge com conflito em `host_profiles.txt`; traz o controle estruturado (#493) com `PAIRED_ITERATION_LIMIT`, `readlane`/`row_scan`/`half_reduction` e os testes `paired_*`. |
| `c45b7224` | brcly | xshader: check the ordinary loop limits whichever form a loop takes | `paired_readlane_loop.rs`: a asserção de `tb_pc`/`tb_guard++ < 1000000u` passa a ser condicional a `emitter.body.contains("tb_pc")`, aceitando tanto o dispatcher de blocos quanto o laço estruturado. |
| `e0540c64` | brcly | xcrdapi: put note_write's comment back above it | Só comentário: `queue.rs` devolve o doc comment a `note_write` (o #486 o havia deixado acima de `unwritable`). |
| `56ebdc81` | brcly | d3d12: say where each frame's time went in the frame log | Novo `diagnostics/frame_breakdown.rs` (254 linhas) com colunas de submissão, lock, placement, host submit, fence, pipeline, present e memory wait; `performance.rs` acrescenta as colunas ao CSV; `memory_wait.rs`, `present.rs`, `device.rs` instrumentam; `tools/frame_report.py` (128 linhas) resume o log; `TUXBOX_HITCH_MS` documentado. |
| `eed2b43b` | brcly | xshader: add two examples for looking inside a recorded request | Dois exemplos novos: `examples/request_isa.rs` (imprime registros FSSM e desmonta RDNA 2) e `examples/request_features.rs` (stage, SFI0, root flags); mais um `tmp_features.rs` de rascunho. |
| `ad551d44` | brcly | xshader: remove a scratch copy of request_features committed with it | Remove `examples/tmp_features.rs` (6 linhas) que entrara em `eed2b43b`. |
| `f33c068c` | brcly | Merge branch 'pr490' into batch-merge | Merge de #490: leva o registro de 80 bytes, `RECORD_20004_DWORDS`, o teste de página inacessível e `records=72,80` no recibo. |
| `affc60df` | brcly | Merge branch 'pr499' into batch-merge | Merge de #499: leva a decodificação completa de inline sampler e a sanitização de endereço de sampler do console. |
| `f2361a2d` | brcly | Merge branch 'pr496' into batch-merge | Merge de #496: leva atômicos de imagem/buffer de 32 bits pelo heap e `heap_atomics.rs`. |
| `bbba1169` | brcly | Merge branch 'pr500' into batch-merge | Merge de #500: leva `WorkerFenceWait`, blend inteiro e rastreio de cópia por endereço. |
| `f14ae0f9` | brcly | Merge branch 'pr508' into batch-merge | Merge de #508: leva BC6H, cache de zlib, I/O sobreposto e `IFactory1` no `xcrdapi`. |
| `fa057022` | brcly | Merge branch 'pr506' into batch-merge | Merge de #506: leva a evidência do RX 6600 e o `RESULTS.md`/`progress.svg` regenerados. |
| `f329266d` | brcly | Merge branch 'pr480' into batch-merge | Merge de #480: leva o empacotamento saturado de D16 inteiro. |
| `b186ee66` | brcly | Merge branch 'pr494' into batch-merge | Merge de #494: leva a preservação de arredondamento binary16 nas árvores de redução. |
| `7530b60e` | brcly | Merge branch 'pr502' into batch-merge | Merge de #502: leva o *bind* de `/tmp/.wine-$UID` em disco sob tmpfs. |
| `c04608b7` | brcly | Merge branch 'pr498' into batch-merge | Merge de #498: leva a sincronização paralela de páginas de shadow e o estágio `Stage::Shadow`. |
| `e0a1d9fe` | brcly | Merge branch 'pr495' into batch-merge | Merge de #495: leva o cache de *backing runs* de placement e o seqlock de mapeamento. |
| `2d6dc338` | brcly | d3d12: leave the shadow sync stage to the batch time in the frame log | `frame_breakdown.rs` (+3/−1): a sincronização de shadow deixa de ser somada como estágio próprio no relatório do lote (o tempo fica no estágio de submissão). |

## Pull requests abertas (11)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#510` | xcrdapi: export the GDK 26100 XCrd surface and split DStorage X1/X2 | Exportar os 20 símbolos `XCrd*` que o `xgameruntime.dll` 26100 importa e `DStorageGetMappedControlPage` do `xmem.dll`; separar DStorage X1/X2 (+783/−28, 11 arquivos). | Não. ABI 26100, sem entrada no catálogo. |
| `#511` | acphal: allocate all SHAPE contexts and stop faking the ACP channel | Alocar os contextos SHAPE de verdade e parar de devolver `S_OK` em todos os métodos do vtable de 32 slots (+737/−130). | Não. |
| `#512` | d3d12: consume descriptor tables at draws and dispatches | Tabelas de descritor viram bases lógicas; alocação, pin e materialização acontecem no comando que consome (+554/−166). | Não provado. Área de D-13 (slot 62) só por proximidade. |
| `#513` | xmem: report the console title memory budget | Reportar os 13.312 MiB de um Series X em vez de RAM do host/commit do processo (+371/−221). | Não. |
| `#514` | d3d12: validate inline scenes in queue publication order | Validar cena inline pela identidade lógica de pool/subalocação e pelo endereço publicado em ordem de fila (+406/−21). | Não provado; toca a área de D-16 (ordem de fila), sem relação demonstrada. |
| `#515` | xshader: tighten mesh/ray-query bounds and descriptor size tracking | Apertar checagens de bounds e rastreio de tamanho de descritor no `tuxbox-xshader` (+158/−7). | Não provado. |
| `#516` | xmem: commit shared physical-page sections before publishing handle | Fechar a corrida em `shared_pages.rs` em que `Section::handle` publica o handle antes do commit (+65/−20). | Não provado; mesma família de D-17 (backing), sem prova. |
| `#517` | gameinput, xgameruntime, tools: add scripted input, profile auto-select, and game harness | Canal de input roteirizado, auto-seleção de perfil e harness de jogo (+1.595/−22). | Não. |
| `#518` | d3d12: use final pixel footprints for mesh table mirrors | Espelhos de tabela de mesh passam a usar a pegada final de pixel; depende de #512 (+851/−176). | Não provado. |
| `#519` | d3d12: support multi-slice R16/R32 depth-UAV pairs and gate memory-wait release | Pares depth-UAV `R16`/`R32` multi-slice e liberação de memory-wait condicionada (+632/−167). | **Mesma área de D-25** (profundidade 16 bits sem plano UAV gravável), sem prova de que corrige. |
| `#520` | xshader: keep no local arrays in the console node test | Remover arrays locais no teste de nó BVH do console (draft, +80/−18). | Não. |

## Pull requests mescladas (11)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#480` | xshader: pack typed integer D16 image loads correctly | `f329266d` | Empacotamento saturado de D16 inteiro (`0ff12459`) — o merge leva só os 5 arquivos de shader/check. |
| `#490` | d3d12: accept the 80-byte SDK 2.4 create-device record | `f33c068c` | Registro de 80 bytes em 16 arquivos, mais o teste de página inacessível (`981f62cd`, `f04df92b`). |
| `#494` | xshader: retain each binary16 rounding in paired wave64 reduction trees | `b186ee66` | `half_reduction_safe` e o perfil `binary16-tree-two-waves` (`caaa1d29`). |
| `#495` | xmem, d3d12: cache placement backing runs across clean section-backed textures | `e0a1d9fe` | 20 arquivos: `CachedRuns`, seqlock `TuxBoxPhysicalMappingState`, bit `UNMONITORED` (`38894edc`). |
| `#496` | xshader: support 32-bit heap image/buffer atomics and all-dim integer loads | `f2361a2d` | 5 arquivos de `xshader` com atômicos de heap e `heap_atomics.rs` (`ba2892e2`). |
| `#498` | d3d12: parallelize shadow page sync with guarded 64 KiB digests and surface Stage::Shadow | `c04608b7` | 9 arquivos de `d3d12` com `shadow.rs` reescrito e estágio `shadow` (`5835d1f6`). |
| `#499` | dxbc, d3d12: decode full inline-sampler state and sanitize console root signature flags | `affc60df` | 7 arquivos: `inline_sampler.rs`, `same_state`, `sanitize_static_sampler_address` (`f1ad1a41`). |
| `#500` | d3d12: harden view lifetimes, worker fence waits, integer RT blend, and address copy ordering | `bbba1169` | 14 arquivos: `WorkerFenceWait`, blend inteiro, retenção de `ID3D12Resource`, barreira de cópia por endereço (`cfe9193b`). |
| `#502` | host: bind /tmp/.wine-<uid> to disk when /tmp is tmpfs | `7530b60e` | `host.py` e `tests/test_host.py` (`43eb6c64`). |
| `#506` | evidence: an RX 6600 on GE-Proton11-14 | `fa057022` | `evidence/endeavouros-rx6600-ge-amd.json`, `RESULTS.md`, `progress.svg` (`fe7e6338`). |
| `#508` | xcrdapi: add BC6H codec, zlib continuation cache, overlapped reads, and GDKX ABI chains | `f14ae0f9` | 14 arquivos de `xcrdapi` (`e7d7f455`). |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash. Dos 29 defeitos do `TuxBox` em `catalogo/defeitos.csv`, 25 têm hash
  em `corrigido`: `c679f13`, `e9c8fb6` (D-02 e D-03), `d10b369`, `4b4c08c`, `1b0dfaa`, `00200ba`,
  `baa315b`, `c561d03`, `72766e7`, `cf427e8`, `97b8ad3`, `e8af9fd`, `faf8b19`, `98043df`, `524cd21`,
  `315b287`, `95b242b`, `40e1565`, `1a50eb9`, `0e00f83`, `cda1912`, `2edd4a9`, `6161046`, `2d887b3`.
  Nenhum é prefixo de qualquer dos 35 hashes desta hora, e os 4 sem hash (D-09, D-14, D-19, D-20)
  também não são citados por nenhuma mensagem nova.
- **Abre defeito novo?** Não há defeito declarado. `981f62cd` e `f04df92b` estabelecem um fato novo
  (GTA6 1.0.2.1 compila contra D3D12 SDK 2.4 e passa um registro de 80 bytes) que o catálogo não
  registra como defeito de emulação; o `docs/LIBRARIES.md` do próprio repositório passa a documentá-lo.
- **Mesma área, sem prova:** `5835d1f6` e `38894edc` mexem em fences, *backing* e shadow heap, área de
  D-15, D-16 e D-17; `#519` mexe em depth-UAV `R16`/`R32`, área de D-25. Nenhuma linha desses diffs
  cita o hash de correção do catálogo, então não foram contados como correção.

## Confiança

**Verificado pelo diff:** os 35 commits foram lidos um a um pela API REST
(`repos/brcly/TuxBox/commits/<sha>`), com lista de arquivos, `+`/`−` por arquivo e trecho de *hunk*
para cada um. Os 11 merges foram conferidos por `merged_at` (18:28:36Z–18:28:37Z) e
`merge_commit_sha` — todos apontam para um dos 35 hashes acima. Os hashes de `host_profiles.txt`
citados (`0cd2dc04`, `fa2eda26`, `cfa484dc`, `f350fcf4`) são os que o próprio diff grava.

**Não verificado:** (1) os trechos de patch foram truncados em 8 linhas `+`/`−` por arquivo, então
arquivos grandes (`shadow.rs`, `guest_read.rs`, `queue.rs`) foram descritos pela cabeça do diff e pela
estatística, não linha a linha; (2) nenhum teste foi executado neste repositório — as asserções
descritas são as que o diff adiciona, não resultados; (3) as 11 PRs abertas foram lidas pelo corpo e
pela contagem de arquivos/linhas da API, sem ler os patches; (4) a receita de 123/123 do RX 6600 é o
que o JSON de evidência declara, não uma medição feita aqui.
