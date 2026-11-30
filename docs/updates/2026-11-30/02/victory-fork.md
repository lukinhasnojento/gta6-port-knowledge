# fxceless/victory-fork — atualização de 2026-11-30 02:00

## Resumo

Zero commits e zero merges desde `368967f8` (`identical`). Treze PRs foram criadas depois do
`last_run` de 28/11 01:48Z — de `#1505` a `#1532` — e **nenhuma delas está acima do cursor numérico
`#1532`**, porque o repositório recebe PRs mais rápido do que as mescla: o cursor de PRs abertas não
tem para onde avançar e fica parado. A mais relevante para o catálogo é `#1522`, que põe quatro
switches na chave do cache de shader — a mesma classe do defeito **D-02** deste repositório.

## Commits novos (0)

Nenhum. `compare` de `368967f8` com o `head` devolve `status=identical`, `ahead_by=0`. Último
empurrão: `2026-11-28T13:25:51Z`.

## Pull requests abertas (13 na janela, 0 acima do cursor)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#1532` | [pr-feature] Limit speculative texture heaps under low local budget (opt-in) | Limita heaps especulativos de textura quando o orçamento local é baixo; opt-in. Corpo não lido nesta execução. | Não |
| `#1531` | Rebase on VIctory-NVIDIA 829188e (v2026.11.29.01) | Move o fork para o `829188e` do NVIDIA (1.764 commits além da base `959dcaf`): 10 arquivos, +84/−27, e **descarta** quatro correções próprias porque o upstream já as tem (`VICTORY_WATER_TILE_SLOTS` → `emit/water_tile_append.rs`, `VICTORY_WAVE_LOOP_SKIPS` → `103f136`, `VolumePortalsOnly`, `VICTORY_WATER_LIGHT`). Deixa como o upstream os créditos a `aki-gta6/aki-runtime` e `ProjectLeonida/mandy` e os workflows `game-requests.yml`/`spam.yml`. Autor rodou `cargo test -p victory --bin victory play::` (28 passam), não rodou em placa. | Sim, por mecanismo: a PR mexe em switches do tradutor e na chave do cache sem dizer que o faz — a substituição de `VICTORY_WATER_TILE_SLOTS` por `water_tile_append` muda o que entra na chave. Não verificado no diff. |
| `#1525` | GPU: release CPU reservations when by-address setup fails | `Memory::another` abandonava uma alocação de CPU de 64 MiB (`MEM_RESERVE\|MEM_COMMIT`) quando a alocação de backing na GPU ou o registro da cópia falhava, e cada nova tentativa vazava outra. Agora a reserva é dona da alocação até o setup dar certo e a libera com `VirtualFree(..., MEM_RELEASE)` na saída antecipada. Regressão usa `VirtualQuery` para provar `MEM_FREE` depois. Autor: 224 falhas de buffer compartilhado em 3,4 s e commit privado subindo de 23.722 para 38.349 MiB. | Não — vazamento não está no catálogo |
| `#1523` | A mods folder: load every DLL in %LOCALAPPDATA%\victory\mods before the title runs | `load_mods` carrega todo `.dll` da pasta em ordem de nome com `LoadLibraryW` antes de `run::run`; falha de carga não custa a execução. Autor diz que **não compilou neste tree**. | Não |
| `#1522` | Fix crash, add quality preset, fix shader cache key (Issue #1504), ad… | Quatro mudanças: `host.rs` troca `OnceLock` por `Mutex` + retry no prelúdio de estado (corrige crash determinístico de watchdog em `+0x23cf683` sob pressão de VRAM, que envenenava no primeiro OOM); `menu.rs` ganha preset de qualidade gravando em `settings.xml`; **`shader_cache.rs` acrescenta `VICTORY_WATER_TILE_SLOTS`, `VICTORY_WAVE_LOOP_SKIPS`, `VICTORY_MEMORY_NEAR` e `VICTORY_LDS_START` à chave do cache (Issue #1504)**; `console.rs` ganha `VICTORY_TITLE_MEMORY_MB`. Autor: 11–15 fps estáveis, 0 crashes numa RTX 5050 8 GB. | **Sim, por mecanismo — D-02** ("chave do cache de shader não incluía os switches de wave → traduções envenenadas"). `VICTORY_WAVE_LOOP_SKIPS` é exatamente um switch de wave fora da chave. O catálogo registra D-02 como corrigido em `e9765a7`; esta é outra ocorrência da mesma classe, não o mesmo hash. |
| `#1519` | shader: gather opaque coverage as unsigned bits for stencil SRVs | `view_stride_and_kind()` devolvia `(None, 0)` para toda view que não é buffer, então o classificador de cobertura opaca emitia `textureGather.f32` sobre um stencil SRV `X24_TYPELESS_G8_UINT`; passa a propagar `VIEW_INTEGER` para `pc_format 22\|47` e `lower.rs` ramifica no tipo da view em tempo de execução. Testado em RTX 5090 (`595.112.07`) e Blackwell (`620.70.06`). | Não |
| `#1518` | shader: choose the first-lane half with one select (fixes NVIDIA 595.x 24px tile-sort bars) | O `select` aninhado de `readfirstlane` na emulação de wave de 64 lanes é miscompilado pelo driver NVIDIA `595.112.07` (devolve a metade alta mesmo com lane ativa na baixa), o que colapsa o tile-sort 80x45 em barras laranja de 24 pixels. Trocado por um `select` único sobre `And(Eq(lo_has,0), Ne(hi_has,0))`, equivalente nas quatro combinações. Medido nas duas versões de driver. | Não — é miscompile de driver, não defeito do repositório |
| `#1517` | GPU memory: separate RAM from VRAM and use the title's own backing where it can be opened | Porta o projeto de memória do NVIDIA `#916`: modelo explícito de domínio, ledger de posicionamento, auditoria de orçamento, e "copy bridges" que substituem cópias por acesso direto à memória do título **só onde a política já recusou um lado device-local**. 11 arquivos, +3.605/−243; todos os switches desligados por padrão. 19 testes a mais; 3 falhas idênticas à base. Não afirma nada sobre hardware NVIDIA real. | Não |
| `#1509` | Audio: the XMA decoder runs at time-critical priority | O thread decodificador XMA se eleva a `THREAD_PRIORITY_TIME_CRITICAL`; o ring que o título lê tem 21–83 ms de áudio e, sob pressão de memória (150–260 ms por frame), o thread esperava atrás dos ~30 threads de frame e o mixer lia bloco parcial — que o autor identifica como o estalo. Medição ao vivo com prioridade elevada por fora: estalo cede na hora. Limite declarado: o ring continua raso. | Não |
| `#1508` | Tests: the indirect budget tests assert both REST modes instead of the old discard-one | Só teste: os dois testes de orçamento indireto afirmavam o modelo antigo e só passavam com `VICTORY_INDIRECT_REST=1`; passam a afirmar os dois modos e usam dois registros de metade do orçamento cada, para que um mutante que zere o orçamento só uma vez por processo falhe nos dois. Runtime intocado. | Não |
| `#1507` | Shaders: the carry of v_mad_u64_u32 on its dwords (wrong on AMD when the addend shares a register with a factor) | O carry era `r < c` em dois i64; numa RX 7900 XT esse compare erra quando o par do addend compartilha registrador com o segundo fator (124 de 324 carries errados com o addend em `v[2:3]`, 0 em `v[3:4]`). Passa a comparar dwords (alta, depois baixa). Teste exaustivo de 6×6 fatores e 9 addends. | Não |
| `#1506` | Shaders: 64-bit integer compares on their dwords (backport of Marvisak/VIctory#1599) | Backport de `cc7ec2a` (Marvisak `#1599`): `v_cmp_{lt,le,gt,ge,eq,ne}_{i64,u64}` e as formas `v_cmpx_` num `icmp` de i64 erram no compilador AMD quando os dois operandos compartilham dword (28–29 de 100 casos em `_i64`, 49–56 em `_u64`, só nos compares ordenados). Passa a decidir pelas dwords; deixa de precisar de INT64. Medido em RX 7900 XT e WARP. | Não (é defeito do driver, e a correção vem do upstream) |
| `#1505` | Add exhaustive development plan + agent rules — the build book this fork was missing | Só documentação: `src/DEVELOPMENT_PLAN.md` (§§0–14) com inventário dos 279 arquivos, portões de qualidade, capítulos de GUI, memória, resolução, iluminação, ray tracing e run book. Nenhuma mudança de comportamento. | Não |

## Pull requests mescladas (0)

Nenhuma. O `last_run` do repositório está em 28/11 01:48Z e a paginação de pulls fechados não devolveu
nenhum `merged_at` posterior a isso.

## Cruzamento com o catálogo

- **D-02 (chave do cache de shader sem os switches de wave)**: `#1522` é a mesma falha em outro
  conjunto de switches — `VICTORY_WATER_TILE_SLOTS`, `VICTORY_WAVE_LOOP_SKIPS`, `VICTORY_MEMORY_NEAR`,
  `VICTORY_LDS_START` fora da chave, com `Issue #1504` citada. **Não é o hash do catálogo**
  (`e9765a7`): é mecanismo, declarado no corpo da PR, e eu não abri o diff para confirmar que a
  chave é realmente montada assim.
- D-08 (índice de view além do heap) e D-17 (dívida de verificação: "this merged tree was built; its
  test suites were not run") continuam sem tocar. `#1523` acrescenta mais dívida da mesma espécie:
  o autor diz que não compilou o tree.
- **Abre defeito novo?** `#1525` documenta um vazamento de 64 MiB por tentativa falha de alocação que
  não tem entrada no catálogo. `#1531` remove quatro correções locais porque o upstream as tem —
  se alguma delas não estiver de fato no upstream, o fork perde a correção; não verifiquei.

## Confiança

**Verificado.** Zero commits e zero merges (`compare` `identical`; paginação de fechados até
`updated_at < last_run`). As 13 PRs foram identificadas por `pulls?state=open&per_page=100` e
`created_at >= 2026-11-28T01:48:22Z`; **nenhuma tem número maior que 1532**, e por isso o cursor de
PRs abertas fica parado — o resultado é que estas 13 continuam "novas" para o próximo ciclo mesmo
depois de documentadas aqui. Isso é limite do desenho do cursor, não erro de coleta.

**Não verificado.** (1) **Nada foi compilado nem rodado**; nenhuma das 13 foi mesclada, então não há
diff para decidir além do corpo — e o corpo é alegação do autor. (2) Corpos lidos truncados em ~800
caracteres, exceto `#1505`, `#1506`, `#1507`, `#1508`, `#1509`, `#1517`, `#1518`, `#1519`, `#1523`,
`#1525` e `#1531`, que li inteiros; o de `#1532` não foi lido. (3) Não confirmei que
`VICTORY_WAVE_LOOP_SKIPS` etc. estejam de fato ausentes da chave em `368967f8` — a afirmação é do
corpo da `#1522`. (4) `#1531` cita `829188e` como base do NVIDIA; o NVIDIA desta hora está em
`41adb551`, e não verifiquei se `829188e` é ancestral dele.
