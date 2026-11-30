# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-30 00:00

## Resumo

Hora sem commit novo no repositório: o head segue em `41adb551` e o `compare` de `c7ad22ab` devolve os
mesmos `ahead_by: 1.286`. O que esta execução faz é **pagar dívida**: documenta os **40 commits mais antigos
sem documento** da linha principal (autores de `02:22:02Z` a `02:28:50Z` de 2026-11-29), que são as
integrações de wave da madrugada, e move o cursor de `c7ad22ab` para `ae92a8cc`. Restam **218 commits sem
documento** entre o novo cursor e o head. Nenhuma PR foi mesclada na janela (`23:18Z`→`00:07Z`) e 24 PRs
abriram acima do cursor `#3417`.

## Commits novos (40)

Estes commits **não são da janela desta hora**: são a faixa de dívida de 29/11 (`02:22Z`–`02:28Z`), herdada
porque o cursor ficou parado em `c7ad22ab` nas execuções anteriores. Cada linha foi lida pelo diff do commit
(`GET /repos/trustno1-coder/VIctory-NVIDIA/commits/<sha>`), não pela mensagem.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `34cc4fc8` | trustno1-coder | Merge `pr/1114` into wave-3 | `pipeline/library.rs` (+97/−17) acrescenta a thread-local `PLACES` e passa a incluir no **nome** do pipeline os lugares dos static samplers quando eles estão entre os primed; `pipeline/host.rs` só deixa o pipeline ir para a biblioteca se todos os samplers estáticos estiverem nos lugares primed; `pipeline/samplers.rs` documenta que os samplers de `prime()` mantêm o mesmo lugar em todo processo. Efeito: entrada de biblioteca deixa de ser reusada por engano quando os lugares mudam. |
| `ab161346` | trustno1-coder | Merge `pr/1623` into wave-5 | Remove `Sub = 2` do enum `Rmw` em `emit/bitcode.rs` (DXIL não tem subtração atômica e o compilador da placa recusa em LDS) e cria `emit/lower/memory.rs` (28 linhas): `ds_sub_u32`/`ds_sub_rtn_u32` viram laço compare-exchange sobre a dword de LDS; teste novo em `valu_tests.rs` (+65) com a recusa do compilador documentada. |
| `3c3aed3a` | trustno1-coder | Merge `pr/1624` into wave-5 | Novo `victory-gpu/src/fetchmem.rs` (170 linhas): o buffer de fetch do que os shaders escreveram passa a ceder a uma CPU curta em vez de encerrar o título; `host.rs` (+64/−16) solta o buffer antigo pequeno **antes** de pedir o novo e dimensiona sob demanda; `lib.rs` declara o módulo. |
| `bc4507f2` | trustno1-coder | Merge `pr/1764` into wave-6 | Novo `host/fill_wait.rs` (81 linhas), diagnóstico `VICTORY_FILL_WAIT_CHECK=1`: lê os fills de uma submissão que espera por flights **antes e depois** da espera e conta, por origem, quantas vezes os bytes ficaram iguais — fill que nunca muda esperou por nada. Chamado de `late_line` só com `feature = "diagnostics"`. |
| `e296bec2` | trustno1-coder | Merge `pr/1763` into wave-6 (conflito) | Liga `VICTORY_SAMPLED_MARKS` e `VICTORY_SAMPLED_EVICT` em `apps/victory/src/play.rs`; `sampled.rs` ganha `sampled_lately(index, 24)`; `descriptor/host.rs` só acorda textura retida se ela foi amostrada nos últimos 24 frames; `draw.rs` e `resource.rs` passam a contabilizar o tamanho de textura de um `View::Shader` sem cópia host (`object_texture_bytes`) para a folga de upload. |
| `88ede907` | trustno1-coder | Merge `pr/1765` into wave-6 | `list.rs` (+34/−8): contador de clears que o host **nunca fez**, por motivo (0 clear de cor sem lista host, 1 sem view no handle, 2 sem textura host, 3–5 o mesmo para depth). O primeiro de cada tipo é logado com handle; depois, a cada 4096. |
| `d64ebdb7` | trustno1-coder | Merge `pr/1766` into wave-6 | `draw.rs` (+289/−7): `State` guarda `shared: Vec<(usize, u64, u32)>` — tabelas que **outra lista fez no mesmo frame** e esta usa como estão (heap do título, id do heap host, primeiro slot dinâmico); as tabelas ficam paradas para as listas seguintes do frame e são soltas junto com os slots dinâmicos. |
| `3230316e` | trustno1-coder | Merge `pr/1770` into wave-6 | `victory-hle/src/modules/dstorage.rs` (+196/−3): `Lanes` ganha `running_since: HashMap<(u64,u64), stuck::Started>` e o módulo passa a nomear cada comando parado por estágio (não submetido, não iniciado, rodando, status atrás de leituras anteriores, enqueue em fila cheia) — o diagnóstico `VICTORY_DSTORAGE_STUCK_MS` para os travamentos de 30 s de carregamento. |
| `5b6d31ec` | trustno1-coder | Merge `pr/1771` into wave-6 | `resource.rs` ganha `texture_bytes(this)`; `draw.rs` (+22/−7) exclui **placed buffers** da checagem de textura na admissão de primeiro upload, com teste `placed_buffer_is_excluded_from_texture_check` no módulo de testes. |
| `3aa466d6` | trustno1-coder | wave-3: `#1114`'s `primed_places` names `crate::sampler::aniso_point_mip` | Correção de caminho em `pipeline/samplers.rs` (1 linha): a chamada passa a ser qualificada como `crate::sampler::aniso_point_mip`, como em `samplers.rs` da `main`. |
| `dd8ac7f5` | trustno1-coder | Merge `pr/1772` into wave-6 (conflito) | `resource.rs` (+55/−18): `let_go_idle` deixa de curto-circuitar a evicção de VRAM quando a pressão é de memória host — se a placa já está pressionada, a evicção de VRAM continua ativa em vez de só as cópias ociosas serem soltas. |
| `60a1ab7f` | trustno1-coder | Merge `pr/1626` into wave-5 | Novo `cardmeter.rs` (413 linhas): mede o tempo da placa por **tipo de lista** em toda execução, inclusive as listas que a camada cria (cópia/hash); novo `procmem.rs` (346 linhas): caminha o espaço de endereço com `VirtualQuery` e separa as páginas commitadas por tipo, logando a cada 5 s; `copystat.rs` perde `process_memory` (−27), `shadow.rs` ganha `live_copies`, `xmem.rs` chama `procmem::heap_block`. |
| `e3d6f60f` | trustno1-coder | Merge `pr/1627` into wave-5 | `descriptor::release_dynamic` ganha o parâmetro `retire_resources`: só aposenta os recursos dos slots quando a gravação host **não pode rodar de novo**. `draw.rs` no `Drop` passa `true`; `list.rs` em `tables_done` passa `false` para gravação ainda anexada, preservando os donos até os slots reciclados serem sobrescritos. |
| `9bd8da1c` | trustno1-coder | Merge `pr/1633` into wave-5 | Pipeline **em lote** de compare/hash de buffers de placa (`COMPARE_BATCH`): `host.rs` (+319/−40) ganha `batch_root`/`batch_pso` e despacha vários spans de uma cópia num único dispatch lendo um jobs buffer; `shadow.rs` (+195/−6) junta os runs de peças; `indirect.rs` (+124) cria `upload_buffer` no heap de upload; `replay/play.rs` e `upcopies.rs` nomeiam o pipeline e avisam para capturar com `VICTORY_CARD_BATCH=0`. |
| `ae04968c` | trustno1-coder | Merge `pr/1637` into wave-5 | `shadow.rs` (+157/−15): `word_runs` e a atualização in-place de `held` a partir de `title` viram **uma passada AVX2** que já escreve cada chunk de 32 bytes divergente; `watch.rs` (+98/−13) ordena `Journal::ahead` com `merged(asked)` e acrescenta `stale_pages_in` linear. |
| `d99c17f1` | trustno1-coder | Merge `pr/1640` into wave-5 | Hosts pequenos de RAM (#1520): `ahead.rs` escala os buffers L0 por fração em vez de 4096 fixos; `residency.rs` define o corte de "menos de 24 GiB" e explica que o Windows só compartilha metade da RAM; `send::trim` entra na varredura sob pressão; `pool::buffers_on` e o teto de janelas BAR passam a depender do host; `docs/bug-journal.md` registra a entrada. |
| `1c147dab` | trustno1-coder | Merge `pr/1642` into wave-5 (conflito) | `descriptor/host.rs` (+189/−48): o `HostHeap` muda a busca por slots dinâmicos livres e o `kept` (o que cada slot segurava) para **colocar tabelas dinâmicas pequenas no extremo alto** do heap, reduzindo a colisão com as tabelas do título. |
| `99ceae93` | trustno1-coder | Merge `pr/1774` into wave-6 (conflito) | `VICTORY_TABLE_SAME=1`: `draw.rs` (+71) guarda as entradas de tabela que a lista da época trouxe para o mesmo leitor no mesmo epoch e as deixa como estão; `copystat.rs` ganha os contadores `TableEntries`/`TableEntriesSame`. |
| `dd86544d` | trustno1-coder | Merge `pr/1775` into wave-6 (conflito) | `VICTORY_INDIRECT_BATCH=3`: `host.rs` registra em `Deferred` os ranges declarados escritos por shaders desde o lote aberto (`note_batch_write`), `indirect/batch.rs` (+81) mantém a passada de clamps através das esperas até um record estar num desses ranges, e `shadow.rs` chama o registro quando a escrita vem de página aprendida. |
| `4d58a0be` | trustno1-coder | Merge `pr/1776` into wave-6 (conflito) | `VICTORY_QUIET_WAITS`: `draw.rs` (+55) decide se uma espera cheia (barreira em buffers, sync de pipeline, barreira de grupo, espera antes de clamp) tem algo a esperar (`wait_needed`); `list.rs` (+35/−9), `indirect.rs`, `indirect/batch.rs` e `pipeline.rs` marcam se o shader pode escrever onde uma leitura posterior lê; `copystat.rs` conta `WaitsQuiet`. |
| `82b66f5d` | trustno1-coder | Merge `pr/1778` into wave-6 | `VICTORY_PIPELINE_QUICK_FIRST`: `make.rs` troca `newest(requested)` por `newest(...).map(|p| quickest(...))`, fazendo o pipeline de compute que a lista lenta diz ser **mais rápido** sair primeiro; `library.rs` expõe o tempo de confecção quando passa de `SLOW_MS`. |
| `6ceb000e` | trustno1-coder | Merge `pr/1779` into wave-6 (conflito) | `VICTORY_COMPUTE_KEEP`: `Pending` ganha `compute_kept`; workers deixam de pegar pipelines de compute que nenhum draw pediu ainda, com o número de workers livres configurável. |
| `7c8fbfad` | trustno1-coder | Merge `pr/1780` into wave-6 | `host/card_steps.rs` (+250/−2): `Own` ganha `back: Option<ID3D12Resource>` e o buffer "entre" submissões passa a ser **lido de volta** (`late`), aprendendo os lugares que o título escreve depois de enviar — os caracteres esticados e o barco; submissão com fill nesses lugares passa a esperar. Crédito no assunto: upstream `AvatarManz #434` (Jake). |
| `22129d33` | trustno1-coder | Merge `pr/1645` into wave-5 (conflito) | `host.rs` (+6/−3): nos três caminhos de erro de `present_planes` (composer não feito antes e depois de resize, e composite), o `presenter` é solto **antes** do fallback, que trava o mesmo mutex — os fallbacks de dois planos se auto-bloqueavam. `docs/bug-journal.md` registra. |
| `6219a537` | trustno1-coder | Merge `pr/1649` into wave-5 (conflito) | `apps/victory/src/run.rs` avisa quando `VICTORY_CAPTURE` é ligado num build comum (só diagnostics captura); `host/send.rs` remove o campo `gpu` não usado de `Memory`; limpezas de clippy (`is_multiple_of`, `checked_div`) em `streamline.rs`, `streamline/fsr.rs`, `victory-shader/emit/lower.rs`; `xtask/src/policy.rs` sobe `MAX_FILE_SIZE` de 640 KiB para **768 KiB** e `docs/asset-policy.md` acompanha. |
| `1f191611` | trustno1-coder | Merge `pr/1652` into wave-5 | `timeline/record.rs` (+58/−15): se nenhum present chega por `VICTORY_TIMELINE_STALL` segundos (10; `0` desliga) enquanto grava, o que já foi coletado é escrito com `.stall` no nome do arquivo — trace de travamento em vez de arquivo vazio. |
| `642fc49e` | trustno1-coder | Merge `pr/1651` into wave-5 | `pipeline/known.rs` (+67/−16): a leitura do arquivo de cache de pipelines passa a usar `BufReader`/`BufRead` em vez de `Read`+`Seek` posicional, varrendo o arquivo em fluxo durante o warm-up. |
| `a5a511e1` | trustno1-coder | Merge `pr/815` into wave-2 | `dstorage.rs` (+31/−1): o objeto de arquivo guarda o caminho (`path: kept.clone()`), para o erro de arquivo danificado poder nomear o arquivo — os casos #1250 (cortado) e #3335 (não desempacota). |
| `437b003e` | trustno1-coder | Merge `pr/1781` into wave-6 (conflito) | `VICTORY_COMPUTE_FIRST`: `Pending` ganha `long: bool`; `make.rs` (+74) põe pipelines de compute pedidos à frente dos gráficos, do mais rápido para o mais lento, com `VICTORY_COMPUTE_AHEAD` limitando quantos, e marca os de compute que se sabe levarem segundos (`long_compute`). |
| `d04438d2` | trustno1-coder | Merge `pr/1782` into wave-6 (conflito) | `VICTORY_LATE_FILLS=1`: `host/card_steps.rs` (+169) separa em `Taken` os fills de CPU feitos em **páginas aprendidas** e os adia (`put_off`) para quando a placa chega à submissão, em vez de recusar a submissão; `host.rs` (+8) liga o caminho. |
| `6042c333` | trustno1-coder | Merge `pr/1783` into wave-6 (conflito) | `VICTORY_READ_BACK_POOL=1`: `host.rs` (+66) guarda buffers de read-back e os devolve do pool quando ninguém os segura; `copystat.rs` conta `ReadBacksReused` e `ReadBacksMadeBytes`. |
| `621210ae` | trustno1-coder | Merge `pr/1784` into wave-6 | `shadow.rs` (+52): conta as recusas de `window_room_for` em número e em bytes (`WINDOW_ROOM_REFUSED`) e expõe `windows_by_use`; `copystat.rs` (+14) imprime janelas por uso na linha de memória; `VICTORY_CARD_WINDOWS_IDLE_MS` permite soltar janela ociosa antes (desligado). |
| `d46e9473` | trustno1-coder | copystat: COUNTERS 80 → 128 | `copystat.rs`: o array de contadores sobe de 80 para 128 posições porque os contadores de `#1774`, `#1775`, `#1776` e `#1783` passaram do índice 80. Constante, sem lógica. |
| `d4c73298` | trustno1-coder | Merge `pr/1785` into wave-6 (conflito) | `VICTORY_NEW_BATCH=1`: `shadow.rs` (+70) cria `new_batch`/`nothing_new_all` — um flush pergunta de uma vez se as cópias dele têm algo novo, lendo o journal de escrita **uma vez para todas**; `watch.rs` (+31/−3) muda `nothing_new` para o caminho em lote (as três travas de cada cópia continuam uma vez por cópia). |
| `5a98b5a0` | trustno1-coder | Merge `pr/1786` into wave-6 | `VICTORY_FORWARD_PLACED`: `host/card_steps.rs` (+4/−2) e `host.rs` (+44/−15) fazem os fills dentro do destino de uma cópia tomarem os bytes dela em vez de esperarem flights; `host/place.rs` (+120/−12) estende as estatísticas de cópias colocadas. |
| `8ca17ae9` | trustno1-coder | Merge `pr/385` into wave-1 | `host.rs` (+58/−1): novos contadores `READ_WAITED`/`WHY_READ` que dizem **que tipo de leitura** fez uma submissão esperar pela placa, na ordem em que `late_blocked` tenta os motivos. |
| `ec3b8fcc` | trustno1-coder | Merge `pr/1653` into wave-5 | `victory-loader/src/console_insn.rs` (+210): `extrq`/`insertq` do SSE4a com comprimento e índice imediatos passam a ser trocados, na primeira falha, por um salto para a mesma operação em SSE2 (`sse4a_stub`); evidência citada é a execução 19:19. |
| `99d3a2eb` | trustno1-coder | Merge `pr/1656` into wave-5 | `VICTORY_FOLD_FORCE_MS=n`: `queue/behind.rs` (+92/−8) registra desde quando um present está atrás de trabalho cujas partes ainda não são conhecidas e, passado `n` ms, deixa o present ir adiante — um `Create` longo do driver não segura o frame além do watchdog de 30 s do título. |
| `4633fd4a` | trustno1-coder | Merge `pr/1657` into wave-5 | `frame.rs` (+48/−1): cada espera de frame chama `pace::waited(kind, timeout_ms, flags, hr, wait)`; `VICTORY_TIMER_LOG` passa a separar as esperas de cada 5 s por tipo, time-out, flags e como terminaram. |
| `ae92a8cc` | trustno1-coder | Merge `pr/1658` into wave-5 | `pool.rs` (+88/−3): `VICTORY_SPARE_SCALE=1` limita os blocos de textura vazios a **1/32 do orçamento DXGI** em blocos inteiros de 64 MiB, com pisos para o alvo maduro e oito blocos de staging (até 64); `docs/README-foxhound.md` documenta a chave. |

## Pull requests abertos (24 novas acima de `#3417`)

Lidas pelo corpo devolvido pela API na lista de abertas (não pelo diff). Nenhuma cobre defeito do catálogo:
o catálogo não tem entrada para este repositório.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3426` | GPU: prevent pipeline starvation under constrained host commit | Em host de 32 GiB com placa de 8 GiB, carregamento do título e criação de pipeline competem por commit; serializa/limita a criação. | Não |
| `#3436` | Bench: count FSR frame generation presents in run summaries | O benchmark do intro dizia que a geração de quadros nunca rodou; passa a ler o swap chain do FSR 3. | Não |
| `#3438` | Bench: count host pipeline failures by their logged key | Contava zero recusas onde o renderer registrou 57 chaves distintas de falha de pipeline host. | Não |
| `#3440` | Shaders: a folded program takes every branch on a lane mask wave-wide | Programa dobrado (wave64) passa a tomar todo branch numa máscara de lanes de onda inteira. | Não |
| `#3441` | LDS analysis: a region one thread runs, and per-thread footprints over the threads that run it | Parte de `#1435`, sobre `#2358` e `#1773`; análise de LDS por região de thread. | Não |
| `#3442` | Prompts: keyboard keys with MOUSE AND KEYBOARD on, and no gamepad pictures from a load during the redraw | Dois consertos de prompt de teclado na v2026.11.29.02. | Não |
| `#3444` | Validate GameInput replay tapes | Execução não assistida aceitava linha malformada, truncava estado de controle e aceitava arquivo vazio. | Não |
| `#3454` | victory-gpu: start slot eviction when the card is over its budget | `slot_evict` subtraía os ranges livres dos blocos colocados do uso da placa **qualquer que fosse o orçamento**. | Não |
| `#3458` | Shaders: read programs in a VPCS part (VPP1): 644 of 869 programs that had no DXIL part translate | 869 contêineres de shader trazem o programa nativo numa parte `VPCS`/`VPP1` em vez de DXIL. | Não |
| `#3459` | Pipeline library: no rebuild at the end of a run shorter than 10 minutes | Preload era descartado um minuto depois; passa a não reconstruir a biblioteca no fim de run curta. | Não |
| `#3472` | Menu es 2026.11.29.05 | Atualização de menu/localização. | Não |
| `#3474` | Memory guard: no black screen at 0.2 fps on 32 GB PCs | Conserta `#2293`: uma compilação por vez sob o piso de commit, pipelines recusados refeitos, sem esperas de tela de 10 s. | Não |
| `#3475` | Texture sweep: the card's rule frees idle textures under RAM pressure too… | Varredura de textura sob pressão de RAM, com backoff e preservação das texturas mostradas por slots. | Não |
| `#3476` | Texture queue notes no longer wait for its lock… | Fila de textura esperava ~2 s a cada 5 s na linha de lock; nota de slot passa a não pegar a trava, e objetos D3D12 aposentados são liberados em thread própria. | Não |
| `#3478` | Texture pass: a backlog gets three times the time also on a full card or with RAM pressure | `texspk_cap_ms` dá três vezes o tempo a um backlog de texturas depois de corte de cena. | Não |
| `#3480` | land, inplace, watch: batch landing notes across jobs and add lock-free view bounds | Pouso de 63 jobs/frame com ~400 peças de 64 KiB custava 27–47 ms; passa a anotar em lote. | Não |
| `#3482` | texback, host: keep readback pool under pressure, recycle at landing, and offload relay bury | Pool de read-back sob pressão, reciclagem no pouso e relay bury fora da thread. | Não |
| `#3485` | Add a React runtime workbench and improve GPU memory handling and test reliability | Workbench web (F1/F2/F3, telemetria, tradução de shader, HLE) — PR amplo, mistura ferramenta e memória. | Não |
| `#3486` | Prepare bindless buffer copies during scene loading | Primeira passada bindless cria milhares de cópias host enquanto o título desenha o mundo; prepara antes. | Não |
| `#3487` | gpu: make texture states D3D12 refuses legal before they reach a barrier (0x80070057) | Estado de textura inválido faz `Close` falhar; saneia antes da barreira. | Não |
| `#3488` | gpu: close guard, aliasing barriers, copy repairs, and naming/surviving a failed Close (0x80070057) | Constrói sobre `#3043`; guarda de Close, barreiras de aliasing e sobrevivência a `Close` falho. | Não |
| `#3498` | Relay capture: the compare captures what changed in the flight's own submission | `VICTORY_LAND_CAPTURE=1` opcional: o compare copia as peças que mudaram na submissão do próprio flight. | Não |
| `#3499` | Page marks: shaders mark the pages they write, the compare hashes only those | `VICTORY_MARK_WRITES=1`: marca páginas escritas por shader e hasheia só elas; autor mede 18,3→20,0 fps numa RTX 3080. | Não |
| `#3500` | 8 GB cards and 6-core CPUs: narrow fence waits, first uploads under the budget, submit-thread and RAM relief | Três commits para RTX 4060 8 GB / 6 núcleos: esperas de fence estreitas, primeiro upload sob orçamento, alívio de thread de submit e RAM. | Não |

## Pull requests mescladas (0)

**Zero** `merged_at` posterior a `2026-11-29T23:18:00Z` em toda a lista de PRs fechadas paginada até
`updated_at` cair abaixo do `last_run`.

As 38 integrações de ramo que aparecem nos 40 commits acima **não são merges desta janela**: são merges
locais do mantenedor em `wave-1..6` (assunto `Merge remote-tracking branch 'pr/NNNN' into wave-N`), e as
PRs correspondentes foram fechadas pela API em **`2026-11-29T08:16:53Z`–`08:16:55Z`**, antes do `last_run`.
Conferência individual das 38: **32 `closed`/`merged: true`** no lote de `08:16:5xZ`, e **6 continuam
`open`** com o conteúdo já integrado localmente — `#385` (`8ca17ae9`), `#815` (`a5a511e1`), `#1114`
(`34cc4fc8`), `#1633` (`9bd8da1c`), `#1776` (`4d58a0be`) e `#1780` (`7c8fbfad`). Para a rotina, isso
significa que contar PR mesclada por número ou por `mergedAt` não reproduz a faixa de commits: o vínculo é
o assunto `pr/NNNN` no merge commit.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. Zero interseção entre os 40 hashes e os 262 tokens de `introduzido`/`corrigido` de
  `catalogo/defeitos.csv`, inclusive por prefixo de 7. O catálogo cobre 13 rótulos e **não tem entrada para
  `trustno1-coder/VIctory-NVIDIA`**, então o critério 1 não pode ser satisfeito neste repositório hoje.
- **Abre defeito novo?** Nada no diff desta faixa indica defeito introduzido; são integrações de wave com
  chaves novas desligadas por padrão (`VICTORY_TABLE_SAME`, `VICTORY_INDIRECT_BATCH=3`,
  `VICTORY_QUIET_WAITS`, `VICTORY_NEW_BATCH`, `VICTORY_FORWARD_PLACED`, `VICTORY_SPARE_SCALE`,
  `VICTORY_READ_BACK_POOL`, `VICTORY_LATE_FILLS`) e correções fechadas (`ds_sub` por compare-exchange,
  mutex do present de dois planos, `COUNTERS` 80→128). Candidatos a linha nova no catálogo, se o operador
  quiser cobrir o repositório: `e3d6f60f` (recurso de slot dinâmico aposentado cedo demais quando a
  gravação host ainda pode rodar) e `60a1ab7f` (as próprias linhas de memória do processo passam a existir
  em build comum). Ambos **sem sintoma medido** — não são defeito comprovado, são área descoberta.

## Confiança

**Verificado pelo diff:** os 40 commits foram lidos um a um por
`GET /repos/trustno1-coder/VIctory-NVIDIA/commits/<sha>` (arquivos, adições/remoções e patch). O patch de
cada arquivo foi truncado em 900 caracteres na coleta, então **descrições de comportamento além desse
trecho são leitura do código comentado, não do diff inteiro** — estão marcadas como tal quando dependem de
comentário. O estado das 38 PRs citadas foi conferido individualmente (`state`, `merged`, `merged_at`).

**Verificado por lista:** as 24 PRs abertas acima de `#3417` foram lidas pelo campo `body` da listagem de
abertas; **nenhum diff de PR foi aberto nesta hora**. Títulos e propostas são o que o autor declarou.

**Não verificado:** (a) se o comportamento em runtime descrito nos assuntos tem o efeito medido — nenhum
teste foi executado; (b) os ~1.036 commits que o `compare` não devolve (limite de 250 posições) e os
**218** que restam sem documento na linha principal; (c) se `#1780` (card steps, `7c8fbfad`) corresponde de
fato ao upstream `AvatarManz #434` — o crédito é do assunto, não conferido no diff; (d) qualquer relação
com os defeitos do catálogo, porque o repositório não tem linha lá.

**Cursor:** `last_commit` avança de `c7ad22ab` para **`ae92a8cc`** (o 40º documentado). `head_at_run`
continua `41adb551`. A fila passa de 258 para **218** commits sem documento; o `compare` do novo cursor
ainda devolverá mais de 250 posições, então o próximo ciclo repete o método e começa em `ae92a8cc`.
