# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-30 02:00

## Resumo

Vinte e sete commits entre `cec481f4` e `41adb551`: **17 de linha principal, 10 deles merges**, e os
10 commits de ramo que eles trouxeram. É a dívida registrada na hora anterior, que fecha agora — o
cursor vai de `cec481f4` a `41adb551` e não sobra commit de linha principal sem documento. O grosso é
o caminho de escrita vigiada (`watch.rs`): seis merges mexem nele, todos em desempenho e
bookkeeping, nenhum em correção de conteúdo de imagem. Sem PR mesclada fora dos merges, e **35 PRs
abertas** acima do cursor `#3565`, 31 delas criadas nesta janela.

## Commits novos (17 de linha principal)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `f72cec77` | trustno1-coder | XMem: keep 8 GiB of the title's window spare at start, give it back if the 6.5 GB heap is refused | `reserve_title_spare()` reserva 8.192 MiB (`VICTORY_TITLE_SPARE_MB`) em `[4 GiB, 2^37)` com `VirtualAlloc2`/`MEM_TOP_DOWN` antes de tudo, e `main.rs` a chama junto de `reserve_upload_space()`. Em `XMemVirtualAlloc`, se a alocação restrita falhar, mede a maior lacuna livre (`largest_free_gap` por `VirtualQueryEx`), devolve o spare (`release_title_spare`) e tenta de novo; loga tamanho, flags, maior lacuna em MB, número de corridas livres e se o spare foi devolvido. `VICTORY_TEST_REFUSE_MB=6236` finge a recusa do heap de 6,5 GB para teste. |
| `fbe3dc20` | trustno1-coder | Game-requests workflow: delete requests instead of answering them | `.github/workflows/game-requests.yml`: em vez de comentar e fechar, apaga o post e o comentário de abertura; contadores e mensagens ajustados. 34 linhas somadas, 16 removidas. |
| `7995b81b` | trustno1-coder | Game-requests workflow: catch "do you have the main exe", skip warnings and technical comments | Mais padrões no mesmo workflow: pega post que só pergunta pelo executável, ignora avisos e comentários técnicos antes de decidir. |
| `716a0c99` | trustno1-coder | Game-requests workflow: catch a post that is only the game, its files or its exe | Duas linhas de padrão a mais no workflow. |
| `32b38669` | trustno1-coder | Preload: a short used-pipeline list no longer skips the full warm-up (#3156) | `warm.rs`: `used_list_has_pipelines` passa a exigir `USED_LIST_MIN = 1000` linhas não vazias (`VICTORY_PRELOAD_USED_MIN`) e para de contar depois disso; um run que morreu no menu deixava poucas e o `preload` aquecia só elas ("1 to make" de 60.672). Dois testes novos; a mensagem em `main.rs` passa a dizer "enough pipelines". |
| `0ba02ea2` | trustno1-coder | Native size: monitors below 1440 lines or taller than 16:9 get 2560x1440 (start crash at +0x247af2d) | `native_1440p::for_monitor` ganha uma saída antecipada: monitor com menos de 1.440 linhas ou mais alto que 16:9 devolve `2560x1440`. Antes devolvia a forma do monitor (1920x1200, 2560x1080, 4096x1152 a 125 %), o título fazia alvos de UI menores que o pool e parava no assert `int3` em `0x247AF2D`. Os testes trocam as expectativas antigas pelas novas, incluindo 3840x2400 e 2752x1152. |
| `2a5b86ad` | trustno1-coder | Merge pull request #2854 (split write-watch probes) | Ver mesclados. |
| `5b42f998` | trustno1-coder | Merge pull request #2834 (refused ask) | Ver mesclados. |
| `f366c825` | trustno1-coder | Merge pull request #2814 (fault ask spin backoff) | Ver mesclados. |
| `0f1328be` | trustno1-coder | Merge pull request #2971 (coalesce written page parts) | Ver mesclados. |
| `ad92b353` | trustno1-coder | Merge pull request #2795 (write query summary) | Ver mesclados. |
| `d3035ad9` | trustno1-coder | Merge pull request #2604 (single-pass ask_once) | Ver mesclados. |
| `1ae4ca89` | trustno1-coder | Merge pull request #2530 (shadow refresh hot path) | Ver mesclados. |
| `c267dc88` | trustno1-coder | Merge pull request #2509 (parallel small host copies) | Ver mesclados. |
| `6511915c` | trustno1-coder | Merge pull request #2116 (small copy zen2) | Ver mesclados. |
| `d052b34d` | trustno1-coder | Merge pull request #2607 (remap queue cursor and compaction) | Ver mesclados. |
| `41adb551` | trustno1-coder | Diagnostics build compiles again: the windows-cut line's MB helper, and timing() shadowed in submit | Duas linhas de compilação do build `diagnostics`: `copystat.rs` ganha o helper `mb` que a linha "windows cut nearer" usa, e as três chamadas `timing()` em `host.rs` passam a `self::timing()` (o `submit` tem parâmetro local de mesmo nome). É o `head` atual e o único commit que não passa por merges. |

## Pull requests abertas (35)

Todas acima do cursor `#3565`. Trinta e uma foram criadas nesta janela (01:08Z a 02:09Z).

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3627` | Keep renamed play logs out of automatic rotation | Rotação só considera nomes gerados (`victory-nvidia-play-<ts>-<pid>`, e o antigo `play-`), para não apagar backup renomeado. | Não |
| `#3626` | gpu: land one copy's pieces in one land_card, open their guards a run at a time | `relay_card_back` troca `HashSet` por `Vec` ordenado; `land_card` junta as faixas de guarda e abre cada uma uma vez (64 peças de 64 KiB = 1 abertura); `jobs()` agrupa por cópia. `VICTORY_LAND_BATCH=0` volta ao antigo. | Não |
| `#3622` | Configure precompile threads and pipeline scope in F1 | Duas opções no F1: threads de pré-compilação (padrão 16, até o número de CPUs) e escopo ("usadas antes" × "todas conhecidas"). | Não |
| `#3621` | XMem tests: the range lock's test runs in a process of its own | Só teste: roda `a_read_by_range_waits_only_for_a_remapping_that_meets_it` num processo filho, porque os outros testes de `xmem` remapeiam tudo e o faziam falhar em `main`. | Não |
| `#3618` | F1 menu tests: the two that set where the menu saves no longer race | Só teste: um lock `SAVES` em volta dos dois testes que mexem em `VICTORY_MENU_FILE`/`VICTORY_HOME`. | Não |
| `#3617` | Add Fluent runtime localization | Catálogo Fluent (inglês + chinês simplificado), DirectWrite nas sobreposições, `config --json`/JSONL versionado, `cargo xtask i18n check`. | Não |
| `#3616` | Ignore AppleDouble metadata when checking game archives | O scan de `.rpf` no arranque passa a reconhecer `._nome.rpf` pelo prefixo e pela assinatura AppleDouble, em vez de tratar como arquivo corrompido. | Não (é falha de arranque introduzida em `#1217`, sem entrada no catálogo) |
| `#3614` | Add opt-in native gathers for card-step reads | `VICTORY_CARD_GATHER=1` (desligado): junta leituras disjuntas elegíveis num buffer intermediário com helper de compute. Draft; ganho de FPS não estabelecido. | Não |
| `#3612` | A submission can go to the queue in several calls (VICTORY_SPLIT_SUBMIT=N, from Foxhound; off) | Port do foxhound: uma `ExecuteCommandLists` por N runs, ainda com um signal e um wait. Evidência do autor é uma RDNA2 de 12 GB, 209 ms contra 800–1.250 ms por frame. | Não |
| `#3607` | DirectStorage: a request's source and zlib intermediate are not zeroed before they are written over | `Scratch::for_overwrite` só zera a parte além do que o buffer já continha; usado no source e no intermediário zlib do DirectStorage, que são escritos inteiros depois. Medido pelo autor: 8 MiB 1.559 → 845 µs. | Não |
| `#3604` | watch: waits for the guards' lock are charged to the place holding it | Build de diagnóstico: a espera pelo `guards()` é cobrada ao `track_caller` de quem segura o lock, com linha por segurador e por par segurador←esperador. | Não |
| `#3603` | watch: a hole noted absent in a race with its unmapping is known as a placeholder at the next asking | `guard()` toma como placeholder o buraco que caiu entre as duas perguntas de `protect` e o segura; novo conjunto `Guards::told` para os blocos de que o runtime avisou. Autor mediu `no_mapping_is_lost_between_askers`: 36 falhas em 2.400 em `41adb551`, 0 com a mudança. | Não |
| `#3602` | 8 GB cards: target reserve settles, no black textures from levels on demand, card use past the vkd3d cap | Três consertos: reserva de alvos devolvida quando os alvos assentam (valia só com switch), nível retido sem memória recebe os tiles menores (≤8 tiles, `VICTORY_LEVELS_SMALL_TILES`), e uso no orçamento estimado porque o vkd3d-proton nunca reporta acima dele. Autor: 3.542 uploads sem memória caem para 384–685. | Não |
| `#3599` | Retry in-flight faults after instruction patching | Guarda os bytes originais das instruções sob o lock do patch e só reexecuta uma falha de instrução ilegal se ela casar com um patch registrado — evita o caso em que outra thread patcheia entre a falha e a decodificação. | Não |
| `#3596` | Shader names: a new container's role is found in one pass, not one per name | `ambient::role`/`mirror::part` procuram os nomes numa única passada, só onde `CS_`/`ps_` começa; benchmark do autor: compute 1.049 → 85 µs. | Não |
| `#3592` | Card copies: their piece hashes are slices of shared buffers, not a buffer each | Os hashes de 128 bits por peça de 64 KiB deixam de ser um buffer comprometido por cópia e viram fatias de buffers compartilhados de 4 MiB; autor mediu 871 ms de frame em "first whole copies" caindo para 0,0 ms e ~240 MB de VRAM liberados. | Não |
| `#3591` | Run xtask in the invoking Cargo worktree | Usa o diretório de manifesto que o Cargo passa na invocação para escolher o checkout, em vez do caminho de compilação do executável (worktrees com target compartilhado reportavam contagem de outro checkout). | Não |
| `#3590` | Ray Reconstruction, GAME SETTINGS in F1 (…), X3D option, VRAM presets, F1 language and help | PR grande de F1: `VICTORY_RR`, Reflex, `settings.xml` editável em memória, FOV/lens flares/vignette/DOF ao vivo, 21 linhas escondidas, weather fix e weather manual, opção X3D, presets de VRAM. Cada patch de jogo confere os bytes e mostra NOT ACTIVE se diferirem; tudo desligado por padrão. | Não |
| `#3589` | Resume the rig watcher from the last complete log line | O offset salvo do watcher passa a ser o byte seguinte ao último `\n` completo; antes, um processo morto no meio de uma linha perdia uma amostra de frame time. | Não |
| `#3588` | Surface pipeline journal read errors during warm and preload | Erro de I/O lendo `known-pipelines.bin` passa a ser reportado com o caminho, em vez de virar lista vazia igual a cache novo; imprime os dois caminhos quando há chaves mas nenhum registro completo. | Não |
| `#3587` | Report take-to-fault intervals in performance-counter order | Ordena os registros do fault book pelo contador de performance antes de analisar, porque o escritor amostra antes do mutex e a ordem em disco pode inverter take e fault. | Não |
| `#3586` | DirectStorage: a file released with reads of it in flight stays open until they are done | O último release de um `IDStorageFileX` com leituras em voo mantém o arquivo aberto até elas terminarem, como no console. | Não |
| `#3585` | Forward the NVIDIA launcher exit code to its caller | `play-nvidia.ps1` repassa o código de saída do `play-foxhound.ps1`; com `-File` o chamador recebia sucesso mesmo quando o executável do jogo faltava. | Não |
| `#3584` | Host memory pressure: the free RAM lines can be moved | As linhas de RAM livre do relatório de pressão de memória podem ser movidas/ajustadas. | Não |
| `#3583` | play-rig: rig-runs.csv numbers read the same on every Windows | Lê os números do CSV com cultura invariante, para não depender do separador decimal do Windows. | Não |
| `#3582` | The title's bytes go in under shader writes in one pass (VICTORY_UNDER_FUSED, from SlaktarnVI) | `Shadow::merge_under_writes` numa passada só; switch desligado, medida sintética do autor. | Não |
| `#3581` | victory launcher: make every pipeline ahead, then play | O launcher compila todos os pipelines antes de entrar, em vez de usar a lista da execução anterior. | Não |
| `#3580` | Pr/reflection miss | O programa de miss das reflexões volta a rodar; sem ele o autor via ruído. | Não |
| `#3578` | GPU: the look for idle textures in slices, the longest refreshes first | A varredura de texturas ociosas passa a trabalhar em fatias, começando pelas atualizações mais longas. | Não |
| `#3576` | Shaders: accesses by title address across a 64 KiB page take each dword from its own page (VICTORY_SEAM_LOADS, off) | Port de BackseatDrivers-Unbound (`VIctory-AMD-RT 9492b0d`): leitura por endereço do título que atravessa a fronteira de página pega cada dword da sua página. Desligado por padrão. | Não |
| `#3574` | Windows: late card sides move windows lists still hold (VICTORY_CARD_WINDOWS_LATE) | Continuação de `#1756`: `card_late_windows` só aceitava janela com contagem 1, e qualquer janela pedida no frame anterior também está segurada, então nenhuma janela ganhava lado de placa. | Não |
| `#3573` | Wide threads: the processor count is worked out once, not at every spread of work | `wide_threads()` cacheia `available_parallelism()`, que era chamado a cada `queued`/`wide_each`. | Não |
| `#3572` | GPU: revalidate bound depth state through the list tracker | O cache local `last_depth_state` podia ficar velho quando uma view, cópia ou passe interno mudava a textura sem mudar o DSV; revalida pelo state tracker da lista antes de cada uso. | Não |
| `#3568` | Retired objects can be dropped by a thread of their own (VICTORY_BURY_ASIDE=1, from Foxhound) | Port do foxhound, atrás de switch desligado: objetos aposentados são liberados por uma thread própria. | Não |
| `#3566` | Translate scalar zero-bit counts | Opcodes 13/14 do RDNA 2 (§12.3): `s_bcnt0_i32_b32/b64` e `s_ff0_i32_b32/b64` passam a ser traduzidos. Refs `#1138`, `#3389`. | Não |

## Pull requests mescladas (10)

Todas as dez entraram no mesmo empurrão, entre 22:50:56Z e 22:51:01Z do dia 29/11 (hora local do
autor), com um commit de ramo cada. Nenhuma é merge de PR de fora do mantenedor; todas são `perf` ou
`fix` no caminho `watch`/`shadow`/`host`.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#2854` | Limit split write-watch probes to their merged page range | `2a5b86ad` | Em `ask_rest`, o laço que perguntava cada peça de um grupo passa a usar `partition_point` sobre as peças ordenadas e um `covered_to`: uma pergunta bem-sucedida cobre as peças seguintes até o seu fim. Antes, cada peça era comparada contra uma lista `added` que crescia (`iter().any`). Mesmo conjunto perguntado, custo linear em vez de quadrático. |
| `#2834` | Watch: a range the kernel refused is not asked again for 64 frames, or until the title is given memory over it (VICTORY_REFUSED_KEEP=0: every asking goes to the kernel) | `5b42f998` | Introduz `REFUSED` thread-local (geração, contagem de `GIVEN` vista, conjunto de faixas), `GIVEN` (deque de 256 faixas dadas ao título) e `NEAR` (128 palavras de bits, um bit por MiB, hash). `kernel_written` devolve `None` sem chamar `GetWriteWatch` para faixa recusada; `title_memory_allocated` chama `refusals_given`, que só invalida recusas cujo MiB foi tocado; `refusals_stand()` é `frame/64`, então a cada 64 frames tudo é perguntado de novo. Autor mediu 65 perguntas recusadas por frame no intro, 2,6 ms de chamadas de kernel. |
| `#2814` | gpu(watch): replace QPC spin loop in opening fault wait with bounded fast spin and yield | `f366c825` | Extrai `wait_open_done`/`wait_open_done_with` com `OPEN_FAST_SPINS = 8` rodadas de 64 `spin_loop` e depois `yield_now` até `OPEN_LONGEST_US = 2000`; `Instant::now()` sai do laço quente (só existe no build `diagnostics`). Devolve `Done`/`Cleared`/`TimedOut` e o tratador só continua a execução em `Done` com `again(at, MOST)`. Seis testes cobrem cada transição. |
| `#2971` | GPU: coalesce written page parts into copy runs | `0f1328be` | `part_runs(parts: u16)` devolve as corridas de partes de 4 KiB escritas dentro de uma página de 64 KiB, em ordem, com `u32` para não estourar o shift no fim; `by_parts` (shadow) e `Tracked::take` (watch) passam a usá-la no lugar de dois laços próprios. Teste exaustivo `part_runs_cover_exactly_the_written_parts` percorre as 65.536 máscaras. |
| `#2795` | fix: write query summary | `ad92b353` | `watch::writes_since(start, end, guarded, since) -> Option<(u64, bool)>` responde só "houve escrita mais nova que `since`", sem materializar `Vec` de páginas; `writes_with` projeta o `btree_map::Range` para as duas formas. Em `texture.rs`, as duas decisões `written.iter().all(|&(_, w)| w <= last.asked)` passam a `!changed`, que é a pergunta certa e não perde escritas quando o resumo é o primeiro observador. |
| `#2604` | perf(watch): single-pass ask_once with hoisted OWNED/tell_watch and KEPT fast-path skips | `d3035ad9` | `ask_once` deixa de chamar `ask_ahead` + `ask_rest` e faz uma passada: `tell_watch()` e `owned_snapshot()` uma vez, filtra por `published_after_tell` e `owned_in`, ordena, deduplica, agrupa em runs com `AHEAD_GAP`/`AHEAD_MAX`, segura as faixas e chama `ask_run_all` (que pergunta peça solitária direto ao kernel). `ask_once_end`, `wrote` e `ask_ahead` saem cedo quando `is_kept()` é falso. |
| `#2530` | perf(shadow): avoid redundant locks, wide_each allocs, and per-page dirty/counter churn in refresh hot path | `1ae4ca89` | Cinco mudanças no caminho de atualização: `has_pending` (atômico) evita tomar o mutex de `pending` quando não há nada; `update_free` só reescreve `watched` quando o valor muda; `take_all` pulam `by_parts` quando `again_at` está vazio; `take_all` troca o truque `wide_each` com ponteiro cru por `wide_each_scoped(.., 1, &|lo, hi| ...)`; e `take_all` acumula as faixas sujas e chama `changed_runs` uma vez (mais `echo_same`/`echo_diff` locais em vez de dois atômicos por peça). Dois testes novos de faixas sujas. |
| `#2509` | perf: parallelize many small submission-owned copy runs | `c267dc88` | `parallel_copy_work(beside, moves, total_run_bytes, scatter)` separa a decisão de paralelizar: vale com dispersão, ou ≥256 KiB no total, ou **≥64 runs e >128 KiB** (o caso novo: muitos runs pequenos que antes ficavam no caminho serial). Teste de fronteira em cada termo. |
| `#2116` | Safe copy: copies under 1 KiB by SSE2 moves inside the fault range (VICTORY_SMALL_COPY, 1024; 0: rep movsb as before) | `6511915c` | O laço em assembly de `victory_safe_copy_at` ganha um caminho `movdqu` de 32 bytes, depois 8 bytes, depois byte a byte, tudo dentro da faixa que pode falhar (a falha continua caindo na saída de erro); `rep movsb` fica para ≥1 KiB. `small_copy()` lê `VICTORY_SMALL_COPY` (padrão 1024). Motivo no comentário: `rep movsb` no Zen 2 faz 3,9–6,0 GB/s em peças de 256 bytes contra 15–16 GB/s do memcpy. Os testes de comprimento passam a cobrir 25 tamanhos e 4 desalinhamentos. |
| `#2607` | gpu: compact unpublished RemapQueue bursts and advance cursor on empty refreshes | `d052b34d` | `RemapQueue::record` passa a fundir faixas não publicadas que se **sobrepõem ou tocam** (antes só `last_end == start`) e, quando a fila enche, compacta o sufixo não publicado (`partition_point` sobre `published`, `join`) antes de evictar histórico publicado; `limit == 0` marca tudo evicted. Em `HostHeap::refresh_remapped`, o cursor avança antes da saída antecipada quando nenhum slot casa, então um refresh vazio não é refeito para sempre. Dois testes novos, um deles com 20 rajadas intercaladas de duas faixas. |

## Cruzamento com o catálogo

- **`victory-fork`/`VIctory-NVIDIA` não têm entrada em `catalogo/defeitos.csv`** — o catálogo tem
  `VIctory` (Marvisak), `AvatarManz`, `Belobug-AMD`, `DexNom`, `TuxBox`, `VItoriaBr`,
  `victory-fork`, `Xbox2Windows`, `XCL`, `OpenScarlett`, `SixNG`, `GTA6-Asset-Info` e
  `xbox-emulator`; não há chave para este repositório.
- **Contra os defeitos da família `VIctory`**, nenhum dos 17 commits os toca: D-02 (teto de 1.000.000
  do heap de views), D-12 (view fora do heap), D-13 (`XGameSave`), D-20 a D-27 (tradutor) ficam
  intactos — os arquivos desta janela são `watch.rs`, `shadow.rs`, `host/send.rs`, `safecopy.rs`,
  `descriptor/host.rs`, `xmem.rs`, `warm.rs`, `native_1440p.rs` e `copystat.rs`.
- **Abre defeito novo?** `#3602` (aberto) relata que o vkd3d-proton nunca reporta uso acima do
  orçamento e que a inferência de uso pode subestimar; não está mesclado e não é defeito deste
  repositório no Windows. `#3603` (aberto) descreve uma corrida real em `41adb551` que custa uma
  pergunta ao kernel por asking — o autor a mediu, eu não.

## Confiança

**Verificado.** Os 17 commits de linha principal foram lidos no diff contra o primeiro pai, num clone
local de `G:\VIctory-NVIDIA` sincronizado com `origin/main` (`0f0ada19..41adb551`) — para merges,
`git diff <c>^1 <c>`, que é o que o merge acrescentou. `compare` do `cec481f4` a `41adb551`:
`status=ahead`, `ahead_by=27`, `total_commits=27`; `git log --first-parent` devolve 17, e 17 + 10
commits de ramo fecham os 27 — a contagem bate. Os 10 `merge_commit_sha` da API REST são os 10 merges
do `compare`. Nenhuma escrita nos repositórios monitorados.

**Não verificado.** (1) **Não compilei nem rodei o projeto.** O que digo de cada merge é o que o diff
faz; os números de medição que aparecem aqui (871 ms, 3.542 uploads, 2,6 ms de kernel, 1.049 µs) são
dos autores, citados como deles. (2) Não medi o efeito no título — nenhuma hora desta rotina mediu.
(3) Os 1.224 commits de ramos laterais que a hora anterior contabilizou como dívida **não aparecem
neste `compare`**: os 27 são só o que falta desde `cec481f4`, e os merges de wave que os trouxeram
estão antes do cursor. (4) Corpos das 35 PRs abertas: lidos truncados em ~300 caracteres; "Proposta"
é o que está nesse trecho. (5) `#3590`, `#3617` e `#3614` são drafts grandes com dezenas de arquivos;
descrevi o que o corpo diz, sem abrir o diff de cada um.
