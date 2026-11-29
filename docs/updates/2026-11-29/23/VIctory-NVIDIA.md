# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 23:00

## Resumo

Segunda hora seguida com o cursor de commits **parado** em `c7ad22ab` (1.286 à frente, 250 posições no
JSON do `compare`, ~998 fora do alcance). Na janela entraram **23 commits** — 10 PRs mescladas em um
segundo (`22:54:42Z`–`22:54:43Z`) e três commits diretos —, quase todos no caminho de memória do
`victory-gpu`: write watch, shadow refresh, cópias pequenas e fila de remapeamento de descritor. **31 PRs
abertas** acima do cursor `#3336`, a maior leva por hora desde o começo da rotina.

## Commits novos (23)

`compare/716a0c99...41adb551` → `ahead_by: 23`, `behind_by: 0`. Ordem do mais antigo ao head. As dez PRs
mescladas às `22:54:42Z`–`22:54:43Z` entram como *merge commit* e o commit de ramo correspondente aparece
antes dele na lista (mesmo diff).

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `36c23d49` | OGShotz | Safe copy: copies under 1 KiB by SSE2 moves inside the fault range (VICTORY_SMALL_COPY, 1024; 0: rep movsb as before) | `victory-gpu/src/safecopy.rs` +65/−6: abaixo de 1 KiB a cópia segura deixa de ser um `rep movsb` e passa a movimentos SSE2 dentro da faixa que o handler de fault já cobre; `VICTORY_SMALL_COPY=0` volta ao caminho antigo. O comentário do módulo cita 35.000 chamadas por frame e 39 ms de kernel no thread de submissão |
| `f37bf099` | qlfu | perf(shadow): avoid redundant locks, wide_each allocs, and per-page dirty/counter churn in refresh hot path | `shadow.rs` +151/−53 e `watch.rs` +3: `take_dirty` agrupa runs sujos inteiros e de diferença num passo (teste `take_batches_dirty_runs_for_whole_and_diff_paths`), tira alocações de `wide_each` e o churn de contador por página; `parts_written` devolve vazio sem tocar o journal quando não há páginas |
| `abf4fe07` | wrq2007 | Parallelize many small submission-owned copy runs | `host/send.rs` +42/−3: `parallel_copy_work()` passa a paralelizar também quando há **muitos runs pequenos** — `PARALLEL_COPY_MIN_RUNS = 64` e `PARALLEL_COPY_SMALL_BYTES = COPY_TASK_BYTES + 1` (128 KiB + 1), além do critério antigo de 256 KiB totais |
| `2fe2d4cc` | nidea1 | gpu: compact unpublished RemapQueue bursts and advance cursor on empty refreshes | `descriptor/host.rs` +123/−8: `RemapQueue::record` funde faixas não publicadas sobrepostas ou encostadas e, com a fila cheia, **compacta o sufixo não publicado** antes de descartar histórico publicado; refresh vazio avança o cursor |
| `5c604fec` | qlfu | perf(watch): single-pass ask_once with hoisted OWNED/tell_watch and KEPT fast-path skips | `watch.rs` +148/−10: `owned_in()`/`owned_snapshot()` permitem uma passada só com a lista de donos fotografada, em vez de religar `OWNED` por range; pula o caminho rápido de `KEPT` |
| `789d1ed0` | Nosheboo | gpu(watch): replace QPC spin loop in opening fault wait with bounded fast spin and yield | `watch.rs` +131/−30: a espera de abertura de bloco deixa de girar em `Instant::now()`/QPC por até 100 µs em todo fault; vira giro curto limitado e depois `yield`, com `VICTORY_FAULT_ASK` mantendo a consulta ao Windows |
| `06ff01a6` | ghptc | Skip collecting write journal pages for texture refreshes | `texture.rs` +4/−4 e `watch.rs` +26: novo `writes_since(start, end, guarded, since)`, que responde só se houve escrita mais nova, sem montar o `Vec` de `(página, instante)`; o refresh de textura usa esse caminho |
| `897b0f92` | 101Leafy | Write watch: a range the kernel refused is not asked again for 64 frames, or until the title is given memory over it | `watch.rs` +126: `REFUSED` por thread guarda as faixas recusadas pelo kernel com a geração de `refusals_stand`, mais a memória dada ao título perto delas; deixa de reperguntar por 64 frames ou até o título receber memória sobre a faixa; `VICTORY_REFUSED_KEEP=0` restaura o comportamento antigo |
| `3a9bb049` | ghptc | Limit split write-watch probes to their merged page range | `watch.rs` +9/−5: em `ask_rest`, as peças de uma faixa dividida são sondadas até o fim **da faixa fundida**, e uma sonda anterior cobre a peça quando o fim dela alcança o FIM da peça; antes o filtro `first <= a && b <= last` podia sonder além do grupo |
| `9780f5c4` | Brazzo978 | GPU: coalesce written page parts into copy runs | `watch.rs` +28 (`part_runs(parts: u16)`, runs consecutivos de partes de 4 KiB numa página de 64 KiB) e `shadow.rs` +15/−6: `by_parts` deixa de emitir um run por bit ligado e passa a emitir um run por sequência |
| `32b38669` | trustno1-coder | Preload: a short used-pipeline list no longer skips the full warm-up (#3156) | `warm.rs` +31/−10 e `main.rs` +1/−1: lista de pipelines usadas com menos que `USED_LIST_MIN` não faz mais o preload aquecer só aquelas — uma execução que parou no menu deixava "1 de 60.672" e o resto era compilado em jogo; a mensagem passa a dizer "sem lista de pipelines suficiente" |
| `0ba02ea2` | trustno1-coder | Native size: monitors below 1440 lines or taller than 16:9 get 2560x1440 (start crash at +0x247af2d) | `native_1440p.rs` +24/−8: o tamanho nativo deixa de seguir a forma do monitor em todos os casos; monitor com menos de 1440 linhas **ou** mais alto que 16:9 recebe 2560×1440, contra o crash de início em `+0x247af2d` |
| `2a5b86ad` | trustno1-coder | Merge pull request #2854 from ghptc/perf/split-write-watch-20261129 | Merge (+2 pais) de `3a9bb049`; `merged_at` `22:54:42Z` |
| `5b42f998` | trustno1-coder | Merge pull request #2834 from 101Leafy/nv/refused-ask | Merge de `897b0f92` |
| `f366c825` | trustno1-coder | Merge pull request #2814 from Nosheboo/perf/fault-ask-spin-backoff | Merge de `789d1ed0` |
| `0f1328be` | trustno1-coder | Merge pull request #2971 from Brazzo978/perf/coalesce-written-page-parts | Merge de `9780f5c4` |
| `ad92b353` | trustno1-coder | Merge pull request #2795 from ghptc/fix/write-query-summary-20261129 | Merge de `06ff01a6` |
| `d3035ad9` | trustno1-coder | Merge pull request #2604 from qlfu/pr/perf-single-pass-ask-once | Merge de `5c604fec` |
| `1ae4ca89` | trustno1-coder | Merge pull request #2530 from qlfu/pr/perf-shadow-refresh-hotpath | Merge de `f37bf099` |
| `c267dc88` | trustno1-coder | Merge pull request #2509 from wrq2007/perf/parallel-small-host-copies | Merge de `abf4fe07` |
| `6511915c` | trustno1-coder | Merge pull request #2116 from OGShotz/small-copy-zen2 | Merge de `36c23d49` |
| `d052b34d` | trustno1-coder | Merge pull request #2607 from nidea1/fix/remap-queue-cursor-and-compaction | Merge de `2fe2d4cc` |
| `41adb551` | trustno1-coder | Diagnostics build compiles again: the windows-cut line's MB helper, and timing() shadowed in submit | +4/−3, **é o head**: `copystat.rs` define `mb()` no escopo do bloco de log (faltava no build de diagnóstico) e `host.rs` chama `self::timing()` em vez de `timing()`, que estava sombreado em `submit` |

## Pull requests abertas (31 acima do cursor `#3336`; a lista aberta devolve 300, o teto da API)

| # | Autor | Título | Proposta | Arquivos |
|---|---|---|---|---|
| `#3347` | Lyrnc | Compile memory admission off by default | Desliga a admissão de memória de compilação que `v2026.11.29.01` ligou; `VICTORY_COMPILE_MEMORY=1` reativa. Refs `#2385`, `#2308`, `#2319`, `#2942` (+14/−5) | 1 |
| `#3350` | invismann | Preserve HUD and world-marker placement on ultrawide | Mantém menus/intro em 16:9 nas telas largas e adiciona posição de HUD (centro ou borda) no F1, com marcadores compostos na coordenada projetada (+873/−56) | 12 |
| `#3351` | Lyrnc | Launcher: nomes com I aplicam no Windows turco | O launcher ignorava toda chave `VICTORY_*` com `I` em cultura `tr-TR` (o `i` sem ponto); passa a comparar invariante (+29/−10) | 4 |
| `#3353` | kibagami-nc | XMem: spare do título em 6.300 MiB | `f72cec77` reserva 8.192 MiB; como o heap do título é 6.236 MiB, o spare cai para 6.300 MiB e devolve o resto (+17/−3) | 1 |
| `#3354` | JohnNajar | Docs + script de page-file: RTX 30 a 60+ fps | Relato medido em RTX 3090/i9-9900K: `v2026.11.29.02` com `#2993` sai de 3,5 fps com draws pulados para 60–73 fps exibidos; adiciona doc e script (+124/−0) | 2 |
| `#3363` | Kitrae | Copy phone photo render targets back to game memory | O alvo 960×536 RGBA8 linear da foto ficava na GPU e o jogo gravava JPEG de pixels zerados; registra o alvo no readback existente (+86/−8) | 5 |
| `#3367` | ErRusso | Linux/Proton: view-tree, arquivos quentes em SSD, hole cache opt-in | Porta de `ErRusso/ViceTux`: build do wineserver com view-tree, arquivos quentes em SSD e cache de buracos para o write watch (+399/−0) | 4 |
| `#3369` | masteraapjes | Shaders: LOD explícito em gathers 2D-array | `image_gather4_l`/`_l_o` em array perdem o LOD ao cair em `textureGather` (pedido de mip 1 lê mip 0); estende o lowering de quatro cargas e preserva a camada (+325/−8) | 4 |
| `#3376` | SmallDevBigNothing | Use o device do renderer nos checks de startup | A sonda de shader model do launcher abre o device 12.0 do renderer, com adaptador salvo/override, identificado por LUID (+234/−98) | 5 |
| `#3378` | Kitrae | Preserve a proporção da imagem em janelas com borda | `CreateWindowEx` recebe dimensões externas; a área do jogo fica mais larga que 16:9 e o DXGI estica. Corrige `#3366` (+106/−1) | 1 |
| `#3379` | rickx09x | memguard: piso de commit proporcional à RAM | Piso fixo de 4096 MB é inalcançável em PC de 16 GB (título commita ~17 GB): abaixo de 24 GiB o piso vira 1/8 da RAM (1536–4096 MB) (+174/−11) | 5 |
| `#3380` | T1bolus | Shaders: classifica descritores construídos no código | 42 compute shaders que a ponta recusa começam a baixar, 1.377 baixam com saída mais exata e nenhum dos 6.532 gravados deixa de traduzir, segundo o corpo (+1.508/−37) | 7 |
| `#3381` | Maverick0351a | host/send/uav_pool: poda só pools ociosos não emprestados a 1 Hz | `sweep()` roda a 1 Hz quando tudo pousou; passa a aparar apenas pools de água baixa sem empréstimo (+113/−25) | 3 |
| `#3382` | Maverick0351a | watch/shadow: `PageEpochs::collect_range` O(1) | `asked`/`writes` deixam de varrer `BTreeMap` por faixa e usam `collect_range`; `update_ranges` guarda o lock de pendências (+132/−5) | 1 |
| `#3385` | HailLucifer666 | chore(ci): clippy `-D warnings`, build de diagnóstico e testes obsoletos | Conserta o CI da `main`: 35 avisos de clippy, 9 erros de compilação `--all-features`, 6 testes obsoletos (+114/−59) | 31 |
| `#3387` | suluojin-ui | dstorage: nomeia arquivo danificado em vez de erro zlib cru | Os dois caminhos zlib devolvem `ERROR_INVALID_DATA` sem dizer o motivo; passa a nomear o arquivo e o offset da tabela (+59/−2) | 1 |
| `#3388` | jim139129 | Preserva a proporção do jogo em janelas com borda | Mesmo sintoma de `#3378`, por outro caminho de criação de janela (+82/−42) | 1 |
| `#3389` | xiepeixuan | Translate scalar conditional moves with immediates (draft) | `s_cmovk_i32` e família com imediato, conforme ISA RDNA 2 §§5.5/12.2; refs `#1138`, `#2165` (+49/−3) | 3 |
| `#3392` | Hyo1d | Defect ledger: drops por motivo e pipeline em todo build | Contadores de drop por motivo e por pipeline fora do build de diagnóstico (+212/−18) | 7 |
| `#3395` | qlfu | perf(gpu): SEH AVX2 `word_diff_copy`, `send::take` com WC escopado, `copy_spans`/`refresh_front` fundidos | Quatro melhorias de thread de submissão medidas em 90 s de Series X 1440p DLSS Balanced (5700X + RTX 4070 Ti) (+498/−101) | 4 |
| `#3396` | qlfu | VICTORY_PORT_CBV em heaps limitados a 1M descritores, e CBV raw subword | Liga o port #5 em heaps com `raw_views() == 0` (RTX 20–50) e conserta o lowering de CBV raw de menos de um dword (+237/−23) | 3 |
| `#3397` | Pierrot1398 | 16 GB com placa de 8 GB: cópias de textura em 1 GB e aviso de page-file | Em PC de 13,9 GB com RTX 5060 Ti 8 GB, limita cópias de textura a 1 GB e avisa onde o Windows dimensiona o page-file; o corpo declara não ser correção completa (+170/−11) | 3 |
| `#3398` | Revono | Host pipelines: espera do draw termina quando o guard põe a compilação de lado | Compilação adiada pelo guard de memória não é mais esperada no draw; a pausa dura 1 s (+46/−6) | 1 |
| `#3401` | banaanpapa | GPU: colocação pelo que a placa pode fazer (RO_BAR, RO_TILES, RO_INPLACE) | Pilha sobre `#3268`: seis commits novos atrás de chaves desligadas, com benchmarks; nenhum jogo rodado, segundo o corpo (+2.394/−50) | 11 |
| `#3402` | Kitrae | Shaders: máscara de lane escrita dword a dword mantém o dword alto | Em host de ondas de 32 lanes, máscara wave64 que é número (não EXEC/VALU) perdia o dword alto (+84/−12) | 3 |
| `#3406` | Kitrae | Checa VRAM antes de alocar as primeiras texturas streamadas | Se o placement não acha faixa, o alocador pede heap de 64 MiB mesmo para textura pequena; passa a checar VRAM antes (+164/−15) | 4 |
| `#3408` | Aforno | Fix descriptor type and bounds checks in meshlet buffer loads (draft) | Um dispatch meshlet podia ler descritor pela classe de buffer D3D12 errada e índices do convidado alcançavam slots temporários do host; DRED apontou `ExecuteIndirect` (+282/−90) | 10 |
| `#3411` | dragoso | RTX 5060 Ti: heap writes em pedaços, sleep do Reflex fora do thread de submissão, spares sob pressão | Cinco commits medidos num RTX 5060 Ti 16 GB / 7700X / 32 GB; relaciona `#3050`, `#2323`, `#2440`, `#2464` (+1.463/−63) | 17 |
| `#3413` | Kitrae | Preserva o contexto de fence do relay em device loss | O relato do RTX 5070 mostrava o thread de submissão **entre** submissões enquanto o relay checava fence, e a mensagem dizia GPU ociosa; passa a reportar o thread de submissão (+70/−34) | 1 |
| `#3416` | wrq2007 | perf(cores): não prende workers compartilhados em CPU híbrida | `VICTORY_FAST_CORES` cai de `2` para `1`: frame-critical fica na classe rápida, workers compartilhados voltam ao escalonador do Windows (+5/−5) | 1 |
| `#3417` | ErRusso | DXC fallback: helpers em HLSL 2018 | O fallback DXC de `hlsl.rs` compila os helpers como HLSL 2018 (`-HV 2018`), porque `\|\|` do compilador do sistema não é o mesmo em HLSL moderno; fecha a parte `raise` de `#2769` (+29/−1) | 1 |

## Pull requests mescladas (10)

Todas com `merged_at` entre `22:54:42Z` e `22:54:43Z`; os `merge_commit_sha` são os commits de merge
listados acima.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#2854` | GPU: bound split write-watch retries to their merged range | `2a5b86ad` | Sondas de faixa dividida limitadas ao grupo fundido |
| `#2834` | Write watch: don't ask the kernel again about ranges it refused | `5b42f998` | Cache de recusas por 64 frames com `VICTORY_REFUSED_KEEP` |
| `#2814` | gpu(watch): spin-backoff before yielding in fault-ask open wait | `f366c825` | Giro curto + `yield` no lugar do laço QPC de 100 µs |
| `#2971` | Coalesce dirty page parts into copy ranges | `0f1328be` | `part_runs()` e um run por sequência de partes |
| `#2795` | Texture refresh: query for newer writes without copying page records | `ad92b353` | `writes_since()` sem montar o `Vec` de páginas |
| `#2604` | perf(watch): single-pass ask_once with hoisted OWNED/tell_watch and KEPT fast-path skips | `d3035ad9` | Passada única com snapshot de donos |
| `#2530` | shadow: avoid redundant locks, wide_each allocs, and per-page dirty/counter churn | `1ae4ca89` | Agrupamento de runs sujos e menos locks/alocações |
| `#2509` | perf(host): parallelize many small copy runs | `c267dc88` | Limiar de 64 runs pequenos / 128 KiB |
| `#2116` | Safe copy: copies under 1 KiB by SSE2 moves | `6511915c` | `VICTORY_SMALL_COPY` (1024 por padrão) |
| `#2607` | gpu: compact unpublished RemapQueue bursts and advance cursor | `d052b34d` | Compactação do sufixo não publicado da fila de remapeamento |

Nenhuma PR mesclada depois de `22:54:43Z`. Os dez `merge_commit_sha` foram conferidos contra os commits
da faixa: todos presentes no head.

## Cruzamento com o catálogo

- **Corrige `D-xx`? Não por hash.** Os 23 hashes e os 10 `merge_commit_sha` contra os 262 tokens de
  `catalogo/defeitos.csv`: zero interseção, inclusive por prefixo. O catálogo **não tem linha** para
  `VIctory-NVIDIA` (as linhas de `VIctory`, `AvatarManz` e `DexNom` descrevem outros repositórios).
- **Abre defeito novo? Nenhum identificado.** Duas mudanças de padrão ficam registradas: `#2530`
  (`f37bf099`) altera o caminho quente do refresh de shadow, e `#2834` (`897b0f92`) **deixa de perguntar
  ao kernel** por 64 frames sobre faixa recusada — se a recusa for transitória e a memória mudar sem passar
  por `GIVEN`, a escrita pode ficar sem refresh por até 64 frames. O diff tem a válvula
  `VICTORY_REFUSED_KEEP=0`, e a condição de saída é "título recebeu memória sobre a faixa"; a hipótese não
  foi reproduzida.
- **Por área, hipótese:** a leva inteira é da família `write watch`/`shadow`/`descriptor heap`, que é onde
  o catálogo do `VIctory` registra os defeitos de memória (D-06 a D-09, D-11). Sem hash, sem linha.

## Confiança

**Verificado por API:** `compare` `ahead_by` 23 e `behind_by` 0 a partir de `716a0c99`; `compare` do
cursor para o head devolve `ahead_by` 1.286 com 250 posições; os 23 hashes com autor, data, pais, `stats`,
lista de arquivos e patch; `merged_at` e `merge_commit_sha` das 10 PRs; estado, autor, `draft`, corpo e
`changed_files` das 31 PRs abertas acima de `#3336`.

**Não verificado:** nada foi compilado nem executado. As afirmações de desempenho citadas nos corpos das
PRs (`#3380` 42/1.377/6.532 shaders; `#3395` 90 s de benchmark; `#3411` cinco commits num RTX 5060 Ti;
`#3354` 3,5→60–73 fps) são **relato do autor**, não medição desta rotina. O conteúdo exato dos ~998
commits fora do alcance do `compare` continua não lido; a fila do repositório não fecha nesta hora. O
`merge_commit_sha` de `#2854`…`#2116` é o próprio commit de merge porque o repositório usa merge commit,
não squash; os commits de ramo correspondentes aparecem na tabela acima.
