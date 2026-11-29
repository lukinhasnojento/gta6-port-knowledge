# ivall/xcl — atualização de 2026-11-29 17:00

## Resumo

Faixa de 8 commits, `bc2cbb72` → `0fe06eb0`: **quatro merges** (`#3278`, `#3221`, `#2940`, `#3308`) e os
quatro commits de ramo que eles trazem. Nenhum toca tradução de shader: a hora é de cache de pipeline
(`warm_settings`), de blob obsoleto do driver e de dois testes que envenenavam o `PoisonError` do CI.

## Commits novos (8)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `d04a172e` | KOLESNiii | Shaders: a stale-blob probe the driver takes is not created a second time | `crates/xcl/src/shaders.rs` (+333/−50). A decisão "criar com blob" sai para `build_with_blob`, que recebe o create nativo como closure: se o driver **aceita** um blob que não consegue usar (caso do #2939, blob de 1.418 bytes com 16 bytes a mais), o pipeline compilado do DXIL é o resultado e conta como **um** create; antes ele era descartado pela checagem de tamanho e recriado sem blob no mesmo slot de `XCL_PIPELINE_THREADS`. Se o blob for recusado, continua recompilando sem ele. Blob não usado (tomado obsoleto/recusado/acima do teto) tem o objeto de arquivo invalidado e grava um resultado de persistência (`Saved`/`Disabled`/`BlobUnavailable`/`WriteFailed`). Teste de GPU repete o reprodutor do ettehn: blob da pipeline de estoque com 16 bytes anexados é aceito, feito com um create e substituído pelo blob do driver. |
| `ef599bcb` | grahamster2 | Shaders: scheduling and diagnostic switches leave the warm pipeline key alone | `shaders.rs` (+43/−1): `warm_settings` hasheava toda variável `XCL_*` fora da lista de exclusão, então mudar um botão de execução entre runs fazia **todo** blob salvo errar e re-preparava as pipelines inteiras — o autor mede ~10 min numa RTX 3080. Entram na exclusão 14 nomes de espera/watchdog/dump/DRED/rede/placement e a família `XCL_TRACE_*`; ficam na chave os que mudam descrição de pipeline (tradução, heap/UMA, device, page-alias). Teste novo cobre cada nome isolado, dois `XCL_TRACE_` e todos juntos. |
| `2c003dd6` | Kalmarv | Tests: serialise the pipeline tests that store into the library builder | `shaders.rs` (+4), `shaders/pipeline_library.rs` (+3/−3), `shaders/warm_library.rs` (+1/−1): `pipeline_library` tem **um** builder process-wide, e `Pipelines::make*` grava nele enquanto um teste da biblioteca o tem aberto. Três testes que criavam pipelines sem segurar `BUILD_TEST` caíam em `finish()` contando 3 ou 4 entradas contra as 2 gravadas (`pipeline_library.rs:414`) e, ao entrar em pânico, envenenavam o lock e derrubavam os três seguintes. Agora seguram o lock e **todos** os detentores usam `unwrap_or_else(|e| e.into_inner())`, então um pânico falha sozinho. |
| `51ca7b0d` | Foniass | Tests: a title-queue upload waits for at least the mappings made before it | `hle/d3d12x/title_textures.rs` (+8/−4) e `hle/d3d12x/vram.rs` (+7): o valor de mapeamento é do **device** e sobe com qualquer map/unmap, inclusive liberações atrasadas de outros testes. O `assert_eq!(waited, mapped)` virou `mapped <= waited && waited <= now`, com `vram::mapping_value_for_test` novo; a mensagem imprime os três números. Um upload que não espera continua falhando. Antes, o `assert_eq` falhava com "left: 28, right: 26" e envenenava `TEST_LOCK`, derrubando mais sete testes de `title_textures`. |
| `cef7a549` | Prime1997 | Merge pull request #3278 from Foniass/tests-title-queue-mapping-race | Merge de `51ca7b0d` sobre a `main`: traz o trecho de `title_textures.rs` e a função `mapping_value_for_test` de `vram.rs`. As linhas caem em offsets diferentes das do commit de ramo (a `main` andou no meio), com o mesmo conteúdo. |
| `53896108` | Prime1997 | Merge pull request #3221 from Kalmarv/followup/ci-pipeline-library-test | Merge de `2c003dd6`: os três `let _serial = …BUILD_TEST.lock().unwrap_or_else(|e| e.into_inner())` em `shaders.rs` e as três trocas de `unwrap()` por `unwrap_or_else` em `pipeline_library.rs`/`warm_library.rs`, também reaplicados em offsets novos. |
| `81bfbf0d` | Prime1997 | Merge pull request #2940 from KOLESNiii/shaders-stale-probe-one-create | Merge de `d04a172e`: `shaders.rs` (+333/−50) — `native_creates` sob `#[cfg(test)]`, `build_with_blob` com o create como closure, os testes de unidade com driver falso e o teste de GPU do blob obsoleto aceito. |
| `0fe06eb0` | Ray | Merge pull request #3308 from grahamster2/pr/warm-key-knobs | Merge de `ef599bcb`: a lista de exclusão de `warm_settings` e o teste `warm_settings_ignore_waits_watchdogs_and_traces_but_keep_pipeline_switches`. |

## Pull requests abertos (2)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3436` | D3D12.X: `XCL_LOOK_AHEAD` takes written pages between submits by default | Ramo `d3d12x-look-ahead-default`, 2 arquivos (`README.md`, `title_textures.rs`, +42/−9). Liga por padrão a thread que aquece as páginas escritas entre submits (a `a004fe7b`), com 2 ms; `XCL_LOOK_AHEAD=0` e `XCL_WATCH_HOT=0` desligam. Corpo declara `Fixes #3435` e medição numa RTX 2070 SUPER na `main` d8bd9a38. | Não há hash do catálogo. Área: `title_textures`/write-watch — mesma família das mudanças das 16:00 e 15:00. Diff não lido. |
| `#3437` | D3D12.X: `CopyIntoSubresource` makes the blocks it wrote hot at once | Ramo `d3d12x/copy-into-makes-blocks-hot`, 2 arquivos (`title_textures.rs`, `xg.rs`, +47/−4). Com o write-watch quente (padrão), um `look` pergunta só pelos blocos de 2 MiB escritos nos últimos 1,5 s (`hot_for`); a thread de varredura esquenta o resto uma passada depois. A PR marca como quentes, na hora, os blocos que o próprio `CopyIntoSubresource` escreveu. `Part of #3382`. | Não há hash do catálogo. Diff não lido. |

## Pull requests mesclados (4)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3278` | Tests: a title-queue upload waits for at least the mappings made before it | `cef7a549` (16:17:33Z) | Só teste: a asserção de igualdade exata vira faixa `mapped <= waited <= now`, com `mapping_value_for_test` em `vram.rs`. Não muda comportamento de runtime. |
| `#3221` | Tests: serialise the pipeline tests that store into the library builder | `53896108` (16:18:29Z) | Só teste: `BUILD_TEST` segurado nos três testes que faltavam e tolerância a lock envenenado em todos os detentores. |
| `#2940` | Shaders: a stale-blob probe the driver takes is not created a second time | `81bfbf0d` (16:19:17Z) | O conserto real da hora: um pipeline feito com blob obsoleto aceito deixa de ser criado duas vezes e passa a gravar o próprio blob. O que entrou é exatamente o commit de ramo `d04a172e`, reaplicado sobre a `main` atual. |
| `#3308` | Shaders: scheduling and diagnostic switches leave the warm pipeline key alone | `0fe06eb0` (16:24:20Z) | A exclusão de 14 botões de execução e de `XCL_TRACE_*` da chave do cache de blob, com teste. O que entrou é o `ef599bcb` reaplicado. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. Os 8 hashes de commit e os 4 de merge foram conferidos contra os 262 tokens de
  `catalogo/defeitos.csv`, por prefixo de 7 nos dois sentidos: zero interseção.
- **Abre defeito novo?** Nada visível no diff. Duas observações de risco, não de defeito: (1) `81bfbf0d`
  assume que um blob aceito-mas-inutilizável produz um pipeline válido do DXIL — é o que o teste de GPU
  verifica; em driver que devolva pipeline degenerado sem erro, o caminho novo não tem rede. (2) `0fe06eb0`
  amplia a lista de exclusão da chave: um botão que venha a mudar descrição de pipeline e seja excluído por
  engano causaria blob reaproveitado errado; nenhum dos 14 excluídos muda descrição segundo o comentário do
  próprio diff.

## Confiança

**Verificado.** Os 8 commits lidos por `repos/ivall/xcl/commits/{sha}`, com hunks. Os 4 merges da janela
conferidos por `merged_at` na API REST de pulls fechados; cada merge bate com o commit de ramo homônimo na
faixa (mesmo conteúdo, offsets deslocados). `default_branch` reconferido (`main`).

**Não verificado.** (1) Nada foi compilado nem executado — os testes citados são os do diff. (2) Os dois PRs
abertos foram lidos só por metadados (título, arquivos, corpo); nenhum patch. (3) A `#2940` afirma efeito de
driver ("ettehn's 1,418 → 1,402 byte case") que só se reproduz em GPU real; aqui não se reproduziu.
(4) A dívida antiga de 449 commits registrada no estado continua fora do alcance deste `compare` e não foi
medida de novo.
