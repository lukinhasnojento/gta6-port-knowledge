# trustno1-coder/VIctory-NVIDIA â€” atualizaÃ§Ã£o de 2026-11-29 15:00

## Resumo

**1.435 commits** Ã  frente do cursor `0b8b6a19`, dos quais **539 sÃ£o posteriores ao `last_run`**
(`2026-11-29T02:13:36Z`) e nenhum tinha documento; 40 foram descritos aqui (teto), de `02:19:38Z` a
`02:22:00Z`. **275 PRs mesclados** na janela â€” todos entre `08:16:53Z` e `08:17:00Z`, um lote de sete segundos
â€” e **50 PRs abertos** acima do cursor `#1923`. Os 40 commits sÃ£o **merges de ramo `pr/N`** agrupados em
`wave-1`â€¦`wave-6`: a hora do repositÃ³rio Ã© integraÃ§Ã£o em massa, nÃ£o trabalho novo por commit. O conteÃºdo Ã©
majoritariamente de **memÃ³ria do host e do cartÃ£o** (reserva de textura, buffers de *bounce*, *spares* de lote,
espelhos de pÃ¡gina, *handoff* de submissÃ£o), com dois consertos com sintoma declarado: geraÃ§Ã£o de quadros
**desligada no jogo inteiro** no mundo aberto por causa do *lease* do player Bink, e 3,2 GB de *scratch* de
*lote* vazando em oito minutos numa placa de 16 GB.

## Commits novos (40)

Janela real: data posterior a `2026-11-29T02:13:36Z`, sem hash em `docs/updates`, ordem cronolÃ³gica. Todos sÃ£o
`Merge remote-tracking branch 'pr/N' into wave-K`; o `N` Ã© o ramo local, **nÃ£o** o nÃºmero de PR deste
repositÃ³rio.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `b9d87dfa` | trustno1-coder | Merge pr/702 into wave-2 | `force_mfg(&mut BTreeMap)`: o item **FORCE 3X ON RTX 40** (`VICTORY_FORCE_MFG_RTX40=1`) liga `VICTORY_MFG_UNLOCKER=1` e, onde `VICTORY_FRAMEGEN_X == "2"`, troca para `"3"` e grava `VICTORY_MENU_FRAMEGEN=3` (desligado continua desligado; 4xâ€“6x ficam). `+62/âˆ’1` em 5 arquivos (`play.rs`, `menu.rs`, `streamline.rs`, `play-foxhound.ps1`). |
| `199b4ec2` | trustno1-coder | Merge pr/1077 into wave-3 | SÃ³ higiene de compilaÃ§Ã£o: `#[allow(clippy::too_many_arguments)]` em `first_upload_decision`, `cfg_attr(not(feature="diagnostics"), allow(dead_code))` em `host_pressure_reclaimed`, `1 * MIB` â†’ `MIB` no teste. `+20/âˆ’18` em 11 arquivos. |
| `a2a227f4` | trustno1-coder | Merge pr/1411 into wave-4 | `room()` passa a reservar **3 GiB** por padrÃ£o, ou **2,5 GiB** quando o orÃ§amento DXGI Ã© de no mÃ¡ximo 8 GiB; o resto da lÃ³gica (linha de 72% menos `face_headroom_bytes`) fica. `pool.rs`/`tiles.rs` acompanham. `+63/âˆ’33`. |
| `b5c5bbb2` | trustno1-coder | Merge pr/1414 into wave-4 | `bounce_size(total)`: devolve `total` quando passa de `RETAINED_BYTES` (256 MiB) e, abaixo disso, `next_power_of_two().max(4 MiB)` â€” sÃ³ deixa folga quando o slot pode voltar ao pool livre depois do DIRECT; `give_back` sÃ³ retÃ©m o buffer nesse caso. `+58/âˆ’2` em `host/upq.rs`. |
| `5db162cd` | trustno1-coder | Merge pr/1080 into wave-3 | `shader_model()` passa a devolver `((u32,u32), Option<String>)` â€” o modelo mais o **nome da GPU** â€” com `read_shader_model` separado, para o launcher escolher por placa. `+54/âˆ’20`. |
| `daec943a` | trustno1-coder | Merge pr/1084 into wave-3 | `library_workers(jobs, pipelines)`: o nÃºmero de threads da biblioteca de pipeline fica `min(pedido, pipelines)` â€” antes abria threads para menos pipelines do que threads. `+19/âˆ’1`. |
| `9867c077` | trustno1-coder | Merge pr/1085 into wave-3 | `merge_pipeline()` compila o shader de merge do replay por `crate::host::compile(SOURCE, "main", "cs_5_1")` e cria root signature e PSO a partir do bytecode, no lugar de `D3DCompile`/`ID3DBlob`. `+58/âˆ’37` em `replay/play/merge.rs`. |
| `2132b626` | trustno1-coder | Merge pr/1086 into wave-3 | A mesma troca em `indirect.rs::compile_cs`, com o bytecode servindo de *embedded root signature*. `+16/âˆ’24`. |
| `3e104546` | trustno1-coder | Merge pr/1417 into wave-4 | `play-foxhound.ps1`: o jogo passa a escrever no log **sozinho**, por redirecionamento do `cmd`, em vez de cada linha atravessar um pipe do PowerShell â€” o comentÃ¡rio registra que uma linha que o jogo nÃ£o conseguia escrever de uma vez prendia a thread que a escrevia. `+39/âˆ’3`. |
| `a700ae12` | trustno1-coder | Merge pr/1418 into wave-4 | Nova `relay_copying: OnceLock<Option<(Prelude, ID3D12CommandQueue)>>` (fila e lista de cÃ³pia dedicadas) e `Sent.handoff: Option<Box<Handoff>>`, com o envio dividido (`split_send`) para o que a thread que envia faz. `+643/âˆ’65` em `host.rs`, `card_steps.rs`, `stamps.rs`. |
| `66566be2` | trustno1-coder | Merge pr/1425 into wave-4 | `sampled.rs` reescrito: a mÃ¡scara de slots amostrados (`VICTORY_SAMPLED_MARKS`) vira buffer **VRAM device-local**, com `WaveIsFirstLane` para Ã­ndices uniformes; a cada `SWEEP_EVERY` quadros o `present` copia para um `READBACK` em cache e zera o buffer de VRAM a partir de um `UPLOAD` zero **na GPU**, para nÃ£o disputar PCIe/BAR em placa sem ReBAR de VRAM inteira. `+247/âˆ’163`. |
| `33a49419` | trustno1-coder | Merge pr/1088 into wave-3 | `int_bits`, `int_k` e `float_k` em `emit/bitcode/opt.rs` passam a usar `get(..)?` em vez de indexar: IR malformado devolve `None` em vez de entrar em pÃ¢nico. `+14/âˆ’5`. |
| `0ba6bf2f` | trustno1-coder | Merge pr/704 into wave-2 | `descriptor/slots.rs` novo (1.028 linhas): alocador de slots dinÃ¢micos em **bitmap de dois nÃ­veis** (`bits` 1 bit por slot, `full` 1 bit por palavra de 64) substituindo a varredura linear de `Vec<bool>`, preservando cursor *next-fit*, volta sem quebrar uma corrida contÃ­gua no fim, `free` e `too_long`. `+1.228/âˆ’67`. |
| `d522cb21` | trustno1-coder | Merge pr/1426 into wave-4 | `examples/resource_retention.rs` (278 linhas) â€” carga de cÃ³pia D3D12 independente, com 32 MiB por lote e 4 ondas â€” mais `docs/research/resource-retention.md` e `scripts/sample_resource_retention.py`, para medir retenÃ§Ã£o de recurso fora do jogo. `+485/âˆ’0`. |
| `6a3e77c3` | trustno1-coder | Merge pr/1431 into wave-4 | `dispatch_mesh` passa de `x: u32` para `groups: [u32; 3]` e usa `direct_mesh_grid(groups)`; quando a grade nÃ£o cabe nos limites do D3D12, registra "mesh dispatch exceeds D3D12 grid limits" uma vez. `+43/âˆ’24`. |
| `66fbf262` | trustno1-coder | Merge pr/705 into wave-2 | **NAO VERIFICADO no diff**: `gh api` devolve `0` arquivos (`+0/âˆ’0`) para este merge. |
| `2a399362` | trustno1-coder | Merge pr/1438 into wave-4 | `list/thin.rs` ganha `last: Option<usize>` e `coalesce()`/`repeats(&words, last, op, args)`: chamadas idÃªnticas consecutivas na gravaÃ§Ã£o fina sÃ£o fundidas num registro sÃ³. `+114/âˆ’2`. |
| `0d2fea1a` | trustno1-coder | Merge pr/1097 into wave-3 | `Config::load`: `VICTORY_CONFIG` apontando para arquivo inexistente continua erro fatal, mas o `victory.toml` padrÃ£o ausente passa a ser `None` sem erro, com `ErrorKind` tratado. `+125/âˆ’21`. |
| `8dae57aa` | trustno1-coder | Merge pr/1098 into wave-3 | `VICTORY_KEYS_FROM=world`: as teclas roteirizadas passam a contar do **primeiro quadro do mundo** (primeiro de 500+ draws, `victory_gpu::world_since`), e nada Ã© pressionado antes â€” a rota comeÃ§a no mesmo ponto qualquer que seja o tempo de carregamento. `+87/âˆ’10`. |
| `931585e6` | trustno1-coder | Merge pr/1758 into wave-6 | `LATE_STATS` de 19 para 20 contadores, com o novo `cut_waiting`: submissÃµes juntadas sÃ£o cortadas antes da primeira parte que espera por voos, para as partes anteriores irem Ã  placa sem espera. `+73/âˆ’20`. |
| `fb0a48b6` | trustno1-coder | Merge pr/1441 into wave-4 | `BATCH_SPARES`: pool comum de buffers de *scratch* dos lotes de *clamp*, 512 mantidos (64 KiB cada). Antes cada lista guardava os seus para sempre â€” **12.719 buffers, 3,2 GB pelo sistema, em oito minutos numa placa de 16 GB** (medido em 2026-11-27). `+40/âˆ’3`. |
| `4c919ede` | trustno1-coder | Merge pr/1760 into wave-6 | Novo `FRONT[4]` de estatÃ­stica: tempo gasto peneirando refreshes que nÃ£o copiam nada, perguntando o *write watch* adiantado e nas cÃ³pias das threads, impresso na linha de *split*. `+54/âˆ’1`. |
| `42161359` | trustno1-coder | Merge pr/1442 into wave-4 | `shadow.rs`/`watch.rs`: some a estrutura `Copied` (pÃ¡ginas + duas faixas com nÃºmero de pergunta) e o controle de *write watch* Ã© refeito; `land.rs` e `host/send.rs` acompanham. `+723/âˆ’159` em 6 arquivos. |
| `28791e50` | trustno1-coder | Merge pr/1761 into wave-6 | `AMONG[4]`: a mesma estatÃ­stica de refresh, restrita aos passos com muitos refreshes (*flushes*), impressa como "refreshes among the steps per frame". `+66/âˆ’1`. |
| `092ec054` | trustno1-coder | Merge pr/1444 into wave-4 | `take_movie_plane` passa a respeitar `VICTORY_MOVIE_GATE=1` (desligado por padrÃ£o): no mundo aberto o tÃ­tulo chama o player Bink **cerca de uma vez por present** (194 sinais Bink em cinco segundos, dois filmes abertos, RTX 5080), cada chamada renova o *lease* e a geraÃ§Ã£o de quadros ficava desligada. Com o portÃ£o desligado, `MOVIE_PLANE_MISSES` conta as chamadas. `+28/âˆ’0`. |
| `0cbaecf2` | trustno1-coder | Merge pr/708 into wave-2 | `play-foxhound.ps1`: com `GTA6_ADA_MFG=1` exige `dxgi.dll` e `renodx-mfgunlock.addon64` em `target/<build>/ada-mfg` (host ReShade com diretÃ³rio de aplicaÃ§Ã£o prÃ³prio) e falha com mensagem se faltar. `+19/âˆ’0`. |
| `78d9ede4` | trustno1-coder | Merge pr/1089 into wave-3 | O MFG Unlocker passa a ser carregado sÃ³ num start **com geraÃ§Ã£o de quadros ligada ou pronta** (antes era carregado sempre), e o README acompanha. `+53/âˆ’8`. |
| `326b59b5` | trustno1-coder | Merge pr/1448 into wave-4 | Launcher novo por mÃ¡quina: `Play-MyRig.cmd`, `scripts/play-rig.ps1` (937 linhas: nÃºcleos rÃ¡pidos/lentos, placa e memÃ³ria, memÃ³ria que o Windows ainda comita, disco, monitor), `watch-rig.ps1` (186), testes Pester (230) e `docs/rig-launcher.md`. `+1.518/âˆ’0`. |
| `b35cc854` | trustno1-coder | Merge pr/142 into wave-1 | Mouse look para tÃ­tulo que sÃ³ lÃª gamepad: o movimento do mouse capturado vira o stick direito e os botÃµes viram gatilhos. `VICTORY_MOUSE_CAPTURE=1` obrigatÃ³rio; `VICTORY_MOUSE_STICK=0` desliga; `_SENS` (0,06 por pixel), `_FLOOR` (0,25, acima da zona morta) e `_INVERT_Y`. `+92/âˆ’2`. |
| `b7165cf3` | trustno1-coder | Merge pr/214 into wave-1 | `PLAY_FRAMEGEN.cmd`: o modo `check` passa a sair com o `errorlevel` da verificaÃ§Ã£o ("a failed check says so"), em vez de sempre 0. `+6/âˆ’5`. |
| `2a255a2c` | trustno1-coder | Merge pr/1096 into wave-3 | `pipeline.rs` separa `stores` de `stores_by_address` por programa (`classify_stores`), em vez de tratar os dois como o mesmo teste "algum programa escreve". `+52/âˆ’39`. |
| `474c8a17` | trustno1-coder | Merge pr/1099 into wave-3 | `scripts/bench.ps1` (974 linhas): roda o tÃ­tulo sem vigilÃ¢ncia com o build de diagnÃ³stico, dirige os menus atÃ© o mundo e resume tempos de quadro â€” mediana/mÃ©dia, p99, fps por faixa de draws, amostras de carga e capturas. `+1.086/âˆ’2`. |
| `3bca1000` | trustno1-coder | Merge pr/1762 into wave-6 | `mirror.rs` (387 linhas): sem os raios do tÃ­tulo, a vista do espelho tem sÃ³ a luz direta do sol (um cÃ´modo fica preto). Uma passada prÃ³pria, antes do desenho do cÃ©u, soma Ã  imagem iluminada a luz ambiente multiplicada pela cor de cada texel. `+488/âˆ’0` em 6 arquivos. |
| `861c2a74` | trustno1-coder | Merge pr/709 into wave-2 | `lower.rs`: `root_memory` ganha um parÃ¢metro extra (`None`) e o `Lowered` de teste passa a expor `cmp_preds`/`selects`, para testar acessos guardados. `+166/âˆ’6`. |
| `437b73e8` | trustno1-coder | Merge pr/713 into wave-2 | `play.ps1` muda o padrÃ£o de `VICTORY_D3D12_DRED` para `faults`, com o comentÃ¡rio medindo **~37 ms de tempo de placa por quadro** em RTX 2080 Ti com os *breadcrumbs* depois de cada comando. `+4/âˆ’1`. |
| `a83daead` | trustno1-coder | Merge pr/1450 into wave-4 | `emit/mod.rs`: quando o rebaixamento devolve `NO_WAVE32_LOWERING` para um `cs` wave64 de 64 threads que `known_write_only_kernel(digest)` reconhece, tenta de novo com `lds::with_known_write_only_retry`; `VICTORY_LDS_WRITE_ONLY_OK` desliga a exceÃ§Ã£o. `+77/âˆ’2`. |
| `63e1bcca` | trustno1-coder | Merge pr/711 into wave-2 | `crash.rs`: `instruction_bytes` passa a devolver `Option` e ler no mÃ¡ximo 15 bytes **da pÃ¡gina que faltou**, porque a pÃ¡gina pode ficar ilegÃ­vel antes de o relatÃ³rio ser escrito â€” antes a leitura podia faltar dentro do prÃ³prio tratador. `+62/âˆ’18`. |
| `85964c04` | trustno1-coder | Merge pr/1458 into wave-4 | `Spare::trim_to(most)`: libera o **prefixo mais antigo** atÃ© o limite de pressÃ£o, preservando os pedaÃ§os devolvidos mais recentemente e a ordem para reuso de tamanho exato; `trim_spare_uploads` passa a usÃ¡-lo. `+73/âˆ’30`. |
| `bbac6154` | trustno1-coder | Merge pr/1101 into wave-3 | `gameinput/menu_pad.rs` (99 linhas) + testes (199): um pad de stand-in para o menu de configuraÃ§Ãµes, com `SettingsPadMode`, comparando a leitura convidada completa a cada poll. `+471/âˆ’32` em 10 arquivos. |
| `c7ad22ab` | trustno1-coder | Merge pr/1104 into wave-3 | `pipeline/make.rs`: `promotions_since_sweep` conta promoÃ§Ãµes e a fila varre entradas `early` obsoletas num worker sÃ³ depois de promoÃ§Ãµes suficientes para pagar a varredura (`>= early_slots.div_ceil(2)`). `+36/âˆ’0`. |

## Pull requests abertos (50)

Acima do cursor `#1923`; a janela de `gh pr list --limit 50` vai de `#2532` a `#2636`, entÃ£o o total real Ã©
**â‰¥ 50**. Todos criados entre `13:53Z` e `15:18Z`. Nenhum por hash no catÃ¡logo.

| # | TÃ­tulo | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| #2532 | Compose: keep filtered source rectangles inside their crop | recorta retÃ¢ngulos filtrados dentro do crop | nÃ£o |
| #2535 | GPU: disable implicit stream depth test without a DSV format | desliga teste de profundidade implÃ­cito sem DSV | nÃ£o |
| #2538 | GPU memory: split the copy admission from its allocation, and use the title's own backing where it can be opened | separa admissÃ£o de cÃ³pia da alocaÃ§Ã£o e usa *backing* do tÃ­tulo | nÃ£o verificado (Ã¡rea de `D-17`) |
| #2542 | GPU: keep bound render and depth targets alive on command lists | mantÃ©m alvos ligados vivos na lista | nÃ£o verificado (Ã¡rea de `D-17`) |
| #2543 | Textures: XOR modes detiled from one address part per axis (x3.8-4.5) | detile de modos XOR por eixo (ganho medido 3,8â€“4,5Ã—) | nÃ£o |
| #2545 | Prompts follow the controls: keys under mouse and keyboard, pad buttonâ€¦ | prompts seguem o controle ativo | nÃ£o |
| #2547 | GPU: reject overflowing rectangle vertex ranges | recusa faixa de vÃ©rtice de retÃ¢ngulo que estoura | nÃ£o |
| #2548 | Frame generation artifacts fix (aliased render targets off), FAST INPUT, F1 profiles, swap buffers switch, experimental DLSS 5 path | pacote de correÃ§Ãµes e experimentos de frame generation | nÃ£o |
| #2549 | victory-gpu: bound let_go_idle sweep and back off empty slot_evict passes | limita a varredura e recua quando nÃ£o hÃ¡ o que evictar | nÃ£o verificado (Ã¡rea de `D-17`) |
| #2551 | GPU: start allocation_info running alignment at 1 | alinhamento inicial 1 em `allocation_info` | nÃ£o |
| #2553 | GPU: implement ClearState on command lists | implementa `ClearState` | nÃ£o |
| #2554 | Avoid temporary allocations when binding render targets | evita alocaÃ§Ã£o temporÃ¡ria ao ligar alvos | nÃ£o |
| #2556 | GPU: bound shadow buffer lookup by maximum registered size instead of 64 entries | limita busca por tamanho mÃ¡ximo em vez de 64 entradas | nÃ£o |
| #2565 | panel: a re-shown panel starts its window over | painel reaberto reinicia a janela | nÃ£o |
| #2566 | overlay: a failed box is retried when the picture changes | caixa falha Ã© retentada quando a imagem muda | nÃ£o |
| #2567 | panel: F3 gathered on a thread of its own, every 10 ms | F3 em thread prÃ³pria a cada 10 ms | nÃ£o |
| #2568 | diagnostics: the build compiles again | build de diagnÃ³stico volta a compilar | nÃ£o |
| #2569 | faultbook: the window's end writes the book once | fim da janela escreve o livro uma vez | nÃ£o |
| #2570 | Report dynamic descriptor allocation pressure (draft) | telemetria de pressÃ£o de descriptor dinÃ¢mico | nÃ£o |
| #2571 | Benchmark tools: compare VIctory play sessions and sample memory | ferramenta de comparaÃ§Ã£o de sessÃµes | nÃ£o |
| #2576 | play: respect last-wins unset for VICTORY_FORCE_MFG_RTX40 | respeita unset do switch | nÃ£o |
| #2577 | Deduplicate LIVE pipeline tracking and honor VICTORY_LIBRARY_DIR + writer lock in compact() | dedup de LIVE e lock de escritor no compact | nÃ£o |
| #2578 | compilemem: isolate transient compile spikes & guard deferred compiles from refused/retry | isola picos de compilaÃ§Ã£o e protege compilaÃ§Ãµes adiadas | nÃ£o |
| #2580 | Stop long freezes on pipeline compiles | trava longa na compilaÃ§Ã£o de pipeline | nÃ£o verificado (Ã¡rea de `D-01`) |
| #2581 | run: gate play::load_mods() behind #[cfg(windows)] and execute | correÃ§Ã£o de build nÃ£o-Windows | nÃ£o |
| #2583 | GameInput: native mouse and keyboard no longer hide the XInput pad (#2436) | mouse/teclado nÃ£o escondem mais o pad | nÃ£o |
| #2585 | Loader: resume late faults through recorded console instruction replacements (#2393) | retoma faltas tardias por substituiÃ§Ãµes gravadas | nÃ£o verificado (Ã¡rea de `D-19`) |
| #2586 | compilemem: skip learning when private bytes are unavailable (#2408) | pula aprendizado sem `private bytes` | nÃ£o |
| #2587 | [pr-perf] Eliminate per-submission allocation churn and O(N^2) grouping in card_before, card_record, and send::take | remove churn por submissÃ£o e agrupamento quadrÃ¡tico | nÃ£o |
| #2588 | findings: what a 12 GB card does with Series X, and where its Series S frame goes | documento de mediÃ§Ã£o em 12 GB | nÃ£o â€” Ã© documento |
| #2591 | victory-gpu: restore VRAM eviction under host RAM pressure and recycle alias_rt overflow tiles | devolve evicÃ§Ã£o sob pressÃ£o de RAM e recicla tiles | nÃ£o verificado (Ã¡rea de `D-17`) |
| #2593 | Diagnostics build: compile again | build de diagnÃ³stico | nÃ£o |
| #2599 | diagnostics: add performance log analyzer | analisador de log de desempenho | nÃ£o |
| #2600 | gpu: levels on demand on a budget up to 12 GiB, not 8 | sobe o orÃ§amento de 8 para 12 GiB | nÃ£o |
| #2604 | perf(watch): single-pass ask_once with hoisted OWNED/tell_watch and KEPT fast-path skips | passe Ãºnico no *write watch* | nÃ£o |
| #2605 | perf(descriptor): batch texture recheck claims in heap_textures pass | lote de recheck de textura | nÃ£o |
| #2606 | gpu: scope card-compare and card-steps prelude UAV barriers to touched buffers | barreira UAV sÃ³ nos buffers tocados | nÃ£o |
| #2607 | gpu: compact unpublished RemapQueue bursts and advance cursor on empty refreshes | compacta rajadas e avanÃ§a cursor | nÃ£o |
| #2608 | gpu: gate sampled_lately on consumed readback, accelerate held sweeps, and prioritize visible missing textures | condiciona ao readback consumido e prioriza textura visÃ­vel faltante | nÃ£o |
| #2614 | Console instructions: a fault raced by its own patch runs the new bytes | falta corrida pelo prÃ³prio patch roda os bytes novos | nÃ£o verificado (Ã¡rea de `D-19`) |
| #2615 | Policy: the size-limit test checks the size limit itself | o teste do limite checa o limite | nÃ£o |
| #2616 | gpu: a pipeline refused for want of memory is asked for again, not refused for the run | pipeline recusado por memÃ³ria Ã© pedido de novo | nÃ£o |
| #2618 | GPU: buffer lookups also look through the buffers over 1 MiB when the 64 entries below an address hold none of it | busca tambÃ©m buffers acima de 1 MiB | nÃ£o |
| #2620 | Restore Windows CI on main (draft) | CI do Windows | nÃ£o |
| #2623 | shader: coalesce single-pred blocks and fold dead diamonds in DXIL opt | funde blocos e dobra diamantes mortos no opt | nÃ£o |
| #2628 | Bench: a run without -RayTracing is recorded as "default", not "default (on)" | rÃ³tulo do bench | nÃ£o |
| #2630 | Prompts follow CONTROLS: no key caps in GAMEPAD and DUALSENSE modes | prompts sem teclas nos modos de pad | nÃ£o |
| #2632 | Test display-plane view selection in default builds | teste de seleÃ§Ã£o de view de plano | nÃ£o |
| #2633 | texture: the spare detile pool trims under pressure | pool de detile poda sob pressÃ£o | nÃ£o |
| #2636 | Calibrate replay GPU timing and report resource usage | calibra tempo de GPU do replay | nÃ£o |

## Pull requests mesclados (275)

`merged_at` entre `2026-11-29T08:16:53Z` e `2026-11-29T08:17:00Z`, todos no mesmo lote de sete segundos. A coluna final traz o ramo do PR e marca que o diff **não foi lido** — o teto de 40 commits desta execução ficou nos merges de ramo de `02:19Z`–`02:22Z`.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| #1802 | Host: VICTORY_SETTLE_UNLOCKED=1 waits for the relay's landings in settle_now without the submission lock | `22395d42` | ramo `nv/settle-unlocked`; diff não lido |
| #1908 | Watch: avoid VirtualQuery in write-fault waits using OPEN_DONE (VICTORY_FAULT_ASK) | `60600429` | ramo `port/foxhound-fault-ask`; diff não lido |
| #1823 | Use pageable process memory for CPU-only GPU buffer mirrors | `f5fa635f` | ramo `perf/pageable-card-mirrors`; diff não lido |
| #1700 | Shaders: the ray-tracing structure builder's three wave64 programs on 32-lane hosts (exact, no write-only shortcut) | `e19b4cab` | ramo `wave32-structure-builder`; diff não lido |
| #1715 | Draws: fresh tables with no constant views are shared by a frame's lists, refcounted (VICTORY_SHARED_TABLES=1) | `20ef343a` | ramo `nv/shared-tables`; diff não lido |
| #1587 | Shadows: title buffer copies of 1 MiB and up go to the card's memory on 16 GB cards, the CPU compared 82-100 MB of 1-4 MiB copies a frame | `26ef4076` | ramo `nv/card-buffers-1mib`; diff não lido |
| #1584 | Pipelines: translate ms in the shader translated line | `eb2ccc88` | ramo `nv/translate-ms`; diff não lido |
| #1610 | Show stock Victory keyboard prompts in game | `08d0d6fa` | ramo `keyboard-prompts-only`; diff não lido |
| #1564 | feat(diagnostics): trace GPU submission and resource retirement stalls | `3dfab248` | ramo `codex/gpu-stall-diagnostics`; diff não lido |
| #1588 | Textures: zeros for a texture's first contents and new levels come from one shared buffer in card memory, not an upload buffer per copy (VICTORY_SHARED_ZEROS) | `676c3c3c` | ramo `nv/shared-zeros`; diff não lido |
| #1664 | Capture: saved frames go ahead with their present and a thread writes the PNG (VICTORY_CAPTURE_AHEAD=1) | `4bc8c324` | ramo `nv/capture-ahead`; diff não lido |
| #1619 | VICTORY_HOT_AB: switches that flip while the title runs, driven by a file, with per-segment frame times (off by default) | `7edf6b7a` | ramo `pr/hot-ab`; diff não lido |
| #1609 | Laptop (RTX 5060 8 GB, 8-core) findings: title watchdog quit, logging off the hot threads, ultraperformance in the launcher | `a06751bf` | ramo `perf/laptop-cpu-and-stalls`; diff não lido |
| #1681 | Trace loose pipeline shader metadata and first use | `7d9bb349` | ramo `codex/loose-pipeline-trace`; diff não lido |
| #1545 | feat(diagnostics): trace Xbox physical page backing lifetimes | `f8f42ba8` | ramo `codex/xmem-backing-section-diagnostics`; diff não lido |
| #1542 | Fix ds_bpermute_b32 lane selection on Wave32 hosts | `a9f52960` | ramo `fix/wave32-backward-permute`; diff não lido |
| #1546 | Panel: CPU, the PC's free memory, commit left and two-minute graphs on F3 | `7c8f1bd9` | ramo `tik/panel-graphs`; diff não lido |
| #1551 | Textures: streamed-out copies go first, neutral for gone slots, fuller blocks; soft budget and spare block cap | `b986feb5` | ramo `tik/texture-memory`; diff não lido |
| #1547 | Restrict title DLL loading to simple file names | `de2574d0` | ramo `patch-5`; diff não lido |
| #1558 | play-foxhound.ps1: victory.exe's NVIDIA and AMD files are found too | `f0b40bb0` | ramo `fix/script-finds-victory-exe-sdk`; diff não lido |
| #1524 | Check pipeline stream subobject bounds | `0c1e1056` | ramo `patch-2`; diff não lido |
| #1557 | Slot eviction: a slot another thread is making is not waited for (a freeze with the sampled marks) | `c2135dc5` | ramo `fix/slot-evict-deadlock`; diff não lido |
| #1541 | Publish written depth planes before later draws in the same list | `ce821609` | ramo `fix/same-list-depth-plane-publication`; diff não lido |
| #1552 | Fail victory config on policy violations | `3ea030d1` | ramo `patch-6`; diff não lido |
| #1662 | cores: the V-Cache placement of #1093 opt-in (VICTORY_CACHE_CORES=1): on a 9950X3D it costs 28 % of the median fps | `a908ddce` | ramo `cache-cores-opt-in`; diff não lido |
| #1625 | Pipelines: driver compiles are admitted by memory, and put off rather than refused | `35b0ff2c` | ramo `up/compile-memory`; diff não lido |
| #1607 | perf(cache): coalesce identical concurrent cache misses with self-cleÔÇª | `78c71e5c` | ramo `perf/virex-singleflight-cache`; diff não lido |
| #1695 | Landing: VICTORY_LAND_READS=1 counts first touches of landed pages, made no-access | `7538220a` | ramo `nv/land-reads`; diff não lido |
| #1355 | Tests: validate copied D3D12 descriptors through GPU-visible semantics | `fe846763` | ramo `nv03/descriptor-semantic-validation`; diff não lido |
| #1554 | List calls by method and stage (VICTORY_CALL_STATS=1), capture by time, unwatched memory named | `049a1732` | ramo `tik/diag-call-stats`; diff não lido |
| #1335 | streamline: send the back buffer extent, not 0x0, when clearing frame generation tags | `6835a678` | ramo `fix-streamline-zero-extent`; diff não lido |
| #1345 | perf(gpu): dedup GpuWrite/declared in Batch, reuse front_spans, zero-copy Arc card_dirty, 1-pass send::take | `0d5b7de2` | ramo `pr/submit-batch-and-card-dirty-perf`; diff não lido |
| #1411 | Reduce memory use on 8 GiB GPUs | `a2a227f4` | ramo `codex/memory-8gb`; diff não lido |
| #1468 | Title memory by address: per-frame timings on its log line (log only) | `f1a5b860` | ramo `pr/memory-by-address-timings`; diff não lido |
| #1465 | Place single-page aliases without building run lists | `87f283c1` | ramo `codex/single-page-alias`; diff não lido |
| #1442 | gpu: lock-free refresh checks, single-lock scoped pool, and zero-clone card_dirty (rebased #1094) | `42161359` | ramo `pr/lockfree-refresh-pool-v2`; diff não lido |
| #1246 | Docs: the stops seen most often, by their address in crashes.log | `35499c4c` | ramo `docs/crash-addresses`; diff não lido |
| #1271 | GPU: support multi-frame generation (3X-6X) on RTX 50 by sizing swap chain buffers and options (#1233) | `8688d18f` | ramo `fix/framegen-mfg-multiplier-buffers`; diff não lido |
| #1614 | Steam can start the script launcher, and victory run loads MFG Unlocker | `404b1e93` | ramo `steam-launcher`; diff não lido |
| #1762 | Mirrors: the mirror's view is given the light around (shows with #1541) | `3bca1000` | ramo `pr/mirror-light`; diff não lido |
| #1240 | perf(shader): borrow unpatched native code during IR construction | `da36ecbe` | ramo `perf-shader-borrow-unpatched-code`; diff não lido |
| #1596 | DirectStorage: requests reuse a worker's buffers, within one budget | `a68640af` | ramo `up/dstorage-buffers`; diff não lido |
| #1573 | Textures picked by index: keep looking at the ones the title paints through another view (VICTORY_PAINTED_EVERY) | `241a5362` | ramo `pr-painted-textures`; diff não lido |
| #1316 | A changed executable is told what starts without the 1440p patch (#1300) | `a19f2a7c` | ramo `fix/changed-exe-advice`; diff não lido |
| #1286 | port: default constants port off on Ampere adapters (#1223) | `0e523e14` | ramo `fix/port-constants-ampere-default`; diff não lido |
| #1282 | GPU: extrapolate packed RGB10A2 UNORM rectangle attributes | `cb6443ea` | ramo `fix/rect-packed-unorm`; diff não lido |
| #1284 | Decode signed 16-bit normal target captures as signed channels | `dc49a30f` | ramo `fix/signed-normal-capture`; diff não lido |
| #1462 | Count failed descriptor-table binds separately | `d9ec9e1c` | ramo `codex/descriptor-drop-stats`; diff não lido |
| #1464 | Reuse temporary lookup tables for declared writes | `a013322b` | ramo `codex/declared-write-scratch`; diff não lido |
| #1459 | GPU: release presenter mutex before recursive two-plane fallback | `a91f9b1e` | ramo `fix/presenter-lock-drop`; diff não lido |
| #1460 | Move shader lowering tests into their own module file | `8a6cfac1` | ramo `qa/1429-shader-module-size`; diff não lido |
| #1471 | Keep required staging available after prefetch deferral | `ce198bc7` | ramo `codex/staging-backoff`; diff não lido |
| #1473 | Verify the whole texture backing before pressure reclaim | `9927d569` | ramo `codex/host-texture-reclaim`; diff não lido |
| #1467 | Return dynamic slots once the relay fence has completed | `1a7fa58e` | ramo `codex/descriptor-release-after-fence`; diff não lido |
| #1469 | Require the final narrowing before a descriptor access | `b816bfe5` | ramo `codex/waterfall-final-mask-proof`; diff não lido |
| #1418 | (Opt-in, +1 fps in light scenes) Prepare the next submission while the last one is sent (VICTORY_SUBMIT_SPLIT, VICTORY_OFF_LINE) | `a700ae12` | ramo `pr/submit-split-v2`; diff não lido |
| #1425 | perf(gpu): VRAM DEFAULT sampled-slot marks with async present readback, WaveIsFirstLane dedup, and shader cache key fix | `66566be2` | ramo `perf/sampled-marks-vram-wave`; diff não lido |
| #1414 | Avoid unused VRAM slack for oversized COPY-queue transfers | `b5c5bbb2` | ramo `perf/upq-bounce-size`; diff não lido |
| #1417 | Launcher: the game writes its log itself, not through a PowerShell pipe (a log line held the thread that wrote it) | `3e104546` | ramo `launcher/log-without-pipe`; diff não lido |
| #1450 | Restore Wave32 lowering for known compute kernels | `a83daead` | ramo `codex/wave32-known-lds-retry`; diff não lido |
| #1458 | Drain pressure-evicted chunks without repeatedly shifting the free list | `85964c04` | ramo `perf/linear-pressure-drain`; diff não lido |
| #1431 | GPU: forward all dimensions of direct mesh dispatches | `6a3e77c3` | ramo `fix/nvidia-direct-mesh-grid`; diff não lido |
| #1441 | Indirect batches: scratch buffers go to a pool when their list has run | `fb0a48b6` | ramo `fix/indirect-batch-buffers`; diff não lido |
| #1515 | GPU: the staging pool stays on with VICTORY_TEXTURE_POOL=0 | `23c879dd` | ramo `pr-staging-pool`; diff não lido |
| #1517 | Shaders: the two clippy errors that stop main's clippy in lower.rs | `d5cadc49` | ramo `fix/shader-clippy`; diff não lido |
| #1509 | Route FSR display presents through Streamline | `1b89654b` | ramo `codex/fsr-streamline-present`; diff não lido |
| #1514 | victory play: say what DLSS being off turns off (#1445) | `caedf835` | ramo `fsr-dlss-off-notice-1445`; diff não lido |
| #1537 | Shaders: console waves' pair meetings stop writing when they run out, and do not wait for a half that left | `b8a2a7eb` | ramo `up/wave-pair-meet`; diff não lido |
| #1538 | Shaders: exact rewrites of float maximum, minimum and median on any host | `b8e4dd4e` | ramo `up/minmax-exact`; diff não lido |
| #1527 | CI: clippy and the file-size policy green on main after the 28 November merges | `7edc6492` | ramo `fix/clippy-1128-merges`; diff não lido |
| #1530 | Fix source offsets in upcopy readback | `2d40dbd6` | ramo `patch-3`; diff não lido |
| #1491 | Place small textures at 4 KiB in the pool | `26ae1a20` | ramo `pool-small`; diff não lido |
| #1493 | Policy: the file-size limit is 1 MiB, over the translator's 688 KiB lower.rs (fixes #1429) | `83e1b3b0` | ramo `fix/policy-size-limit`; diff não lido |
| #1488 | Stream BCPack decoding and compact its lookup tables | `f3772ed7` | ramo `contrib/bcpack`; diff não lido |
| #1490 | Apply coupled frame-rate patches atomically | `b74ba2b9` | ramo `contrib/frame-pacing`; diff não lido |
| #1505 | Preload: the shader step prints its progress against a real total (#1423) | `80f43d5d` | ramo `preload-total`; diff não lido |
| #1508 | Distinguish descriptor slot exhaustion from fragmentation | `cc249adb` | ramo `codex/descriptor-miss-cause`; diff não lido |
| #1495 | play-foxhound.ps1: -NoMenu leaves out what the F1 menu saved | `2d578023` | ramo `pr/launcher-no-menu`; diff não lido |
| #1503 | diagnostics: print in-memory bytes per group in the memory map (#756) | `dba7be68` | ramo `copystat-group-in-memory`; diff não lido |
| #1489 | Read warm shader cache entries without a metadata probe | `f9e52e9c` | ramo `contrib/cache-read`; diff não lido |
| #1504 | Wave64 programs exact on 32-lane cards (37 ÔåÆ 0 refused in shaders.rpf), upload guard, placed views over host-written textures | `0f0ec9d4` | ramo `wave64-folded-v2`; diff não lido |
| #1510 | Console API conformance: runtime, GPU, DirectStorage, XG, XMem and audio calls the title makes | `dda28fb1` | ramo `fix/gdk-conformance`; diff não lido |
| #1124 | Pipelines: VICTORY_HELD_FRAME_MS=<ms> stops pipeline waits once a frame has gone that long without a present, so a cold library never holds it to the title's 30 s watchdog | `6c9ad7cc` | ramo `nv/held-frame`; diff não lido |
| #1128 | Report exact frame deadline counts and DXGI present outcomes | `59ae74f7` | ramo `perf/pacing`; diff não lido |
| #1132 | fix(gpu): disable DXGI Alt+Enter exclusive fullscreen on FSR 3 swap chain | `6b050617` | ramo `pr/fix-fsr-alt-enter`; diff não lido |
| #1155 | Words of the title's image held at given values (VICTORY_IMAGE_HOLD, off by default): a fixed world clock for A/B runs | `be203aa3` | ramo `feat/image-hold`; diff não lido |
| #1162 | Record host memory and cgroup pressure independently of GPU sampling | `4dc86ef9` | ramo `diag/linux-cgroup-sampler`; diff não lido |
| #1143 | fix(diagnostics): preserve traces and report frame and scan results accurately | `80ca422c` | ramo `fix/audit-diagnostics`; diff não lido |
| #1133 | perf(gpu): filter no-op refresh spans before ask_ahead and chunk wide_each | `d5c8861f` | ramo `pr/perf-refresh-filter-wide-each`; diff não lido |
| #1137 | perf(gpu): coalesce card-step staging reads behind an opt-in | `4a4ea352` | ramo `port-foxhound-card-step-copies`; diff não lido |
| #1121 | Crash: VICTORY_STACKS_AT_KILL=1 prints every thread's stack when the title writes to address 0, its GPU watchdog's kill | `9c317f33` | ramo `nv/stacks-at-kill`; diff não lido |
| #993 | Relay: a fence wait cut short by a lost device says so, not "fence 18446744073709551615" | `3d8c3359` | ramo `diag/lost-device-fence-message`; diff não lido |
| #1461 | Record preludes that only queue GPU detiling | `ffe3b4b6` | ramo `codex/prelude-detile-only`; diff não lido |
| #1002 | fix(input): pause mouse capture and warp while dragging or resizing the window | `6ee15af7` | ramo `pr/fix-mouse-warp-window-drag`; diff não lido |
| #994 | Test card-copy allocation pressure on an 8 GB GPU | `99d5c0c1` | ramo `codex/low-vram-buffer-pressure-test`; diff não lido |
| #1112 | Shader: verify the software adapter before creating a WARP device | `1389a221` | ramo `review/shader-warp`; diff não lido |
| #1118 | xmem: retry commit() after dropping spare upload buffers on pressure (fixes #1049) | `7787fe1a` | ramo `fix/commit-retry-on-pressure`; diff não lido |
| #1106 | Add experimental FSR 4 frame generation on AMD | `1d5c8779` | ramo `experimental/fsr4-frame-generation`; diff não lido |
| #1108 | fix(loader): keep Windows crash handling out of portable builds | `994f6ea9` | ramo `fix/loader-windows-crash-module`; diff não lido |
| #1163 | Bound the D3D12 list and upload workload in a smoke profile | `0cdf405b` | ramo `diag/list-memory-smoke`; diff não lido |
| #1322 | perf(gpu): split CardShared out of CARD_WORK lock and avoid full-plan flags scan in relay gather | `b2b16e59` | ramo `pr/card-work-lock-and-gather-perf`; diff não lido |
| #1426 | Add a fenced D3D12 resource retention probe | `d522cb21` | ramo `tools/d3d12-resource-retention`; diff não lido |
| #1265 | GPU: compose BGRX scene planes with an RGBA overlay | `e15770d9` | ramo `fix/bgrx-display-planes`; diff não lido |
| #1321 | GPU: validate indirect argument and count ranges against their resources | `7b46785a` | ramo `fix/indirect-resource-bounds`; diff não lido |
| #1497 | GPU: index TextureQueue by due frame (VICTORY_DUE_INDEX) | `561fc512` | ramo `pr/due-index`; diff não lido |
| #1470 | Levels on demand that takes effect, a shader cache key for ray tracing, a hang on the present's fallback; a bus bench and an audit | `7139a683` | ramo `audit/phase-0-1`; diff não lido |
| #1438 | Thin lists: a state call repeated right after itself is left out of the stream (VICTORY_THIN_COALESCE=1, off by default) | `2a399362` | ramo `pr/thin-repeats`; diff não lido |
| #1506 | Coalesce concurrent speculative texture rechecks | `bee419d0` | ramo `codex/texture-recheck-coalescing`; diff não lido |
| #1253 | Preload used pipelines by default when a recorded list exists | `218896e4` | ramo `patch-1`; diff não lido |
| #1199 | docs/linux-proton: longer runs on an RTX 4090 (vkd3d-proton master, Xid 13/109, gamescope WSI) | `9ed6d1a4` | ramo `docs/linux-proton-rtx4090`; diff não lido |
| #1205 | XAsync: publish the final status before removing a completed call | `5cda61d6` | ramo `xasync-publish-before-remove`; diff não lido |
| #1170 | Timers: VICTORY_TIMER_LOG lines in release builds too, so they can be timed on the game clock | `b99ea2b2` | ramo `nv/timers-release`; diff não lido |
| #1182 | Report unavailable private-memory counters in the D3D12 memory example | `d0d7f259` | ramo `fix/list-memory-private-counter`; diff não lido |
| #1220 | Clarify the GPU mesh shader requirement in the README | `4c00367f` | ramo `docs/1201-mesh-shader-requirements`; diff não lido |
| #1224 | Profiler: unwind a copy of the sampled thread's stack (VICTORY_PROFILE no longer crashes the title) | `2bc81df8` | ramo `fix/profiler-stack-copy`; diff não lido |
| #1211 | get-nvidia-sdks.ps1: require valid NVIDIA signatures on downloaded DLLs | `1429cd9c` | ramo `verify-nvidia-signatures`; diff não lido |
| #1213 | Reclaim page-pool registry records on unregister | `7108ee33` | ramo `fix/reclaim-page-pool-records`; diff não lido |
| #1086 | Exercise the card-memory comparison on a hardware D3D12 adapter | `2132b626` | ramo `test/hardware-card-compare`; diff não lido |
| #1084 | Bound preload library workers by the number of eligible pipelines | `daec943a` | ramo `fix/preload-library-worker-count`; diff não lido |
| #1080 | Shader model check: ask the card the game runs on, not Windows' first adapter | `5db162cd` | ramo `fix/shader-model-on-the-game-card`; diff não lido |
| #1088 | victory-shader: bounds-check bitcode value lookups (#1065) | `33a49419` | ramo `fix/bounds-checked-value-lookup`; diff não lido |
| #1215 | CLI: one shader panic does not stop precompile (#1065) | `f666a630` | ramo `codex/issue-1065-preload-panic-containment`; diff não lido |
| #1217 | Series 1.0.2.1: the package's archives are checked before the title runs (port of Marvisak/VIctory#12, and more) | `395ffffb` | ramo `port/startup-archive-check`; diff não lido |
| #1089 | MFG Unlocker: loaded only at a start with DLSS frame generation (#955) | `78d9ede4` | ramo `fix/mfg-unlocker-only-with-framegen`; diff não lido |
| #1050 | Heap hooks: sync the title's view heap by what its stores wrote (VICTORY_HEAP_HOOKS=1) | `1cabab82` | ramo `heap-hooks`; diff não lido |
| #996 | GPU: fix indirect mesh dispatches when the console supplies only X | `6ed4006f` | ramo `fix/indirect-mesh-dispatch-x`; diff não lido |
| #1226 | Wine: safe file-backed XMem and compiler fixes for RTX 4060 Laptop | `8c9ad531` | ramo `wine-rtx4060-laptop`; diff não lido |
| #1104 | Release stale early pipeline entries after promotion | `c7ad22ab` | ramo `fix/release-promoted-queue-entries`; diff não lido |
| #1164 | DLSS MODEL: "AUTO" ÔÇö pick the right nvngx preset per resolution mode | `88501a7c` | ramo `feat/dlss-auto-preset`; diff não lido |
| #1042 | Frame generation: a card's model number is read past a mark in its name (#1028) | `f8165180` | ramo `fix/rtx-model-past-marks`; diff não lido |
| #1041 | XMem: title memory below 128 GiB, the by-address directory's reach (#218) | `c6bb4fb0` | ramo `fix/xmem-below-128gib`; diff não lido |
| #1038 | perf(xmem): write-watch large XMemAllocDefault allocations | `b977dbc6` | ramo `perf/watch-large-xmem`; diff não lido |
| #1204 | GPU: cache the raw SRV byte-bias flag when building the root bindings | `8c6cc8b9` | ramo `perf/cache-root-srv-bias-in-binding`; diff não lido |
| #1101 | Add opt-in controller navigation to the F1 settings menu | `bbac6154` | ramo `review/1061-controller-menu-input`; diff não lido |
| #1017 | Replay: sample depth and stencil using their copy layouts | `327da4d0` | ramo `fix/replay-depth-plane-pixel-probe`; diff não lido |
| #1033 | GPU: batch memory notifications from each landing job | `bb45e56c` | ramo `nvidia/perf-landing-notifications`; diff não lido |
| #1014 | Clip GPU-read-only PAGE_GRAPHICS_* sub-ranges from shader UAV writes (+16% FPS) | `2d53cf8e` | ramo `gpu-ro-uav-clipping`; diff não lido |
| #1009 | feat(victory-hle,victory-gpu): VICTORY_WINDOW_OFFSCREEN=1 keeps the title's window off every screen | `7b901923` | ramo `pr/offscreen-window`; diff não lido |
| #1006 | shader: SafeSingleWave widening for 64-lane compute shaders and IC SH integration | `029e252c` | ramo `pr/safe-single-wave`; diff não lido |
| #1099 | Bench: scripts/bench.ps1 on its own (from #1046), with a route from the world's first frame | `474c8a17` | ramo `bench/script`; diff não lido |
| #1059 | victory play: on Windows 10, a runtime in place and still below 6.6 names Windows' own floor, not only the driver (#1035) | `ad1f3b54` | ramo `launch/windows-10-runtime-advice`; diff não lido |
| #1185 | Mouse and keyboard: bindings read again after KEY BINDINGS, also after a file that did not read | `64683d86` | ramo `fix/mnk-bindings-read-again`; diff não lido |
| #1097 | fix(config): report invalid configuration file paths | `0d2fea1a` | ramo `fix/config-file-errors`; diff não lido |
| #1154 | victory.exe: a copy of Windows' d3d12.dll beside it is set aside for System32's (#1035) | `39dfea3d` | ramo `fix/d3d12-from-system32`; diff não lido |
| #1096 | pipeline: classify stores in a single decode pass (#1055) | `2a255a2c` | ramo `fix/shader-classify-single-decode`; diff não lido |
| #1098 | Input: scripted keys from the world's first frame (VICTORY_KEYS_FROM=world) | `8dae57aa` | ramo `input/keys-from-world`; diff não lido |
| #1077 | play.ps1: run as the Series S at 1280x720 | `199b4ec2` | ramo `nv/play-series-s`; diff não lido |
| #1123 | Send: VICTORY_SEND_PASS_AWAY=1 makes the pass for changed words off the submitting thread, copies meanwhile | `d1589ad5` | ramo `nv/send-pass-away`; diff não lido |
| #770 | Tools: compare compute pipeline creation with first bind in play logs | `eb181546` | ramo `tools/compute-pipeline-timing-1128`; diff não lido |
| #677 | GPU: a method that is not implemented logs its four argument registers (port of Marvisak#1839) | `67678761` | ramo `fix/unimplemented-methods-log-arguments`; diff não lido |
| #834 | Watch: a late lock-free fault no longer undoes the guard taken since (#817) | `db643f97` | ramo `fix/watch-late-fault-817`; diff não lido |
| #670 | HLE: a refused audio heap allocation is told in the crash log (port of Marvisak#1720) | `41527608` | ramo `fix/apu-heap-refusals-logged`; diff não lido |
| #679 | victory-gpu: FSR 3 framegen needs DLSS upscaling, not DLAA (#663) | `35c85734` | ramo `fix/fsr-framegen-dlaa-guard`; diff não lido |
| #753 | Lifecycle: a WM_CLOSE to the window ends the title, as the close button does (#726) | `aa24adcf` | ramo `fix/wm-close-ends-the-title`; diff não lido |
| #687 | ci: resolve Clippy failures on main | `76ca5cd4` | ramo `ci/clippy-cleanup-8fc2254`; diff não lido |
| #705 | CI: clear the four clippy -D warnings errors on main | `66fbf262` | ramo `fix/ci-clippy`; diff não lido |
| #693 | gpu: fix alias liveness check, Memory::heaps drop eviction, and stream Bytecode UB | `2fbf1627` | ramo `fix/gpu-alias-liveness-heap-evict-stream-ub`; diff não lido |
| #698 | Loader: a clzero on a guarded line goes through the guard, not out of the run (Intel 0xc000001d; port of fxceless#1380) | `664b3002` | ramo `fix/clzero-on-guarded-line`; diff não lido |
| #728 | Fix warp_batch_charges_every_execution ordering, budget barriers, and REST=1 coverage | `88929dab` | ramo `fix/indirect-unit-tests`; diff não lido |
| #681 | Exclude DLAA from FSR 3 frame generation guard | `feb0022d` | ramo `fix/dlaa-fsr3-guard`; diff não lido |
| #708 | Launcher: allow an isolated RTX 40 frame-generation host | `0cbaecf2` | ramo `patch-1`; diff não lido |
| #709 | shader: check OOB_SELECT 1 root-view elements | `861c2a74` | ramo `fix/root-view-oob-select`; diff não lido |
| #928 | Get-D3D12.cmd: Microsoft's newer Direct3D 12 runtime for a build of your own, in one double-click (#861) | `5cfc57b2` | ramo `launch/get-d3d12-cmd`; diff não lido |
| #926 | docs/linux-proton: NVIDIA's shader cache under umu, the borderless window, Wine's HLSL compiler | `82d4004b` | ramo `pr/linux-notes`; diff não lido |
| #898 | XAsync: cleanup waits for provider calls under way, Terminate waits and cancels only its own, pool and timer threads bounded (port of VIctory-7900XTX #244 + #466) | `834fed1f` | ramo `port-228`; diff não lido |
| #953 | GPU: an upload buffer refused for want of memory is asked again once the spare scratch chunks are freed (#944) | `d75a0b5b` | ramo `fix/upload-oom-frees-spare-chunks`; diff não lido |
| #942 | Method tables with no room after their last method get slots that log | `c270955d` | ramo `table-margins`; diff não lido |
| #941 | Files: read the game's archives through the Windows file cache (faster loading) | `6c062cb4` | ramo `pr/file-buffered`; diff não lido |
| #869 | Preload progress window over the title's splash screen | `4b0ab475` | ramo `feat/preload-window`; diff não lido |
| #856 | DLSS: frame generation's state read past the card's memory budget counts too (#1482) | `880ccb56` | ramo `fix/dlss-out-of-vram-is-recorded`; diff não lido |
| #943 | Slot eviction: say what it did every 5 seconds | `706f8130` | ramo `diag/slot-evict-line`; diff não lido |
| #882 | Newer resource descriptions are 64 bytes, not 72: an array of them was read off its stride (device method 0x360) | `12cc48b1` | ramo `console-definitions`; diff não lido |
| #879 | HLE/Loader: confine host DLL loads to System32 and title DLL imports to title_dir | `b6563947` | ramo `fix/dll-load-policy-traversal`; diff não lido |
| #873 | Linux: fetch NVIDIA's DLSS files without PowerShell, and the Proton check of DLSS | `988fb313` | ramo `linux-dlss-fetch`; diff não lido |
| #1131 | Samplers: the composer's static sampler takes its place in the list | `a5c3b489` | ramo `sampler-compose`; diff não lido |
| #1126 | Attribute observed graphics queue gaps to lane states | `22dd3580` | ramo `perf/queue`; diff não lido |
| #1005 | fix(gpu): enable >65,535-group indirect dispatches on NVIDIA (`runs_wide`) | `aec28b30` | ramo `pr/wide-indirect-dispatches`; diff não lido |
| #724 | Watch tests: the tests that guard views of their own run one at a time (11 to 2 failures in 64 runs under load) | `67bf3db1` | ramo `test/watch-view-guard-tests-one-at-a-time`; diff não lido |
| #1085 | Compile the replay merge helper through the shared compiler and test its output | `9867c077` | ramo `fix/replay-merge-compiler`; diff não lido |
| #1022 | Add VICTORY_ALLOW_MODDED=1 to allow 1440p/upscaler patches on modded executables | `2824e212` | ramo `allow-modded-1440p`; diff não lido |
| #978 | Shaders: preserve FP16 rounding changes in whole-wave sections | `cd1c0637` | ramo `nvidia/port-fp16`; diff não lido |
| #974 | HLE: fail DirectStorage startup when no worker can start | `d38c28ee` | ramo `nvidia/fix-dstorage-worker-startup`; diff não lido |
| #972 | Slot eviction: what it did is in the frame-rate lines (#955) | `a9ad1b85` | ramo `diag/slot-eviction-line`; diff não lido |
| #1003 | perf(gpu): use runtime-dispatched AVX2 non-temporal stores for large snapshot copies | `cfd0f93b` | ramo `pr/perf-avx2-snapshot-copy`; diff não lido |
| #987 | GPU: share descriptor mirroring and test contiguous copies | `d61b5423` | ramo `nvidia/port-descriptor-mirrors`; diff não lido |
| #981 | Shaders: reject side effects in simulated whole-wave sections | `afb129a0` | ramo `nvidia/port-wave-side-effects`; diff não lido |
| #758 | Launchers keep VICTORY_HOME, VICTORY_ADAPTER and VICTORY_LOG (#751) | `6da58551` | ramo `fix/launcher-keep-victory-home`; diff não lido |
| #747 | DLAA only where its full-size scene fits: the title had no room for it (#663) | `f830cc2a` | ramo `fix/dlaa-series-s`; diff não lido |
| #734 | Docs: show how to select a GPU by name | `ab4ea6d2` | ramo `docs/599-select-gpu`; diff não lido |
| #779 | Warm-up: the quarantine follows the fingerprint, so an update tries those pipelines again | `b60d2894` | ramo `fix/warm-quarantine-follows-the-fingerprint`; diff não lido |
| #774 | Scripts: VICTORY_HOME is kept and followed, as victory.exe does (#751) | `4ca5b59a` | ramo `fix/scripts-keep-victory-home`; diff não lido |
| #843 | GPU: keep the remap history for every view heap, coalesced and bounded (port of Kamiloj9/victory-dlss 2023d5c8b) | `427b0fd5` | ramo `port/remap-history-queue`; diff não lido |
| #700 | GPU: a list's small first scratch chunk may be a kept 4 MiB one (port of fxceless#1367, first part) | `e32d481e` | ramo `perf/scratch-small-chunk-takes-a-kept-one`; diff não lido |
| #896 | Diagnostics: request a frame capture while the title is running | `05b5d3c0` | ramo `diagnostics/request-frame-capture`; diff não lido |
| #921 | Input: controller input keeps the display and the PC awake, as keyboard and mouse do (#893) | `90a230ce` | ramo `codex/controller-display-idle`; diff não lido |
| #713 | play.ps1: device-removed data keeps page faults only by default (breadcrumbs cost ~37 ms of card time a frame) | `437b73e8` | ramo `scripts/play-dred-faults-by-default`; diff não lido |
| #711 | Loader: a breakpoint's report shows its bytes, read through a checked read (port of Vice-Tay#359) | `63e1bcca` | ramo `fix/crash-report-instruction-bytes-checked`; diff não lido |
| #704 | gpu/descriptor: 2-level 64-bit bitmap DynamicSlots allocator and batched reclamation | `0ba6bf2f` | ramo `perf/dynamic-slots-bitmap-batch-release`; diff não lido |
| #837 | Loader/HLE: run the process-detach notices when a title calls ExitProcess | `39ea7543` | ramo `fix/exitprocess-detach-v2`; diff não lido |
| #836 | HLE/xgameui: a password text entry hides what is typed | `dba877a7` | ramo `fix/gameui-password-scope`; diff não lido |
| #835 | HLE/files: a title path's ".." stops at the mounted drive's root | `7a88bfcc` | ramo `fix/mount-root-dot-clamp`; diff não lido |
| #842 | GPU/diagnostics: count the pieces that differ on the relay and card merges | `309137ee` | ramo `fix/backdiffer-relay-count`; diff não lido |
| #841 | HLE/xmem: a page-mapping copy that cannot be served leaves the buffer it showed | `0a52f7d7` | ramo `fix/xmem-map-atomicity`; diff não lido |
| #839 | HLE/gameinput: a pad an all-zero receiver answers for is not a device | `96a5295a` | ramo `fix/gameinput-phantom-pad`; diff não lido |
| #805 | Input: Stadia controllers read from HID, over Bluetooth or USB | `391f8b75` | ramo `stadia-pad`; diff não lido |
| #799 | GPU: narrow placed-copy, enhanced-group, buffer and pipeline-sync barriers (VICTORY_NARROW_BARRIERS) | `061470e9` | ramo `pr/narrow-barriers`; diff não lido |
| #785 | Tests: views off their elements are placed from a window's start (flaky in one run in twenty) | `703c7465` | ramo `test/views-off-elements-from-a-window-start`; diff não lido |
| #825 | Card awake: only through frames of many submissions, not in menus (fixes #771) | `7328f208` | ramo `fix/card-awake-only-in-busy-frames`; diff não lido |
| #820 | docs: AGENTS.md, the repository guidelines for AI coding assistants | `a0de005e` | ramo `docs/repository-guidelines`; diff não lido |
| #601 | Improve F1 menu selection marker readability | `e12d494d` | ramo `fix/f1-selection-marker`; diff não lido |
| #667 | Loader: a crash report is appended in one write (port of Marvisak#2033) | `a2b429a1` | ramo `fix/crash-reports-one-write`; diff não lido |
| #506 | Pipelines: scalar ops s_pack/s_bitreplicate/s_bfm; device method 0x218 read, off by default (VICTORY_LOOSE_COMPUTE=1) | `56cb726d` | ramo `feat/loose-compute-pipelines`; diff não lido |
| #673 | Shader tests: no opcode of the ISA may crash the translator (port of Marvisak#2378) | `7467dd4d` | ramo `test/isa-census-never-panics`; diff não lido |
| #668 | F3: distinguish active frame generation from a one-frame present | `97bba032` | ramo `fix/f3-framegen-one-present`; diff não lido |
| #538 | XMem: a page mapping that cannot be served leaves the memory as it showed | `ef2a4235` | ramo `fix/xmem-remap-unknown-page`; diff não lido |
| #674 | formats/bcpack: strip-streaming, branchless rANS, and fast BC1-BC7 reconstruction | `5347fb7f` | ramo `perf/bcpack-strip-streaming`; diff não lido |
| #840 | HLE/gameinput: a reading-callback registration is refused like the platform | `6c1da78f` | ramo `fix/gameinput-reading-callback`; diff não lido |
| #210 | fix(play): fetch the D3D12 runtime on Windows 10 when no device is made | `b1a374f5` | ramo `fix/d3d12-fetch-when-no-device`; diff não lido |
| #838 | HLE/gameinput: the system button registration gets its own six arguments | `2b6eb838` | ramo `fix/gameinput-system-button-arity`; diff não lido |
| #750 | Series S: no DLAA, its 1920x1080 scene stops the game at the start (#707, #710) | `b66e3e36` | ramo `fix/series-s-no-dlaa-scene`; diff não lido |
| #214 | framegen: PLAY_FRAMEGEN.cmd check returns the check's answer | `b7165cf3` | ramo `fix-play-framegen-check-exit`; diff não lido |
| #283 | perf(gpu): lift slow-pipeline cap on warm library loads and boost waited-for workers | `a6eb3966` | ramo `pr/pipeline-warm-boost`; diff não lido |
| #321 | Launcher: finer host-copy windows on PCs with 16 GB of RAM or less (6.0 -> 5.2 GB of the PC's memory held by the card) | `c951b569` | ramo `lowspec-windows`; diff não lido |
| #246 | Shaders: isolate cross-half LDS storage at each Wave32 exchange site | `24a941a6` | ramo `fix/wave32-half-exchange-slots`; diff não lido |
| #250 | Reflex low latency only while frame generation is on (+7% with it ready but off) | `e9591d69` | ramo `perf/reflex-only-with-framegen`; diff não lido |
| #666 | perf(gpu): split VIEW_SHAPES lock, O(1) FxHashMap, and forget() read-check in descriptor.rs | `942bb688` | ramo `pr-view-shapes`; diff não lido |
| #343 | Docs: a troubleshooting page for the errors asked about most | `daf8d41f` | ramo `docs/troubleshooting`; diff não lido |
| #342 | play-foxhound: VICTORY_CARD_AWAKE and VICTORY_RELAY off, VICTORY_POOL_SMALL at its default (RTX 5070 Ti measurements) | `73c5d26e` | ramo `launcher-nvidia-defaults`; diff não lido |
| #347 | gpu: cache heap handles, fast-path twins_written, reuse Deferred allocations, and stack-allocate hot list paths | `06cd70b5` | ramo `perf/host-handles-and-deferred-reuse`; diff não lido |
| #368 | ReadFile: VICTORY_READ_BOUNCE, large reads through a buffer of ours (start-up int3: shader database read with runs of zeros) | `8c78f95a` | ramo `dstorage-workers`; diff não lido |
| #366 | Start: say so when Windows has no audio output (issue #305) | `1e77feae` | ramo `fix/no-audio-endpoint`; diff não lido |
| #215 | play: the VICTORY_ clearing reads names without case | `d0b33258` | ramo `fix-env-clear-case-insensitive`; diff não lido |
| #542 | Leave VICTORY_CARD_AWAKE off by default in the launchers | `4ef4807d` | ramo `card-awake-off`; diff não lido |
| #293 | Default windows and sends to card memory on a small shared GPU budget | `dae59ac8` | ramo `up-small-shared`; diff não lido |
| #304 | Add input source selection to the F1 menu | `e40bdb29` | ramo `codex/controls-settings-pr`; diff não lido |
| #527 | test(gpu): validate synthetic DLSS output and measure warm SR calls | `0cabfe32` | ramo `test/vn03-validated-upscaler`; diff não lido |
| #492 | PLAY_FRAMEGEN: game folder search takes folder names literally (folders with [ ] stopped it) | `0e68f36e` | ramo `fix/framegen-launcher-literal-paths`; diff não lido |
| #477 | Windows of title memory that grow from what is asked for, instead of 4 MiB each (VICTORY_WINDOW_GROW=1, off by default): windows 1.4-1.5 GB smaller | `607738d4` | ramo `window-grow`; diff não lido |
| #502 | Feature/rtx3060 laptop lowspec | `a914cdaa` | ramo `feature/rtx3060-laptop-lowspec`; diff não lido |
| #512 | streamline: read workstation RTX generations from the name (#312) | `e433f0a9` | ramo `fix/workstation-gpu-names`; diff não lido |
| #510 | Preserve VICTORY_HOME across play and preload | `841d0713` | ramo `fix/victory-home-cache-paths`; diff não lido |
| #404 | gpu, shader: add opt-in raw-byte table constant buffer reading (VICTORY_PORT_CBV) | `fe94aa5c` | ramo `feat/port-cbv`; diff não lido |
| #392 | A/B switches in a release build: an `ab` feature | `5bd91413` | ramo `pr/ab-in-release`; diff não lido |
| #419 | The title's thread affinities on the fast cores first (Intel hybrid CPUs) | `43413f17` | ramo `title-affinity-fast-cores`; diff não lido |
| #444 | descriptor: replace HostHeap::dynamic Vec<bool> scan with u64 bitset | `7e6f9224` | ramo `perf/dynamic-slot-bitset`; diff não lido |
| #426 | Add a privacy-friendly frame log summary | `bc22954f` | ramo `diagnostics/frame-log-summary`; diff não lido |
| #546 | fix(intel-gpu): a rest pipeline in place of a mesh pipeline before other work | `56cf3e20` | ramo `fix/arc-mesh-pso-rest`; diff não lido |
| #644 | Make DLSS menu layout tests independent of Streamline environment | `ae306b10` | ramo `menu-dlss-test-fix`; diff não lido |
| #637 | gpu: distinguish allocator and list reset failures and report OOM budgets | `baca315e` | ramo `fix/report-d3d12-reset-oom`; diff não lido |
| #646 | Descriptors: a null constant buffer view description writes a null view (port of Marvisak#2449) | `8d2d77c4` | ramo `fix/null-cbv-clears-the-slot`; diff não lido |
| #594 | Preserve queued and live saves when an import fails | `af5b447b` | ramo `fix/preserve-pending-save-import`; diff não lido |
| #598 | Timeline test: a contended lock's waits are counted together (failed 1 run in 10 under load) | `df4bbe03` | ramo `fix/timeline-test-second-thread-waits`; diff não lido |
| #629 | F1 menu: clear the shader cache (#496) | `06478fe0` | ramo `feat/menu-clear-shader-cache`; diff não lido |
| #622 | play: shader-model check on the game's card; memory warning before a start (foxhound pre.3/pre.4) | `db0602dd` | ramo `port/upstream-delta`; diff não lido |
| #621 | gpu: windows on the card sized for 16 and 24 GB cards | `2944c2f6` | ramo `port/vram-tiers`; diff não lido |
| #613 | test(gpu): validate combined SR/FG and bound readback allocation | `33f2c416` | ramo `test/vn03e-combined`; diff não lido |
| #617 | Keep the saved DLSS mode visible in F1 when Streamline is unavailable | `45ee38b3` | ramo `fix/dlss-settings-persistence`; diff não lido |
| #653 | gpu: keep the page guard lock when no mapping query is needed (opt-in) | `7e470dec` | ramo `perf/keep-guard-lock`; diff não lido |
| #563 | Preserve launcher paths and working directory on F1 restart | `2558bd1a` | ramo `fix/shader-preload-startup`; diff não lido |
| #568 | VICTORY_KEEP_RAM_GB: keep the game's memory in RAM on 32 GB PCs | `d9fae4e9` | ramo `keep-ram`; diff não lido |
| #548 | copystat: register the counting allocator only in diagnostics builds | `1fd3dedc` | ramo `copystat-diagnostics-allocator`; diff não lido |
| #559 | Shaders: fix the AMD RDNA 4 compiler crash: a buffer's size through a non-uniform handle of its own (DexNom PR 62) | `bdf9acfa` | ramo `rdna4-size-handle`; diff não lido |
| #572 | Loader: a clzero loop the stub cannot take reserves no room, and far-apart loops are tested | `6fea23c0` | ramo `fix/clzero-stubs-per-reach`; diff não lido |
| #592 | Frame generation stuck at one frame a present is switched off and on again | `b6f09982` | ramo `framegen-rearm-stuck`; diff não lido |
| #588 | Input: generic HID pads (no-name USB pads), and `victory pads` to see their buttons | `99226c23` | ramo `feat/generic-hid-pads`; diff não lido |
| #665 | CI: the rest of main's clippy findings, so that with #1517 and #1459 both builds are clean | `6e2f1358` | ramo `ci/clippy-green-after-8fc2254`; diff não lido |
| #584 | Save sharing: a zip's Saves and Storage import in any letters | `4723694a` | ramo `fix/save-import-part-names-any-case`; diff não lido |
| #139 | perf(gpu): shard RETIRED resource queue 16-way and add VICTORY_WIDE_THREADS | `9c2ed178` | ramo `perf/sharded-retired-wide-threads`; diff não lido |
| #265 | clippy: the workspace passes clippy with -D warnings again | `bc1546b4` | ramo `clippy-workspace-clean`; diff não lido |
| #237 | fix(gpu): send valid frame count on DLSS-G off and show real Streamline refusal reason | `bc7a8009` | ramo `fix/dlssg-off-and-notice`; diff não lido |
| #142 | Input: mouse look through the stand-in pad's right stick (the title reads no GameInput mouse) | `b35cc854` | ramo `mouse-look-right-stick`; diff não lido |
| #471 | This change distinguishes the automatically selected VRAM limit. | `87430d71` | ramo `main`; diff não lido |
| #339 | Residency: count what the pagefiles can still grow by as commit left (no false memory pressure with RAM free) | `5ab21985` | ramo `residency-commit-growth`; diff não lido |
| #501 | perf(gpu): compare big card copies only where written lately | `357550f1` | ramo `perf/lazy-card-compare`; diff não lido |
| #481 | victory-gpu: WC BAR honours the write-back cutoff (VICTORY_WC_BAR=1; =2 legacy) (#355) | `55750ca6` | ramo `fix/wc-bar-writeback-cutoff`; diff não lido |


**Contagem contra commits:** 275 merges para 539 commits posteriores ao `last_run` (e 1.435 Ã  frente do
cursor). O lote de merges Ã© de **sete segundos** (`08:16:53Z`â€“`08:17:00Z`), o que Ã© o padrÃ£o do repositÃ³rio:
PRs ficam parados e entram em bloco. Nenhum `merge_commit_sha` desta tabela coincide com os 40 commits
descritos acima, que sÃ£o merges de ramo `pr/N` anteriores (`02:19Z`â€“`02:22Z`).

## Cruzamento com o catÃ¡logo

- **CritÃ©rio 1 inaplicÃ¡vel por construÃ§Ã£o.** `catalogo/defeitos.csv` nÃ£o tem nenhuma linha com
  `repo = "trustno1-coder/VIctory-NVIDIA"`; os 262 hashes de `introduzido`/`corrigido` do catÃ¡logo foram
  conferidos contra os **539** hashes candidatos e contra os **275** `merge_commit_sha`: **zero interseÃ§Ã£o**.
  O critÃ©rio 1 nÃ£o acionou.
- **Corrige D-xx?** NÃ£o por hash. Por Ã¡rea, `092ec054` (o *lease* do player Bink renovado a cada present
  desligava a geraÃ§Ã£o de quadros no jogo inteiro) Ã© a mesma classe de **`D-02`** (`VIctory`: estado global que
  trava um recurso pelo resto da execuÃ§Ã£o) e `fb0a48b6` (3,2 GB de *scratch* presos por lista) Ã© a famÃ­lia de
  **`D-17`** (uso-apÃ³s-liberar / retenÃ§Ã£o sem limite). Ambos ficam como **hipÃ³tese**.
- **Abre defeito novo?** Nada verificado. Dois candidatos a acompanhamento: `a700ae12` cria uma **segunda
  fila** (`relay_copying`) cuja ordenaÃ§Ã£o em relaÃ§Ã£o Ã  fila principal Ã© declarada no comentÃ¡rio do `Handoff`,
  nÃ£o medida; e `a83daead` reexecuta o rebaixamento para um conjunto de kernels reconhecido por digest
  (`known_write_only_kernel`), o que Ã© uma exceÃ§Ã£o por lista fixa â€” se um desses kernels passar a escrever de
  verdade, o retry esconde a recusa.

## ConfianÃ§a

**Verificado:** os 40 hashes existem na `main` de `trustno1-coder/VIctory-NVIDIA` com assunto, data e autor
citados (`gh api repos/trustno1-coder/VIctory-NVIDIA/commits/<sha>`); contagens `+A/âˆ’B`, nÃºmero de arquivos e
nomes de arquivo vÃªm de `stats`/`files`. Os 275 `merged_at`/`merge_commit_sha` vÃªm de
`repos/trustno1-coder/VIctory-NVIDIA/pulls?state=closed&sort=updated` filtrados por
`merged_at > 2026-11-29T02:13:36Z`; os 50 abertos vÃªm de `gh pr list --state open` e continuam `state=open`.
`default_branch` conferido (`main`) e igual ao estado.

**NÃ£o verificado:** (a) o diff de `66fbf262` (`pr/705`), que a API devolve vazio; (b) o diff dos **275**
merges da tabela â€” a linha traz o ramo e o tÃ­tulo do PR, nada alÃ©m; (c) o efeito em runtime de qualquer
commit: os nÃºmeros citados (3,2 GB e 12.719 buffers em `fb0a48b6`, 194 sinais Bink em cinco segundos em
`092ec054`, ~37 ms de placa por quadro em `437b73e8`) sÃ£o **medidas do autor** nos comentÃ¡rios do cÃ³digo, nÃ£o
reproduzidas aqui; (d) a janela de PRs abertos: `--limit 50` devolve os 50 mais novos, entÃ£o o total real Ã©
â‰¥ 50; (e) a ordenaÃ§Ã£o temporal dos 40 commits: todos caem em 143 segundos e a data Ã© a do commit de merge.

**Fila que fica:** 499 commits da janela sem documento (539 âˆ’ 40). O `compare` devolve sÃ³ 250 dos 1.435 Ã 
frente do cursor, e a listagem paginada de `main` precisou de 26 pÃ¡ginas para cobrir a janela.

