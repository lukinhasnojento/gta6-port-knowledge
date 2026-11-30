# ivall/xcl — atualização de 2026-11-30 02:00

## Resumo

Onze commits novos desde `53e85fb1`, todos chegados por **cinco merges entre 01:35:50Z e 01:38:17Z**
— dois merges fecham a hora anterior, a fila andou. As cinco PRs são consertos: um scanner de
containers sem decodificação completa, o `XGameSave` que devolvia erro para container sem dados, BVH
vazia/raio NaN, `MAXIMUM_ALLOWED` na VFS e a dominância do prólogo compacto no tradutor direto.
Dezesseis PRs abertas acima do cursor `#3471`, catorze delas criadas nesta janela.

## Commits novos (11)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `3c325a90` | TG0000 | Shaders: console containers are walked without decoding instructions | Cria `gpu/rdna2_scan.rs` (244 linhas): `step()` devolve op, tamanho e variante sem construir um `Decoded` inteiro. `xbox.rs` passa `is_data_block`, `split_segments` e `branch_targets` a usá-lo; `branch_targets` cai para a decodificação completa quando vê `s_setpc_b64` logo após um `s_getpc_b64` (far jump). `InstCounts` conta por índice de instrução e variante e resolve o nome uma vez por mnemônico no `flush` (`rdna2::mnemonic_of`). `is_src_type`/`is_valu32`/`is_valu` viram `pub(super)` e o módulo entra em `TRANSLATOR_SOURCES` no `build.rs` (revisão de glue do tradutor). |
| `e41e1054` | emirduran707 | XGameSave: GetContainerInfo of a container with no saved data succeeds | Remove a constante `E_GS_CONTAINER_NOT_FOUND`. `blobs_of` vira `try_blobs_of` com `io::Result` e `NotFound` → lista vazia; `each_container` devolve `Result<usize, HRESULT>` e propaga `E_FAIL` em erro de I/O. `XGameSaveGetContainerInfo` passa a validar o comprimento do nome (`E_GS_INVALID_CONTAINER_NAME`) e devolve `S_OK` mesmo quando nenhum container foi encontrado; as duas `Enumerate*` deixam de engolir erro e devolvem o HRESULT. |
| `71c978c9` | b3IKK | D3D12.X: handle empty BVH in Bvh::bounds() and NaN rays in intersect_node() | `Bvh::bounds()` devolve `(+inf, -inf)` quando `root == INVALID`, em vez de ler o nó 16 de um buffer inexistente. Em `intersect_node`, um `t1`/`t2` NaN marca o filho inválido e sai do laço de eixos. Dois testes novos: `empty_bvh_bounds_does_not_panic` e `nan_ray_misses_all_boxes` (origem e direção NaN). |
| `c4d01319` | luckyteagirl | VFS: route MAXIMUM_ALLOWED opens through the overlay | `MAXIMUM_ALLOWED` (`0x0200_0000`) entra em `WRITE_ACCESS`, então uma abertura que só pede esse direito passa a ser servida pela cópia no overlay em vez de ir direto ao arquivo do jogo. Teste `maximum_allowed_open_uses_an_overlay_copy` confere que o original fica intocado. |
| `ee1efda6` | Krzysztof Kania | Recompiler: initialize static sampler handles before the entry branch | Em `dxil/lower_image.rs`, ao criar o handle de um sampler estático no bloco de init, liga `set_insert_before_term(true)` durante a emissão e restaura o valor anterior depois — um programa que termina a entrada física antes do primeiro uso (DispatchX) deixava o handle depois do terminador. |
| `43902aa2` | Krzysztof Kania | Recompiler: initialize compact register slots after their first value | `Init` passa a emitir o `store` do slot no bloco em que o valor é definido (`def_block(v)`, com `entry` como reserva), não no `entry`: a máscara EXEC de um `DispatchX` só existe no join do prólogo. `kernel.rs` ganha teste de GPU `gpu_compact_slots_use_the_dispatch_prologues_exec_mask`, com limites de thread 32 e 17. |
| `fa38bb88` | trustno1-coder | Merge pull request #1192 (gamesave) | Merge de `#1192`; o conteúdo é `e41e1054`, descrito acima. |
| `f0e7b794` | trustno1-coder | Merge pull request #3154 (compact compute prologue) | Merge de `#3154`; traz `ee1efda6` e `43902aa2`, descritos acima. |
| `34740467` | trustno1-coder | Merge pull request #2694 (vfs maximum allowed) | Merge de `#2694`; traz `c4d01319`. |
| `748d05c6` | trustno1-coder | Merge pull request #1082 (shader container scan) | Merge de `#1082`; traz `3c325a90`. |
| `9335bc0d` | trustno1-coder | Merge pull request #1322 (bvh empty bounds) | Merge de `#1322`; traz `71c978c9`. É o `head` atual. |

## Pull requests abertos (16)

Todas acima do cursor `#3471`. Catorze foram criadas nesta janela (23:15Z a 01:22Z).

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3487` | README: document XCL_COHERENT_HEAPS | Uma linha no README: heaps gráficos vão à janela coerente por padrão, `0` os mantém fora, `sparse`/`sparse:N` os põe em VRAM. Só documentação, conferida contra `kernelx.rs`. | Não |
| `#3486` | Recompiler: flat heap reads outside the windows take the null view | Com `XCL_HEAP_FLAT=1`, uma lane fora das janelas (ou sob guarda falsa) lia a memória da janela 0 no endereço que recebeu; passa a selecionar `MEM_NULL_LOAD`, como já fazem os acessores HLSL. Depende de `#3349`. | Não; vizinho de `#2626` (falha de GPU VA 0 no primeiro frame do mundo) |
| `#3485` | Scripts: mirror the testing feed into Discord from GitHub Actions | Move os posts do feed de testes de um bot local para Actions (`scripts/discord_mirror.py` + workflow), com estado em branch própria. 832 linhas, todas novas. | Não |
| `#3484` | Tests: account for deferred stand-in pipeline release | Só teste: captura a liberação adiada via `late_release` em vez de assumir liberação síncrona. É o teste que falha em `main` hoje. | Não |
| `#3483` | D3D12.X: log what title texture uploads were for every 1024 submits | Diagnóstico separado do `#3482`: uma linha a cada 1024 submits com texturas inteiras, páginas escritas por CPU, páginas remapeadas e remapeadas comparadas e descartadas, em contagem e MB. | Não |
| `#3482` | D3D12.X: compare the pages a mapping changed under a texture before upload | Páginas de 64 KiB trocadas por `CopyPageMappingsBatchX` subiam sem comparação (~4.400 texturas/1.024 submits no mundo, medido em amd-dev); passam a ser comparadas com o hash do último upload. Corrige de passagem um bug de `main`: `publish_download` mantinha hashes velhos, então uma página que voltasse a ter os bytes antigos era dada como igual. `XCL_TEXTURE_REMAP_COMPARE=0` desliga. | Não (é defeito novo, apontado pelo próprio autor, ainda sem entrada no catálogo) |
| `#3481` | D3D12.X: XCL_DEPTH_PLANE_NOW and XCL_TWIN_TRACE for depth twins in UAV | O switch e o trace que acompanham `#3480`, separados por exigência do CONTRIBUTING. | Não |
| `#3480` | D3D12.X: draws that test a depth buffer left in UAV get its twin first | Draft: um draw que testa contra um depth buffer ainda em `UNORDERED_ACCESS` lia o plano de antes das escritas dos shaders; a lista passa a seguir qual lado foi escrito por último e copia antes do trabalho. Adaptação do `0e68d606` do amd-dev. | Não; relacionado ao sintoma "espelho mostra o céu" |
| `#3479` | Recompiler: XCL_DIRECT_COMPACT_MIN=<n> takes big compute programs compact | Switch (desligado por padrão) que força a forma compacta a partir de n instruções; no amd-dev o programa de shadow-mask cai de 95,6 para 24,7 ms por dispatch numa RX 9070 XT. | Não |
| `#3478` | Recompiler: direct compute LDS is the block the program declares | O bloco de LDS do compute direto passa a ser o que o `COMPUTE_PGM_RSRC2` declara (mais as palavras do tradutor), em vez dos 8.192 dwords fixos; 491 de 497 programas com LDS encolhem. `XCL_DECLARED_LDS=0` volta ao layout antigo. | Não |
| `#3477` | D3D12.X: a look finds the blocks new to the watched ranges by their change | `new_blocks` compara as faixas ordenadas com as da última olhada em vez de reconstruir um conjunto dos ~1.800 blocos de 2 MiB a cada mudança, com `HOT` tomado. Port de `5ff2b663` do amd-dev. | Não |
| `#3476` | D3D12.X: mapped ranges asked again at the same generation need no lock | Cacheia a última resposta de `mapped_ranges` com a geração (`MAPPED_GEN`) e a devolve sem tomar `STATE` enquanto a geração não muda. Port de `707123ad`. | Não |
| `#3475` | Recompiler: compact block-PC table reads one word, and words() counts it | Pilha sobre `#3473`: `Plan::words()` passa a contar a tabela de PC e as de literal, o que o limite `MAX_TABLE_WORDS` conferia sem elas; a tabela de PC ganha a leitura de uma palavra. | Não |
| `#3474` | Tests: the stand-in race test keeps the let-go pipeline on its thread | Só teste: `concurrent_shell_miss_reuses_winner_and_releases_loser_pipeline` falhava 15 de 15 em `main` porque o pipeline é liberado por `late_release`; o teste passa a capturar `LET_GO`. Runtime não muda. | Não |
| `#3473` | Recompiler: compact literal indices are read from one table word on AMD | Um índice de literal podia atravessar duas palavras e o driver AMD devolvia 0 (lido como 10045 no teste); a largura do índice vira potência de dois e a leitura é de uma palavra. Reproduzido em iGPU RDNA2. | Não |
| `#3472` | Tests: recording-memory tests leave no fake allocator backing behind | Só teste, pelo autor: os testes de memória de gravação deixam de deixar um alocador falso para trás. Corpo não lido nesta execução (só o título). | Não |

## Pull requests mescladas (5)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#1192` | XGameSave: GetContainerInfo of a container with no saved data succeeds | `fa38bb88` (01:35:49Z) | `e41e1054`: o `E_GS_CONTAINER_NOT_FOUND` some, container inexistente devolve `S_OK` sem chamar o callback, erro de I/O passa a propagar em vez de virar lista vazia. Bate com o que a PR prometia. |
| `#3154` | Recompiler: preserve compute prologue dominance in direct DXIL | `f0e7b794` (01:36:03Z) | Dois commits, `ee1efda6` (handle de sampler estático antes do terminador da entrada) e `43902aa2` (slot compacto inicializado no bloco do primeiro valor, para ver a máscara EXEC do `DispatchX`). O teste de GPU cobre limite de thread 32 e 17 — 17 é o caso em que a máscara antiga sobrescrevia sentinelas. |
| `#2694` | VFS: route MAXIMUM_ALLOWED opens through the overlay | `34740467` (01:36:17Z) | `c4d01319`: `MAXIMUM_ALLOWED` incluído em `WRITE_ACCESS`; a primeira abertura de um arquivo do título com esse direito cria a cópia no overlay. |
| `#1082` | Shaders: console containers are walked without decoding instructions | `748d05c6` (01:37:22Z) | `3c325a90`: scanner leve novo, usado por `is_data_block`, `split_segments` e `branch_targets`, com recuo para decodificação completa em far jump. O censo de instruções deixa de pagar a construção de nomes por instrução. |
| `#1322` | D3D12.X: handle empty BVH in Bvh::bounds() and NaN rays in intersect_node() | `9335bc0d` (01:38:15Z) | `71c978c9`: BVH vazia devolve caixa infinita-vazia sem panico; raio NaN não acerta nenhuma caixa. |

## Cruzamento com o catálogo

- **Nenhum dos 11 hashes está em `catalogo/defeitos.csv`** (conferência hash a hash). Nenhuma das
  entradas do `XCL` (D-01 a D-24) é reaberta ou corrigida por estes commits: D-20/D-21
  (`ExecuteIndirect` com root signature errada) e D-24 (`getDimensions` → `textureLoad` em
  `Texture2DMS`) não são tocadas; `bvh.rs`, `vfs.rs` e `gamesave.rs` não aparecem no catálogo.
- **Abre defeito novo?** `#3482` (aberto, não mesclado) descreve um bug de `main` que ainda não tem
  entrada: `publish_download` limpa `gpu_written` mas mantém os hashes de página do upload anterior,
  então uma página que volte a conter os bytes velhos é dada como igual e a textura do PC fica com os
  texels da GPU. Não é hash mesclado — é afirmação do autor, não verificada por mim no código.
- `#3482`, `#3480` e `#3486` citam bugs relatados em amd-dev/`#2626`; nenhum deles está no catálogo
  deste repositório.

## Confiança

**Verificado.** Os 6 commits de conteúdo foram lidos no diff completo, num clone parcial
(`--filter=blob:none`) de `ivall/xcl` em `9335bc0d`; os 5 merges tiveram o pai e o conteúdo conferidos
(`git show` de cada um, e o mapeamento merge → commit de ramo pelos pais). `ahead_by` e
`total_commits` do `compare` concordam (11). Os 5 `merge_commit_sha` devolvidos pela API REST são
exatamente os merges do `compare`. Nenhum desses 11 hashes aparece em `docs/updates` anterior —
conferido por busca.

**Não verificado.** (1) Não rodei nada: nem `cargo test`, nem GPU, nem o título. O que afirmo sobre
efeito é o que o diff faz, não o que ele mede — os números de teste e de smoke que aparecem nas PRs
citadas são dos autores, e estão marcados como tal quando aparecem. (2) O corpo de `#3472` não foi
lido; a linha dela na tabela vem do título. (3) Os 15 outros corpos de PR foram lidos truncados em
~420 caracteres; "Proposta" é o que está nesse trecho, não o corpo inteiro. (4) A dívida antiga de 449
commits (23/11 a 28/11) que o estado registra continua sem medição — o `compare` de hoje não a
alcança; os 6 commits de ramo desta janela têm data de 24/11 a 28/11 e são novos no `main`, mas não
posso afirmar que sejam parte daquela dívida nem que não sejam.
