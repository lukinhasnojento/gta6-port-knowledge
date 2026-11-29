# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 19:00

## Resumo

**Nove commits novos** desde o head anterior `55d06914` (o `compare` a partir do cursor `c7ad22ab`
devolve 1.257 à frente, dos quais só os mais recentes vêm no JSON; esta hora teve delta real de 9).
É a hora mais explícita de regressão do dia: `5c262d7b` desliga o *wave64 folding* por padrão,
`4ffb47bb` desliga o aliasing de render targets, `b214e008` volta o alocador de slots ao *next-fit*
anterior a #704 e `1b4b6cd4` restaura o *idle list trimming* que o revert de #479 havia levado junto.
Nenhuma PR mesclou; **71 PRs abertas** acima do cursor `#2773`.

## Commits novos (9)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `33e9fed2` | trustno1-coder | Native output: size the UI pool for 2560x1440 UI targets at every output size (#2055) | `apps/victory/src/native_1440p.rs` (+4/−2): o segundo termo do pool de UI passa de `ui_surface_bytes(width(), height())` para `ui_surface_bytes(DEFAULT.0, DEFAULT.1)` — os alvos de UI ficam em 2560×1440 em qualquer tamanho de saída. O corpo registra o sintoma: em 3440×1440 sobravam mais de `0x1FFFFF` e todo *start* parava no `int3` em `0x247AF2D`. |
| `5c262d7b` | trustno1-coder | Shaders: wave64 folding is off unless VICTORY_WAVE_FOLDED=1 | `crates/victory-shader/src/fold.rs` (+5/−3): `ON` deixa de ser "ligado a menos que `0`" e passa a `is_some_and(|v| v == "1")`; o doc diz que os programas dobrados custam tanto tempo de placa que o jogo caiu de 15–20 fps para 3 ou menos, e cita 25,3 contra 21,5 fps na RTX 5070. Como a chave do cache inclui o switch, o cache invalida. |
| `1b4b6cd4` | trustno1-coder | GPU memory: restore idle list trimming, scratch release at landing and fetch buffer shrinking (stops tree flashing) | 9 arquivos, +1.184/−15. `list.rs` ganha `release_scratch()`; `host.rs` ganha `FREE_RAM_SAID` e o *bench* novo `host/membench.rs` (899 linhas) que passa frames sintéticos pelas chamadas do título e mede cada classe; `residency.rs` consulta `GlobalMemoryStatusEx` uma vez e aceita o valor injetado pelo bench; `shader_cache.rs` cresce `KEYED` de 45 para 46 com `VICTORY_SCALAR_SPLITS` e as variáveis do oráculo; `pool.rs`, `shadow.rs` e `texture.rs` passam `#[cfg(any(test, feature = "diagnostics"))]`; `docs/shader-memory-validation.md` (102 linhas) documenta base e validação. O corpo liga a ausência dessas partes ao *revert* de #479 ("without them trees flash in daylight"). |
| `3222c1eb` | trustno1-coder | Prompts follow the F1 settings only: Xbox pictures by default, keys only with CONTROLS=KEYBOARD or MOUSE AND KEYBOARD on | `apps/victory/src/run.rs` (+33/−1): a condição `VICTORY_PROMPTS.is_none_or(|m| m == "keys")` é trocada por `keyboard_selected()`, e o caminho de gamepad imprime que os ícones são do título; `README.md` reescreve o parágrafo. Nada é detectado. |
| `4ffb47bb` | trustno1-coder | Render targets: aliasing off by default and depth twins made at once (block artifacts) | `alias_rt.rs`: `VICTORY_ALIAS_TARGETS` passa a exigir `=1` (antes era ligado a menos que `0`); `resource.rs` (+13): sem `VICTORY_LAZY_TWINS=1` o gêmeo de cor da textura de profundidade é criado na primeira pergunta (`ensure_twin`), para não haver sincronização pulada sobre conteúdo velho. O corpo nomeia a origem: aliasing de #1147 e gêmeos preguiçosos deixavam blocos na tela. |
| `b214e008` | trustno1-coder | Descriptor slots: the plain next-fit scan is the default again | `crates/victory-gpu/src/descriptor/slots.rs` (+75): novo campo `plain: Option<Vec<bool>>` e `plain()` que só devolve verdadeiro com `VICTORY_SLOTS_BITMAP=1`; o alocador por bitmap de #704 fica atrás do switch. O corpo diz que a bisseção dos artefatos de personagem apontou #704 e que o padrão volta a ser o que `v2026.11.28.03` trazia. |
| `d7c2d8a7` | trustno1-coder | Descriptor heap: 393,216 dynamic slots on a capped host (draws dropped as an area streams in) | `descriptor/host.rs` (+12/−5): `PORTABLE_DYNAMIC_DEFAULT = DYNAMIC + (DYNAMIC >> 1)` (393.216) e o cálculo passa a `spare.max(PORTABLE_DYNAMIC_DEFAULT.min(ceiling)).max(floor)`; `VICTORY_DYNAMIC_SLOTS` continua mandando. O corpo mede até 1.900 draws descartados em cinco segundos com 262.144 e nenhum com 393.216. |
| `1082df39` | trustno1-coder | Input: pad readings recorded to a file and replayed from one, for unattended test runs | `crates/victory-hle/src/modules/gameinput.rs` (+131/−1): `VICTORY_INPUT_RECORD=<arq>` grava cada mudança de leitura com ms desde o primeiro poll; `VICTORY_INPUT_REPLAY=<arq>` devolve essas leituras nos mesmos tempos; linha `wait` segura o replay até existir `<arq>.go`. Desligado sem as variáveis. |
| `f889bb07` | trustno1-coder | Merge main (spam workflow) into the v2026.11.29.02 hotfix | `.github/workflows/spam.yml` (+32/−2): link de download (host de arquivos, programa, release de outro repositório, arquivo "fix") passa a receber nota 3 e ser removido por si, independentemente do texto; imagens, vídeos, logs e zips anexados ao próprio GitHub continuam permitidos. |

## Pull requests abertas (71)

O catálogo não tem seção deste repositório (`catalogo/defeitos.csv` cobre 13 dos 15 monitorados), então
a coluna "cobre defeito conhecido" é **—** em todas; onde o título casa com uma regressão desta janela,
está anotado. Proposta pelo título e pelo primeiro trecho do corpo; tamanho pela API
(`additions`/`deletions`/`changedFiles`).

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#2776` | Memory: windows of title memory in place over the page pool, soft writes | Janelas de memória do título *in place* sobre o pool de páginas, em vez de cópias; desligado por padrão (+1.188/−38, 11 arq.) | — |
| `#2779` | Describe skipped work accurately in the F2 advisor | Distinguir no F2 o trabalho que o backend deixou de fora de propósito (+4/−3) | — |
| `#2783` | gpu, scripts: fix 5s VirtualQuery frame-pacing spikes, glass reflection specks, and 6-core thread sizing | Três correções medidas: picos de 5 s de `VirtualQuery`, pontos no reflexo de vidro e dimensionamento de threads em 6 núcleos (+83/−26) | — |
| `#2785` | fix(shader-info): report scan failures and safely save dumps | Reportar falha de leitura/varredura e gravar dumps com segurança (+158/−25) | — |
| `#2787` | Pc optimizations | Pacote de otimizações para PC (+1.438/−15, 11 arq.) | — |
| `#2788` | Diag/build fixes | Consertar o build `diag` e permitir A/B de `VICTORY_QUIET_WAITS` (+14/−5) | — |
| `#2792` | CI: repair Clippy gate after 11.29.01 combine | Reparar o job de Clippy que falha desde a combinação 11.29.01 (+93/−175, 21 arq.) | — |
| `#2795` | Texture refresh: query for newer writes without copying page records | Consumir só a propriedade "alguma página mudou" do resultado do journal (+30/−5) | — |
| `#2796` | Plan front refreshes in the submission list walk | Planejar refreshes na própria caminhada da lista, sem sequência temporária (+54/−48) | — |
| `#2797` | Avoid creating the GPU detiler for CPU texture staging | Não construir o detiler de GPU ao checar staging de CPU (+4/−1) | — |
| `#2798` | Prompts: PlayStation symbols with VICTORY_PROMPTS=playstation | Símbolos de PlayStation desenhados na memória, como os key caps (+1.531/−50) | — |
| `#2799` | Translate, shader-info: shaders are not saved into a source tree | Recusar gravar dump de shader dentro de árvore de código (+70/−1) | — |
| `#2801` | Shaders: Translate single-stream triangle geometry shaders | Portar a tradução de geometry shader de triângulo de stream única (Marvisak#1315) (+1.443/−133) | — |
| `#2802` | Crash files: keep only the newest ones when asked (VICTORY_KEEP_CRASHES) | Reter só os N crash dumps mais novos (+164/−0) | — |
| `#2803` | Title threads: a pool of slow cores for the title's slow processors | Mapear os processadores lentos do título em um pool (`VICTORY_TITLE_SLOW_SPREAD`) (+206/−8) | — |
| `#2804` | Descriptors: per-thread copies of the placed-view shapes | Cópias por thread da tabela de formas de view, sem `RwLock` por consulta (+114/−8) | — |
| `#2805` | Measuring: an autopilot pad and each A/B phase's CPU | `VICTORY_AUTOPILOT` e CPU por fase de A/B (+124/−3) | — |
| `#2809` | Cursor: the title's window answers WM_SETCURSOR with a pad too | Responder `WM_SETCURSOR` também com pad (fixes #2807) (+6/−2) | — |
| `#2811` | gpu(send): use AVX2 non-temporal streaming stores for writeback uploads | Stores não temporais AVX2 no envio de writeback (+140/−4) | — |
| `#2812` | gpu(card_steps): prune dependency scans and batch constant slot writes | Podar varreduras de dependência e agrupar escritas de slot de constante (+515/−88) | — |
| `#2813` | gpu(draw): batch table descriptor copies/retirements and hoist list hotpath lookups | Agrupar cópias/aposentadorias de descritor e içar consultas do hot path (+517/−162) | — |
| `#2814` | gpu(watch): spin-backoff before yielding in fault-ask open wait | *Spin-backoff* no laço de espera de fault-ask (+131/−30) | — |
| `#2824` | Rig launcher: numbers in one form on every PC, and -Compare reads decimal comma | Formatar número em cultura invariante e ler vírgula decimal no `-Compare` (+21/−5) | — |
| `#2825` | tools: victory-probe-mod — F4 mod menu with an automated, 100% autonomous test system | DLL de mod com menu F4 e sistema de teste autônomo (+4.985/−0, 15 arq.) | — |
| `#2826` | fix(cache): recover cleared roots and verify publication | Recriar o root do cache de conversão quando o diretório foi limpo e verificar a publicação (+134/−17) | — |
| `#2828` | Count skipped work across frame meter resets | Amostrar o contador cumulativo de trabalho descartado entre resets do medidor (follow-up de #2779) (+30/−7) | — |
| `#2833` | Shaders: f16 math in native half on cards with 16-bit operations | Baixar matemática f16 para `half` nativo onde houver operação de 16 bits, e contá-la no `translate` (+858/−24) | — |
| `#2834` | Write watch: don't ask the kernel again about ranges it refused | Memorizar as faixas que `GetWriteWatch` recusou (+126/−0) | — |
| `#2835` | Input: rumble for the generic pads Linux can rumble | Vibração para pads genéricos (GreenAsia, DragonRise, Zeroplus, ACRUX…), direto ou atrás de x360ce (+1.214/−21) | — |
| `#2840` | RecompLauncher support: recomplauncher.json and a README badge | Manifesto e badge do RecompLauncher (fixes #2727) (+24/−0) | — |
| `#2846` | Mods folder: optional victory_mod_* exports a mod may be called at | Exports opcionais que um mod pode implementar (draft) (+341/−6) | — |
| `#2851` | Rig launcher tests: the preload row test passes on a CPU with one kind of core | Corrigir o teste de rig em CPU de um só tipo de núcleo (+5/−2) | — |
| `#2852` | GPU: attribute timed pipeline rebinds on a command list | Atribuir o rebind de pipeline medido à command list certa (+15/−20) | — |
| `#2853` | Shaders: a folded program reads the joins of its lane masks | Programa dobrado lê os *joins* das máscaras de lane (o atlas de luz de partículas ia ao limite do laço) (+15/−2) | Relaciona-se a `5c262d7b` (folding), mas é outra correção. |
| `#2854` | GPU: bound split write-watch retries to their merged range | Limitar as retentativas do write-watch dividido à faixa mesclada (+9/−5) | — |
| `#2856` | gpu: keep the narrow barriers' scratch per thread and ask for CommandList7 once | Scratch por thread nos narrow barriers e uma única consulta de `CommandList7` (+260/−79) | — |
| `#2859` | Config: a path with < > " \| ? * is refused at once, naming the setting | Recusar caminho com caractere de placeholder na hora, nomeando a chave (fixes #2808) (+64/−1) | — |
| `#2862` | GPU: count one alias-seed subresource per Texture3D mip | Contar uma sub-recurso de semente de alias por mip de `Texture3D` (+44/−4) | — |
| `#2866` | Keep gamepad prompts by default and isolate controller-only modes | Desfazer o par de bugs que forçava ícones de teclado e mantinha mouse/teclado ativos (fixes #2836, #2505, #2489) (+322/−36) | Relaciona-se a `3222c1eb` (prompts), mesma área. |
| `#2868` | Fix F1 settings persistence, reset, script parity, and add SAVE AND CLOSE GAME | Persistência/reset das opções do F1 e paridade de script (+352/−52) | — |
| `#2869` | GameInput: adjust captured mouse stick sensitivity live in F1 | Sensibilidade do stick do mouse capturado ao vivo no F1 (+110/−16) | — |
| `#2870` | GPU: batch sparse texture working-set queries and retain per-page fallback | Agrupar consultas de working set de textura esparsa (porte de fxceless#177) (+129/−29) | — |
| `#2872` | Reflections: VICTORY_RAYMISS_ZERO clears the image a left-out miss program would have written | Limpar a imagem de reflexo onde um miss program omitido escreveria (+301/−42) | — |
| `#2873` | Prompts: VICTORY_PROMPTS=dualsense draws the DualSense's buttons | Terceiro estilo de prompt (DualSense) (+635/−57) | — |
| `#2877` | keep a busy descriptor slot, and leave the address-space walk off in release | Dois cortes de um fork em RTX 3080 Ti: manter slot ocupado e desligar a caminhada de espaço de endereço (+43/−6) | — |
| `#2879` | hle(kernel): return FALSE from GetModuleHandleExW/A when module is not found | `GetModuleHandleExW/A` devolvia `TRUE` sem módulo; passa a `FALSE` (+71/−11) | — |
| `#2881` | [pr-perf] Batch relay dynamic/shared table releases, reuse RelayScratch, and fast-path Flights::done | Menos locks, menos `HashMap` duplo e menos alocação na thread de landing (+793/−105) | — |
| `#2884` | Add opt-in stable buffer-window reuse and GPU diagnostics | Reuso estável de janela de buffer (opt-in) com diagnóstico de GPU (draft, +655/−60) | — |
| `#2886` | Memory guard: a pipeline put off again and again is made on a lower commit floor | Pipeline repetidamente adiado é compilado com piso de commit menor (+128/−5) | — |
| `#2888` | GPU: retry a mesh pipeline refused with E_OUTOFMEMORY after making room | Repetir pipeline de mesh recusado com `E_OUTOFMEMORY` depois de liberar espaço (+23/−1) | — |
| `#2890` | GPU: look up slot-eviction candidates by the raw texture key | Consultar candidatos de despejo pela chave crua da textura (parte de #2778, draft) (+10/−2) | — |
| `#2894` | Input: allow mouse and keyboard to feed stand-in pad under CONTROLS=gamepad | Com `CONTROLS=gamepad` e `VICTORY_MNK=1`, `Host::keys()` devolvia vazio; passa a alimentar o pad (fixes #2844) (+10/−7) | — |
| `#2895` | Verify AMD FSR downloads without Get-FileHash | Verificar o download do FSR sem `Get-FileHash` (+16/−2) | — |
| `#2899` | Add PlayStation controller prompt glyphs | Glifos de controle PlayStation no lugar da imagem Xbox (+1.091/−1) | — |
| `#2904` | Split Windows CI into four independent jobs | Quatro jobs independentes de CI no Windows (draft) (+183/−10) | — |
| `#2910` | 24% Less Shared GPU Memory (Window Growing + Card Memory Ledger) | Ligar `VICTORY_WINDOW_GROW` por padrão com o razão de memória de placa (+1.403/−25, 16 arq.) | — |
| `#2916` | Shaders: vector buffer loads through a descriptor built around a table in the code | Load vetorial por descritor montado em torno de tabela no código (`s_getpc_b64`) (+75/−0) | — |
| `#2917` | Shaders: a translator panic is a refusal, and the translation switches are put back after one | Converter pânico do tradutor em recusa e restaurar os switches depois (+56/−48) | — |
| `#2923` | port: keep VICTORY_PORT_CONSTANTS off by default across GPU generations | Voltar `port::on()` ao padrão `false` (fixes #1223) (+15/−25) | — |
| `#2927` | hle(xasync): avoid reading freed AsyncBlock on duplicate complete_call | Não ler `AsyncBlock` liberado em `complete_call` duplicado (+64/−8) | — |
| `#2934` | Document moving the shader cache to another drive | Documentar `VICTORY_CACHE_DIR` e reuso de cache (addresses #2919) (+19/−0) | — |
| `#2935` | GPU: reuse decoded shader instructions for write classification | Reusar a decodificação de shader na classificação de escrita (+50/−59) | — |
| `#2936` | Reuse the raw inflater across SGD5 records | Reusar um inflater `zlib-rs` por thread nos registros SGD5 (+18/−1) | — |
| `#2938` | Streamline: rearm stuck DLSS Frame Generation before advancing SIMULATION_START | Rearmar o DLSS FG travado antes de avançar o estado de simulação (+13/−6) | — |
| `#2940` | shadow: credit free texture-pool space in window_room_for up to real budget margin | Creditar espaço livre do pool de textura no `window_room_for` (+57/−13) | — |
| `#2954` | Input: add an opt-in radial curve for captured RMB motion | Curva radial opcional para o mouse capturado no stick direito (+133/−19) | — |
| `#2955` | GPU: preserve the shape of implicit depth-stencil views | Preservar a dimensão da view implícita de depth-stencil (não forçar `TEXTURE2D`) (+89/−4) | — |
| `#2956` | GPU: bound raw descriptor synchronization to the host mirror | Limitar a sincronização crua ao espelho do host, não ao heap inteiro (+63/−2) | — |
| `#2960` | Back reads: who touches what comes back from the card, per buffer (VICTORY_BACK_READS) | Implementar o read watch de `texback.rs`, que estava só nomeado (+1.293/−0) | — |
| `#2968` | Policy: the site tables name offsets and tags, not the title's bytes | Tabelas de sítio passam a nomear offset e tag, sem bytes do título (+50/−3) | — |
| `#2971` | Coalesce dirty page parts into copy ranges | Montar faixas de cópia a partir de partes sujas consecutivas de cada página de 64 KiB (+43/−8) | — |

## Pull requests mescladas (0)

Nenhuma PR mesclada desde `last_run` (`2026-11-29T17:12:00Z`): a listagem de pulls fechadas, paginada
até `updated_at` abaixo do cursor, não devolveu nenhum `merged_at` posterior.

## Cruzamento com o catálogo

- **Corrige D-xx?** O catálogo **não tem seção deste repositório** — as 305 linhas de
  `catalogo/defeitos.csv` cobrem 13 dos 15 monitorados, e `trustno1-coder/VIctory-NVIDIA` está fora.
  Não há, portanto, hash de correção a comparar; nenhuma afirmação de correção catalogada é feita.
- **Abre defeito novo?** Não declarado. As quatro mudanças de padrão (`5c262d7b`, `4ffb47bb`,
  `b214e008` e a restauração de `1b4b6cd4`) são, pelo próprio corpo, correções de regressões
  introduzidas nas versões `v2026.11.29.01`/`.02` do mesmo dia; o diff confirma a inversão de padrão
  (`is_some_and(|v| v == "1")` em três arquivos, `plain: Option<Vec<bool>>` no alocador).

## Confiança

**Verificado pelo diff:** os 9 commits foram lidos pela API REST
(`repos/trustno1-coder/VIctory-NVIDIA/commits/<sha>`), com arquivos, `+`/`−` e trecho de *hunk*; os
números citados (fps, MiB, slots, contagem de draws) são os que o próprio corpo do commit declara, não
medições feitas aqui. O `compare` `55d06914...f889bb07` devolve 9 e `c7ad22ab...f889bb07` devolve 1.257
(250 no JSON).

**Não verificado:** (1) **~998 dos 1.257 commits da fila herdada continuam fora do alcance**: o
`compare` devolve só os 250 mais recentes, e avançar o cursor para a ponta pularia commits sem
documento — o cursor ficou parado em `c7ad22ab` e esta hora documentou apenas os 9 posteriores a
`55d06914`; (2) as 71 PRs abertas foram catalogadas pelo título, pelo primeiro trecho do corpo e pela
contagem de arquivos/linhas da API — **nenhum patch de PR foi lido**; (3) patches de commit truncados
em 8 linhas `+`/`−` por arquivo (o de `1b4b6cd4` tem 1.184 adições e foi descrito pela cabeça do diff
e pelos arquivos); (4) nada foi compilado ou executado.
