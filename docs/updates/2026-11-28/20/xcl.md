# ivall/xcl — atualização de 2026-11-28 20:00

## Resumo

A `main` andou de `10d27297` para `765b2c5b` (merge `#3203`, "Merge nvidia-dev into main", 19:48:20Z):
**508 commits à frente do cursor**, dos quais o `compare` devolve 250. Esta hora documenta os **40
primeiros da faixa** (os mais antigos), como manda o teto; o cursor fica em `f0409021` e os outros 468
esperam o próximo ciclo. O conteúdo dos 40 é história de upstream de 24–25/11 entrando na árvore com a
data original preservada: cadeias de dispatch para compute direto dividido, orçamento de passos de laço
por dispatch, `s_getpc_b64` lendo os dados constantes depois do programa, dobra de dispatch acima de
65.535 grupos e a frente de páginas de GPU do `kernelx`. Na janela de PRs entraram **14 merges**, dez
deles no mesmo segundo (19:48:22Z–23Z).

## Commits novos (40 de 508)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `9e6a5208` | theaustinayers | README: say which compute loops the dispatch's share bounds | `README.md` +7/−4: acrescenta o bullet que diz que o laço de um programa de compute rodado por `Dispatch` termina depois da cota de passos do dispatch (1024–65.536 por thread) e que `XCL_DISPATCH_LOOP_BUDGET=0` deixa a cota da thread. |
| `8cbb0a64` | theaustinayers | Tests: guard both back edges of a loop in the loop-forest tests | +12/−3 em teste de floresta de laços: passa a exigir guarda nas **duas** arestas de retorno do mesmo laço, não em uma. |
| `543990a8` | theaustinayers | Tests: check that a direct loop's count of 0 ends the program | +22/−1: caso em que a contagem do laço direto é 0 e o programa da thread termina ali. |
| `eaffac2c` | theaustinayers | Tests: compile a compute program's HLSL loop counts with DXC | +17: compila com DXC o HLSL emitido com as contagens de laço. |
| `79fe6906` | theaustinayers | Merge `wm7/loops` (a compute loop's passes shrink with the dispatch) | Merge +618/−11 em 10 arquivos. O que entra: `loop_parents()` novo em `crates/xcl/src/gpu/dxil/cfg.rs` (laço imediatamente em volta de cada cabeçalho, por corpo de aresta de retorno e menor laço contenedor) e, no tradutor direto, uma contagem por laço escrita na entrada do programa e restaurada na cabeça do laço externo, a partir do mesmo io slot; laço que estoura termina a thread. Medição do autor no corpo: programa 4×4×4 despachado como 16×16×16 grupos com laço que nunca termina levava ~31 s numa GPU média — passava do tempo que o Windows dá antes de resetar o driver. `ExecuteIndirect`, forma compacta e forma per-lane ficam com a cota da thread. |
| `89f11059` | theaustinayers | Merge upstream main `06c9f55` (dispatch chains, list Reset #139) | Merge +1739/−89 em 17 arquivos. Entra o particionador novo `crates/xcl/src/gpu/dxil/module/split.rs` (1.076 linhas: corta a entrada de compute nas arestas de CFG; componente fortemente conexa é indivisível; cada aresta de corte ganha layout compacto de estado), o campo `Kernel::dispatch_chain` e `dispatch_piece_limit()` (`XCL_DIRECT_SPLIT_INSTRUCTIONS`, padrão 12.500), `Shader::dispatch_piece()`, e `crates/xcl/src/hle/d3d12x/dispatch_chain.rs` (PSO da primeira peça é o devolvido ao chamador; as outras e a forma inteira pertencem a ele). |
| `0f2fa3ee` | theaustinayers | Recompiler: keep split wave64 compute programs whole instead of chaining | `kernel.rs`: se o programa é um wave64 dividido que encontra a outra metade por contadores em grupo que a entrada zera (`Partner::Spin`), ele **não** é cortado em cadeia — uma peça posterior reiniciaria os contadores em zero enquanto o número corrente da troca conta desde o início do programa. Loga o tamanho e o total (4 primeiros + potências de dois). Teste `split.rs` deixa de exigir GPU wave32. |
| `52b3873c` | theaustinayers | D3D12.X: build a backlog build's chain pieces on its own worker | `pso_async.rs`: `build_is_backlog_only()` — worker de backlog cujo build ninguém espera mantém as peças na própria thread, porque ajudantes iriam para a fila dos builds que o bind espera, à frente deles (+33/−1). |
| `9663ff32` | theaustinayers | D3D12.X: a chain piece whose build panics fails instead of hanging its caller | +20/−1: `catch_unwind` em volta do job da peça; o resultado é sempre enviado (`0` = falha), senão o chamador esperaria para sempre. |
| `aec904f4` | theaustinayers | D3D12.X: bind dispatch chain pieces and the whole form past the list hook | +21/−7 em 4 arquivos: `record_dispatch_chain` passa a receber o `bind`; em lista adotada do título usa `list_x::set_compute_pipeline` em vez de `SetPipelineState`, para não virar o pipeline ligado da lista (e ganhar marcador DRED sem rótulo). Mesmo tratamento no `ExecuteIndirect`. |
| `8aa9ed2a` | theaustinayers | D3D12.X: hold the title while a split program's whole form is built in its call | +3: `pso_async::pc_call()` em volta da compilação de driver da forma inteira, na thread do título. |
| `8e6b5089` | theaustinayers | D3D12.X: log a huge dispatch chain pipeline the driver refuses | +11/−1: se `CreateComputePipelineState` falha e o DXIL passa do limiar `huge_pso_bytes()`, loga registro, bytes de DXIL, nome do cache de driver e ms gastos no driver. |
| `6c7bce1a` | theaustinayers | D3D12.X: cap the scratch chained dispatches hold together | +82/−7 em 2 arquivos: contador `SCRATCH_HELD` e teto do scratch que as cadeias seguram juntas; a linha de log passa a imprimir MiB retidos. |
| `094e43f3` | theaustinayers | D3D12.X: log the compute split counts only when they change | +6: `log_counts()` compara com o último `[u64;4]` e não escreve quando nada mudou (era chamado a cada 10 s em toda execução). |
| `182f8c23` | theaustinayers | D3D12.X: the interface probe releases what QueryInterface gave through its own vtable | +11/−2: `release_through_its_own_vtable()` lê o `Release` do vtable do próprio ponteiro devolvido por `QueryInterface`, em vez do vtable do objeto original. |
| `2e72554c` | theaustinayers | D3D12.X: a list submitted again waits for its previous submit | +120/−1 em `alloc_pool.rs` e `real.rs`: quando `note_resubmits` encontra lista ainda na GPU, `wait_for_previous_submits` espera antes de executar (`XCL_RESUBMIT_WAIT_MS`, 2.000; 0 volta ao comportamento antigo). Corpo: a PC não aceita lista de novo antes do fim da execução anterior (debug layer id 553), um título retail fazia isso ~1×/s no mundo e chegou a 128 vezes antes de remover o device com falha de memória de shader. |
| `6e2456bd` | theaustinayers | D3D12.X: a Dispatch past 65 535 groups a dimension is said, with the program | +10: aviso único (8 vezes) com as dimensões e o PSO de compute quando qualquer eixo passa de 65.535 (debug layer id 1296); um título retail despacha `82.606 × 1 × 1` por frame no mundo. |
| `4e318aa5` | theaustinayers | Merge `wm8/upmerge` (upstream `06c9f55`) | Merge +1979/−89 em 17 arquivos — mesma importação de `89f11059`, refeita na branch `world-main` junto do Reset #139. |
| `f2a7249e` | theaustinayers | D3D12.X: `XCL_TRACE_FORMATS` keeps the frame trace to draws into targets of those formats | +8 em `bind.rs`: lista de números de formato DXGI; sem o switch o comportamento não muda; a motivação no comentário é que os 160 primeiros kinds de um frame ocupado são passes iniciais e o alvo procurado nunca chegava a ser listado. |
| `6ee3743c` | grahamster2 | Recompiler: split wave64 groups of one console wave meet at a group barrier | +122/−10 em `emit.rs` e testes: `x64_spin_for(threads, env)` — grupo de **uma** wave64 encontra a outra metade em barreira de grupo; grupo de várias waves usa os contadores limitados; `XCL_WAVE64_SPIN=1` força contadores, `=0` mantém a barreira onde existe uma wave. |
| `794c6ae0` | theaustinayers | D3D12.X: the frame trace can start in the world and names what a copied T# samples | +123/−32 em 4 arquivos: `XCL_TRACE_AFTER_S` adia o rastro de kinds e acrescenta os argumentos de root (`root_args_summary`); `console_heap::named_by_index()` resolve o recurso PC que o índice do T# nomeia; `probe_gpu_content` passa a ler **todos** os mips do primeiro slice (`XCL_TRACE_PROBES`, padrão 4). |
| `b9215274` | theaustinayers | Merge upstream main `68a284a` (35 commits) | Merge +2887/−312 em 29 arquivos. Amostra do diff: `is_series_s()` passa a usar `parse_device_type` (aceita "lockhart"/"series s"/"xsx" em qualquer grafia); `compact.rs` ganha `Plan::inline` e `TABLE_WORDS` 8.192 fixo vira `TABLE_WORDS_WAVE32` = 12.288 em GPU que só roda wave de 32; e2e novo roda o título sob debug layer **com** `XCL_DRED=1` (#2298). |
| `6e4fef56` | theaustinayers | Merge `wm9/upmerge` (upstream `68a284a`) | Merge +2887/−312 em 29 arquivos: a mesma importação de `b9215274`, na branch `world-main`. |
| `41f1a85a` | MacieGx | Recompiler: loads through `s_getpc_b64` read the constant data after the program | +416/−40 em 12 arquivos. `Fssm::rodata()` devolve os blocos de dados constantes que seguem o programa; `CODE_ADDRESS_HI = 0xC0DE` marca endereço de código quando há mais de uma janela de memória, e `Lw::rodata_loads()` substitui os dwords lidos de um endereço de código pelos do bloco; `TRANSLATOR_VERSION` 10 → 11. Corpo: um tone-map LUT bake de título retail lia **zeros** nos coeficientes de spline e escrevia uma só cor em cada texel. |
| `3842807a` | bmjask | Shaders: isolate DXC compiler heaps for parallel AOT | +283/−9 em 5 arquivos: `windows-core` 0.62 entra, `IMalloc`/`IMalloc_Impl` passam a dar um heap por worker do DXC (antes os workers dividiam o heap do processo). |
| `fe650b66` | Tarosul | D3D12.X: dispatches of more than 65 535 groups in X are folded into Y | +529/−39 em 9 arquivos: `IO_GROUP_LIMIT` (slot 114, contagem de grupos do console em X, 0 = não dobrado) e `FOLD_X = 65_535`; o HLSL emitido calcula `gid.x + gid.y * 65.535` e devolve cedo nos grupos além de `n`. Corpo: os `72.512 × 1 × 1` de um título retail **travavam** a GPU despachados sem dobra. |
| `82daf31d` | Tarosul | gpu: a folded dispatch is unfolded in the direct translators too | +81/−18 em 3 arquivos: a mesma dobra aplicada no caminho direto (o primeiro commit só cobria o HLSL). |
| `005a4427` | NWProgramming00 | D3D12.X: sampled textures go without their top mips while video memory fills up | +468/−14 em 3 arquivos: sob pressão de VRAM a textura amostrada perde os mips de topo em vez de falhar. **Ressalva:** o mesmo título aparece revertido mais adiante na faixa (`81c0cff2`, `Revert "Merge upstream pull request #2385: D3D12.X: sampled textures go without their top mips…"`); não confirmei que as linhas acrescentadas aqui sejam exatamente as removidas ali — ver Confiança. |
| `68046733` | theaustinayers | Shaders: fall back to the process heap when a private DXC heap fails | +114/−27: se `IMalloc` privado não é criado, o worker usa o heap do processo em vez de não compilar. |
| `ca1e6ad6` | theaustinayers | D3D12.X: keep the fold's clamp off bundles and name the console's groups | +27/−15: a dobra de dispatch não se aplica a bundles, e o log passa a nomear os grupos do console. |
| `fc4481d9` | theaustinayers | Merge `wm10/shaders` (PR #2229 tabelas constantes após o programa; #1428 dobra de dispatch) | Merge +1031/−90 em 19 arquivos: traz `41f1a85a` e `fe650b66` juntos para `world-main`. |
| `60380a2c` | theaustinayers | Merge `wm10/dxc` (PR #688 heaps privados do DXC) | Merge +376/−15 em 5 arquivos: traz `3842807a`/`68046733`. |
| `6a8de1fa` | theaustinayers | D3D12.X: the frame trace says what a draw's depth-stencil view names | +25/−1 em 3 arquivos: a linha do rastro de frame passa a imprimir o que a DSV do draw nomeia. |
| `e13baaa2` | theaustinayers | kernelx: an address keeps the page the title mapped there last | +93/−5 em `kernelx.rs`: o mapa endereço→página guarda a **última** página mapeada pelo título naquele VA, em vez de uma entrada antiga. |
| `38a90af1` | theaustinayers | kernelx: decode the batches of the queue's `CopyPageMappingsBatchX` | +116 novos: decodifica os lotes de `CopyPageMappingsBatchX` (contagem e pares) em vez de tratar o buffer como lista única. |
| `f9abe064` | theaustinayers | kernelx: GPU-view pages record the physical page mapped into them | +402/−3: cada página de GPU view grava a página física mapeada nela. |
| `6580640a` | theaustinayers | D3D12.X: depth buffers with unordered access are kept with their DSVs | +395/−3 em 5 arquivos: depth buffer com UAV passa a ser retido junto das DSVs que o nomeiam. |
| `4f32a5ab` | theaustinayers | D3D12.X: a stencil UAV of a depth buffer can be a view of an R8 twin | +434/−17: UAV de stencil de um depth buffer vira view de um gêmeo `R8` quando o formato permite. |
| `519e712c` | theaustinayers | kernelx: a GPU-view page follows its physical page where it is kept | +189/−13: a página de GPU view acompanha a página física onde ela estiver guardada. |
| `f0409021` | theaustinayers | kernelx: the changed pages of a GPU view, and the views a write reaches | +202 novos: calcula as páginas alteradas de uma GPU view e as views que uma escrita alcança. |

## Pull requests abertos (5)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3202` | README: document `XCL_LAZY_PSO` | 4 linhas em `README.md`; o switch já existe em `pso_async.rs` (`lazy()` ligado a menos que o valor seja exatamente `"0"`). Sem mudança de runtime. | Não. Documentação. |
| `#3205` | Tests: sweep two-pass mesh shapes to pin a shape-dependent hang | `gpu_mesh_shape_sweep` em `recomp/tests.rs` (+99): varre formas de `MsInterface` (threads, vértices/primitivas até 256/256, linhas de saída acima dos 32 KB por grupo) e rasteriza pelo caminho real de duas passagens; a primeira forma que erra (hang vira erro pelo fence de 10 s) é reportada. Autor declara **não executado em GPU**. | Área de D-19 (forma split de geometry) e da classe de hang de mesh; não é o defeito. |
| `#3206` | D3D12.X: keep descriptor heap binding lists inline | +113/−36 em 4 arquivos: armazenamento inline de duas posições com queda para alocação; usado no dispatch de console, na reconstrução de heap nativo e nos argumentos crus. Endereça `#3204`; *draft* até validação Windows. | Não diretamente; toca o caminho de bind de heap de D-02. |
| `#3207` | Recompiler: add `mesh_poison` to test compressed depth/colour after a mesh pass | +352: `mesh_poison`/`PoisonReport` amarram `R8G8B8A8_UNORM` + `D32_FLOAT_S8X24_UINT`, escrevem para preparar a compressão de depth e correm as fases seguintes em submissões cercadas por fence, nomeando a que trava. | Área de D-24/`amdxc64`? Não: é a classe de remoção de device sem page fault. Sem linha no catálogo. |
| `#3208` | D3D12.X: add GPU-based validation behind `XCL_D3D12_GBV` | +42/−2: `ID3D12Debug1::SetEnableGPUBasedValidation(true)` uma vez por processo, antes do device, com as mensagens indo para `xcl.log` pelo callback existente. | Não; instrumento de diagnóstico para a mesma classe. |

## Pull requests mesclados (14)

Todos em `main`, entre 19:22:24Z e 19:48:23Z.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3195` | Shaders: bound history-backed launch preparation | `3af13ae3` | +129/−16 em `shaders.rs`, `milestone.rs`, README: teto para a preparação de pipelines vinda do histórico. |
| `#3196` | D3D12.X: identify exact graphics recipes in manifests | `c1215416` | +52/−14 em 6 arquivos (`gfx_records.rs`, `pso_manifest.rs`, `pso_async.rs`): receita gráfica identificada por chave exata no manifesto. |
| `#3197` | Shaders: prepare exact graphics history at launch | `e7aae15b` | +163/−24: prepara no arranque o histórico gráfico exato (não aproximado) por receita. |
| `#3198` | Shaders: report bounded preparation timing | `5b711248` | +71/−4: telemetria de tempo da preparação limitada. |
| `#541` | D3D12.X: a console MS in the AS slot is translated as the mesh shader it is | `fe6b1209` | +189/−13 em `real.rs`: um `MS` do console no slot de `AS` deixa de ser tratado como raiz e é traduzido como mesh shader. Corpo do merge diz que a branch carregava commits de orçamento de `#304` já presentes na árvore. |
| `#1329` | D3D12.X: the committed window gets a copy in video memory | `6a472144` | +363/−99 em 8 arquivos (`runner.rs`, `uma.rs`, `bind.rs`, `list_x.rs`, `real.rs`): a janela commitada ganha cópia em VRAM. |
| `#1803` | D3D12.X: shaders that index the heaps themselves get the heaps' addresses | `9c8ed7c2` | +81/−6 em 4 arquivos: endereços dos heaps em SGPRs de usuário depois dos argumentos de root. |
| `#1887` | D3D12.X: the console's DispatchMesh indirect argument (107) is a PC DispatchMesh | `e23b043b` | +34/−5 em `device_x.rs`: argumento indireto 107 traduzido como `DispatchMesh` da PC. |
| `#2542` | Recompiler: Return BVH misses for unmapped memory windows | `add86168` | +57/−4 em 4 arquivos: `lower_image.rs`/`emit.rs` respondem *miss* de BVH para janela de memória não mapeada. |
| `#2572` | Nvidia dev | `3f39671d` | +4/−2 em `sparse.rs`: tiles pedidos num submit são preenchidos dentro de **256 MB**, não 16 — com 16 MB um close-up de malha detalhada era desenhado com parte faltando. |
| `#2636` | D3D12.X: drop `CreatePlacedResourceX` alias table once logged and avoid hot-path formatting | `6e8bb25c` | +128/−9 em `device_x.rs`: tabela de aliases descartada depois do primeiro log; formatação sai do caminho quente. |
| `#2790` | D3D12.X: stencil views get a uint T# format, so shaders load them as integers | `7d6c62dc` | +121/−9 em `runner.rs`/`real.rs`: view de stencil recebe formato T# inteiro. |
| `#1911` | Recompiler: read a second atomic operand only where it is used | `f8de0bf4` | +80/−15 em `lower_mem.rs`/`lower_dxil.rs`: o segundo operando atômico só é lido onde é usado. |
| `#3203` | Merge nvidia-dev into main (makes `#2572` mergeable) | `765b2c5b` | +51.948/−8.343 em 102 arquivos: a leva inteira de `nvidia-dev` (inclui os merges acima e a frente de PSO/manifesto). Não revisei arquivo a arquivo — ver Confiança. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum hash de commit da janela casa com os 270 tokens de `catalogo/defeitos.csv`
  (verificado por prefixo de 7 caracteres contra 250 hashes de commit da faixa e contra os 14 hashes de
  merge que ficam fora desses 250). Nenhuma linha do catálogo é fechada por hash nesta hora.
- **Por área, como hipótese e não como fecho:** `41f1a85a` toca a leitura de dados constantes por
  `s_getpc_b64` — vizinho de **XCL D-01** (janela de memória UMA escolhida pelo dword alto), mas o
  commit trata endereço de **código**, não a escolha de janela; `fe650b66`/`82daf31d` (dobra de
  dispatch) e `2e72554c` (lista reenviada espera o submit anterior) ficam na área de **XCL D-20**
  (ordem entre o que escreve e o que lê argumentos indiretos), sem ser o defeito; `0f2fa3ee` e
  `6ee3743c` mexem na troca entre metades de wave64 dividido, área próxima de **XCL D-16** (máscara
  wave64 obsoleta reportada só na metade baixa), sem fechar.
- **Abre defeito novo?** Não identifiquei um no diff dos 40. Dois candidatos ficam registrados como
  observação, não como linha: (a) `005a4427` é revertido adiante na mesma faixa por `81c0cff2`, então
  o head pode não ter o efeito — se o revert não cobrir tudo, sobra o comportamento "sem mips de topo"
  sob pressão de VRAM; (b) a dobra de dispatch (`fe650b66`) depende de o programa ler o slot 114, e o
  caminho `ExecuteIndirect` fica de fora da dobra por construção.

## Confiança

- **Verificado por diff:** os 40 commits, um a um, por `repos/ivall/xcl/commits/<sha>` — arquivos,
  adições/remoções e hunks. As afirmações de mecanismo vêm dos hunks lidos (`loop_parents`,
  `split.rs`, `CODE_ADDRESS_HI`, `IO_GROUP_LIMIT`, `x64_spin_for`, `release_through_its_own_vtable`,
  `wait_for_previous_submits`, `rodata_loads`).
- **Verificado por `compare`:** `ahead 508`, `behind 0`, `status=ahead`; a listagem satura em 250
  commits, então **258 commits da faixa não foram lidos nesta execução** e ficam para os próximos
  ciclos (o cursor avança só até `f0409021`).
- **NÃO VERIFICADO:** o conteúdo de `005a4427` contra o revert `81c0cff2` (não comparei os dois
  diffs); o conteúdo de `#3203` arquivo a arquivo (102 arquivos, +51.948/−8.343 — li a mensagem e a
  lista de arquivos); os merges `89f11059`, `4e318aa5`, `6e4fef56`, `b9215274` foram lidos por amostra
  de hunk, não integralmente; nenhum dos cinco PRs abertos foi executado — todos os números de
  desempenho citados são do corpo do PR, não medidos aqui; `#3205`, `#3206`, `#3207` e `#3208` são
  *draft* e declaram, no próprio corpo, não ter rodado em GPU.
- **Datas:** 30 dos 40 commits têm data de 24–25/11 porque entraram por merge de upstream com a data
  original. A janela "desde o cursor" é de ordem de grafo, não de data — por isso a faixa parece velha.
