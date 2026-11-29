# Marvisak/VIctory — atualização de 2026-11-29 18:00

## Resumo

Zero commits desde `63bcca43` (`compare` devolve `identical`). A fila deste repositório é de pull requests:
**46 abertas** acima do cursor `#3787`, de `#3788` a `#3853`, e **nenhuma mesclada** desde o `last_run` de
27/11T13:20Z. Quinze delas tiveram corpo, tamanho e arquivos lidos por API nesta execução e vão com o que
propõem; as outras 31 entram só com o que o título e o ramo declaram — e estão marcadas assim. Nenhum hash
do catálogo na janela.

## Commits novos (0)

`gh api repos/Marvisak/VIctory/compare/63bcca43...main` devolve `status=identical`, `ahead_by=0`. O head
continua `63bcca43c6a00a758510398fa43096ce7e4f7df0`.

## Pull requests abertos (46)

Todas acima do cursor `#3787`. "Corpo lido" = `repos/Marvisak/VIctory/pulls/<n>` consultado; sem essa
marca, só metadados (título, ramo, data de criação).

| # | Ramo | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|---|
| `#3788` | `codex2/shader-host-readiness` | Shaders: explain D3D12 pipeline preflight failures | Só metadados. | Não avaliado |
| `#3789` | `codex2/warm-traversal-errors` | CLI: report incomplete shader-cache warm-up scans | Só metadados. | Não avaliado |
| `#3791` | `codex2/dxil-reuse-plan` | Shaders: reuse the DXIL emit plan when collecting shader flags | Só metadados. | Não avaliado |
| `#3792` | `codex2/dxil-int64-usage` | Shaders: stop scanning for integer-width usage once resolved | Só metadados. | Não avaliado |
| `#3793` | `import/pr-fixes` | Import/pr fixes | Só metadados; é o único de ramo `import/`. | Não avaliado |
| `#3794` | `codex2/xma-complex-pairs` | Formats: keep each XMA FFT point together | Só metadados. Área: decodificador XMA. | Não avaliado |
| `#3796` | `codex2/identical-select-operands` | Shaders: omit DXIL selects with identical values | Só metadados. | Não avaliado |
| `#3797` | `codex2/shader-lower-test-module` | Shaders: move lowerer unit tests to their own file | Só metadados; parece só movimentação de teste. | Não avaliado |
| `#3798` | `codex2/warm-cache-refusal-reasons` | CLI: group shader cache refusals by reason | Só metadados. | Não avaliado |
| `#3801` | `codex2/warm-cache-size-enumeration` | CLI: avoid per-file path allocation when measuring shader cache size | Só metadados. | Não avaliado |
| `#3803` | `fix/f16-directed-conversion` | Shaders: honor directed rounding in v_cvt_f16_f32 | Só metadados; ramo `fix/`. | Não avaliado |
| `#3804` | `codex2/f16-multiply-directed` | Shaders: honor directed rounding in v_mul_f16 | Só metadados. | Não avaliado |
| `#3805` | `fix/16bit-int-stage-io` | Shaders: widen and pack 16-bit integer stage IO without f16 conversion | Só metadados; ramo `fix/`. | Não avaliado |
| `#3806` | `fix/bvh-guard-invalid-and-branch-type` | Shaders: guard BVH node loads and split box/triangle intersection by node type | Só metadados; ramo `fix/`. | Não avaliado |
| `#3807` | `fix/i16-f16-directed-rounding` | Shaders: honor directed rounding in integer-to-FP16 conversions | Só metadados; ramo `fix/`. | Não avaliado |
| `#3811` | `codex2/packed-multiply-directed` | Shaders: honor directed rounding in v_pk_mul_f16 | Só metadados. | Não avaliado |
| `#3813` | `codex2/packed-lowering-fixed-reads` | Shaders: keep packed operands and results in fixed arrays | Corpo lido: o lowering empacotado guarda os dois ou três operandos por metade e os dois resultados em arrays fixos, lendo na ordem existente. Sete comparações alternadas de release no Windows: nove shaders packed (multiply, FMA, mistos) deram **DXIL byte-idêntico** e passaram o validador da Microsoft; o alocador de contagem mediu três alocações e 96 bytes pedidos a menos por instrução empacotada nas 63 comparações; em 512 instruções o shader misto caiu de 16.968 para 15.432 alocações. +29/−23 em 1 arquivo. | Não. Desempenho do emissor. |
| `#3815` | `mods-folder` | A mods folder: load every DLL in %LOCALAPPDATA%\victory\mods before the title runs | Só metadados. Mesmo tema do `#1892` já mesclado no `VIctory-NVIDIA` (`4aef7607`, 05:29Z). | Não avaliado |
| `#3817` | `loader/engine-knobs` | Loader: opt-in switches for the title's LOD, small-object cull, vehicle LOD and shadow settings | Só metadados. | Não avaliado |
| `#3818` | `test/sparse-bvh-directory-boundary` | Tests: cover sparse BVH reads and BC7 and 3D texture copies | Só metadados. | Não avaliado |
| `#3819` | `cli/hardware-settings-report` | CLI: report the selected adapter, memory budgets and launch settings | Só metadados. | Não avaliado |
| `#3820` | `docs/contribution-compliance-interoperability` | docs: add contribution, compliance, and interoperability guidance | Só metadados; só documentação. | Não avaliado |
| `#3822` | `atomic/per-half-aggregated` | Shaders: a divergent aggregated atomic aggregates per host half in wave64 emulation | Corpo lido: empilhada em `#189` (base `3e39e34`), os **dois últimos commits** são a mudança. Sob `Wave64Mode::Emulate`, ballot de 64 lanes em fluxo divergente é recusado, o que também pega o idioma de *append* do compilador de console (eleger a primeira lane ativa com `s_ff1_i32_b64`, contar com `s_bcnt1_i32_b64`, um `buffer_atomic_add` da lane eleita, depois broadcast da base para cada lane somar seu posto) — forma de vários dos programas de mundo mais pesados que caíam. Passa a deixar cada metade hospedeira ballotar só as próprias lanes quando isso não muda o resultado. +5.274/−609 em 19 arquivos (a maior parte é o ramo base). | Não. Lacuna de emulação wave64. |
| `#3823` | `shaders/joined-masks-in-pair-meetings` | Shaders: with pair meetings, a lane mask joined with a number is exchanged where the mask is written (on #3683) | Só metadados; empilhada em `#3683`. | Não avaliado |
| `#3824` | `shaders/half-sums-in-pair-meetings` | Shaders: with pair meetings, a 16-bit wave sum goes on in the block after each exchange of the halves (on #3683) | Só metadados; empilhada em `#3683`. | Não avaliado |
| `#3826` | `perf/pack-b32-f16-bfi` | Shaders: pack f16 halves with one Bfi (v_pack_b32_f16, v_cvt_pkrtz_f16_f32) | Só metadados; mesma família dos `#3828`/`#3829`/`#3843`. | Não avaliado |
| `#3827` | `shaders/scc-past-an-exec-branch` | Shaders: the SCC of an EXEC write is known past the branch on that EXEC | Corpo lido: um commit sobre a `main`. Os quatro `bvh_skinning:CSComputeSkinningPedBlendShapes*` param com "a lane mask read as data": depois de um laço waterfall o compilador emite `s_mov_b32 exec_lo, s3` / `s_cselect_b32 s3, exec_lo, 0` / `s_or_b32 s3, vcc_lo, s3` / `v_cndmask_b32 v8, v8, 0xffff, s3`, com o SCC de um `s_andn2_wrexec_b32` como átomo uniforme. O diff torna esse SCC constante: `s_*_saveexec`/`s_*_wrexec` deixam `SCC = (EXEC != 0)` e o `s_cbranch_execz`/`execnz` atrás deles ramifica no mesmo EXEC, então a aresta tomada com EXEC = 0 tem SCC limpo (saída do laço) e a outra o tem setado. +167/−0 em 3 arquivos. | Não por hash; a classe (máscara de lane lida como dado) já apareceu no acervo em `xcl` e `TuxBox`. |
| `#3828` | `perf/half-write-bfi` | Shaders: insert 16-bit results into their half with one Bfi | Só metadados. | Não avaliado |
| `#3829` | `fix/lds-d16-bfi` | Shaders: insert LDS d16 reads into their half with one Bfi | Só metadados; ramo `fix/`. | Não avaliado |
| `#3830` | `shaders/descriptor-words-in-mask-joins` | Shaders: in the console flow, a lane-mask join takes no lane from an edge that brings a descriptor's address or format (on #439) | Corpo lido: empilhada em `#439` (fluxo de console em metades), sem depender de `#3683`. Dez programas `rtdirectionalshadows:CS_RTShadowTrace32HQ*` (wave32) leem uma lane nomeada sob os branches das próprias lanes, caem no fluxo de console em todo host e param com "a descriptor's address or format read as data" — nada neles lê endereço de descritor; o compilador de console reusa um registrador (`s16` recebe `s_load_dwordx8` de um descritor e depois `v_cmp_ne_u32`). O diff impede que a junção de máscara de lane tome lane de uma aresta que traz endereço ou formato de descritor. +5.028/−1.465 em 28 arquivos. | Não por hash. Área: fluxo de console/wave32. |
| `#3831` | `perf/descriptor-view-registry` | GPU: inline CBV/placed records, wait-free ShapeArena, and RwLock ViewMap | Só metadados. | Não avaliado |
| `#3832` | `perf/host-heap-sharded-kept-and-batch-release` | GPU: RwLock SHADER_HEAPS, shard HostHeap::kept, and batch dynamic slot release | Só metadados. | Não avaliado |
| `#3833` | `feat/gameinput-record-replay` | HLE: timed GameInput recording and replay (VICTORY_INPUT_RECORD / VICTORY_INPUT_REPLAY) | Só metadados. O `VIctory-NVIDIA` já tem o equivalente (`#3833` é citado pelo `#3847` como base de um A/B). | Não avaliado |
| `#3834` | `fix/vs-16bit-inputs-1512` | Shaders: 16-bit vertex inputs are unpacked into the low half (revives #1519, fixes #1512) | Corpo lido: `Lower::load_input` recusava **qualquer** entrada de vértice com `half` na assinatura ("a 16-bit input is not supported"), então todo vertex shader que lia atributo de 16 bits falhava. A carga de 32 bits do host passa a ser estreitada para a forma do console (float16 por `legacyF32ToF16`, inteiro por `& 0xffff`), uma vez que o console deixa o valor na metade baixa do VGPR. Fetch empacotado (dois valores por dword) segue recusado. Crédito a `1bb2d44a` de @Bloh09, rebaseado sobre `63bcca4`. +135/−6 em 3 arquivos, com `vertex_input_tests.rs` novo (80 linhas). | Não por hash; fecha a issue `#1512` e retoma o `#1519`. |
| `#3835` | `main` | Fix divide-by-zero crash when FidelityFX returns 0 jitter phase count | Corpo lido: `out_phase_count` de `ffxQuery` (`GET_JITTER_PHASE_COUNT`, `0x1_0003`) passa a ter mínimo **1** quando a DLL do host devolve `0` ou negativo, evitando divisão inteira por zero (`0xc0000094`) no título. +24/−1 em `crates/victory-hle/src/modules/fidelityfx.rs`. | Não por hash; defeito declarado na issue `#3800`. |
| `#3837` | `dogan-hizlan-patch-1` | Fallback to standard root signature flags when directly-indexed flags (0xc00/0xc01) are refused | Corpo lido: se o runtime D3D12 do host recusa `CBV_SRV_UAV_HEAP_DIRECTLY_INDEXED`/`SAMPLER_HEAP_DIRECTLY_INDEXED` com `E_INVALIDARG` (hosts limitados a Shader Model 6.5), a criação refaz a root sem esses bits em vez de falhar; o corpo diz que isso evita dezenas de milhares de pipelines pulados. +62/−32 em `pipeline/host.rs` e `fidelityfx.rs`. | Não por hash; defeito declarado na issue `#3696`. |
| `#3839` | `pr/githooks-executable` | Hooks: track .githooks/pre-commit as executable so the policy hook runs | Só metadados. | Não avaliado |
| `#3840` | `shader/lane-mask-as-data` | Shaders: materialize lane-mask SCC as data | Só metadados; mesma família do `#3827`. | Não avaliado |
| `#3841` | `gpu/derived-pipeline-state` | GPU: CreateDerivedPipelineStateX patches stream state | Corpo lido: liga o slot 55 da vtable do device (`0x1b8`) a `CreateDerivedPipelineStateX`, implementando o formato de derivação observado nos títulos: registros de `0x14c` bytes, primeiro dword é o tipo de parte e o payload vem em `+4`; partes 0–3 reusam os layouts de depth-stencil, rasterizer, blend e sample-mask do stream; parte 5 não é modelada e é ignorada; parte desconhecida falha; contagem limitada a 64 como guarda de entrada corrompida. Clona o estado gráfico da base (re-possuindo nomes de semântica de input), aplica os patches e devolve um pipeline completo que compartilha os contêineres de shader e serve de base. O ponteiro de saída é zerado **antes** da validação, então toda falha deixa pipeline nulo. +416/−6 em 4 arquivos. | Não. Área: device/PSS. |
| `#3843` | `fix/d16-format-load-bfi` | Shaders: pack d16 buffer format loads with one Bfi | Corpo lido: `buffer_load_format_d16_*` (view tipada) e `tbuffer_load_format_d16_*` (view crua com formato) passam a empacotar cada par de canais de 16 bits no dword com **um** `Bfi` (`dx.op.quaternary.i32` 53, largura 16, offset 16) em vez de mascarar, deslocar e `Or`; como `Bfi` só usa os 16 bits baixos dos dois operandos, canal inteiro perde o `And 0xFFFF` dentro do par, e o último canal ímpar mantém a máscara. Medição do próprio corpo com shader sintético (`tbuffer_load_format_d16_xy`, instruções DXIL): `16_16_FLOAT` 29→28, `16_16_UINT` 23→20. +76/−22 em `bitcode.rs` e `lower.rs`. | Não. Área: emissor DXIL. |
| `#3845` | `perf/xmem-same-page-remap` | HLE: mapping the pages a range already shows changes nothing | Corpo lido: `XMemMapPhysicalPages` retorna na hora quando todo endereço da faixa já mostra a página pedida, e o `…Scatter` herda o atalho. Antes, remapear a mesma página custava `UnmapViewOfFile2`, split de `VirtualFree`, `MapViewOfFile3` e um commit por chamada, **cortava** uma view de várias páginas em views de uma página (mais views depois) e chamava `victory_gpu::title_memory_remapped`, fazendo o lado da GPU tratar a faixa como memória nova e parar de guardá-la, sem nada ter mudado. Páginas desconhecidas, `pages` nulo (unmap) e `n == 0` seguem o caminho antigo. +74/−4. Ideia creditada a `crossducking/RAZDA4A-XEN` (GPL-3.0). | Não. Área: XMem. |
| `#3847` | `tools/frames` | xtask: frames, a run's frame time from its log and an A/B of runs | Corpo lido: `cargo xtask frames <log>...` lê o relatório de quadro que o host já grava a cada cinco segundos (`X fps, Y ms/frame (… preparing …; … on the GPU …), N draws/frame, dropped …`), com ou sem códigos de cor e inclusive log do PowerShell em UTF-16; pula os primeiros relatórios (`--skip`, padrão 2: carregamento e criação de pipeline) e imprime uma linha Markdown por log (média, mediana e pior ms/quadro, fps, preparing, GPU, draws e dropped por quadro) mais a média de cada execução contra a do primeiro log. +270/−0 em 2 arquivos. | Não. Ferramenta de medição. |
| `#3848` | `gpu/memory-lifecycle` | GPU: retire regenerable memory under pressure | Corpo lido: textura de host passa a ser **evictável** quando o conteúdo pode ser reconstruído, em vez de excluir toda textura cujas flags a fazem gravável pela GPU — a que nunca foi escrita no host começa vazia/valor de clear ou pode ser reenviada da memória do título, e a que só existe no host continua presa. Escritas de render-target, depth, clear e UAV passam a ser marcadas na submissão que as faz. A pressão considera orçamento de VRAM local **e** commit do sistema, despejando a reconstruível menos recentemente usada primeiro, com carência para cópias ainda seguradas por lista cuja marca não pousou; janelas soltas de shadow ganham ciclo de vida por carimbo de quadro (300 quadros ociosos). +473/−91 em 8 arquivos. | Não. Área: residência/memória (parente de D-17 no catálogo, sem hash). |
| `#3850` | `pr/marked-equal-race` | GPU: preserve title dirty marks after equal marked-page reads | Corpo lido: uma página marcada pode comparar igual ao snapshot do título e uma thread do título sujá-la imediatamente depois; chamar `Tracked::taken` nesse caso limpa a marca nova e o próximo `Shadow::update` deixa o byte do título velho na cópia do host. O diff retorna antes de reconhecer a página quando a comparação não pede escrita. Fixture determinístico escreve um byte logo depois da leitura e checa que a atualização seguinte o pega: contra a `main` a atualização copiava **zero** bytes, com o conserto copia a página e o byte casa; 10 de 10 testes da suíte de sombra. +34/−2. | Não. Classe de corrida em cópia de sombra. |
| `#3852` | `main` | GPU and Shader Test Improvements | Corpo lido: testes de GPU passam a verificar que continuam passando com o view heap limitado abaixo de `HEAP_VIEWS` e que cada thread roda o próprio hook de preparação de view; testes de shader verificam que `VICTORY_WARP=1` força WARP em toda checagem de device; o README documenta como rodar teste de shader depois de um fault de driver. +128/−58 em 6 arquivos. | Não. Só teste e documentação. |
| `#3853` | `perf/fork-optimizations` | Pipeline: deduplicate concurrent cache conversions with per-path gates | Corpo lido: porta do `VIctory-NVIDIA` a deduplicação Flight/Gates: cache miss com hash idêntico no mesmo processo compartilha **uma** conversão por registro de gate indexado pelo caminho canônico; só o primeiro miss converte e os seguintes adquirem o gate e reconferem a entrada publicada. O registro usa `Weak`, então drena quando não há voo vivo, e o lock nunca fica preso durante conversão ou I/O; `publish_staging` tolera corrida de rename no Windows. Cinco testes novos de concorrência, isolamento de chave e retry. +241/−8 em `crates/victory-pipeline/src/cache.rs`. | Não. Desempenho de carregamento de mundo. |

## Pull requests mesclados (0)

A página de PRs fechadas não tem nenhum `merged_at` posterior ao `last_run` de `2026-11-27T13:20:45Z` para
este repositório.

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum dos 46 títulos de PR cita hash do catálogo e nenhum commit existe na janela. O
  catálogo tem 27 entradas para `VIctory`, e a única cujo hash aparece na página de fechadas é `edf64e2`
  (D-01), de um merge muito anterior ao `last_run`.
- **Abre defeito novo?** Não avaliável por diff nesta execução: só 15 dos 46 PRs tiveram corpo lido e
  nenhum teve os arquivos baixados para leitura de patch. O que dá para afirmar é o que os corpos declaram,
  e três deles declaram fechar issue própria (`#1512` no `#3834`, `#3800` no `#3835`, `#3696` no `#3837`).

## Confiança

Verificado por API: `default_branch`, `compare 63bcca43...main` (`identical`), a página de 100 PRs
fechadas (nenhum merge na janela) e a lista de 100 abertas com os números, ramos e datas. Quinze PRs
tiveram `pulls/<n>` lido (corpo, `additions`/`deletions`/`changed_files`) e cinco tiveram `pulls/<n>/files`
lido (`#3853`, `#3843`, `#3834`, `#3837`, `#3835`) — nenhum patch foi lido linha a linha, então "o que
propõem" aqui é o que o corpo do PR declara, não o que o diff faz. As 31 restantes estão marcadas "só
metadados": o título é tudo o que se sabe. Não verificado: build, testes e qualquer execução.
