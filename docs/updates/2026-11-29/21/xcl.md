# ivall/xcl — atualização de 2026-11-29 21:00

## Resumo

Quatorze commits novos na `main` (head `1bd9cee1`): sete de ramo, de `17:25Z` a `18:53Z`, e os sete
merges que os trouxeram, entre `20:19:22Z` e `20:20:17Z`. A hora é a do **cache de pipeline preparado**:
os limites de reuso passam a falhar fechado por componente (gráfico e compute com identidade própria),
uma migração de identidade só é aceita depois de validada no dispositivo de runtime, e o cache de DXIL
gerado passa a normalizar comentários e indentação. Nove PRs abertas novas, seis delas *follow-up* direto
dos merges desta hora.

## Commits novos (14)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `dbe1ca61` | bmjask | Shaders: fail closed when prepared caches differ | Cria `cache_only_miss(corpus_exists, cache_only)` e o chama nos dois caminhos de falha de `prepare_for_launch` (sem corpus, e corpus cujo `reuse` devolveu falso), sob o switch novo `XCL_PREPARE_CACHE_ONLY=1` (adicionado à lista de `warm_settings` e ao teste que a fixa). Sobe o comando de CLI `xcl cache status <pasta\|exe>`, que imprime `pipeline cache: compatible/incompatible (...)` e o tamanho esperado de cada biblioteca sem preparar nada; `semantic_changes` nomeia cada identidade que mudou (corpus, layout, translation, settings, windows, driver). README +2. |
| `119f88d0` | bmjask | Shaders: track pipeline library compatibility per component | Recibo v1 → v2: `Receipt { version, corpus, graphics: Option<Component>, compute: Option<Component> }`, cada componente com a própria `Compatibility` (layout, translation, settings, windows, driver) e o tamanho. `read()` aceita o `pipeline-libraries-v1.json` e o converte (com `version == 1` conferido), e um v2 corrompido **não** cai para o v1. `reuse` passa a exigir corpus igual, conjunto de componentes igual ao do corpus e compatibilidade por componente. Dois testes novos cobrem a conversão e a ausência de fallback. |
| `e62a02ff` | bmjask | Shaders: stabilize prepared cache identities | `build.rs` fixa `LEGACY_TRANSLATOR_SOURCE_ID` (`35a3ab2f5e487481`) e `LEGACY_PIPELINE_LAYOUT_ID` (`8aeabcb8e2578671`) e sobe o ABI de preparação para `xcl-native-preparation-v2`. Em `shaders.rs`, a chave de `warm_settings` passa a ser canônica: só os 40 switches semânticos (`semantic_pipeline_setting`) entram, ordenados, com prefixo `xcl-pipeline-settings-v2` e FNV-64 sobre nome+valor (o teste novo garante que a ordem não muda a chave e que `XCL_NEW_LOG` é neutro); o conjunto anterior fica como `legacy_warm_settings_key()`. `pso::identity_from_source` é extraído de `translation_cache_identity` e exposto como `legacy_translation_cache_identity()`. `warm_library::reuse` ganha o parâmetro `strict_identity` e `compatible_identity_migration`/`identity_migration`: aceita a migração **apenas** se a identidade salva for exatamente a legada e o resto bater; `strict` (o modo cache-only) recusa. |
| `7599439b` | bmjask | Shaders: validate prepared libraries on the runtime device | Separa a leitura/tamanho dos arquivos (agora sem device) da ativação: `validate()` deixa de abrir a biblioteca, `validate_set()` recebe só o `driver`, e `pipeline_library::activate()` passa a devolver `Result` e a **validar de verdade** no dispositivo de runtime (identidade do driver igual, `NativeLibrary::supported`, `open` de gráfico e compute), gravando o recibo migrado só depois do sucesso (`Ready.migration`). Em `real.rs`, `preparation_adapter_identity` e `preparation_driver_identity_for_adapter` permitem obter a identidade do driver sem criar device, com teste que compara as duas rotas. |
| `fe348253` | bmjask | D3D12.X: persist graphics pipelines built in 50 ms | Uma constante: `KEEP` de 250 ms para 50 ms no `driver_cache` de `real.rs` (compute continua em 20 ms via `COMPUTE_KEEP`), com o teste ajustado e o README. O efeito é salvar blob de driver para pipelines gráficos que antes eram descartados por serem "curtos". |
| `db569c7d` | bmjask | Recompiler: canonicalize generated HLSL cache keys | `dxc.rs` ganha `code_lines_keyable` (recusa fonte com `__LINE__`, `??/`, `#line` ou continuação de linha pendente), `hash_code_lines` (ignora comentários de bloco e espaço nas pontas de cada linha, preservando strings) e `KEY_CODE_LINES_BELOW = 1 MiB − 64 KiB` como teto (acima dele o tamanho da fonte muda as flags do DXC, então a chave exata fica). `generated_cache_key` usa a forma canônica e `exact_key_for_toolchain` mantém a exata; em `pso.rs` um HLSL editado por depuração é marcado `edited` e compila com `compile_cached_in` (chave exata). O README declara que uma entrada exata pré-existente é promovida sem recompilar. |
| `3ad7e458` | bmjask | Scripts: keep smoke runs on the JIT path | `scripts/smoke.ps1` põe `XCL_PREPARE=0` em `$psi.EnvironmentVariables` do filho; `test-smoke-artifacts.tests.ps1` passa a conferir que o filho viu `0` e que o valor do chamador é restaurado/removido no `finally`. |
| `c00ec729` | Ray | Merge pull request #3453 from bmjask/scripts/smoke-jit-default | Merge do `3ad7e458`. Conteúdo já descrito acima. |
| `f6742de7` | Ray | Merge pull request #3445 from bmjask/shaders/cache-only-status | Merge do `dbe1ca61`. |
| `745b822b` | Ray | Merge pull request #3446 from bmjask/shaders/cache-receipt-v2 | Merge do `119f88d0`. |
| `5085e1cf` | Ray | Merge pull request #3447 from bmjask/shaders/cache-stable-identities | Merge do `e62a02ff`. |
| `f6a39101` | Ray | Merge pull request #3448 from bmjask/shaders/cache-runtime-validation | Merge do `7599439b`. |
| `53bd824a` | Ray | Merge pull request #3449 from bmjask/d3d12x/cache-graphics-50ms | Merge do `fe348253`. |
| `1bd9cee1` | Ray | Merge pull request #3450 from bmjask/recompiler/canonical-dxil-cache | Merge do `db569c7d`. |

Os sete merges são `--no-ff` e cada um traz exatamente o commit de ramo correspondente: a contagem de
PRs mescladas (7) bate com a de commits de ramo (7) e com os 7 merges da faixa.

## Pull requests abertos (9)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3454` | README: document `XCL_PSO_REBUILD_RECIPES` | 1 arquivo, +1/−0, `romeawayfromhome-rgb`, **draft**. Documenta o switch que guarda as entradas de reconstrução sozinho. | Não. |
| `#3455` | Recompiler: a pixel shader's carry ballot reads its quad lane by lane, not through `quadOp` | 2 arquivos, +136/−15, `ArtuArtaza`. Relata crash `0xc0000005` em `amdxc64.dll` na primeira carga de mundo numa RX 6700 XT, ~1 ms após começar a construir um pipeline (registro de pixel shader `7381166e…`); a proposta lê o ballot por lane em vez de `quadOp`. | Não por hash. É a classe de falha do `amdxc64` já registrada em execuções anteriores do acervo, sem entrada de catálogo. |
| `#3456` | Docs: keep the original author when carrying someone's commits | 2 arquivos, +2/−0, `rafaelfalcao11`. Regra de processo (de `#3174`): preservar autoria ao carregar commits de terceiros. | Não. |
| `#3457` | xcl-menu: a themed menu for a controller that starts games with `xcl run` | 27 arquivos, +16.937/−0, `ArtuArtaza`, **draft**. Menu de sofá: lista pastas, inicia `xcl run <pasta>` e pré-compila shaders com `xcl pso-precompile`, com barra de progresso, fila e pausa; teclado, mouse e controle. | Não. |
| `#3458` | D3D12.X: `XCL_DUMP_ON=<file>` dumps the next frames each time the file appears | 2 arquivos, +63/−1, `lucsoft`. Gatilho de dump por arquivo-sentinela, para pegar a cena certa em vez de depender de tempo. | Não. |
| `#3459` | Recompiler: preserve macro lines across HLSL block comments | 1 arquivo, +56/−2, `andrewDoing`, **draft**. *Follow-up* do `#3450`: o DXC trata comentário de bloco dentro de macro como espaço, e a chave canônica nova tomava o newline como fim de diretiva — dois HLSL diferentes podiam dividir entrada compilada. | Não. É aresta aberta pelo commit desta hora, declarada no corpo. |
| `#3460` | Scripts: apply smoke overrides to the same child environment | 2 arquivos, +37/−14, `andrewDoing`. *Follow-up* do `#3453`: `ProcessStartInfo.EnvironmentVariables` fotografa o ambiente antes dos outros overrides, então o filho podia herdar rede ligada e duração do chamador. | Não. |
| `#3461` | Shaders: preserve runtime prepared-cache activation errors | 5 arquivos, +81/−14, `andrewDoing`, **draft**. *Follow-up* do `#3448`: a ativação pode recusar uma biblioteca que passou no recibo e no tamanho; num arranque cache-only o erro virava falha de device genérica e podia cair no backend nulo. | Não. |
| `#3462` | README: document `XCL_DXC_THREADS` | 1 arquivo, +3/−0, `romeawayfromhome-rgb`, **draft**. Só documentação. | Não. |

## Pull requests mesclados (7)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3445` | Shaders: fail closed when prepared caches differ | `f6742de7` | `dbe1ca61`. |
| `#3446` | Shaders: track pipeline library compatibility per component | `745b822b` | `119f88d0`. |
| `#3447` | Shaders: stabilize prepared cache identities | `5085e1cf` | `e62a02ff`. |
| `#3448` | Shaders: validate prepared libraries on the runtime device | `f6a39101` | `7599439b`. |
| `#3449` | D3D12.X: persist graphics pipelines built in 50 ms | `53bd824a` | `fe348253`. |
| `#3450` | Recompiler: canonicalize generated HLSL cache keys | `1bd9cee1` | `db569c7d`. |
| `#3453` | Scripts: keep smoke runs on the JIT path | `c00ec729` | `3ad7e458`. |

Todos mesclados entre `20:19:22Z` e `20:20:17Z`, ou seja, **depois** do `last_run` de `17:12Z` gravado
para o repositório — por isso os sete entram na janela. Cada merge traz um PR distinto, sem diferença
entre o prometido no título e o que o diff faz.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash: os 14 hashes da janela foram conferidos contra os 40 tokens de
  `corrigido`/`introduzido` da seção `XCL` do `catalogo/defeitos.csv`, zero interseção. Tematicamente,
  a série desta hora toca a classe de **identidade de cache de pipeline**, que já apareceu no catálogo
  por outro caminho (chaves que mudam sem o conteúdo mudar); nada aqui fecha um D-xx listado.
- **Abre defeito novo?** Nada verificado como defeito. Um ponto a observar no próximo ciclo: a chave
  canônica de `db569c7d` só vale abaixo de `1 MiB − 64 KiB`, e o próprio autor já abriu `#3459`
  (`andrewDoing`, draft) dizendo que a normalização toma o newline de um comentário de bloco dentro de
  macro como fronteira de diretiva. O commit **não** tem esse caso coberto; o `#3459` é o remendo.

## Confiança

Verificado: as sete faixas de patch completas por `repos/ivall/xcl/commits/<sha>` (linhas `+`/`−`
integrais lidas), o `compare` de `0fe06eb0...main` (`ahead_by` 14, `status` `ahead`, sem `diverged`), a
lista de PRs mescladas por `merged_at > 2026-11-29T17:12:00Z` (7, com o `merge_commit_sha` de cada uma
conferido contra a faixa de commits) e as nove PRs abertas por `repos/.../pulls/<n>` (título, corpo,
tamanho, `draft`, ramo).

Não verificado: execução, GPU ou build — nada foi compilado nem rodado; os efeitos declarados
(`xcl cache status`, migração de recibo, chave canônica) vêm do código lido, não de teste executado. O
acervo já registrou (execução de 03:00) uma dívida de **449 commits** de `23/11T18:55Z` a `28/11T19:48Z`
que o `compare` a partir deste cursor não devolve; ela segue fora do alcance e não foi retomada aqui.
