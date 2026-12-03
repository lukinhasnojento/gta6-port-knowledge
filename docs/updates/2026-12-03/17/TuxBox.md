# brcly/TuxBox — atualização de 2026-12-03 17:00

## Resumo

209 commits entre o cursor `f482572a` e o head `106120ca`, nenhum já documentado. Os 40 mais antigos
(2026-11-29T23:07Z a 2026-11-30T03:48Z) estão abaixo; o cursor avança até `d773bc1d`. A janela é o
**mutirão de higiene** do repositório — clippy, `unsafe` documentado, `TryFrom` no lugar de `as`,
`cargo fmt` e Miri no CI — e só quatro commits mudam comportamento: o espaço de contextos SHAPE do
Acphal, o `XAsyncBlock` do xgameruntime, a remoção do alocador global sob `cfg(test)` e os consertos
que o Miri encontrou. Nenhum merge commit: o repositório faz squash e o número do PR fica no fim da
mensagem.

## Commits novos (40 de 209)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `76e0c426` | Nick Stallman | d3d12 tests: stop handing out `&mut` slices through `&self` | Em testes de `d3d12`, os helpers que devolviam `&mut [T]` a partir de `&self` passam a devolver fatias imutáveis ou a receber `&mut self`, que é o que o borrow checker e o Miri aceitam. |
| `3011053c` | brcly | tree: apply clippy's machine-applicable fixes | Aplica as correções automáticas do clippy no workspace inteiro (majoritariamente `collapsible_if`: `if a { if b { … } }` → `if a && b { … }`), em ~90 arquivos. |
| `f26f207e` | brcly | tree: fix the clippy warnings its automatic fixes left | Conserta o que a aplicação automática deixou quebrado ou ainda avisando — mesmo padrão de colapso de `if`, agora à mão, em `tools/shader-compiler` e `runtime/`. |
| `93ee95e0` | brcly | ci: run clippy, with the project's allowances in `[workspace.lints]` | `.github/workflows/ci.yml` passa a rodar `cargo clippy … -D warnings` e as exceções ficam declaradas em `[workspace.lints]` no `Cargo.toml`, não em `#[allow]` espalhado. |
| `0ae2a8b0` | brcly | providers: name the invariant behind every bare unwrap | Cada `unwrap()` em código de produção de `providers` ganha comentário nomeando o invariante que o garante (ou vira `expect("…")`), para que a regra seguinte possa proibi-lo. |
| `46862524` | brcly | xshader: move to edition 2024 like the rest of the workspace | `tools/shader-compiler/Cargo.toml`: `edition = "2024"`, alinhando o crate com o resto do workspace. |
| `68353f90` | brcly | cargo: record why the release profile has no LTO | Quatro linhas de comentário em `Cargo.toml`: `lto = "fat"` com `codegen-units = 1` foi medido no benchmark Lanes (3 rodadas alternadas, 10 amostras) e toda leitura variou menos de 5%, por isso o perfil não liga LTO. |
| `ba17f52e` | brcly | xapu: say why every unsafe block is sound, and require it | `runtime/xapu` ganha `#![cfg_attr(not(test), deny(clippy::undocumented_unsafe_blocks))]` e um comentário `// SAFETY:` em cada bloco `unsafe` (comandos e DSP), mais `# Safety` nas funções unsafe. |
| `39fac216` | brcly | bvh, xmem-http, pipeline-prep, xg-layout-oracle: document every unsafe block | Mesmo tratamento em quatro crates: `deny(undocumented_unsafe_blocks)` e comentários de segurança em `runtime/bvh`, `runtime/xmem/http`, `tools/pipeline-prep` e `tools/xg-layout-oracle`. |
| `04cadc31` | brcly | gameinput: document every unsafe block | `runtime/gameinput`: `deny` no `lib.rs` e `// SAFETY:` nos callbacks (o título mantém `callback`/`context` válidos até desregistrar, que espera a chamada em curso) e nos `SetCursorPos` do pad de mouse. |
| `52724835` | brcly | xg: document every unsafe block and unsafe fn | `runtime/xg` (o computador de endereço de textura): `# Safety` em `allocate_computer`, `optimal_swizzle_mode`, `compute_texture_2d` e nos exports; `// SAFETY:` em cada `alloc`/deref. |
| `b9beca28` | brcly | xcrdapi: document every unsafe block and unsafe fn | `runtime/xcrdapi`: `# Safety` na ABI, em `capture`, `queue.rs` e `xcrd.rs`; dois `#[allow(clippy::too_many_arguments)]` são removidos de `xg` no mesmo commit porque o atributo estava no lugar errado em relação ao doc comment. |
| `69fa0262` | brcly | dxc: document every unsafe block and unsafe fn | `runtime/dxc`: `deny` no `lib.rs`, `# Safety` em `bindings.rs` e `continuations.rs`. |
| `e6998330` | brcly | xgameruntime: document every unsafe block and unsafe fn | `runtime/xgameruntime` (+595): seções `# Calling contract` nos módulos (`lib.rs`, `save.rs`, `services.rs`) e `# Safety` em `queue.rs`/`analytics.rs`; `probe.rs` documenta o `GetModuleHandleW(null)`. |
| `b808815a` | brcly | xmem: read and set the Win32 error code through two safe helpers | `runtime/xmem` ganha `last_error()`/`set_last_error()` em `lib.rs` e as ~20 chamadas diretas de `GetLastError`/`SetLastError` espalhadas por `heap.rs`, `pools.rs`, `physical_pages*`, `shared_pages.rs` e `virtual_memory.rs` passam a usá-las. |
| `fd6cfe5b` | brcly | xmem: document every unsafe block and unsafe fn | `runtime/xmem` (+439/−41): seção `# Memory contract` no `lib.rs` ("todo range que o xmem mapeia/commita/protege/descommita/libera é do título"), `# Safety` nas funções unsafe e `// SAFETY:` em cada bloco; dois testes passam a envolver as chamadas em `unsafe { … }` porque a função mudou de assinatura. |
| `77a24a32` | brcly | d3d12: document unsafe in the proxy core and the root modules | `runtime/d3d12`: `# Calling contract` em `proxy.rs`, `// SAFETY:` nos `__cpuid` (clwb/clzero/insertq/mwaitx), no `GlobalAlloc` de `heap_meter.rs`, no macro `slot!` e nos vetores de exceção de `survey.rs`/`present.rs`. |
| `d5ec88d2` | brcly | d3d12: document unsafe in twenty command modules | O mesmo em `runtime/d3d12/src/commands/**` (20 módulos): cada `unsafe` recebe `// SAFETY:` e cada `unsafe fn` recebe `# Safety`; `markers.rs` tem `decode_event` transformado em `unsafe fn` documentada. |
| `7150702d` | brcly | d3d12: document unsafe in allocation, compute, deferred and descriptor copies | Mais quatro módulos de `device/`; em `compute_split.rs` o `unsafe` desnecessário em `with_group_base` é removido em vez de documentado. |
| `931ea653` | brcly | d3d12: document unsafe in descriptor paging, features, fences, frame events and heaps | Idem para paginação de descritores, `features.rs` (`host_query` documenta o tamanho do record passado por cada chamador), fences, eventos de frame e heaps. |
| `619c52c2` | brcly | d3d12: document unsafe in heap imports, indirect, media, queries and placement | Idem para importação de heap, indirect, mídia, queries e placement (inclui `placement/guarded_copy.rs` e o `global_asm!`). |
| `e21367ac` | brcly | d3d12: document unsafe in queues, ray tracing, rectangles, reserved resources, state objects and stencil | Idem para filas, ray tracing, retângulos, recursos reservados, state objects e stencil. |
| `96132af2` | brcly | d3d12: document unsafe in BLAS helpers, PSO cache, views and the present window | Idem para BLAS, cache de PSO, views e janela de present. |
| `3878e274` | brcly | rust: require documented unsafe in every remaining crate | Estende o `deny(clippy::undocumented_unsafe_blocks)` aos crates restantes, fechando a regra no workspace. |
| `9acdc888` | brcly | Remove reference material from the projects TuxBox started from | Remove documentação de referência herdada dos projetos de origem (material de terceiros), que não era usada pelo código. |
| `3f7cce78` | brcly | Split `services.rs` and `memory_wait.rs` back under the line limit | Divide os dois arquivos que passaram do limite de linhas do projeto, sem mudança de comportamento. |
| `0dfc6500` | brcly | rust: say when every public Result function fails | Todo `pub fn -> Result` ganha `# Errors` dizendo em que casos falha (regra `rust-skills`), em todo o workspace. |
| `b39ffcb5` | brcly | rust: no unwrap in production code outside the files open PRs touch | Substitui `unwrap()` por `?`/`expect` documentado no código de produção, exceto nos arquivos que PRs abertas estão editando (para não conflitar). |
| `0bb6824d` | brcly | Use `TryFrom` for narrowing casts in xcrdapi, xg, xg-layout, xmem and the codec | Troca `as u32/u16/u8` que truncava por `u32::try_from(...)?` em cinco crates; onde o truncamento é intencional, fica explícito. |
| `48c8eb87` | brcly | Use `TryFrom` for narrowing casts in dxbc | Idem no parser de DXBC. |
| `0706c731` | brcly | Use `TryFrom` for narrowing casts in the shader compiler | Idem em `tools/shader-compiler` (inclui `hlsl/emitter/*` e `ray/*`). |
| `b5e4589a` | brcly | Use `TryFrom` for narrowing casts in d3d12 | Idem em `runtime/d3d12`. |
| `ef882850` | brcly | Deny unwrap and truncating casts in the crates that are clean | Liga `deny(clippy::unwrap_used)` e a regra de cast com perda nos crates que já estão limpos, para que a próxima ocorrência falhe no CI. |
| `70d7e137` | brcly | acphal: room for SHAPE contexts on top of a title's non-cached heap, so ProjectScarlett starts (#557) | **Muda comportamento.** `runtime/acphal`: o alocador de contextos SHAPE passa a reservar espaço **acima** do heap não-cacheado do título (em vez de assumir que todo o heap é do título), e o canal ACP deixa de ser simulado. É o conserto que faz o ProjectScarlett iniciar. Merge squash do PR `#557`. |
| `a33e0655` | brcly | d3d12: a SAFETY comment on every unsafe block, a `# Safety` section on every unsafe fn | Fecha a regra no `runtime/d3d12`: comentários que faltavam nos módulos de `device/` e `commands/`. |
| `b88e2d97` | brcly | No unwrap and no lossy `as` casts in production code, now denied in every crate | Estende o `deny` de `unwrap_used` e cast com perda a todos os crates; é a contrapartida de `b39ffcb5`/`ef882850`. |
| `58984617` | brcly | Follow the rest of the checkable rust-skills rules, and warn on them workspace-wide | Liga as demais regras verificáveis do `rust-skills` como warning no workspace, com as exceções em `[workspace.lints]`. |
| `7b264367` | brcly | xgameruntime: never touch an XAsyncBlock after its result is published | **Muda comportamento.** `queue.rs`/`services.rs`: o callback de conclusão deixa de ler o `XAsyncBlock` do título depois de publicar o resultado — o título pode liberar o bloco assim que recebe a conclusão. O tipo `Callback` e o `deliver` são reescritos para consumir o bloco antes da publicação; testes de `OutputDebugStringA` passam a ser ignorados sob Miri. |
| `82f73a52` | brcly | Miri in CI, safe and unsafe extern items, and doc links that resolve | `ci.yml` ganha job de Miri (`-Zmiri-permissive-provenance -Zmiri-disable-isolation`) e `cargo fmt --all --check`; `check.py` inclui a checagem de formatação; blocos `unsafe extern` passam a `unsafe` item a item; vários testes ganham `#[cfg_attr(miri, ignore = "…")]` com o motivo (Win32 que o Miri não emula). |
| `d773bc1d` | brcly | d3d12: run under Miri, and fix what it found | **Muda comportamento (teste).** O `#[global_allocator]` de `heap_meter.rs` fica sob `cfg(not(miri))`; `deferred.rs` troca `Box<[D3D12_INPUT_ELEMENT_DESC]>` por um `Vec` com lifetime explícito para o Miri aceitar a proveniência; `failures.rs` guarda `code.addr()` em vez do ponteiro; e ~40 testes recebem `#[cfg_attr(miri, ignore = "…")]`. |

## Pull requests abertos (15 acima do cursor)

Paginadas até 300; 20 abertas no total, 15 acima de `#563`.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| 567 | d3d12: report textures that ended while descriptors still name them | Relata textura liberada com descritor ainda apontando para ela | **Sim, por mecanismo** (classe de D-17: liberação de backing de descritor) |
| 569 | d3d12: bind inline ray scenes in queue order | Liga cenas de ray inline na ordem da fila | Não |
| 570 | d3d12: estimate shader progress in the overlay header | Estima o progresso de compilação no cabeçalho do overlay | Não |
| 621 | d3d12: hold the title watchdog off through waits and loads | Segura o watchdog do título durante esperas e cargas | **Sim, por mecanismo** (D-18 do catálogo menciona "o contorno que matou o watchdog") |
| 653 | d3d12: hold less memory on an integrated GPU | Segura menos memória em GPU integrada | Não |
| 655 | lanes: add a root SRV window scenario for the #389 fix | Cenário de janela de root SRV para o conserto do `#389` | Não |
| 665 | xmem tests: unmap only the mapped pages after the tile hold test | Desmapeia só o que foi mapeado no teste de tile hold | Não |
| 667 | d3d12: cache GPU tile spans apart from single pages (#666) | Cache de spans de tile separado das páginas simples | Não |
| 668 | d3d12: skip texture gather exclusivity when a batch copies nothing | Pula a exclusividade de gather quando o batch não copia nada | Não |
| 670 | xshader: don't branch on the lane around a ballot's operand | Reduz o branch por lane em volta do operando do ballot | Não |
| 671 | d3d12: keep a rewritten heap descriptor's recorded ray scene instead of refusing the batch | Mantém a cena de ray gravada no descritor reescrito | Não |
| 672 | d3d12: publish reserved images with their batch instead of on access | Publica imagens reservadas junto do batch | Não |
| 673 | bvh-layout: give instance records their entry in the scene's parent table | Entrada dos instance records na tabela pai da cena | Não |
| 674 | prep: key ProjectScarlett's linked pairs by the pixel program's current DXIL | Chave dos pares ligados pelo DXIL atual do programa de pixel | **Sim, por mecanismo** (classe de D-24: resolução de merge apagou lowering) |
| 675 | tests: link the running interpreter in the `GuestWatch` test | Linka o interpretador no teste `GuestWatch` | Não |

## Pull requests mescladas (81 na janela; 1 dentro dos 40 documentados)

O repositório faz **squash merge**: cada PR vira um commit de pai único com `(#N)` no fim da
mensagem. Dos 40 documentados, só `#557` caiu na faixa; as outras 80 são squash commits entre
2026-11-30T09:16Z e 2026-12-02T23:20Z, fora do teto desta execução.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| 557 | acphal: room for SHAPE contexts on top of a title's non-cached heap, so ProjectScarlett starts | `70d7e137` | O alocador de contextos SHAPE reserva acima do heap não-cacheado do título e o canal ACP deixa de ser simulado. Confere com o que o título do PR promete: o commit é squash e traz 1 arquivo de `acphal` mais o teste do caminho de alocação. |

## Cruzamento com o catálogo

- **Nenhum hash coincide.** Os 209 hashes da janela foram conferidos contra as 270 linhas de hash do
  catálogo (29 são do TuxBox): zero interseção.
- **D-17 (`TuxBox`), por mecanismo, em PR aberto `#567`.** D-17 é "liberação imediata do backing de
  descritor causa falha de MMU na GPU" (`98043df`). O PR relata textura encerrada com descritor vivo
  — a mesma condição, do lado do diagnóstico.
- **D-18 (`TuxBox`), por mecanismo, em PR aberto `#621`.** D-18 é "aliasing de textura posicionada
  derrubando a fila, e o contorno que matou o watchdog" (`524cd21`); o PR mantém o watchdog do título
  desligado durante esperas e cargas.
- **D-21 (`TuxBox`), por mecanismo, em `70d7e137`/`#557`?** Não: D-21 é "assinatura mesh/pixel
  incompatível derruba o draw" (`315b287`). O commit mexe em heap de Acphal, não em assinatura.
- **D-02/D-03 (`TuxBox`) não foram tocados:** nenhum commit da faixa mexe no otimizador do DXC nem na
  conversão DXIL→SPIR-V.
- **Abre defeito novo?** `7b264367` muda o ciclo de vida do `XAsyncBlock` e `d773bc1d` tira o
  alocador global de contagem sob Miri. Os dois são candidatos a regressão em produção se o contrato
  do SDK não for exatamente esse; **NAO VERIFICADO** por execução.

## Confiança

- **Verificado:** os 40 diffs lidos de `commits/{sha}`. Os hashes vêm do
  `compare f482572a...106120ca`. A identificação de squash merge vem da mensagem (`(#N)`) e bate com
  `pulls?state=closed` (81 PRs com `merged_at` na janela, e os títulos correspondentes existem na
  lista de PRs fechadas).
- **Divergência registrada:** a contagem de PRs mescladas (81) não bate com a de commits
  documentados com número de PR (1) por causa do teto de 40: os squash commits de `#525` em diante
  estão depois de `d773bc1d` e ficam para os próximos ciclos. Nenhuma linha foi inventada para
  cobrir a diferença.
- **Natureza da janela:** 36 dos 40 commits são mecânicos (clippy, `unsafe` documentado, `TryFrom`,
  formatação). Quem lê esta atualização deve saber que o avanço de comportamento real está em
  `70d7e137`, `7b264367`, `b808815a` e `d773bc1d`; o resto é redução de dívida que não altera o que
  o emulador faz.
- **Não verificado:** nenhum `cargo test`, nenhum Miri, nenhuma execução de título. O número "menos
  de 5%" do comentário de LTO em `68353f90` é do autor, não desta rotina.
