# brcly/TuxBox — atualização de 2026-11-29 16:00

## Resumo

Cursor `f2524d16` → head `d7cb8400`, `ahead 50` (50 commits no JSON), **35 sem documento** — todos descritos
abaixo, o que esgota o alcance do cursor. A faixa abre com dois merges de `origin/main` para dentro da branch
de trabalho `work/adaptive-large-compile-budget-20261126` (46.572 e 27.082 linhas) e depois concentra o dia em
quatro frentes: **compilação de shader grande** (`-O0` com `simplifycfg`, orçamento adaptativo de compilações),
**descritor recusado deixando de derrubar a lista** (`3ac0fcce`, `f4bf6c91`, `42d74c6f`), **xshader/ISA**
(`ds_permute`, BVH32, D16 em imagem inteira, PC em lockstep) e **medição no RADV** (`vulkan_approx.py` mais
9.389 linhas de evidência). Três PRs mescladas às 15:49Z e 16:02Z — `#484`, `#486`, `#488` — e cinco abertas
depois.

## Commits novos (35)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `b01594d34f` | Valdi320 | d3d12: adapt large shader compile concurrency to available memory | `compile_gate.rs` +63/-11: `TUXBOX_LARGE_COMPILES` deixa de ser 0..4 fixo e passa a "Automático (1–4)" calculado por memória disponível, reservando 2 GiB por compilação grande (`RESERVED_BYTES = 2 GiB`); `parse_slots` devolve `None` para valor inválido. Cargo ganha `Win32_System_SystemInformation` |
| `f1e2214e0e` | Valdi320 | Merge remote-tracking branch 'origin/main' into work/adaptive-large-compile-budget-20261126 | Merge (`parents=2`) que traz `origin/main` para a branch de trabalho: 121 arquivos, +45.740/-832. O conteúdo grande é de `main` (evidências `f64-modes`, `dpp8`, documentação de PROGRESS/PROJECTSCARLETT, fixture de wave alloc); a contribuição própria da branch é `b01594d34f` |
| `88aea59c7d` | Valdi320 | d3d12: wake all adaptive compile waiters when a slot is freed | `compile_gate.rs` +7/-1: `notify_one()` → caminho que acorda todos os esperadores quando o orçamento adaptativo cresce mais de uma vaga; mutex e predicado de admissão continuam valendo. Teste novo `growing_budget_admits_all_newly_available_slots` |
| `e5f8b5808f` | Valdi320 | Merge remote-tracking branch 'origin/main' into work/adaptive-large-compile-budget-20261126 | Merge (`parents=2`), 9 arquivos +427/-14: traz a frente **bindless compute** (root direto indexado, `compute_bindings.rs` com `index_map`, `compute_table.rs` +42/-4, `examples/lanes/selftest.cpp` +170, `tests/test_lanes_bindless.py` novo) |
| `42bc3e57df` | brcly | Merge main into work/adaptive-large-compile-budget-20261126 | Merge (`parents=2`), 271 arquivos, +24.954/-1.412: sincronização grande com `main` — inclui `.devcontainer/start-display.sh` recusando rodar fora de container, novo `pull_request_template.md`, `CONTRIBUTING.md` com "teste o que sua mudança toca", README com banner e `docs/ENVIRONMENT.md` com novas variáveis |
| `bfbc898ed1` | JeffreyBytes | tools: run the approximate float instructions through the Vulkan driver | `tools/native_rdna2/vulkan_approx.py` novo (+206) e `vulkan_float.py` refatorado (+8/-4): roda os shaders GLSL de `check_approx.py` por RADV, guarda as instruções emitidas entre load e store; `run_raw` separado para devolver bytes crus e linhas |
| `9561e84617` | JeffreyBytes | evidence: record the approximate float instructions through RADV on an RX 6700 XT | Arquivo novo `evidence/native-rdna2-vulkan-approx.json` com 9.389 linhas de medição em RX 6700 XT: as palavras que o RADV emite para cada instrução aproximada |
| `d4a9d176b8` | JeffreyBytes | tests: hold the Vulkan words of the approximate instructions to the native words and the model | `tests/test_native_rdna2_vulkan_approx.py` novo (+174): compara as palavras do RADV contra as nativas e contra o modelo de referência, instrução por instrução |
| `aa0c09827f` | JeffreyBytes | docs: describe the Vulkan witness for the approximate instructions | `docs/CONSOLE_REFERENCE.md` +4: registra `vulkan_approx.py verify/record --replace` e o comando de teste, e descreve a segunda testemunha via RADV |
| `c204da6e46` | NickStallman | d3d12: do not copy a structure whose build was refused | 6 arquivos, +82/-19: `publish_refused` passa a **devolver** o armazenamento (`Option<Released>`) e o `build_raytracing.rs` o libera via `raytracing::release`, para que cópia/atualização/consulta de tamanho de uma estrutura recusada não leiam armazenamento sem estrutura construída. Cena `ray-tracing-refused-structure` ganha o caso |
| `b0f14212fa` | s3rius | xshader: translate s_incperflevel/s_decperflevel as no-ops | `scalar.rs` +3: `s_incperflevel`/`s_decperflevel` (SOPP 0x14/0x15) emitem nada; inventário e `docs/INSTRUCTIONS.md` saem de "unsupported SOPP" para "nothing", e a contagem cai de 29 para 27 codificações sem tradução |
| `dd79700726` | ReverendOzmund | d3d12: let TUXBOX_SKIP_SHADERS leave out graphics draws too | 11 arquivos, +81/-12: `skip_draws` flui de `device/graphics.rs` (digest de VS/PS/DS/HS/GS) até `commands/recording.rs`, que não grava draws diretos nem indiretos; ray dispatch zera a flag. Antes a variável só cobria compute |
| `9f9266eccf` | DrArroway | xmem, d3d12: cut write-watch scan and slab allocation overhead | 8 arquivos, +606/-71: `CELL_UNTRACKED` na varredura de write-watch (página não rastreável não entra na fila de `rearm`), slabs de arena de 16 MiB (`ARENA_SLAB_PAGES = 256`) bump-alocadas, e placeholder de 4 MiB reservado por `PrivateSpan` com `MEM_WRITE_WATCH` |
| `df2a6a9357` | DrArroway | d3d12: parallelize in-place placement checks without XMem lock contention | 7 arquivos, +682/-69: novo `placement/check_pool.rs` (+198) com passada paralela de resolução/digest por mip (`check_mip_in_place`), fila `check_queue` em `upload.rs`, e `submit_profile::merge_parallel` somando contadores e tomando o wall time do worker mais lento |
| `3ac0fcce4f` | Jerkin42 | d3d12: skip the work that reads a refused paged descriptor table instead of failing its list | `compute_bindings.rs` +14 (conjunto `refused_tables`), `descriptors.rs` +8, `recording.rs` +8: tabela paginada recusada com `E_INVALIDARG` marca a slot e só o dispatch que a lê é pulado; a lista continua e escreve seus labels |
| `f4bf6c916d` | Jerkin42 | d3d12: clear refused tables with their root, skip ray dispatches and bundles too | +32/-2 em 5 arquivos: recusas são limpas quando a root signature do bind point muda e todas quando os heaps mudam (`refused_tables.clear()`); ray dispatch e bundle também são pulados; a mensagem de skip passa a nomear slot e faixa |
| `42d74c6f30` | Jerkin42 | d3d12: keep failing a list on descriptor pin overflow | `descriptors.rs` +9/-3: `E_OUTOFMEMORY` de pin overflow volta a falhar a lista (o `Close` reporta), como os cenários `descriptor-reclaim` do Lanes esperam; só as outras recusas viram skip. Co-autoria declarada: Claude Opus 5.5 |
| `7e27ad3c71` | s3rius | d3d12: split partial-mips "inside" images in the overlap ledger | `overlap.rs` +13 e `budget.rs` +1: `Kind::Inside` ganha `missing_mips` e uma imagem com mips grandes deixados de fora passa a ser tratada como caso próprio no ledger de sobreposição, em vez de "tudo mapeado" |
| `bfe8bd1ec5` | brcly | xshader: read a scalar load's address as two words when checking scan scratch | `wave_alloc.rs` +13/-3: a checagem de vivacidade lê o endereço de carga escalar como par de 64 bits (`s_load_dwordx4 s[0:3], s[16:17]`) e o `s_buffer_load` como descritor de quatro palavras, em vez de usar a largura do valor carregado; prefixo exclusivo de wave64 volta a virar `WavePrefixSum` |
| `a65c5c45d1` | NickStallman | xshader: hide the lane number of mesh programs that vote | `mesh.rs` +11/-1: em programa mesh que vota, o número de lane é obtido de forma que o compilador não reconheça `lane >> 5` (48 de 147 programas mesh medidos davam exports diferentes no RTX 5090, driver 620.70.10). O próprio autor classifica como workaround de causa desconhecida |
| `d7f634dd1c` | s3rius | d3d12: share one native image between same-subresource views | 6 arquivos, +262/-48: `Planned` passa a ser compartilhado entre views do mesmo subrecurso, `budget.rs` conta a imagem nativa uma vez (`HashSet` por ponteiro) e `residency.rs` guarda o backing compartilhado. Cenário novo `shared-view` no Lanes |
| `49f141208e` | brcly | xshader: take the PC as one number for the whole wave in lockstep proofs | `lockstep.rs` +6 e `check_lockstep_gpu.py` +9: `s_getpc_b64` marca o destino como `Class::Uniform`, ignorando o campo fonte `s0` que o decodificador lista; programas com máscara em s0 ao tirar o PC voltam a poder ramificar com a wave inteira |
| `b447672086` | brcly | xshader: load D16 halves from integer images | `emitter/image.rs` +22/-1: carga D16 de imagem tipada como inteira empacota as metades baixas do texel (`int_d16_load`), em vez de ser recusada; stores e atômicos inalterados. Novos casos `load-d16-uint` e teste `d16_loads_of_integer_images_pack_the_low_halves` |
| `a359de66fb` | glovepost | xshader: lower inline BVH32 ray-query loops to native TraceRayInline | 6 arquivos, +615/-13: `hlsl/ray_query/bvh32.rs` novo (+354) converte o laço com dois `image_bvh_intersect_ray` (passo de topo e instância) em ray query nativa; `ray_query.rs` ganha fixture de 47 palavras assemblada com `llvm-mc -mcpu=gfx1030` e `check_translator_gpu.py` ganha `bvh32-query` |
| `e6048f34f5` | brcly | xshader: read the sampler heap in compute programs that index only it | `driver/abi.rs` +12 (`compute_sampler_heap_base`) e `setup.rs` +2/-1: programa compute com SFI0 bit 26 e root `SAMPLER_HEAP_DIRECTLY_INDEXED` (0x800) recebe a base do sampler heap no SGPR de usuário da linha classe-6, em vez de declarar um registrador que a root não tem (`s66` na slot 6) |
| `a81c1766c8` | glovepost | launcher: run DXC -O0 fallback through helper with simplifycfg and warm-cache fast paths | 11 arquivos, +547/-109: `O0_FLAGS = ("-O0","-opt-disable","debug-nops")` acrescido de `-simplifycfg`; `-fdisable-loc-tracking` acima de 1 MiB; `scarlett_prep.py` reserva 1.5 GiB por worker (`PREP_JOB_MEMORY`) e limita jobs por memória livre; `.prep-verified.json` permite pular requisições inalteradas e `vkd3d_cache.py` mapeia o arquivo em vez de ler bytes |
| `26de890d26` | MathiewMay | xshader: resolve local PC jumps formed by subtraction with borrow | `rewrite/lanes.rs` +12/-7: GETPC + `S_ADD_U32/S_ADDC_U32` **ou** `S_SUB_U32/S_SUBB_U32` + SETPC no mesmo bloco básico passam a resolver o offset de 64 bits completo (subtração nega o offset inteiro, não só a palavra baixa). Teste com `borrowed_jump` |
| `1818969440` | brcly | Provide stand-ins for raytracing shaders | 5 arquivos, +162/-11: `compute_scene.rs` +106 monta nós BVH zerados por cena ("até o runtime escrever estruturas em formato de console, toda cena é vazia"), `compute_bindings.rs`/`recording.rs` ligam o BVH à root, e `compute.rs` nomeia o pipeline recusado na thread que compila |
| `197419e77f` | glovepost | xshader: predicate guarded ALU blocks with select() and elide large-shader ISA comments | 18 arquivos, +490/-117: `exec_group/predicate.rs` novo (+135) transforma escritas puras de VGPR sob guarda em `select()`, achatando diamantes de CFG; comentários ISA por instrução passam a sair só em shaders ≤ 1500 instruções ou com `TB_ISA_COMMENTS`. `float64.rs` reescrito no mesmo estilo |
| `1cee9c5acc` | MathiewMay | xshader: select compute SM6.6 for constant-index heap samplers | 9 arquivos, +154/-17: `pipeline.rs` seleciona SM6.6 quando `compute_heap \|\| uses_heap_sampler`; cenário novo `bindless-sampler-only` (slot 66 contra decoys com filtro point, 63 guardas de saída) em `shader_fixture.py`, `verify.py` e `selftest.cpp` |
| `660714ee5a` | MathiewMay | d3d12: reflect an ordinary raster table followed by root constants | 9 arquivos, +202/-22: `dxbc/compute_table.rs` reconhece o índice de parâmetro de **uma** tabela seguida de constantes de root (`raster_constants = root.is_some() && stage <= 1 && class == 2`), e `compute_table.rs` reflete esse arranjo; cenário `raster-table-constants` (tabela + 4 constantes em `b500`) |
| `15ff9f1beb` | 3kynox | xcrdapi: fail a read whose destination is not committed instead of faulting | `queue.rs` +61: `unwritable(dest, len)` verifica comprometimento do destino antes da escrita e devolve erro de `ReadFile` em vez de derrubar o processo com store em memória não comprometida/liberada. Teste do caso parcialmente comprometido |
| `065a7f9ab8` | brcly | Merge pull request #484 from MathiewMay/xshader-independent-sampler-heap | Merge (`parents=2`) de `1cee9c5acc`: mesmos 9 arquivos e +154/-17 do commit trazido |
| `e39fede8ee` | brcly | Merge pull request #486 from 3kynox/pr-xcrdapi-unwritable-destination | Merge (`parents=2`) de `15ff9f1beb`: mesmos 3 arquivos e +138/-1 |
| `d7cb840055` | brcly | Merge pull request #488 from MathiewMay/d3d12-raster-table-constants | Merge (`parents=2`) de `660714ee5a`: mesmos 9 arquivos e +202/-22. É o head atual |

## Pull requests abertos (5)

Cursor de abertos `#483`; abertas acima dele: `#485`–`#492`. O `gh pr list --state open --limit 50` devolveu
15, então a janela está completa (não saturada).

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `485` | launcher: add launch-prep timing, boot timeline, RLIMIT_NICE, log window | 15 arquivos, +1161/-26 (`perf/launcher-warm-launch-and-timing`, glovepost): tempo por etapa do preparo, `nice_limit.py` novo, janela de log em `project_tuxbox/` | NÃO — contínua `a81c1766c8` (mesma área de preparo de shader), sem linha D-xx |
| `489` | xshader: emit structured control flow for reducible shader CFGs | 11 arquivos, +1590/-33 (`perf/xshader-structured-cfg`): `hlsl/structured_cfg/` novo (emit + mod), com `check_lockstep_gpu.py` e `check_wave_guard.py` ajustados | NÃO — mesma família de `197419e77f` (achatar CFG para agradar DXC/dxil-spirv) |
| `490` | d3d12: accept the 80-byte SDK 2.4 create-device record | 16 arquivos, +185/-35 (`abi-26100-d3d12`): aceita o record de create-device de 80 bytes do SDK 2.4, com README/LIBRARIES e vários `*_guest.cpp` | NÃO |
| `491` | d3d12: fix overlay clipping via typography-derived layout, polish HUD | 11 arquivos, +380/-88 (`feat/d3d12-overlay-layout-i18n`): layout do overlay derivado da tipografia e i18n (`overlay/locale.rs` novo) | NÃO |
| `492` | xshader: execute proven nonuniform readlane loops as paired waves | 9 arquivos, +397/-19 (`xshader-paired-readlane-loops`): laços `readlane` provados não uniformes executados como ondas pareadas; `tools/check_paired_wave64.py` e `hlsl/paired_wave64.rs` novos | NÃO, mas é a mesma frente de `bfe8bd1ec5`/`49f141208e` (prova de lockstep) |

## Pull requests mesclados (3)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `484` | xshader: select compute SM6.6 for constant-index heap samplers | `065a7f9ab8` (15:49:33Z, `xshader-independent-sampler-heap`) | 9 arquivos, +154/-17: exatamente o que o título promete — `pipeline.rs` passa a considerar `uses_heap_sampler`, e entra o cenário `bindless-sampler-only` |
| `486` | xcrdapi: fail a read whose destination is not committed instead of faulting | `e39fede8ee` (16:02:14Z, `pr-xcrdapi-unwritable-destination`) | 3 arquivos, +138/-1: `unwritable()` antes da escrita e o teste do destino parcialmente comprometido. Confere |
| `488` | d3d12: reflect an ordinary raster table followed by root constants | `d7cb840055` (16:02:18Z, `d3d12-raster-table-constants`) | 9 arquivos, +202/-22: reconhecimento do índice de parâmetro para tabela única + constantes, refletor e cenário de Lanes. Confere |

As três são merges de conteúdo: cada `parents=2` traz um commit cujo diff é idêntico ao do merge. Nenhum dos
três `merge_commit_sha` aparece no catálogo.

## Cruzamento com o catálogo

- **Nenhum** dos 35 hashes de commit e dos 3 `merge_commit_sha` desta faixa está nas colunas
  `introduzido`/`corrigido` de `catalogo/defeitos.csv` (29 linhas de TuxBox, 262 hashes no arquivo).
- **Corrige D-xx?** Nenhum pelo hash. Duas sobreposições de área que merecem registro, sem afirmar correção:
  - `a81c1766c8` (fallback `-O0` com `simplifycfg`, cache quente e limite por memória) ataca o mesmo sintoma de
    **D-03** ("conversão DXIL→SPIR-V leva minutos em `cs_6_6` compilado em `-O0`", corrigido em `e9c8fb6`).
    Também toca `vkd3d_cache.py` (mapa em vez de leitura integral), que é a área de **D-05** ("varredura O(n)
    case-insensitive do Wine na cache de shaders"). O commit **reduz** os dois sintomas por outro caminho; não
    reaplica os hashes de correção. **NÃO VERIFICADO** se o defeito de D-03 continua fechado com este código.
  - `b01594d34f` (orçamento adaptativo de compilações grandes) e `df2a6a9357`/`9f9266eccf` (paralelismo e
    alocação do xmem) são a mesma frente de desempenho de **D-02** (otimizador do DXC estourando o tempo).
    Área comum, defeito distinto.
- **Abre defeito novo?** Nada verificado. Dois riscos registrados sem confirmação:
  - `3ac0fcce4f` + `f4bf6c916d` trocam "falhar a lista" por "pular o trabalho". Se a tabela recusada for a única
    fonte de um label que outra fila espera, o skip pode esconder trabalho perdido — o commit assume que
    labels continuam sendo escritos, e `42d74c6f30` preserva a falha só para pin overflow. **NÃO VERIFICADO** se
    resta caminho em que o skip silencia conteúdo.
  - `a65c5c45d1` é declarado workaround de causa desconhecida no RTX 5090 (620.70.10); se o driver mudar de
    comportamento, o valor "escondido" deixa de ser inofensivo. **NÃO VERIFICADO** em hardware.
  - Os dois merges de `origin/main` (`f1e2214e0e`, `42bc3e57df`) trazem 74 mil linhas; o tipo de acidente de
    **D-24** ("resolução de merge apagou lowering") não foi descartado por leitura linha a linha — só por o
    head atual compilar os testes do próprio repositório, o que não foi executado aqui.

## Confiança

- **Verificado por API**: `default_branch` = `main` (igual ao estado); head `d7cb840055`; `compare`
  `f2524d16...d7cb8400` com `status=ahead`, `ahead_by=50`, 50 commits no JSON; 35 sem documento por prefixo de
  hash contra `docs/updates`; 3 PRs mescladas com `merged_at > 2026-11-29T15:13:36Z`; 5 PRs abertas acima de
  `#483`.
- **Verificado pelo diff**: cada linha da tabela de commits vem do patch de
  `repos/brcly/TuxBox/commits/<sha>` (arquivos, +/-, linhas alteradas). Nos dois merges grandes
  (`f1e2214e0e`, `42bc3e57df`) a descrição diz o que o merge **traz**, não que o conteúdo foi lido linha a linha:
  são 46.572 e 27.082 linhas, acima do que esta hora consegue verificar.
- **NÃO VERIFICADO**: (1) os dois merges de sincronização acima, linha a linha; (2) se os testes novos de shader
  e de Lanes passam em GPU — nenhum CI consultado; (3) o efeito real dos workarounds de driver (`a65c5c45d1`,
  `5835139244` do repositório vizinho) em hardware Blackwell/5090; (4) qualquer fechamento de defeito do
  catálogo — nenhum foi afirmado.
