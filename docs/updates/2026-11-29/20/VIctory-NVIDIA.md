# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 20:00

## Resumo

**Dois commits novos** desde `f889bb07` (o `compare` de `c7ad22ab` devolve **1.259** à frente, dos
quais só os 250 mais recentes vêm no JSON). O primeiro é o achado da hora: `05d1c564` reintroduz o
*folding* wave64 como **último recurso** depois de `5c262d7b` — documentado na execução das 19:00 —
tê-lo desligado por padrão; o próprio corpo mede o efeito colateral da decisão anterior (folhagem
piscando a partir de cache de shader vazio, três programas de compute sem tradução). O segundo,
`cec481f4`, é interface: `SAVE AND CLOSE GAME` no menu F1. Nenhuma PR mesclou na janela; **54 PRs
abertas** acima do cursor `#2971`.

## Commits novos (2)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `05d1c564` | trustno1-coder | Shaders: a wave64 compute program is folded before the wave-wide and approximate forms (foliage flickered from an empty shader cache) | +41/−0 em 2 arquivos. `crates/victory-shader/src/fold.rs` ganha `last_resort()`: com `VICTORY_WAVE_FOLDED` **ausente ou diferente de `0`** devolve verdadeiro, isto é, o padrão passa a permitir uma dobra de emergência mesmo com o *folding* desligado — é o inverso exato de `enabled()`, que só liga com `=1`. `emit/mod.rs` usa a função em dois pontos do `emit_strict`: (a) antes das formas que custam barreira de grupo (skips profundos, ramos wave-wide) e das aproximadas, dentro do laço `for exact in [true, false]` no ramo `!exact`, chamando `fold_named()` e devolvendo o programa dobrado se der certo, com a linha `WAVE64-RETRY folded (before wave-wide)`; (b) depois de esgotadas todas as formas, como último recurso. `VICTORY_WAVE_FOLDED=0` desliga as duas. O corpo declara o motivo: com o padrão da `.02`, cerca de 120 programas de compute wave64 do console passaram a tomar outras formas, **três não tinham nenhuma** e seus dispatches foram descartados; a release foi testada num cache que ainda guardava as traduções dobradas de um build anterior, então o defeito não apareceu. Medição declarada: cache vazio na *save* das árvores, RTX e Series X; dobrar só antes das formas aproximadas, ou só como último recurso, ainda piscava. |
| `cec481f4` | trustno1-coder | F1 menu: SAVE AND CLOSE GAME, and the two save rows at the bottom of the list | +47/−17 em 2 arquivos. `crates/victory-gpu/src/host/menu.rs` (+45/−16): as constantes de índice das ações são renumeradas (`PRELOAD` 2→0, `CLEAR` 3→1, `RESET` 4→2, `EXPORT` 5→3, `IMPORT` 6→4), o que desloca a lista e cria a ação nova "SAVE AND CLOSE GAME" no topo; `SAVE AND RESTART NOW` e `SAVE FOR NEXT START` descem para o fim da lista, abaixo de `CLOSE`. `README.md` (+2/−1) atualiza o parágrafo do menu F1. Nenhuma mudança de comportamento de renderização. |

## Pull requests abertas (54)

Catálogo por **título, primeiro parágrafo do corpo e tamanho da API**. O catálogo não tem seção deste
repositório, então a coluna de defeito conhecido é `—` em todas. Nenhum patch de PR foi lido.

| # | Título | Proposta | Tamanho |
|---|---|---|---|
| `#2982` | A launcher: install, update and play from one window | Lançador com instalar/atualizar/jogar numa janela; o corpo parte do "baixe o `victory.exe` e clique duas vezes" e cobre atualização, ramo `main`, escolha por placa e downloads de terceiros. | +10.829/−0, 18 arq. |
| `#2983` | shader(fold): sign-extend negative inline constants in upper mask9 half | `mask9` do `fold.rs` ao dobrar VALU de 64 lanes em metades: constante inline negativa passa a ser estendida com sinal na metade superior. | +38/−0, 1 arq. |
| `#2986` | fix(gpu): admit first uploads for on-demand tiles, map coarse mips first, and count tiled sweep bytes | Três defeitos em `tiles.rs`/`resource.rs` com `VICTORY_LEVELS_ON_DEMAND=1` e VRAM acima da linha de textura: textura reservada sem nenhum tile, falha fino→grosso deixando `first_shown() == None`. | +85/−20, 2 arq. |
| `#2988` | fix(gpu): raise 12GB VRAM window gate to 88% | Placas de 12 GB caíam no `_ => 80` do `default_window_card_percent`; passa a 88% para não derramar para memória compartilhada cedo. | +6/−6, 1 arq. |
| `#2993` | Shaders: CS_TraceShadowRays_FullAdaptive translates (joins fed by a scalar load are data, on the retry only) | Faz traduzir o último programa de `shaders.rpf` sem tradução: máscara de lane alimentada por carga escalar é tratada como dado, só na retentativa. | +48/−1, 3 arq. |
| `#3011` | FSR 4 on cards without DLSS: Series X upscaler, upscaler DLL download, docs | FSR 4 não funcionava em Series X sem DLSS e `get-fsr` não baixava a DLL; traz o upscaler e a documentação. | +99/−33, 8 arq. |
| `#3027` | Preserve the legacy UI aspect on ultrawide displays | Preserva o aspecto legado da UI em 3440×1440 e 3840×1080, com as correções de arranque portadas para a `main`. | +291/−48, 3 arq. |
| `#3038` | Compare descriptor records at their fixed slot widths | Compara registros de descritor em arrays de largura fixa (16 bytes para sampler, 32 para view) em vez de campo a campo. | +38/−9, 1 arq. |
| `#3039` | Pack each scatter offset and word in one upload store | Offset e valor de cada *scatter* num único store de 64 bits, mantendo o par lido com `Load2`. | +42/−14, 1 arq. |
| `#3041` | GPU: revalidate depth state after a colour twin transition | Draw gráfico podia manter o mesmo DSV enquanto a textura ia para `COPY_DEST` pelo gêmeo de cor; revalida o estado. | +14/−9, 1 arq. |
| `#3043` | gpu: bounce cross-format CopyTextureRegion and CopyResource through a temporary buffer (#2914) | Desvia `CopyTextureRegion`/`CopyResource` entre formatos por um buffer temporário; fecha #2914. | +656/−28, 2 arq. |
| `#3044` | Ambient: raise stays inside the image it writes (Xid 13 under Vulkan at DLSS Performance) | Corrige o Xid 13 (falha de MMU) da parte `raise` de #2769 sob Vulkan. | +8/−1, 1 arq. |
| `#3048` | Detect active HAGS state through WDDM adapter capabilities | Detecta HAGS pelas capacidades do adaptador WDDM em vez de ler `HwSchMode` no registro. | +79/−2, 1 arq. |
| `#3049` | gpu(menu): retire old Buffers on format/scale change instead of mem::forget | Vazamento permanente de recurso GPU/COM no `menu.rs`: aposenta os buffers antigos em vez de `mem::forget`. | +3/−1, 1 arq. |
| `#3055` | Honor keyboard button remaps in native mouse mode | Remapeamento de botões do teclado passa a valer no modo de mouse nativo; fecha #3009. | +177/−27, 7 arq. |
| `#3058` | Reflections: the miss program's sky is left out only while the structure builder is off | Com ray tracing ligado, reflexo que não acha nada saía preto (metal e vidro pretos); o céu só é omitido com o construtor desligado. | +5/−1, 1 arq. |
| `#3061` | Tests: four races, the BCPack oracle, the shader key's stale names, and a loop-latch test | Quatro corridas de teste, o oráculo BCPack, nomes velhos na chave de shader e um teste de trava de laço; três commits separados. | +86/−17, 7 arq. |
| `#3062` | List: title copies name a held host copy's levels, and are fitted to the host's textures | Cópia de host só com os níveis que as views da textura colocada mostram, ajustada às texturas do host. | +348/−4, 2 arq. |
| `#3063` | Ray tracing: the BVH rehydration programs stop at 32 rounds | Rehidratação do BVH pára em 32 rodadas e a memória do construtor é coerente só onde ele pede; corpo cita +15% de fps com RT. | +188/−7, 7 arq. |
| `#3064` | Shaders: five translation fixes from cool_fox and VIctory-NVIDIA-RT | Cinco correções de tradução: consultas de imagem, destinos escalares, `CalculateLOD` em arrays, stores parciais e `LDS` com add negado. | +524/−18, 8 arq. |
| `#3065` | GPU: the ambient depth table bound by the resolve only, and frame generation asked again | Duas correções: tabela de profundidade ambiente ligada só pelo resolve; geração de quadros pedida de novo quando o DLSS-G permite mais. | +17/−2, 2 arq. |
| `#3066` | Draw: a table UAV a shader's buffer stores do not name is not written back | Deixa de escrever de volta todo UAV de tabela ligada; só o que os stores do shader nomeiam. | +115/−27, 3 arq. |
| `#3067` | Ray tracing: the ray test misses inverted boxes, as the console's does | Teste de caixa espelhada: filho com mínimo acima do máximo é tratado como a caixa entre os cantos, como no console; +57% de fps com RT. | +61/−1, 5 arq. |
| `#3068` | Draw: VICTORY_ROOT_BIND_CACHE=1 leaves out root bindings a list already has | Desligado por padrão; com o switch, a lista lembra por pipeline as ligações de raiz já feitas. | +251/−95, 1 arq. |
| `#3069` | GPU: three opt-in switches and no 4 KiB placement probe that cannot fit | `VICTORY_SPLIT_SUBMIT`, `VICTORY_RELAY_COPY_RUNS`, `VICTORY_WAVE_ZERO_MASK` e o fim da sonda de colocação de 4 KiB que nunca cabe. | +185/−8, 5 arq. |
| `#3070` | Textures: VICTORY_TEXTURES_IN_PC=1 places streamed textures in system memory when the card is full | Desligado por padrão; com o switch, textura transmitida vai para memória de sistema quando não há lugar na placa. | +256/−52, 3 arq. |
| `#3071` | HLE: VICTORY_BVH_LOG=1 notes what the title's BVH builder is asked | Loga o que o título pede ao construtor de BVH (`XboxBvhBuilder.dll`), construção em lote e rehidratação. | +373/−0, 3 arq. |
| `#3072` | Streamline: NVIDIA Reflex low latency without frame generation | Reflex só era ligado com geração de quadros; passa a valer sozinho, `VICTORY_REFLEX=on\|boost`. | +2.048/−45, 7 arq. |
| `#3073` | Options: VICTORY_RESIDENCY_LIMITED, VICTORY_FSR_RESET, VICTORY_GAMERTAG, VICTORY_AMBIENT_FLOOR, -PreloadAll / -SkipRayWork | Cinco switches novos e dois parâmetros do lançador; cinco commits separados. | +116/−10, 5 arq. |
| `#3074` | Diagnostics: loading lines under the frame rate, crash minidumps, the PSO budget watch and a memory-by-kind line | Linhas de carregamento sob o fps, minidumps de crash, vigia do orçamento de PSO e memória por classe; quatro commits. | +450/−17, 14 arq. |
| `#3075` | GPU: VICTORY_GPU_TIMING_ALSO lists named programs past the top 40 | Lista programas nomeados além dos 40 mais pesados do `VICTORY_GPU_TIMING`, para comparar antes/depois. | +9/−1, 1 arq. |
| `#3078` | Avoid rounding oversized GPU uploads past the pool limit | Upload grande deixa de ser arredondado para potência de dois quando o pool não pode reusar o buffer (513 MiB deixa de virar 1 GiB). | +53/−9, 2 arq. |
| `#3080` | GPU: make command-list timestamps opt-in in production builds | Timestamps de command list passam a exigir `VICTORY_CARD_METER=1`, inclusive no Windows nativo. | +5/−6, 1 arq. |
| `#3081` | Fix NVIDIA wave32 lane numbering and skip unsupported texture readbacks (11.28.03 backport) | Backport da `.03`: numeração de lane do Xbox em shaders de coleta de triângulo em wave32 NVIDIA, readback da altura do oceano e recusa de cópia de layout que a CPU não decodifica. | +530/−32, 9 arq. |
| `#3082` | GameInput: preserve relative mouse motion during captured right-button holds | Caminho legado mouse→stick amostrava coordenada inteira; passa a preservar o movimento relativo durante o botão direito capturado. | +364/−24, 4 arq. |
| `#3085` | hle(xmem): export VirtualQuery and VirtualProtect hooks when VICTORY_LAZY_VIEWS=1 | Exporta `VirtualQuery`/`VirtualProtect` quando as views preguiçosas estão ligadas. | +31/−2, 1 arq. |
| `#3086` | Diagnostics build: mb at module scope, and the stage spans stop hiding timing() | Conserta o build de diagnóstico (`mb` no escopo do módulo, spans de estágio escondendo `timing()`); fecha #3037. | +20/−10, 3 arq. |
| `#3091` | Record startup errors in the play log | Registra erros de arranque no log de jogo; relacionado a #3026. | +40/−3, 2 arq. |
| `#3097` | shader(fold): mark EXEC_LO dirty at basic-block leaders | Marca `EXEC_LO` sujo nos líderes de bloco básico para a estabilização atravessar blocos. | +37/−0, 2 arq. |
| `#3102` | tuning-v3: from 132 to 99 ms a frame on an i5-10400F | Pacote de ajuste de um jogador com i5-10400F: 132 → 99 ms por quadro, `CBV_ROOT`, `CBV_CARD` e switches medidos. | +10.901/−1.099, 78 arq. |
| `#3103` | fix(host): isolate unlocked relay_wait telemetry and fix settle_unlocked races | Corridas restantes de `VICTORY_SETTLE_UNLOCKED=1` com `VICTORY_SUBMIT_SPLIT=1`: telemetria de `relay_wait` isolada e `settle_unlocked` sem corrida. | +216/−32, 6 arq. |
| `#3104` | perf(descriptor): defer TextureQueue WRITE ops to per-heap pending inbox | Elimina ~98% do tráfego do mutex global de `TextureQueue`, adiando `mirror(handle)` para uma caixa de entrada por heap. | +354/−128, 2 arq. |
| `#3105` | perf(gpu): dense watch::Tracked with lock-free clean skip | Corta CPU em `sync_heaps` e na varredura de mudanças de descritor (skip limpo sem lock, `safe_changed` desenrolado 4x). | +406/−107, 4 arq. |
| `#3106` | shader(opt): update barrier state on Op::VolatileLoad | Passe `BARRIERS` passa a atualizar o estado em `Op::VolatileLoad`. | +47/−0, 1 arq. |
| `#3108` | perf(gpu): parallel nested refresh fan-out, lock-free scoped_active bitmask | Menos CPU em refresh de buffer (`refresh_front`, `flush_all`, `copy_stale`, `take_landed`) e na busca de época de watch. | +937/−220, 4 arq. |
| `#3109` | perf(gpu): scope title write invalidations, trim submit steps, and speed up texture refresh | Reduz o custo por submissão (`steps_oth`, `run_deferred`, `prelude`) e a checagem de refresh de textura. | +503/−111, 6 arq. |
| `#3122` | shader(lower): check title_lds_dwords instead of lds_dwords in ds() | A checagem de alocação de LDS em `Lower::ds` olhava `lds_dwords` em vez de `title_lds_dwords`. | +40/−1, 2 arq. |
| `#3123` | GPU meter: clarify write-combined range totals per frame | Medidor somava 117.703,6 MB/quadro de faixas write-combined declaradas; separa total lógico de tráfego e residência. | +8/−8, 2 arq. |
| `#3124` | Descriptor heaps: discard deferred sampled wakes when a heap retires | Descartar wakes amostrados adiados quando o heap se aposenta, para um heap reusado não receber evento do anterior. | +122/−55, 2 arq. |
| `#3125` | Host pipelines: record memory pressure at the first OOM per stage | Registra pressão de memória no primeiro OOM de cada estágio (59 OOMs de mesh numa execução sem nenhuma amostra acima do orçamento). | +77/−17, 3 arq. |
| `#3126` | XMem: title-placed reservations are write-watched only when asked for (Series S boot, #3023) | Tira do caminho padrão o write-watch de reserva colocada pelo título, que travava o kernel no boot de Series S. | +46/−5, 1 arq. |
| `#3127` | Expose idle sampled texture eviction in the F1 menu | Item de F1 "Evict idle sampled textures"; desligado por padrão nesta PR, persistido, com aviso do piscar de folhagem. | +15/−0, 2 arq. |
| `#3128` | Enable sampled texture eviction by default through 10 GB of VRAM | Evicção de textura amostrada passa a ser padrão em placa de até 10 GB de VRAM dedicada. | +46/−7, 4 arq. |
| `#3129` | Sampled slots: intersect readback marks with evicted indices before queueing wakes | Interseção entre marcas de readback e índices evictados antes de enfileirar wakes; menos trabalho por varredura concluída. | +100/−35, 1 arq. |

## Pull requests mescladas (0)

Nenhuma PR mesclada com `merged_at` posterior a `last_run` (`2026-11-29T19:30:00Z`). A listagem de
pulls fechadas, ordenada por `updated` e paginada até cair abaixo do cursor, não devolveu nenhum merge
na janela — os dois commits desta hora entraram por push direto na `main`, ambos de `trustno1-coder`.

## Cruzamento com o catálogo

- **Corrige D-xx?** O catálogo **não tem seção deste repositório** (as 306 linhas cobrem 13 dos 15
  monitorados). Não há hash de correção a comparar e nenhuma afirmação catalogada é feita.
- **Abre defeito novo?** Não declarado. O commit `05d1c564` é, pelo próprio corpo e pelo diff, a
  correção de uma **regressão introduzida na release anterior do mesmo dia** (`v2026.11.29.02`, via
  `5c262d7b`, documentado às 19:00): com o *folding* desligado, três programas de compute wave64
  ficaram sem tradução e seus dispatches foram descartados, e a folhagem piscava. O diff confirma o
  mecanismo: `enabled()` continua exigindo `VICTORY_WAVE_FOLDED=1`, e `last_resort()` devolve
  verdadeiro com a variável ausente, criando o meio-termo que faltava.
- **Padrão de regressão do mesmo tipo:** é a segunda hora seguida em que o repositório desfaz, no
  mesmo dia, um padrão que ele próprio mudou (ontem à noite foram `5c262d7b`, `4ffb47bb`, `b214e008`
  e `1b4b6cd4`). Nenhum deles está no catálogo; o registro fica aqui com hash.

## Confiança

**Verificado pelo diff:** os 2 commits foram lidos pela API REST
(`repos/trustno1-coder/VIctory-NVIDIA/commits/<sha>`), com arquivos, `+`/`−` e trechos de *hunk*:
`05d1c564` (+41/−0, `emit/mod.rs` +33 e `fold.rs` +8) e `cec481f4` (+47/−17, `host/menu.rs` +45/−16 e
`README.md` +2/−1). O `compare` `f889bb07...main` devolve **2** e `c7ad22ab...main` devolve **1.259**
(250 no JSON). A numeração e a contagem de PRs abertas acima do cursor (`#2971`) saíram da mesma
listagem da API usada para montar a tabela.

**Não verificado:** (1) **163 dos 250 commits do JSON continuam sem documento** — o lote de combinação
de *waves* de `02:48Z` a `05:29Z` (merges `pr/N` em `wave-1..6` mais os consertos de conflito) — e
**cerca de 998 dos 1.259 nem vêm na resposta** do `compare`; o cursor de commits fica parado em
`c7ad22ab` e esta hora documenta só o delta real de 2, porque avançar a ponta pularia 1.161 commits
sem documento; (2) as 54 PRs foram catalogadas por título, primeiro parágrafo do corpo e
`additions`/`deletions`/`changedFiles` da API — **nenhum patch foi lido**, e por isso a coluna de
proposta é o que o autor declara, não o que o diff faz; (3) os números citados nos corpos (fps, MiB,
contagem de OOM) são declarações do autor, não medições feitas aqui; (4) nada foi compilado ou
executado; (5) as duas entradas `#2982` e `#3102` são grandes (+10.829 e +10.901 linhas) e foram
descritas pelo corpo, não pelo diff.
