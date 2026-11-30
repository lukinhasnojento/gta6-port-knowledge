# Marvisak/VIctory — atualização de 2026-11-30 01:00

## Resumo

Sem commit novo (head `63bcca4`, `compare` do cursor `identical`) e sem PR mesclada. A hora é só de PR:
7 abertas acima do cursor `#3856` — `#3858`, `#3860`–`#3865` — todas criadas em 29/11 entre `19:20Z` e
`23:05Z`, nenhuma na janela desta hora, e nenhuma documentada antes (a última análise, de 29/11 18:00,
parava em `#3853`). O que trouxe o repositório a este deep dive é o critério 1: o `#3858` nomeia no corpo
o **teto de 1.000.000 de descritores do view heap shader-visible da NVIDIA**, que é o mecanismo de
**D-02** do catálogo. Três PRs (`#3860`, `#3863`, `#3864`) são uma pilha sobre esse mesmo arquivo,
`descriptor/host.rs`, construindo um "portable heap" de 1.000.000 de views com orçamento de slots
dinâmicos.

## Commits novos (0)

`compare(63bcca43c6a00a758510398fa43096ce7e4f7df0...63bcca43c6a00a758510398fa43096ce7e4f7df0)` =
`identical`, `ahead_by: 0`. O último push do repositório é de `2026-11-25T23:27:48Z`.

## Pull requests abertos (7 acima do cursor `#3856`; 0 criadas na hora)

| # | Título | Proposta (diff) | Cobre defeito conhecido? |
|---|---|---|---|
| `#3858` | fix(gpu): coalesce host heap overflow warnings | `descriptor/host.rs` +39/−5. Corpo: "the NVIDIA shader-visible view heap is capped at 1,000,000 descriptors, so `HostHeap::mirror` can receive title indices beyond the available host heap"; logar cada overflow de forma síncrona com os locks de descritor presos serializava a inicialização. Passa a logar **só o primeiro overflow por heap**, mantendo índice, contagem e contexto `for_draw`; slots fora da faixa continuam devolvendo `None`. Refs `#3851`; declara que **não** conserta o teto nem um slowdown de ~2,4 s de submissão. | **Área de D-02** (teto de 1.000.000 do host), **sem** o hash do conserto |
| `#3860` | gpu: preserve dynamic descriptor budget on capped heaps | `descriptor/host.rs` +61/−12, **sem corpo**. Diff: nova `dynamic_capped_slots()` lê `VICTORY_DYNAMIC_SLOTS` e limita o orçamento a `[MIN_DYNAMIC=1<<16, PORTABLE_VIEWS/2]` (padrão `DYNAMIC=1<<18`); nova `capped_heap_slots(count, budget)` devolve `(kept_title, dynamic)` com `kept = count.min(PORTABLE_VIEWS - dynamic)`, ou seja, num heap limitado os slots do título deixam de ser cortados por um `MIN_DYNAMIC` fixo. | **Área de D-01/D-02** (esgotamento de slots dinâmicos e teto de views), **sem** hash |
| `#3863` | Fix/rtx3060 portable heap | 4 arquivos, +110/−12, **sem corpo**. Diff: `portable_heap_slots(count, budget)` reserva os **três últimos slots** do heap (`PORTABLE_VIEWS - dynamic - 3`) para o raw UAV, raw SRV e o null genérico; `victory-shader/Cargo.toml` ganha a feature `portable-heap`; sob ela `HEAP_VIEWS` passa de `1<<21` para **1_000_000** (`emit/shader.rs`); `build.rs` inclui a feature no hash da fonte, porque o layout portable muda os índices de descritor do shader emitido. | **Área de D-02** (layout para heap limitado a 1.000.000), **sem** hash |
| `#3864` | Fix/rtx3060 adaptive wave | 12 arquivos, +565/−61, **sem corpo**; **inclui o patch do `#3863`** (empilhada). Diff: `WaveTarget { Native, Wave32Only }` em `emit/mod.rs` com `cache_tag()`; `lower_for_target()` em `lower.rs` rebaixa programa wave64 para 32 lanes só no subconjunto de permutações dentro de cada metade (`supports_split_wave64`) e devolve `Wave64 emulation required but not implemented` fora dele; `host.rs` ganha `wave_path()` (Native / EmulationRequired / Unsupported) com testes; a chave do cache de shader (`shader_cache.rs`) e o `tag()` da pipeline library passam a incluir `wave_target`; `Options` ganha o campo; `HostHeap` ganha `overflow: [AtomicU32; 2]` (baldes separados para sync e draw), retrabalhando o log do `#3858`. | Não por hash; **área de shader wave64** (o catálogo tem D-03/D-24 sobre máscara wave64) |
| `#3865` | GPU: render deserialized graphics pipelines | 13 arquivos, +3567/−58. Empilhada em `#3586` e **exige o `#3862`**. Pipelines gráficos desserializados deixam de ser objetos inertes cujos draws caem: blobs de estado fixo decodificam no mesmo estado gráfico do parser de stream, o código de máquina de cada estágio entra no caminho normal de shader/pipeline em containers nativos sintetizados, e os draws rodam no host. Arquivos novos: `pipeline/deserialize.rs` (+2372), `pipeline/digest.rs` (+228), `game/src/shaderdigests.rs` (+274); `pipeline/host.rs` +319/−39, `draw.rs` +257/−13. O corpo afirma que, inicializando o título assim, chega-se à tela de seleção de conta — os **primeiros frames não-pretos**. | Não |
| `#3862` | Shaders: translate pipeline-library vertex memory and exports | 16 arquivos, +893/−346. Shaders de vértice de pipeline library que fazem *manual vertex pulling*: classificam `s[0:1]` copiado como memória do título (inclusive as formas mascaradas de 40 bits), tratam `s0`/`s1` como ponteiro de memória e `s2` como base/start vertex, e baixam cargas indexadas raw, sub-dword e de formato tipado. Diferença estrutural: `lower.rs` **−332** e um `lower/buffer.rs` novo (+453). Também exports comprimidos f16 e `v_interp_mov` de provoking vertex. | Não |
| `#3861` | CLI, GPU: add Series S temporal and native 720p modes | 4 arquivos, +191/−9. Modos opt-in `VICTORY_SERIES_S_TEMPORAL=1` (resolve temporal do título na escala Series S) e `=720p` (1:1, saída 1280×720, layout de UI legado), mais `VICTORY_PRESENT_PRIMARY_SIZE=1` para compor no tamanho do plano de cena mesmo com plano de UI maior. Novo `apps/victory/src/series_s.rs` (+122); a identidade do executável é checada antes de gravar uma entrada de cache separada. Créditos declarados: `trustno1-coder/VIctory-NVIDIA ba360f5` (que credita `fxceless/victory-fork#798`) e `0c0d466`. | Não |

## Pull requests mescladas (0)

Nenhum `merged_at` acima de `2026-11-29T18:28:00Z` (o `last_run` do repositório). A coleta REST de
`pulls?state=closed` paginou até `updated_at` cair abaixo dessa data.

## Cruzamento com o catálogo

- **Corrige D-xx?** **D-02** ("Heap de views limitado pelo host (teto de 1.000.000 da NVIDIA) → slot de
  tabela do título aliasava slot dinâmico ou passava do fim → device hung"). O `#3858` cita o teto
  exatamente, mas **só agrupa o aviso**; o `#3863`/`#3864` é que mudam o layout para caber em 1.000.000 e
  reservam os três slots finais de null. Nenhum dos três traz o hash que o catálogo registra para D-02, e
  nenhum foi mesclado — **D-02 continua aberto**.
- **Área, sem hash:** `#3860` (orçamento de slots dinâmicos em heap limitado) é a família de **D-01**
  (esgotamento de slots dinâmicos → draw lê o descritor do título → remoção de device).
- **Abre defeito novo?** Não avaliável por diff completo: o `#3864` mexe em lowering de wave64 e o
  catálogo tem duas entradas dessa família (**D-03**, máscara wave64 restaurada por dois `s_mov_b32`;
  **D-24**, `s_addc_u32`/`s_subb_u32` sem SCC). O diff lido troca `lower()` por `lower_for_target()` e
  força `wave_size = Some(32)` com `mask_data = MaskData::None` em `Wave32Only` — **é exatamente a
  combinação que D-03 descreve** (máscara guest-wide não materializada a partir de ballot físico), aqui
  declarada como intencional e restrita ao subconjunto `supports_split_wave64`. Se esse subconjunto não
  for suficiente para o programa real, o efeito seria o de D-03. **NÃO VERIFICADO**.

## Confiança

- **Verificado por API**: `compare` do cursor = `identical`; as 7 PRs acima de `#3856` com corpo (quando
  existe), lista de arquivos e estatísticas; zero `merged_at` na janela.
- **Verificado por patch**: `#3860`, `#3863` e `#3864` não têm corpo — para esses três o resumo acima vem
  do **patch da PR** (`GET /pulls/<n>/files`), não do título. `#3858` teve o corpo lido e o número do teto
  conferido no texto. Para `#3861`, `#3862` e `#3865` leram-se corpo e lista de arquivos, **não** o patch
  linha a linha.
- **NÃO VERIFICADO**: que `#3861`/`#3865` compilam ou rodam (o `#3865` declara chegar à tela de seleção de
  conta; nada foi executado aqui); que o `#3864` aplica o mesmo patch do `#3863` sem conflito (a conclusão
  vem dos hunks idênticos em `descriptor/host.rs`, não de um `merge-base`); e o risco de D-03 apontado
  acima.
- **Cobertura**: 0 commits, 7 PRs (3 por patch, 4 por corpo + arquivos), 0 merges.
