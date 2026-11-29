# R0Y00/Xbox2Windows — atualização de 2026-11-29 19:00

## Resumo

O `compare` a partir do cursor `c4e5785a` devolve **129 commits** (`ahead`, 0 atrás); **61** deles não
têm documento. Esta execução descreve os **40 mais antigos da fila** — `97fcd1eb` (28/11 14:03:24Z) a
`d396c1e1` (29/11 13:54:14Z) — e deixa 21 para o próximo ciclo. O grosso é o censo de recusas do
`ExecuteIndirect` por pipeline, uma leva de testes de recusa (`PSO recipe`, MRT, compute, heap SRV,
`a16`), a publicação do manifesto `packed_d16_x` e três merges de `main` em ramos de trabalho
(16.835, 3.269, 3.973 e 3.807 linhas). Uma PR mesclou na janela (#3411, merge `d3e306a7`) e 11 abriram.

## Commits novos (40)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `97fcd1eb` | Kelbo | Runtime: always commit fresh slot in section_for() | `src/xmem_mapped_pages.cpp` (1 linha): sai o `!first_slot_committed &&` da condição, então `commit_slot` roda em toda chamada com slot novo, não só na primeira. |
| `d61a0075` | Kelbo | Runtime: add present-path diagnostic logging | `startup_stubs/d3d12_present.inl` registra falha de `QueryInterface`, `CreateDescriptorHeap(RTV)`, `GetBuffer(i)` e `CreateRenderTargetView(i)`; `d3d12_xs_device.cpp` loga "no drawable planes resolved (count=N)" ou a contagem de planos, limitado por `first_calls(shown_log, 4)`. |
| `3f01f5ec` | Cursor Agent | startup: name ExecuteIndirect pipeline refusal causes | `per_reason_refusal_census.h` ganha totais por chave (até 1.024 chaves, 32 no relatório, mais linha de *overflow*); `d3d12_xs_device.cpp` classifica cada recusa em `bucket/code` (`no_translation`, `mesh_profile_missing`, `translated_draw_off`, `guest_root`, `non_direct`, `pipeline_kind`, `placeholder`, `compute_pipeline`); `CMakeLists.txt` cria dois testes por código (um caso e um controle); `triage_run.py` passa a ler a tabela. |
| `ae205ac9` | Cursor Agent | startup: record the guest-root ExecuteIndirect refusal | `d3d12_draw.inl` para de consultar `translation_by_pipeline()` sob lock para pipelines reais de slot 86 (usa a chave de stream gravada na criação); teste cobre duas assinaturas vazias que compartilham o mesmo root desktop. |
| `d9b064e5` | Cursor Agent | startup: key ExecuteIndirect mesh and compute refusals | `d3d12_capture.inl`: `hash_guest_stream()` mistura o descritor copiado (palavras de ponteiro zeradas nos slots 57/67) com os bytes de shader/estado; `d3d12_draw.inl` define a ordem da chave (mesh, compute request, trace, tradução do console, slot 86, hash do guest); chave 0 deixa de ser ranqueada e vira `no_pipeline_key`. |
| `8eb54e86` | Leyukaka | tests: cover malformed PSO recipe target count | `tests/startup_pso_recipe_check.cpp`: um `targets 9` é recusado com `malformed targets line` e `recipes.empty()`. |
| `4a85b050` | Leyukaka | tests: cover malformed PSO recipe target format | Mesmo arquivo: formato de alvo trocado por `invalid` recusa com `malformed target format`. |
| `c9f69719` | Leyukaka | tests: cover malformed PSO recipe dsv | Mesmo arquivo: `dsv 65536` recusa com `malformed dsv line`. |
| `6673ba31` | Leyukaka | tests: cover zero MRT manifest write mask and clear native shader overrides | `tests/startup_mrt_check.py`: `X2W_NATIVE_SHADERS`/`_ONLY` são removidas do ambiente do caso; `check_manifest_refusal` passa a comparar a mensagem de recusa de um manifesto com máscara de escrita zero. |
| `9d4efb4b` | Leyukaka | tests: reject MRT manifest without its RTV record | Remove a linha `rtv1 ` do manifesto e exige `x2w-draw RTV manifest missing for <key>`. |
| `a533ef96` | Leyukaka | tests: reject invalid MRT manifest sampler heap | Acrescenta `smpheap 0 0` e exige `invalid sampler heap manifest for <key>`. |
| `316ff0e6` | Leyukaka | tests: add a pixel-stage a16 image_store refusal fixture | `tests/native_image_store_a16_check.py` monta um store `a16` em estágio de pixel e exige a recusa (os estágios gráficos continuam recusando store `a16` com dados de 32 bits). |
| `e3add830` | Leyukaka | tests: write v0 before the pixel-stage a16 store refusal case | Acrescenta `v_mov_b32 v0, 0` antes do caso de recusa, para o fixture não depender de lixo em `v0`. |
| `c8ecf031` | Leyukaka | tests: cover invalid compute resource heap range | `startup_compute_dispatch_texture_check.py`: manifesto com faixa de heap inválida é recusado com `Dispatch(2, 1, 1) refused: ...` e a textura fica intacta. |
| `85b67e46` | Leyukaka | tests: cover compute unsupported output view | Troca `uav 0 tex2d` por `uav 0 bogus` e exige `an unsupported compute output view`. |
| `dbe4ff6c` | Leyukaka | tests: cover a malformed compute entry-source row | Troca `udsrc 0 rootconst` por `udsrc 0 bogus` e exige a recusa de entrada que não é root constant nem palavra de descritor. |
| `57cfea6e` | Leyukaka | tests: cover a skipped compute static sampler index | Acrescenta `smp 1 0 0 0 0` fora de ordem e exige `a sampler that is not a plain static one`. |
| `3e9a107b` | Leyukaka | tests: cover compute entry count mismatch | Troca `ud 3` por `ud 4` e exige recusa por contagem de entrada/saída. |
| `843ede1d` | Leyukaka | tests: check refusal of s_load_dwordx2 through an added heap address | `native_global_srv_heap_replay_check.py` acrescenta o caso `added_x2` (`s_load_dwordx2`) e espera `heap descriptor address must load one descriptor with s_load_dwordx4`. |
| `23c09121` | Leyukaka | tests: check refusal of a second SGPR offset on an added heap address | Caso `added_second_sgpr` (`s17` como segundo offset) recusado com `heap descriptor address with a second offset register`. |
| `066d9058` | Leyukaka | tests: cover scalar buffer loads from the descriptor heap | Caso `heap_scalar_buffer` (`s_buffer_load_dwordx4`) recusado com `scalar buffer load from the descriptor heap is not translated`. |
| `e1f46195` | Leyukaka | tests: cover heap descriptor loads without an SGPR index | Caso `heap_no_sgpr` (`s_load_dwordx4 ..., 0x0`) recusado com `needs a GPU-selected index (SGPR offset)`. |
| `69a0d2f1` | Leyukaka | tests: cover stride reads from typed heap slots | Caso `typed_stride_read` (`s_bfe_u32 ... 0xe0010`) recusado com `... stride read is not translated with a view contract`. |
| `3a54f0bf` | Cursor Agent | compute: keep one-component D16 stores on the half-buffer manifest | `src/gfx1013_direct_compute.inl`: sai a classificação `half && n == 1 && !graphics_input → packed_d16_x_uav`; store de um componente volta a ser `half_buffer_uav` e `bufd16x` só é publicado para binding `packed_d16_x_uav`; doc e teste do manifesto acompanham. |
| `866e48ef` | Cursor Agent | tests: include the packed D16 reference check in the pull-request preset | `CMakePresets.json`: `startup_compute_packed_d16_x_uav_reference` entra no filtro do preset de PR (o check não precisa de device). |
| `e799c4e1` | Cursor Agent | startup: count ExecuteIndirect refusals without keying every call | `d3d12_xs_device.cpp`: totais sempre ligados por código e tipo de assinatura (três buckets), censo por chave limitado às primeiras `detail_entries` chamadas ou a todas com `X2W_INDIRECT_PIPELINE_KEYS=1`; novo código `mesh-profile-86`; `triage_run.py` lê as linhas `count`. |
| `14aae9ba` | Leyukaka | shader: name the f16 min3/max3/med3 denormal gate and document the ops | `gfx1013_direct_compute.inl` troca a mensagem genérica por `unsupported binary16 min3/max3/med3 denormal mode`; novo `docs/experiments/native-minmax-med3-f16.md` com escopo (ordem inteira IEEE-754, NaN duplo `0x7e00`, `-0.0h`). |
| `925a4065` | Leyukaka | tools: report static stand-in import coverage | `compat_report.py` vira versão 2 e passa a reportar cobertura estática de exports pelo novo `tools/standin_exports.py` (244 linhas, status `implemented`/`trap`/`absent`/`unmeasured`); `gdk_shim_coverage.py` lê `.def` com `nome@ordinal`; `pe_inventory.import_tables` ganha `typed_symbols`. |
| `63416373` | Leyukaka | docs: say which denormal mode the f16 min3/max3/med3 gate refuses | Só documentação: "outro modo que não *preserve* (por exemplo `s_denorm_mode 3`, que descarta denormais binary16)". |
| `7af897ad` | Leyukaka | tools: count stand-in exports from included sources and parse .def lines one way | `standin_exports.py` segue `#include "..."` locais ao contar exports; `gdk_shim_coverage.py` unifica a leitura de `.def` e recusa ordinal duplicado; `compat_report_check.py` passa a esperar 4 imports e 2 `unmeasured`. |
| `393b80eb` | Leyukaka | Merge main into the indexed atomic UAV dispatch | Merge (433 linhas, 10 arquivos) que resolve `CMakePresets.json` e mantém os dois casos de motivo do manifesto; traz de `main` a publicação `packed_d16_x` em `direct_compute_cache.cpp` e no leitor de manifesto, com `native_compute_manifest_reasons.cpp` cobrindo o novo tipo. |
| `d456d3f2` | JB2WIN | Merge branch 'main' … into native/compute-cube-srv | Merge grande (16.835 linhas, 204 arquivos) com conflito em `tests/startup_stream_consumer.cpp`. Traz de `main`: `tools/startup/run_preset.py` e a seção de presets no `AGENTS.md`; Opus ligado por padrão no Windows com libopus 1.5.2 fixada e `find_package(Opus QUIET)`; a política de teste por mutação no `CONTRIBUTING.md`; `src/startup_stubs/cache_index.h`, `input_view_token.h`, `pipeline_colour.h`, `view_content_token.h` e `clear_value_format.h`; uma dúzia de notas de experimento (f16 `log`, `cvt_f64`, `div_fixup`, `div_fmas`, `qsad`, VCC/EXEC nas SALUs, perfis SDWA admitidos) e o `v_log_f16`. |
| `beb33721` | Leyukaka | tests: cover the .def reader's error paths | `compat_report_check.py`: casos de `.def` com dois ordinais numa linha, `Bar =`, nome duplicado, ordinal duplicado, sem `EXPORTS` e `EXPORTS` vazio, cada um com a linha de erro esperada. |
| `ee117c4f` | Leyukaka | tests: drop the VCC count refusals and refuse vcc_hi as a 64-bit source | `native_salu_bitscan64_vcc_check.py`: `vcc_hi` (`VCC+1`) passa a ser a fonte inválida (`invalid s_ff1_i32_b64 source`, 7 formas recusadas em vez de 6); `native_scalar_mask64_check.py` remove os dois casos que esperavam `VCC` recusado como contagem de 64 bits. |
| `a96d1f6b` | Leyukaka | Merge main into the indexed atomic UAV dispatch | Merge (3.269 linhas, 29 arquivos): mantém o `Kind` e o switch de dimensão de `main` no laço de views e acrescenta o UAV atômico indexado a `output`/`supported`/`slot.atomic`; o flag `volume` do ramo é descartado em favor do switch. |
| `db5334bf` | Leyukaka | Merge main into tools-compat-import-coverage | Merge (3.973 linhas, 42 arquivos) que leva o preset de PR com `startup_compute_packed_d16_x_uav_reference` e o resto de `main` para o ramo de cobertura de imports. |
| `c68ffa88` | Leyukaka | tests: compute stand-in source lines instead of pinning them | `compat_report_check.py`: `direct_export_source()` localiza a definição `extern "C" __declspec(dllexport)` por regex e devolve `arquivo:linha`, em vez de fixar números de linha. |
| `711f2227` | Leyukaka | tools: do not count a refusal stub as a trap stand-in | `standin_exports.py` remove o mapeamento de `XMemTransferMemory` como `trap`; o export passa a sair como `unmeasured` e o teste espera 5 imports e 2 `unmeasured`. |
| `bcaacadf` | JB2WIN | Merge branch 'main' … into native/compute-cube-srv | Merge (3.807 linhas, 42 arquivos) com conflito em `docs/startup-runtime.md` e `tests/native_compute_manifest_reasons.cpp`; consolida no ramo o `startup_input_view_token_check` com sete controles de mutação, a tabela de recusa `a16`, `fuzz_cpu` com a área `fault_reads` e o manifesto `packed_d16_x`. |
| `d396c1e1` | JB2WIN | docs: image_load on a cube stops in the translator; the cube binding is off the default route | Duas notas: `image_load` em cubo é recusado antes da publicação (`unsupported cube or multisample operation`) e o binding de cubo só é lido na rota publicada — com o padrão dos launchers (`X2W_NATIVE_SHADERS_ONLY=1`, sem `-Translate`) o `load_compute_translation` retorna antes de ler `<key>.txt`. |

## Pull requests abertas (11)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3498` | compute: publish comparison_texture_srv and smpc manifests | Publicar manifesto para `comparison_texture_srv` 2D (33 shaders na varredura de #3224) e para `smpc` (+471/−14, 9 arquivos). | Não provado. |
| `#3499` | tools: log thread ids and per-thread gaps in traced calls | Logar id de thread e lacunas por thread nas chamadas rastreadas (item 8 de #3477), empilhado em #3463 (+319/−36). | Não. |
| `#3500` | native: read 2D table texture width and base level from entry words | Ler largura e base level de textura 2D de tabela das palavras da entrada do descritor (+609/−9). | Não provado. |
| `#3501` | runtime: forward CopyBufferRegion from a title-backed buffer through a snapshot | `CopyBufferRegion` de buffer title-backed sem cópia desktop deixa de ser ignorado e passa por snapshot (+68/−6). | Não provado; o corpo descreve conteúdo velho no constant buffer. |
| `#3502` | startup: record bound slot 57 targets with the creation capture | Gravar os alvos de render ligados ao slot 57 junto da captura de criação (+672/−124). | Não. |
| `#3503` | startup: read slot 57 mesh blend words at the shifted offset | `state_block_blend.h` lia os oito `CB_BLENDn_CONTROL` em +0xD0 sem olhar a tag de layout em +0x004; passa a aplicar o deslocamento (+112/−35). | Não provado; é correção de leitura de estado de blend. |
| `#3504` | compute: publish root_buffer_srv compute runtime manifests | Manifesto para `root_buffer_srv` (10 shaders/47.110 dispatches na varredura) (+535/−35). | Não. |
| `#3505` | tooling: draft reviewed slot 57 profiles from captures | Rascunhar perfis revisados de slot 57 a partir de capturas (+1.399/−166, empilhado em #3493/#3497/#3503). | Não. |
| `#3506` | startup: async native compute with published fallback | Tradução nativa de compute em thread de trabalho com *fallback* para tradução publicada (+678/−42, assume #3467). | Não. |
| `#3508` | tests: compare run_preset mount line with the resolved package path | O teste comparava o caminho não resolvido; passa a comparar com o resolvido (+7/−4). | Não. |
| `#3509` | tests: wait for the queues before settling retired resources | O teste de aposentadoria checava logo após o release, sem esperar as fences (+9/−2). | Não. |

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3411` | startup: name ExecuteIndirect pipeline refusal causes per pipeline key | `d3e306a7` (merged 18:41:06Z) | O merge leva o censo por chave e por código já descrito em `3f01f5ec`, `ae205ac9`, `d9b064e5` e `e799c4e1`, mais `6f748bfd` ("hash slot 57 streams from the normalized descriptor"), que está **fora** dos 40 documentados. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash. Dos 30 defeitos do `Xbox2Windows`, 29 têm hash de 8 caracteres em
  `corrigido` (o `21e8f5c0` cobre D-02 e D-03): `2a898640`, `21e8f5c0`, `2260b7a4`, `05ef4d92`,
  `583178d4`, `83bb752d`, `20fa94a9`, `2c1dcdd6`, `f360d30a`, `0b649c69`, `b3a90888`, `313803bc`,
  `ac539650`, `e50a72bc`, `14d6023e`, `6ef541f3`, `b87a99a3`, `5b29fe0f`, `13745b1b`, `2e5fdca4`,
  `9a2b9cd8`, `d28732b6`, `5d6d5f52`, `6855f425`, `07f2464f`, `c3c3ab3c`, `f37fe7b8`, `22989d61`.
  **Nenhum** é prefixo dos 40 hashes desta hora.
- **Abre defeito novo?** `97fcd1eb` muda o ponto de commit de `section_for()` e `e0383059` (fora dos 40
  desta hora) desfaz a mudança "deixando para #3364" — é o mesmo padrão do D-29 do catálogo (mutação
  temporária revertida), mas em outro arquivo e sem relação com o caso catalogado.
- **Mesma área, sem prova:** `316ff0e6`/`e3add830` tocam `a16` `image_store`, área de D-27 (`a16` de
  `image_sample`/`image_sample_lz`); `3a54f0bf` toca D16 empacotado, área de D-28 (conversão
  UNORM/SNORM), sem interseção demonstrada. Nenhuma dessas linhas cita o hash de correção.

## Confiança

**Verificado pelo diff:** os 40 commits foram lidos pela API REST
(`repos/R0Y00/Xbox2Windows/commits/<sha>`), com arquivos, `+`/`−` e trecho de *hunk*. A fila foi montada
**por hash**: cada um dos 40 foi conferido contra o texto de `docs/updates/**` e nenhum aparece em
documento anterior. O merge `d3e306a7` foi conferido por `merged_at` (18:41:06Z) e
`merge_commit_sha`.

**Não verificado / divergências:** (1) o `compare` devolve **129** commits agora, contra **291** medidos
às 18:07Z com o mesmo cursor `c4e5785a`; `c4e5785a...77d63db8` devolve 122 e `77d63db8...main` 14, o
que fecha em 129 e não em 291. O número de 18:00 não se reproduz — a fila real é de 61 commits sem
documento, e o motivo da diferença não foi estabelecido; nenhum `compare` devolveu `diverged`.
(2) Os 21 commits mais novos (`80ab69e8` 13:56Z a `d3e306a7` 18:41Z) ficaram fora do teto de 40 e não
foram lidos. (3) O head mudou durante a execução: `5b86df1d` foi gravado às 19:12:16Z, depois do
`compare`, e não está documentado. (4) Os patches foram truncados em 8 linhas `+`/`−` por arquivo: os
merges de `main` (16.835, 3.973, 3.807 e 3.269 linhas) foram descritos pelos arquivos que trazem, não
linha a linha. (5) Nenhum teste foi executado aqui; as recusas citadas são as que os fixtures esperam.
(6) As 11 PRs abertas foram lidas por título, corpo e contagem de arquivos, sem ler os patches.
