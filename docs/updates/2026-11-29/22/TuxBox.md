# brcly/TuxBox — atualização de 2026-11-29 22:00

## Resumo

A `main` foi **reescrita** entre `21:53:54Z` e `21:54:01Z`: o head saiu de `39463ea5` para `97f21fad`,
o `compare` passou a devolver `diverged` (24 à frente, **37 atrás**) e os 37 commits documentados na
execução de 21:00 sumiram do histórico. No lugar deles há **24 commits novos** (22 squashes de PR e 2
diretos) em cima de `4198b48c`, com os assuntos preservados e os SHAs trocados. Na janela de merges do
GitHub entraram **16 PRs** em dois lotes (`21:27:38Z`, 7; `21:51:41Z`, 9) e há **26 PRs abertas**, 5
acima do cursor `#545`.

## O que a reescrita apagou e o que ela não apagou

Verificado por API, não por leitura de mensagem:

- `compare/39463ea5...97f21fad` → `status: "diverged"`, `ahead_by: 24`, `behind_by: 37`.
- Os 37 commits que saíram do head, com data de autor, começam em `edf498f0` (`13:24:21Z`, "xg-layout:
  compare the calculators with the console and fix two results") e terminam em `39463ea5`
  (`21:07:48Z`, "Merge pull request #512 from MathiewMay/d3d12-consumption-time-tables"). No meio
  estão os cinco `Merge branch 'prNNN' into batch3` de `20:51Z` a `20:52Z` e `409ffd3f` (`21:05:19Z`,
  `#530`).
- Os SHAs que a execução de 21:00 registrou como merge de PR **não são alcançáveis do head novo**:
  `compare/97f21fad...59aea881` (`#545`) devolve `diverged`, 85 à frente e 24 atrás. O mesmo vale para
  `39463ea5`, que era o cursor de ontem e agora é apenas um objeto solto.
- O ancestral comum é `4198b48c` (`19:21:46Z`, "xshader: count the structured loop watchdog inside the
  loop body"), pai `4083822a`.
- Nos 24 commits novos, `commit.committer.date` fica entre `21:53:54Z` e `21:54:01Z` e os pais formam
  cadeia linear (`7836cf8d` → `cec4f829` → … → `97f21fad`): é rebase/squash, não trabalho original
  feito nessas horas. O autor de cada commit foi preservado (`brcly`, `Nick Stallman`, `csj0oe`,
  `MathiewMay`, `Lawrence Beckwith`, `Kayotic1337`).

Consequência prática: **os hashes da execução de 21:00 para este repositório estão mortos**. O conteúdo
sobrevive nos 22 squashes (mesmos números de PR nos assuntos), o hash não.

## Commits novos (24)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `7836cf8d` | brcly | lanes: check a title's XG texture upload in the self-test | `examples/lanes/selftest.cpp` +144: cenário `xg-texture` declara `Desc`/`Layout` da XG pelo ABI (`sizeof(Desc) == 56`, campos em `offsetof` 16 e 44), manda a XG calcular o layout, grava os texels nos endereços devolvidos, coloca a textura sobre a memória do título e confere cada mip por cópia de GPU. Casos: 200×120 tiled com 3 mips, 64×64 tiled até 1×1 (mip tail empacotado) e 37×13 linear; `build.py` passa a construir o BVH builder que empacota |
| `cec4f829` | Nick Stallman | xshader: keep no local arrays in the console node test (#520) | `tools/reference/bvh-node/node.hlsl` (+21/−15) troca array local por buffer de heap; `hlsl/bvh_node.rs` +10/−3 acompanha; `tests/test_bvh_node_scratch.py` novo (+49) afirma que não sobra array local |
| `72e266bf` | csj0oe | xg: move the provider to the 26100 ABI (#476) | 33 arquivos, +2.226/−185. `runtime/xg-layout/src/lib.rs` +170/−29 e `pattern.rs` novo (+109) reorganizam o cálculo de layout; `tools/xg-layout-oracle/src/main.rs` (+511) é um oráculo que roda a `xg_xs.dll` do console sob Wine e compara caso a caso (variável `TUXBOX_XG_DLL_DIR`, senão sai 0); `runtime/xg/guest.cpp` +53/−20, `xg_xs.def` +20/−16 e seis JSONs de evidência novos |
| `9a266c1a` | csj0oe | xgameruntime: serve the analytics class a title asks for (#526) | `src/analytics.rs` novo (+121): classe `b884675d-b738-4a9c-815d-9a9a1e0c6c9b`, slot 3 devolve `XSystemAnalyticsInfo` de 144 bytes por ponteiro oculto em RDX, família `Windows` e forma `Desktop`; `guest.cpp` +34 registra a classe |
| `051bdf79` | csj0oe | acphal: follow the 26100 APU heap, flag and alignment rules (#527) | `runtime/acphal/src/lib.rs` +222/−69 com regras de heap/flag/alinhamento do 26100; os testes (+367/−16) passam a serializar todo teste que toca os heaps do processo com um `HEAP_TEST_LOCK` estático, porque o cargo roda testes em paralelo |
| `9e087199` | brcly | xg-layout-oracle: declare the workspace licence | Uma linha em `tools/xg-layout-oracle/Cargo.toml` (`license.workspace = true`), para satisfazer o check do `#505` que exige Apache-2.0 em toda crate |
| `6498c3b5` | csj0oe | xgameruntime: packaged identity, content mounts and folder saves (#530) | `src/services.rs` +160/−8, `src/save.rs` +129/−5, `guest.cpp` +98: identidade de pacote instalado, montagem de conteúdo e API de save em pasta. A nota do módulo muda de "slot numbers follow the GDK header order" para "come from the interfaces the console wrappers ask for, not from the header order" |
| `0155f5c1` | MathiewMay | d3d12: consume descriptor tables at draws and dispatches (#512) | `commands/compute_bindings.rs` +68/−51, `recording.rs` +31/−35, `descriptors.rs` −37, `device/compute_table.rs` +44; `examples/lanes/descriptor_tail.h` novo (+174) com o caso de tabela consumida sem descritor e o consumidor recusado; a tese do commit: quem consome não gasta descritor, o programa é dono do footprint |
| `849225c9` | csj0oe | xcrdapi: export the 26100 XCrd surface and split DStorage X1/X2 (#510) | `xcrd.rs` novo (+293) declara as entradas XCRD (mount, device, streaming region, control page) e devolve `E_NOTIMPL`/`FALSE` limpando handles, em vez de sucesso sem trabalho; `xcrdapi.def` +21, `tests/fixtures/xcrdapi-surface.json` +45, evidência de exports +142 |
| `52a503f2` | csj0oe | dxbc: record console container fixtures for the shader reader (#531) | `runtime/dxbc/src/tests/console_container.rs` novo (+174) constrói do zero o DXBC directory, o header DXIL, o diretório XDAT com FSSM comprimido em zlib e a região de código, para o leitor errar nomeando o campo e não "difere da gravação"; `lib.rs` +4 |
| `d36f45c5` | csj0oe | xg: refresh the 4 KiB UAV X receipt after the ABI fold (#537) | `evidence/providers/xg-uav-x-variant.json`: `differing_bytes_after` 16 → **0** e `provider_hash_after` passa a `0x91c28273c3161610`, igual ao `target_hash`. É um recibo trazido a zero, não código |
| `f85be382` | csj0oe | verify: refuse to stage a build that predates its sources (#538) | `project_tuxbox/verify.py` +51: tabela `BUILT_SUITES` liga cada suite que empacota binário ao alvo que o reconstrói, aos arquivos gerados e às fontes; `verify` recusa binário mais velho que a fonte em vez de portar provider velho. `tests/test_verify.py` +46 |
| `e3ce8b8b` | csj0oe | d3d12: answer the console marker and capture entries (#541) | `commands/markers.rs` +159 e `diagnostics/gpu_trace.rs` +122 implementam `InsertGpuMarker`, `InsertTimingMarker`, eventos de fila e `BeginCapture`/`EndCapture` nas tabelas de slots; `tests/commands/pix_markers.rs` +164 fixa que o título que nomeia trabalho não aborta e que o nome chega ao relatório de device-lost |
| `beeea253` | csj0oe | xshader: check the guest mode on its real encoding before lowering extrema | `hlsl/wave_alloc.rs` +139/−44 e `driver/pipeline.rs` +14/−8: a checagem de "lane inativa" passa a ler a codificação real do modo do convidado antes de escolher a identidade (`0` para add/or/xor/max, `−1` para min/and, `i32::MAX` para `v_min_i32`); testes novos de wave_alloc (+220) e de redução divergente (+117) |
| `0fc0011d` | csj0oe | xshader: accept any equivalent mesh launch calculation (#544) | `hlsl/mesh_launch.rs` novo (+492): duas formas de checar como o programa de mesh recupera os índices de lançamento que o tradutor sintetiza — `canonical` (sequência que o compilador do console emite hoje) e `equivalent` (replay até o primeiro desvio), aceitando `s_lshr_b32`, `s_bfe_u32`, `v_lshlrev_b32`+`v_add_u32` etc.; `hlsl/mesh.rs` perde 76 linhas da checagem antiga |
| `3a8643e5` | MathiewMay | d3d12: validate inline scenes in queue publication order (#514) | `device/blas/scene_view.rs` +47/−13 e `blas.rs` +1: a cena inline é validada na ordem em que a fila a publica; `tests/commands/scene_publication.rs` novo (+286) exercita o alocador de memória do convidado e a checagem de submissão e consulta a cena na GPU |
| `e5cf97c9` | Lawrence Beckwith | xmem: commit shared physical-page sections before publishing handle (#516) | `runtime/xmem/src/shared_pages.rs` +23/−20: `Section` deixa de ter `handle: OnceLock<OwnedHandle>` + `committed: AtomicBool` e passa a `OnceLock<(OwnedHandle, bool)>`, de modo que o commit da seção acontece antes de o handle ficar visível; teste +42 |
| `6a86d3a9` | MathiewMay | d3d12: use final pixel footprints for mesh table mirrors (#518) | `device/mesh_table.rs` +72 e `stream.rs` +10: o espelho da tabela de mesh usa o footprint final do pixel, não o declarado; `tests/device/mesh_table.rs` +91 e `tests/test_lanes_raster.py` +50 fixam o caso de recipiente de pixel portátil malformado |
| `51d4cbda` | Kayotic1337 | tools: check ds_wrxchg_rtn_b32 on the GPU (#521) | Uma linha em `tools/check_basic_alu_gpu.py`: entra o caso `ds_wrxchg_rtn_b32` com semântica `(retorna o antigo, escreve o novo)` |
| `a57e21f0` | Lawrence Beckwith | d3d12: deduplicate stream PSOs with shared keys and single-flight coalescing (#524) | `device/stream/pso_cache.rs` novo (+468): canonicaliza padding de alinhamento e ponteiros aninhados numa `StreamPsoKey`, reusa o PSO nativo em hit e faz as faltas concorrentes esperarem uma única compilação de driver (`Condvar`); `stream.rs` +92/−25, teste +115 |
| `4011bddf` | Lawrence Beckwith | xshader: add --capabilities, --stride-report, and --stride-hints CLI options (#547) | `tools/shader-compiler/src/main.rs` +280: três opções novas — `--capabilities` imprime o que o tradutor aceita, `--stride-report`/`--stride-hints` relatam e sugerem o stride das SRVs derivadas; `emitter/resources.rs` +19 |
| `b84f2eda` | csj0oe | gameinput: publish the console GameInputDeviceInfo layout (#528) | `runtime/gameinput/console_abi.h` novo (+529): o registro `GameInputDeviceInfo` de 320 bytes com cada offset afirmado (`static_assert`), e as tabelas de interface presas por slot; `build.py` +34/−9 para montar o header; `abi.cpp` −10; teste de ABI +119 |
| `2938e7db` | csj0oe | xgameruntime: serve the store, accessibility and feature classes locally (#529) | `src/services.rs` +241/−6 acrescenta `Payload::StoreLicense` e serve as classes de loja, acessibilidade e feature offline; `guest.cpp` +158; `probe.rs` +40/−16 |
| `97f21fad` | csj0oe | tree: describe fixtures by their contract, not their origin (#545) | 10 arquivos, +13/−13, só comentário: `Scarlett slot 101 (GDK d3d12_xs.h)` → `console ABI`, `EndEvent (GDK d3d12_xs.h)` → `console ABI`, `graphics_profile.py`/`inspect.py`/`README`s idem |

## Pull requests abertas (5 acima do cursor `#545`; 26 devolvidas pela API, mínima `#389`)

| # | Autor | Título | Proposta | Arquivos (API) | Cobre defeito conhecido? |
|---|---|---|---|---|---|
| `#551` | NickStallman | launcher: keep the Wine server bind out where namespaces cannot nest | `project_tuxbox/host.py` +5/−1 e `tests/test_host.py` +19: o bind do wineserver sai do caminho que não pode ser aninhado | 2 arquivos | Não |
| `#550` | DrArroway | d3d12: fix placement run-cache invalidation on watch rearm and skip first-upload double digest | `device/placement/guest_read.rs` +26/−14, `tracking.rs` +9/−5, teste `check_pool.rs` +6: invalidar o run-cache do placement no rearme do watch e não digerir duas vezes o primeiro upload | 3 arquivos | Não (classe de D-17/D-19 não se aplica: é cache de run, não uso-após-liberar) |
| `#549` | glovepost | xshader: gate CbDyn and tbuf_uint vector loads on exec_lo | A API devolve **73 arquivos** e 38 commits à frente/24 atrás do head: o ramo está sobre a `main` **anterior** à reescrita, então o diff inclui a cadeia velha inteira. Pelo título, o trabalho é gate de carga vetorial em `exec_lo`; o diff real da PR **não é legível** enquanto ela não for rebasada | 73 (inflado) | Não |
| `#548` | NickStallman | xshader: run lane permutes behind branches with the whole wave | `hlsl/lockstep.rs` +18/−1, `emitter/vector_exchange.rs` +35/−7, `emitter/vector.rs` +12/−3, `tests/hlsl/lockstep.rs` +65 e `tools/check_lockstep_gpu.py` +55: permutes de lane atrás de desvio passam a rodar com a onda inteira | 7 arquivos | Não |
| `#546` | NickStallman | xshader: run lane-read loops that spill scalars as paired waves | `hlsl/rewrite/lanes.rs` +96, `hlsl/paired_wave64.rs` +27/−12, `hlsl/float64.rs` +9/−5, testes novos de spill pareado (+120) e de f64 (+13), `tools/check_paired_wave64.py` +58 | 7 arquivos | Não |

## Pull requests mescladas (16 na janela)

Os `merge_commit_sha` gravados pela API **não existem mais no head**: como os lotes foram rebasados, o
merge que a API registra é o da cadeia antiga. A coluna "entrou como" aponta o squash que está de fato na
cadeia nova.

| # | Título | Merge (API) | Mesclado em | Entrou como | O que entrou de fato |
|---|---|---|---|---|---|
| `#510` | xcrdapi: export the 26100 XCrd surface and split DStorage X1/X2 | `c5cc4461` | `21:27:38Z` | `849225c9` | `xcrd.rs` de 293 linhas, entradas XCRD devolvendo `E_NOTIMPL`/`FALSE`, `.def` com 21 nomes |
| `#531` | dxbc: record console container fixtures for the shader reader | `b70d8c45` | `21:27:38Z` | `52a503f2` | fixture de 174 linhas que constrói container console do zero |
| `#537` | xg: refresh the 4 KiB UAV X receipt after the ABI fold | `140db692` | `21:27:38Z` | `d36f45c5` | recibo de evidência com 0 bytes de diferença contra o alvo |
| `#538` | verify: refuse to stage a build that predates its sources | `add18148` | `21:27:38Z` | `f85be382` | `BUILT_SUITES` e recusa de binário defasado |
| `#541` | d3d12: answer the console marker and capture entries | `c89ef03a` | `21:27:38Z` | `e3ce8b8b` | marcadores e captura nas tabelas de slots, com traço no device-lost |
| `#543` | xshader: check the guest mode on its real encoding before lowering extrema | `2c34e49c` | `21:27:38Z` | `beeea253` | checagem pela codificação real do modo + testes de identidade por opcode |
| `#544` | xshader: accept any equivalent mesh launch calculation | `007b982d` | `21:27:38Z` | `0fc0011d` | `mesh_launch.rs` com as formas `canonical` e `equivalent` |
| `#514` | d3d12: validate inline scenes in queue publication order | `cd4ce9f4` | `21:51:41Z` | `3a8643e5` | validação na ordem de publicação e teste de 286 linhas |
| `#516` | xmem: commit shared physical-page sections before publishing handle | `483212c8` | `21:51:42Z` | `e5cf97c9` | commit dentro do `OnceLock`, handle só depois |
| `#518` | d3d12: use final pixel footprints for mesh table mirrors | `3a638fc5` | `21:51:41Z` | `6a86d3a9` | footprint final no espelho da tabela de mesh |
| `#521` | tools: check ds_wrxchg_rtn_b32 on the GPU | `6199c443` | `21:51:41Z` | `51d4cbda` | uma entrada no harness de ALU |
| `#524` | d3d12: deduplicate stream PSOs with shared keys and single-flight coalescing | `e48c8990` | `21:51:41Z` | `a57e21f0` | cache de PSO de stream com chave canônica e coalescência de faltas |
| `#528` | gameinput: publish the console GameInputDeviceInfo layout | `9700295f` | `21:51:41Z` | `b84f2eda` | header de ABI de 529 linhas com o registro de 320 bytes |
| `#529` | xgameruntime: serve the store, accessibility and feature classes locally | `cd8937eb` | `21:51:41Z` | `2938e7db` | classes de loja/acessibilidade/feature e `Payload::StoreLicense` |
| `#545` | tree: describe fixtures by their contract, not their origin | `59aea881` | `21:51:41Z` | `97f21fad` | 13 linhas de comentário trocando "GDK d3d12_xs.h" por "console ABI" |
| `#547` | xshader: add --capabilities, --stride-report, and --stride-hints CLI options | `55db8cf8` | `21:51:41Z` | `4011bddf` | três opções de CLI no `main.rs` (+280) |

Fora da janela mas **dentro da cadeia nova**, porque foram mescladas entre `21:04:36Z` e `21:07:48Z` e
também foram rebasadas: `#520` (`21:04:36Z` → `cec4f829`), `#476` (`21:04:37Z` → `72e266bf`), `#526`
(`21:04:36Z` → `9a266c1a`), `#527` (`21:04:36Z` → `051bdf79`), `#530` (`21:06:32Z` → `6498c3b5`) e
`#512` (`21:07:48Z` → `0155f5c1`). Com esses seis, os 22 squashes de PR da cadeia fecham: 16 na janela +
6 anteriores a ela.

## Cruzamento com o catálogo

- Corrige `D-xx`? **Não.** Os 24 hashes da cadeia nova (e os 37 hashes que ela substituiu, conferidos na
  execução anterior) não casam com nenhum dos 262 tokens de `catalogo/defeitos.csv`. `brcly/TuxBox` não
  tem linha própria no catálogo.
- Abre defeito novo? **Nenhum identificado por diff.** O que a hora tem de anômalo é de processo, não de
  código: a reescrita de `main` invalidou os hashes das documentações anteriores deste repositório.
- Por área (hipótese, não catálogo): `#516` (`e5cf97c9`) mexe na publicação de handle de memória
  compartilhada — mesma família da janela de uso-após-liberar que as horas anteriores registraram como
  D-17 do próprio acervo; o diff fecha a janela (commit antes de publicar), não a abre.

## Confiança

**Verificado por API:** `compare` `diverged` 24/37; head `97f21fad` (`committer.date` `21:54:01Z`);
ancestral comum `4198b48c`; lista completa dos 37 commits que saíram do head, com data e assunto; os 16
`merged_at` e `merge_commit_sha` da janela; `changed_files`/`additions`/`deletions` e a lista de arquivos
de cada um dos 24 commits; o conteúdo de cada diff (patch lido por arquivo); o estado `diverged` do merge
`59aea881` contra o head novo; a inflação da PR `#549` (73 arquivos, 38 commits à frente, 24 atrás).

**Não verificado:** que os 22 squashes tenham exatamente o mesmo conteúdo dos 37 commits que
substituíram — a comparação foi por assunto, número de PR e leitura do diff novo, não por `git diff`
entre as duas cadeias (o `compare` diverge e a API só devolve o diff de árvore, 136 arquivos, não o
mapeamento commit a commit). O diff da PR `#549` não foi lido: com o ramo sobre a `main` antiga, o que a
API devolve é a cadeia velha inteira, não o trabalho dela. Nenhuma das 26 PRs abertas teve corpo lido;
a coluna "proposta" vem do título e da lista de arquivos.
