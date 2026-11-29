# brcly/TuxBox — atualização de 2026-11-29 03:00

## Resumo

A hora mais movimentada do repositório no acervo: **93 commits** desde o cursor `b8355fa2` e **26 pull
requests mesclados** entre `01:16:17Z` e `01:45:02Z`, quase todos de ramos `fix/*` (o lote `glovepost`,
`NickStallman`, `smith-3`, `DrArroway`, `KainanP`, `JeffreyBytes`). O conteúdo é a frente `xshader` fechando
recusas uma por uma — BVH64 inline virando ray query nativa, cargas gated por EXEC em buffer tipado e
imagem, interpolantes de pixel pela tabela de parâmetros de hardware, DPP de meia precisão — mais duas
frentes de infraestrutura: o heap de APU da `acphal` passa a liberar e coalescer blocos, e a `xgameruntime`
recebe o layout GDKX 2026.10.

Foram documentados **40 dos 93** commits (teto de 40). O cursor avança até `e1e21c1a`; ficam 53 commits
na fila, entre eles os 26 commits de merge do lote das `01:31Z`–`01:45Z`.

## Commits novos (40 de 93)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `021d0a5f` | KainanP | d3d12 checks: keep the owned and splash windows above others while sampling | +31/−2 em `runtime/d3d12/frame_present.cpp`: nova `coverage(HWND)` que percorre os pontos de amostra e conta quantos caem em outra janela raiz (`GetAncestor(WindowFromPoint(...), GA_ROOT) != window`), para que uma amostra preta tenha explicação no log em vez de virar falha muda do check. |
| `d3ffc93e` | KainanP | d3d12: say when the package splash has no window hook | +11 em `present/splash.rs`: quando o hook `WinEvent` in-context é recusado (o caso citado é `ERROR_MOD_NOT_FOUND`), o código lia `hook.is_invalid()` e seguia calado; passa a registrar `package splash <imagem> not shown: no window hook (0x…)` com o código do erro. |
| `595ad2a5` | KainanP | d3d12 checks: raise a sampled window only when another covers it, on Windows | +48/−16 em `frame_present.cpp`/`.h`: troca o "topmost sempre" por `covered_at(HWND, POINT)`, que caminha o z-order com `GetWindow(GW_HWNDPREV)` e descarta janelas cloaked (`DwmGetWindowAttribute`, atributo 14) e overlays layered click-through; o estado `raised_` evita erguer a janela mais de uma vez. Motivo declarado: sob Proton em Xwayland privado o topmost fazia as amostras lerem preto com a janela já visível. |
| `7600c7cb` | smith-3 | xshader: set s_andn2_b64 scc from bit 0 in wave_cull mode | +35/−1: em `hlsl/emitter/scalar.rs`, quando `wave_cull` está ligado e a instrução é `s_andn2_b64`, o SCC passa a vir de `(t{t}l & 1u) != 0u` em vez de `((t{t}l \| t{t}h) != 0u)`, porque máscaras copiadas de EXEC de 64 bits mantêm bits altos depois do ANDN2. Teste novo em `tests/hlsl/mesh.rs` com o encoding `0x8a82_007e` (`s_andn2_b64 s[2:3], exec, s[0:1]`). |
| `2471cb3b` | gtb-sbe | d3d12: size title-memory BLAS vertex ranges by their largest index | +339/−16: `guest_addresses::vertices_named(indices, width)` devolve o maior índice + 1 (16 e 32 bits) e um `INDEX_LIMIT` de 64 MiB recusa buffers maiores em vez de lê-los; o cenário `ray-tracing-index-range` do selftest monta dois triângulos com índices muito além do `VertexCount` de 3 e exige acerto depois de uma atualização in place, com um segundo build apontando para memória só reservada que deve ficar de fora. |
| `fbea6519` | NickStallman | xshader: read structured, typed and image resources only in lanes inside EXEC | +112/−5: `buffer.rs` e `image.rs` passam a emitir `t = (ty)0; if (exec_lo & 1u) t = <load>;` para buffer estruturado, tipado e `image_load`, como `#386` já fazia com carga raw; teste novo `tests/hlsl/exec_gated_loads.rs` (99 linhas) com encodings de `llvm-mc -mcpu=gfx1030`. |
| `45a211f9` | NickStallman | lanes: trace a scene over a structure built over after it was recorded | +89/−36 em `examples/lanes/selftest.cpp`: `RayQuery`/`Probe`/`Hit` com `static_assert(sizeof(Probe) == 36)` e um cenário em que uma lista gravada antes de um build que reescreve a estrutura, e submetida depois, ainda copia a estrutura e acerta o triângulo. |
| `d5002e03` | NickStallman | d3d12: withdraw a title-memory structure when the list over it is submitted | +108/−35: `blas::Released { guest, native, storage }`, `SceneCommand::Release` e `raytracing::release`; o armazenamento privado de uma estrutura sobrescrita só é devolvido quando a lista que a lê é submetida, em vez de no momento da gravação. |
| `bd7ee9dc` | glovepost | acphal: reuse freed APU heap blocks and report the 20-byte heap state | +400/−59: `ApuFree` deixa de ser no-op — devolve o bloco a uma free list first-fit e coalesce vizinhos livres; `AcpHalReleaseShapeContexts` devolve o array de contextos XMA; `ApuHeapGetState` passa a preencher os 20 bytes (livre, alocado, perdido, maior bloco, contagem) em vez de dois u32; `SHAPE_XMA_APU_ARRAY_OFFSET = 0x58` e registro de `0x60` bytes no layout GDKX 2026.10. Testes novos (132 linhas) cobrem alocação, liberação e coalescência. |
| `323f4c3b` | glovepost | xgameruntime: fix GDKX 2026.10 struct layouts and HRESULTs, add slots, stop leaking async records | +317/−54 em 7 arquivos: `XPackageGetInstallationProgress` passa a escrever o registro de 32 bytes (três u64 e os bools em +24/+25) em vez de 24; a classe `0x3e241977…` deixa de ser `Unknown3e241977` e vira **XGameAccessibility** (11 classes na tabela); códigos novos `INVALID_CONTAINER_NAME 0x80830001`, `UPDATE_TOO_BIG 0x80830005`, `PROVIDED_BUFFER_TOO_SMALL 0x80830007`; `COMPLETED_RUN_KEYS` com teto de 4.096 para não vazar registros assíncronos. |
| `4bf4a285` | glovepost | rdna2: sign-extend the SMEM immediate offset and name the GFX10.3 global-only FLAT opcodes | +53/−17: `operands.rs` troca `i64::from(second & 0x1f_ffff)` por `(((second & 0x1f_ffff) << 11) as i32 >> 11)` — o OFFSET `[52:32]` do `ENC_SMEM` é 21 bits **com sinal**, e o decodificador antigo lia −4 como ~2 MiB; os dois matchers de tabela fixa do FSPX passam a recusar o bit 20 (`0xfff0_0003`) em vez de resolver para offset grande; `opcodes.rs` ganha `global_load_dword_addtid`, `global_store_dword_addtid` e `global_atomic_csub` (Flat 0x16/0x17/0x34), e o inventário vai de 1.085 para 1.088 instruções. |
| `95cc6922` | NickStallman | lanes: trace scenes over structures written over before they ran | +79/−2: terceiro cenário no selftest — depois de o build sobre a estrutura rodar, a memória do título não guarda estrutura traversável, então a instância tem de ficar inativa e os dois raios erram. |
| `a2b56c94` | NickStallman | d3d12: make an instance inactive when its title-memory structure is gone | +126/−10: `blas::unbacked()` e a tabela de ranges sem estrutura do `instance_fixup.hlsl` (ranges `[start, end)` ordenados depois dos pares endereço-do-título/endereço-do-host); quando a instância nomeia um endereço retirado, o campo é zerado, o que torna a instância inativa, em vez de o host traversar memória crua do título. `subtract()` com testes de coalescência de pools. |
| `d03b111b` | glovepost | xshader: name a static sampler per space when its register is used in two spaces | +36/−4: em `resource_block.rs`, um mesmo número de registrador usado em dois espaços (o `s6` do app no espaço 1 e a cópia privada do runtime no 32765) deixa de ser erro `static sampler s6 overlaps another space` e ganha nome próprio por `slot + n * SPACE_ALIAS`; teste em `sampler_heap.rs` com dois `image_sample` no mesmo heap. |
| `f19cb27a` | DrArroway | d3d12: flush GPU fault trace on device loss and mark raytracing commands | +173/−18: `gpu_trace::around`/`enabled` passam a rotular `BuildRaytracingAccelerationStructure`, a reidratação e `DispatchRays` com tipo, flags, contagem, destino convidado e nativo, e o traço é descarregado no device loss. |
| `9600ab0f` | NickStallman | verify: run the shader-session gates side by side | +383/−202: `check()` ganha `around`, o contexto em que o convidado roda, e `prefix_pool.py` (39 linhas novas) empresta um prefixo próprio a cada gate; as 37 gates que traduzem com worker de shader deixam de rodar uma atrás da outra. |
| `4adb50cd` | glovepost | xshader: read pixel heap buffers through the runtime's stride table | +127/−9: shader de pixel que carrega descritor do heap em índice de runtime e lê com `s_buffer_load` era recusado com `s_load at N: heap buffer in a pixel shader`; a tabela de strides do runtime (`t1, space32766`) passa a decidir entre CBV e buffer raw. |
| `9a6925e2` | NickStallman | lanes: replace the late pipeline's stand-in in seconds, not minutes | +30/−8: o programa de stand-in da pipeline tardia era uma cadeia de 60.000 passos só para o DXIL passar de 512 KiB e cair no prazo grande; o driver levava 45 s (RADV) a 100–130 s (RTX 5090) e estourava os dois minutos do cenário. O diff troca o tamanho pelo que basta, e `docs/ENVIRONMENT.md` ganha uma linha. |
| `d14b252d` | glovepost | xshader: let each mesh lane read its own index in a WaveActiveMin waterfall loop | +302/−4: em programa de mesh de 128 vértices que percorre lista por lane com waterfall `WaveActiveMin`, o novo emissor lê o índice de cada lane (`v_permlanex16_b32` + dois `v_readlane_b32`) em vez de usar o mínimo do wave para todas, e sai do laço em `0xffffffff`. |
| `dad8c960` | JeffreyBytes | tools: record float instructions natively on an RDNA 2 card through Vulkan | +500: `tools/native_rdna2/vulkan.c` (155 linhas) mais o gerador `vulkan_float.py` — um shader compute GLSL por instrução sob cada modo float do SPIR-V, rodado por um runner Vulkan headless; recusa gravar se o disassembly do driver (`RADV_DEBUG=shaders`) não contiver a instrução. |
| `582274c8` | JeffreyBytes | evidence: record the float arithmetic family on an RX 6700 XT | +7.343: `evidence/native-rdna2-vulkan-float.json` com 17 instruções (`v_fmac_f32` a `v_cvt_u32_f32`) como o RADV do Mesa 26.3.1 emite em Navi 22 com waves de 64 lanes, no modo padrão e em quatro modos de execução SPIR-V. |
| `472eeafe` | JeffreyBytes | tests: compare the recorded RDNA 2 float results with IEEE-754 and the ALU check | +471: `tests/test_native_rdna2_vulkan.py` (223 linhas) compara cada palavra registrada com um modelo IEEE-754 exato e enumera as cinco regras que explicam os desvios (flush de denormais, NaN não quietado, NaN quieto negativo em operação inválida, `0 * inf`). |
| `787f6a3d` | JeffreyBytes | docs: describe the RDNA 2 console reference and what it found | +118: `docs/CONSOLE_REFERENCE.md` (109 linhas) — o que a rota Vulkan mede e o que não mede, como regerar, as instruções registradas e onde o modelo do check de ALU discorda. |
| `b6138753` | glovepost | xshader: lay out pixel interpolants from the hardware parameter table | +232/−45: programa de pixel cujas leituras nenhum layout de registradores de assinatura explicava era recusado com `PS attrN has no signature register`; o compilador de console empacota **elementos** meia-precisão, não registradores, em ordem de declaração, e o diff reproduz isso a partir da tabela de parâmetros. |
| `ce620c77` | NickStallman | d3d12: build an update in full when its title-memory source was never built | +121/−18: uma atualização in place resolvia a origem depois de colocar o destino; quando a estrutura não tinha armazenamento, a atualização lia o próprio armazenamento novo como estrutura (cabeçalho zero → elos de pai lidos antes dele). O diff resolve a origem antes e constrói inteiro quando ela nunca existiu. |
| `59296720` | JeffreyBytes | tools: model MODE's rounding and denormal fields in the float reference | +220/−135: `ieee_float.py` passa a arredondar nas quatro direções que o MODE nomeia e a tratar flush/preservação de denormais de origem e de resultado separadamente; as divergências da placa saem do teste Vulkan e viram função de um valor de MODE em `rdna2_float.py`. |
| `7495a733` | JeffreyBytes | tools: run the float arithmetic family natively under every MODE value | +163: `float.hip` escrito à mão por instrução (como `kernels.hip`) para a família que a rota Vulkan registra e que o `gfx1030` monta em formas DX9 (`v_mul_legacy_f32`, `v_fmac_legacy_f32`, `v_fma_legacy_f32`); o assembler recusa `v_mac_f32`, `v_mad_f32`, `v_madak_f32`, `v_madmk_f32` e `v_mac_legacy_f32`. |
| `c866add3` | JeffreyBytes | evidence: record the float family under every MODE value on an RX 6700 XT | +3.165: `evidence/native-rdna2-float.json` — 20 instruções, 329.728 comparações de modelo sobre todas as combinações de bits do MODE que importam, **sem divergência**; hash por combinação e as palavras sob `0xc0`; três execuções idênticas nos 1.024 valores. |
| `e5fb3080` | JeffreyBytes | tests: check the MODE receipt against the model and the Vulkan receipt | +171: o modelo reproduz o hash de cada combinação; o modo padrão do Vulkan é igual a `0xc0` (o valor de partida do tradutor) nas 17 instruções compartilhadas, denormais preservados é `0xf0` e `DenormFlushToZero` é `0x00`. |
| `ecf28fa9` | JeffreyBytes | docs: make the MODE route the primary console reference for float arithmetic | +73/−41 em `docs/CONSOLE_REFERENCE.md`: a rota ROCm (que roda as instruções exatas sob cada MODE) passa a ser a referência primária e o recibo Vulkan o segundo testemunho; descreve os bits de MODE que cada instrução lê e o override HSA. |
| `f4fb2dfa` | glovepost | xshader: lower inline BVH64 ray-query walks to native ray queries | +946/−3: um `RayQuery` de HLSL com um único `Proceed()` e sem código de candidato, que o upstream recusava com `raw BVH node …`, é traduzido para um laço em volta de `image_bvh64_intersect_ray`, com pilha de nós em shared memory, desvio de nó de instância que transforma o raio e teste de triângulo first-hit/closest-hit. |
| `b964a265` | glovepost | xshader: let mesh register-array index waterfalls read each lane's own index | +61/−8 em `hlsl/mesh.rs`: shaders de mesh que indexam array em registradores passam a ler o índice da própria lane (`v_readfirstlane_b32` + `v_cmp_eq_u32` por iteração) em vez de repetir o primeiro índice do wave. |
| `b09dbd97` | glovepost | xshader: translate mesh programs that exchange values through group shared memory | +175/−16: programas de mesh de 128 vértices com `shared_bytes` de 10.368 (ou 3.072) no PSV0 eram recusados por inteiro; o diff traduz o padrão LDS → `s_barrier` → leitura do que outra lane escreveu. |
| `9fc62750` | glovepost | xshader: lower half precision DPP wave sums | +28/−2 em `emitter/vector_exchange.rs`: soma de meia precisão por lane compila para a mesma borboleta DPP mascarada da soma f32, com `v_add_f16` em cada passo, `SAVEEXEC`, seleção de `+0.0` para lane inativa, três DPP8, row_mirror e `v_permlanex16`. |
| `8e50226c` | JeffreyBytes | docs: cite where the starting MODE comes from | +5/−3: o documento chamava o MODE inicial de questão aberta; o diff registra que todo descritor de estágio da ProjectScarlett amostrado guarda `0xc0` em `+0x44` (#333), que é de onde o tradutor parte. |
| `46a792d7` | brcly | xshader: translate ProjectScarlett's console BVH walks | +1.990/−103: as passagens de ray tracing do título andam as estruturas de console com `image_bvh_intersect_ray`; **51 dos 64** programas que a usam passam a traduzir nas raízes gravadas e 4 nas raízes de stride do heap que o runtime já tentava. |
| `70f48920` | brcly | xshader examples: shader inspection tools used for the BVH walks | +62: quatro exemplos novos — `bvh_census` (entry points de shaders que usam `image_bvh`), `entry_name`, `psv_resources` e `inline_sites`. |
| `e7e615c6` | glovepost | tools: read only complete lines from a killed GPU guest's receipt | +51/−2: o `result.txt` do convidado era lido depois da saída do sandbox e ainda assim produzia `dictionary update sequence element #882 has length 1` sob carga de CPU; o diff lê só linhas completas, com teste em `tests/test_frosty_gpu_guest.py`. |
| `0f2c5a43` | NickStallman | d3d12: time each submission stage under TUXBOX_SUBMIT_PROFILE | +272/−12: com `TUXBOX_SUBMIT_PROFILE=1` e `TUXBOX_LOG`, o provider registra a cada ~5 s, por tipo de fila, quanto `ExecuteCommandLists` passou esperando o lock de submissão, fixando leases de descritor, assentando texturas colocadas, submetendo ao host e confirmando tabelas. |
| `e1e21c1a` | NickStallman | d3d12: break the placement stage into its steps under TUXBOX_SUBMIT_PROFILE | +330/−17: o estágio de placement vira passos contados por lote — juntar as texturas vistas, checar escritas não publicadas, ler e digerir mips do convidado — com tempo, contagem de texturas/mips e bytes por passo. |

## Pull requests abertos (2)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#436` | d3d12: do not copy a structure that title memory never held | +249/−17 em 6 arquivos. Quando a origem de um `CopyRaytracingAccelerationStructure` em memória do título não tem armazenamento privado, o `main` erra de duas formas (destino também sem armazenamento, ou endereços crus indo para a cópia); o PR recusa/trata o caso. Aberto `2026-11-29T02:30:45Z`. | Área de `D-17`/`D-18` (estrutura posicionada e ciclo de vida do backing), sem hash de catálogo no diff lido por título. |
| `#413` | d3d12: keep GPU-written placed textures on the GPU until title memory is looked at (#300, draft) | +8.811/−331 em 56 arquivos: protótipo de #300 reconstruído sobre o `main` atual, com o write-watch que ele precisa. O próprio corpo diz que **não está pronto** para merge e lista um "Before merge". Aberto desde `2026-11-28T20:57:37Z`. | Área de `D-17` e do write-watch; é draft declarado, não correção fechada. |

## Pull requests mesclados (26)

Todos mesclados em três rajadas — `01:16:17Z`, `01:31:10Z`–`01:32:04Z` e `01:45:01Z`–`01:45:02Z` — e
todos com o `merge_commit_sha` **dentro** da faixa de 93 commits, mas na parte que ficou fora do teto de 40
(posições 41 a 93). O que a tabela registra é o que o PR propõe e o commit de conteúdo que o merge traz,
quando esse commit está entre os 40 documentados.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#405` | d3d12 checks: keep the owned and splash windows above others while sampling | `db4c18e9` | Os dois commits de check de present (`021d0a5f`, `595ad2a5`): diagnóstico de cobertura e topmost só quando outra janela cobre. |
| `#407` | xshader: set s_andn2_b64 scc from bit 0 in wave_cull mode | `b7183863` | `7600c7cb` e o teste do encoding `0x8a82_007e`. |
| `#408` | xshader: read structured, typed and image resources only in lanes inside EXEC | `b5663136` | `fbea6519` com o teste `exec_gated_loads.rs` (99 linhas). |
| `#409` | d3d12: withdraw a title-memory structure when the list over it is submitted | `055d4ff3` | `d5002e03`, mais `45a211f9`/`95cc6922` (cenários) e `a2b56c94` (instância inativa com ranges sem estrutura). |
| `#410` | acphal: reuse freed APU heap blocks and report the 20-byte heap state | `f7e302f1` | `bd7ee9dc`: free list first-fit com coalescência e estado de 20 bytes. |
| `#411` | xgameruntime: fix GDKX 2026.10 record layouts and save HRESULTs, add three slots, stop leaking async records | `1f483adc` | `323f4c3b`: registro de 32 bytes, `XGameAccessibility`, três HRESULTs novos e teto para registros assíncronos. |
| `#414` | verify: run the shader-session gates side by side | `1df85fca` | `9600ab0f` com `prefix_pool.py`. |
| `#415` | lanes: replace the late pipeline's stand-in in seconds, not minutes | `2f1e7d70` | `9a6925e2`. |
| `#417` | rdna2: sign-extend the SMEM immediate offset and name the GFX10.3 global-only FLAT opcodes | `83f0ea08` | `4bf4a285`: OFFSET de 21 bits com sinal, três opcodes novos, inventário 1.085 → 1.088. |
| `#418` | xshader: name a static sampler per space when its register is used in two spaces | `00fef789` | `d03b111b`. |
| `#420` | tools: a native RDNA 2 reference for float arithmetic (T5) | `9eece0a1` | +12.051/−2 em 13 arquivos: os quatro commits da rota Vulkan (`dad8c960`, `582274c8`, `472eeafe`, `787f6a3d`). |
| `#421` | xshader: let each mesh lane read its own index in a WaveActiveMin waterfall loop | `4d579151` | `d14b252d`. |
| `#422` | xshader: lay out pixel interpolants from the hardware parameter table | `09b774cc` | `b6138753` (+232/−45 em 37 arquivos). |
| `#423` | xshader: read pixel heap buffers through the runtime's stride table | `ce56f29f` | `4adb50cd`. |
| `#424` | d3d12: flush GPU fault trace on device loss and mark raytracing commands | `bfda5992` | `f19cb27a`. |
| `#425` | xshader: lower inline BVH64 ray-query walks to native ray queries | `62cc99fa` | `f4fb2dfa` (+946). |
| `#426` | xshader: translate mesh programs that exchange values through group shared memory | `9c8b7349` | `b09dbd97`. |
| `#427` | xshader: let mesh register-array index waterfalls read each lane's own index | `c67f0ab6` | `b964a265`. |
| `#428` | d3d12: size title-memory BLAS vertex ranges by their largest index | `3513d118` | `2471cb3b` e o cenário `ray-tracing-index-range`. |
| `#429` | xshader: lower half precision DPP wave sums | `c21e2531` | `9fc62750`. |
| `#430` | d3d12, xmem: check only the placed textures that may have been written | `55abb7e4` | +6.406/−253 em 45 arquivos. O commit de conteúdo não está entre os 40 lidos; só o tamanho e os arquivos. |
| `#431` | tools: read only complete lines from a killed GPU guest's receipt | `7a2599af` | `e7e615c6`. |
| `#432` | gameinput: drive XInput rumble from SetRumbleState | `d0e1caeb` | `b2b65182` (fora dos 40 lidos; só título e merge). |
| `#433` | d3d12: present on a worker thread when TUXBOX_ASYNC_PRESENT=1 | `28717263` | `363a8e71` (fora dos 40 lidos). É o commit que fecha a faixa (`head`). |
| `#434` | xshader: accept a mesh primitive count just above the allocation registers | `189145a7` | Conteúdo fora dos 40 lidos. |
| `#435` | xshader: match an EXEC election past one-word neighbours | `8e74b5be` | `fba4a8b8` (fora dos 40 lidos). |

## Cruzamento com o catálogo

- **Nenhum hash do catálogo na janela.** Os 93 hashes da faixa e os 26 `merge_commit_sha` foram conferidos
  contra os 262 valores de `introduzido`/`corrigido` de `catalogo/defeitos.csv`: zero interseção por prefixo
  de 7 caracteres.
- **`D-12`** (stride de descritor inline incompatível com o RADV) e **`D-14`** (tabela de slots da lista
  Scarlett deslocada) **não** são tocados: `4adb50cd` lê a tabela de strides do runtime, mas para separar
  CBV de buffer raw em shader de pixel, não para corrigir o stride nem a tabela de slots.
- **`D-21`** (assinatura mesh/pixel incompatível derruba o draw) é a área de `#434` (contagem de primitivas
  de mesh) e de `b6138753` (interpolantes de pixel pela tabela de parâmetros): o segundo **fecha uma recusa**
  (`PS attrN has no signature register`) por layout de elementos meia-precisão, não pela assinatura.
- **`D-17`/`D-18`** (ciclo de vida de backing posicionado) é a área de `#436` e de `#413`, ambos **abertos**.
- **Nenhum defeito novo do catálogo é aberto** pelos commits lidos: a maior parte é tradução de instrução
  (recusa fechada) ou ferramenta de verificação.
- A "tabela de pistas" citada pelo procedimento continua **inexistente** em `docs/automacao/ANALISE_HORARIA.md`
  (só a menção da linha 233); as áreas acima foram tomadas das seções D do catálogo, como nas horas anteriores.

## Confiança

- **Verificado:** `compare b8355fa2...28717263` devolve `status=ahead`, `behind_by 0`, `ahead_by **93**`, e
  o JSON traz as 93 posições. As 40 primeiras foram lidas com diff completo (arquivos, contagens e hunks);
  nenhum dos 40 hashes aparece em `docs/updates` de horas anteriores (conferência por hash, não por data).
- **Verificado:** os 26 PRs mesclados foram lidos por `pulls?state=closed&sort=updated`, filtrando
  `merged_at > 2026-11-28T17:12:17Z`; `#425` aparece com `+1.220/−3` porque o GitHub conta o PR inteiro
  (dois commits), e o commit squash na faixa tem `+946/−3` — a diferença é o commit de teste do exemplo.
- **NÃO VERIFICADO:** o diff dos 26 commits de merge (estão nas posições 41–93 da faixa, fora do teto). Para
  `#430`, `#432`, `#434` e `#435` isso significa que **não li o conteúdo**: a linha da tabela repete o que o
  PR declara no título e o tamanho que a API devolve.
- **NÃO VERIFICADO:** o efeito em runtime de qualquer commit. Nada foi compilado nem executado; os check
  harnesses (`examples/lanes`, `project_tuxbox/verify.py`) não rodaram aqui, e nenhum recibo de GPU acompanha
  os diffs desta hora.
- **NÃO VERIFICADO:** as afirmações numéricas dos próprios autores — `46a792d7` ("51 de 64 programas
  traduzem"), `c866add3` ("329.728 comparações, sem divergência"), `9a6925e2` ("45 s no RADV, 100–130 s no
  RTX 5090"). Foram lidas no corpo/README dos commits, não reproduzidas.
- **Deriva de leitura:** `0f2c5a43` e `e1e21c1a` têm data de commit `2026-11-28T08:00Z`/`08:07Z`, anteriores
  ao cursor, e aparecem no fim da lista porque o `compare` ordena por data de commit. Não estavam
  documentados em `docs/updates`; ficam documentados aqui e o cursor passa deles.
