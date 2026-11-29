# brcly/TuxBox — atualização de 2026-11-29 23:00

## Resumo

Doze commits novos sobre o cursor `97f21fad` (o head da cadeia reescrita da hora anterior), e a forma
como quatro deles entraram é o fato da hora: `#501`, `#550`, `#539` e `#540` foram **fechadas sem merge**
(`closed`, `merged: false`) entre `22:13:28Z` e `22:13:42Z`, mas o conteúdo delas já estava na `main` como
squash **direto** de `22:03:22Z`–`22:03:38Z` (`22e529cb`, `038c478d`, `beed153e`, `6bab5478`). O único
merge de PR da janela é `#513` (`f360038d`, `22:20:08Z`). O resto são seis commits diretos de `brcly`
sobre CI, evidência de commit testado, rota do DXC e `check --changed`. Fila de commits zerada; três PRs
abertas acima do cursor `#551`.

## Commits novos (12)

`compare/97f21fad...f482572a` → `ahead_by: 12`, `behind_by: 0`, `status: ahead`. Ordem do mais antigo ao
head.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `cd71666a` | csj0oe | xmem: report the console title memory budget | +371/−221 em 15 arquivos: cria `runtime/xmem/src/title_memory.rs` com um ledger único do título (limite `13_958_643_712` bytes = 13.312 MiB, o documentado do Series X Advanced); `pools.rs` passa a `charge`/`release` por bloco; `diagnostics.rs`, `history.rs`, `physical_pages.rs` e `virtual_memory.rs` leem o snapshot em vez de `K32GetProcessMemoryInfo`/`GlobalMemoryStatusEx`; `xmem.h` troca `XMEM_TITLE_STATISTICS_V2` pela struct de 120 bytes com os nomes do console (`GameAllocatedPhysicalPageCount` em 36, `GpuOptimalBandwidthLimit` em 40) e `guest.c` fixa os offsets em `_Static_assert` |
| `22e529cb` | DrArroway | xmem, xcrdapi, d3d12: fix hybrid private-views aliasing and mixed buffer imports (#501) | +775/−102 em 12 arquivos, **fechada sem merge, entrou como squash direto**: `BackingGuard` ganha `_parent` (cadeia de guardas), `import_piece` recebe `pin_live` e `mirror` e abre a peça sombreada (`open_shadow_piece`) em vez de recusar `E_NOTIMPL` quando há páginas mapeadas; `BackingOrigin::PrivateView` passa a carregar o span (não funde VAs de spans diferentes, o que o import userptr do amdgpu recusava); `physical_pages` ganha `readonly_secondary_aliases` para promover alias em fault de leitura; `xcrdapi` ganha `access.rs` (+122) com `TuxBoxAcquirePhysicalAccess` e cópia para runs, usado por `queue.rs` no lugar do `unwritable()` |
| `038c478d` | DrArroway | d3d12: fix placement run-cache invalidation on watch rearm and skip first-upload double digest (#550) | +41/−19 em 3 arquivos, **fechada sem merge, squash direto**: `tracking::Watch::rearm()` devolve `(reason, was_written)` com o bit `CELL_WRITTEN = 1`, e `guest_read::Check` guarda `watch_written`; o run-cache de placement é invalidado quando o rearm viu escrita, e o primeiro upload deixa de calcular o digest duas vezes; teste em `check_pool.rs` grava `previous[level] = Some(digest)` para exercitar o cache |
| `beed153e` | csj0oe | dxbc: check the decoder's per-format instruction counts (#539) | +306 em 4 arquivos, **fechada sem merge, squash direto**: `runtime/dxbc/src/tests/rdna2/format_stats.rs` (+214) monta três programas à mão e fixa a contagem por **formato** (DPP row, DPP8, SDWA sub-dword, packed math), que a contagem por mnemônico não vê; `tools/format-stats/README.md` +87 e uma nota em `docs/SHADER_HARNESS.md` |
| `6bab5478` | csj0oe | rdna2: record an ISA conformance corpus for the decoder (#540) | +2.673 em **126 arquivos**, **fechada sem merge, squash direto**: `fixtures/isa-conformance/` (casos `.txt`, `expected.txt` com palavras e decodificação esperada, matriz de cobertura de 5 eixos), `runtime/dxbc/src/tests/rdna2/conformance.rs` (+274) que compara o decodificador com o que o `llvm-objdump` lê das mesmas palavras, `tests/test_isa_conformance.py` (+215) e `tools/isa_conformance/{model,record}.py` para regenerar com `llvm-mc`/`llvm-objdump` |
| `f360038d` | brcly | Merge pull request #513 from csj0oe/abi-xmem-budget | Merge (+2 pais) de `cd71666a`; `merged_at` `22:20:08Z`, `merge_commit_sha` igual ao head da branch |
| `a8cf795f` | brcly | ci: typecheck every crate for Windows and run on batch branches | +16/−9: `.github/workflows/ci.yml` passa a rodar em `main` **e** `batch/**` (mais `workflow_dispatch`) e troca o typecheck de `-p tuxbox-d3d12 -p tuxbox-bvh` por `--workspace --tests`; `check.py` faz o mesmo localmente; template de PR e `CONTRIBUTING.md` acompanham |
| `357eda01` | brcly | check: end with an evidence line naming the commit that was tested | +66/−1: `check.py` ganha `source_state()` (`git rev-parse HEAD` + `git status --porcelain`) e imprime uma linha `Evidence:` por placa nomeando o commit testado; `verify.py` grava `report["source"]`; teste em `tests/test_check.py` |
| `235e8d7c` | brcly | shaders: record which DXC path produced each program, and flag slower ones | +132/−23 em 7 arquivos: `runtime_shaders.compile_dxil` recebe `route` e registra a sequência de tentativas (`fast`, `without-inlining`, `default`, `O0`), com `failure_reason()` para timeout/`ToolFailure`; `shader_harness` ganha `COMPILE_PATHS`, `compile_path()` e `slower_paths()`, que aponta programa que só compilou depois de o caminho rápido falhar |
| `06a0151d` | brcly | ci: run the translator through Microsoft's DXC, and Lanes' programs with the runtime's flags | +208/−2: job `translator` no CI (Ubuntu, Python 3.12) e `tools/check_runtime_dxc.py` (+99) que traduz os programas sintéticos de `examples/lanes/*_fixture.py` e exige compilação no caminho rápido; `check.py` inclui o passo; teste novo `tests/test_check_runtime_dxc.py` |
| `1a977c3f` | brcly | check: `--changed` runs only the GPU checks the changed files need | +152/−6: `gpu_plan(paths)` mapeia arquivo alterado → suítes de GPU (`SHADER_LANES`, `LAUNCHER_SHADERS`) seguindo a tabela do `CONTRIBUTING`; `tuxbox.py check --changed [BASE]` (padrão `origin/main`) e teste com casos de doc-only, tradutor e arquivo não coberto |
| `f482572a` | brcly | docs: point agents at the rust-skills rules the maintainers' agents use | +2/−1, **é o head**: `AGENTS.md` e `CONTRIBUTING.md` apontam para as regras `rust-skills` (MIT) e o comando `npx skills add leonardomso/rust-skills` |

## Pull requests abertas (3 acima do cursor `#551`; 24 abertas no total)

| # | Autor | Título | Proposta | Arquivos (API) |
|---|---|---|---|---|
| `#555` | glovepost | xshader: use 3-bank ballots and double-buffered reads in page_waves | Separa de `#523`: ballot de `page_bits` em três bancos conforme o orçamento de LDS e leitura dupla de `page_lane_values`, para `tb_page_ballot`/`tb_page_read` largarem as barreiras de pré-clear/pós-leitura quando o uso estático de `groupshared` permitir (+232/−13) | 7 |
| `#553` | csj0oe | xmem: trace the title budget once | `TUXBOX_TRACE_XMEM=1` imprime uma vez, em stderr, a linha `xmem: budget selector=… limit=… used=… peak=… physical_pages=…` na primeira consulta de working set (+69/−1) | 4 |
| `#552` | NickStallman | d3d12 checks: measure constant and raw buffer views at every 16-byte offset | Refs `#251`: três controles opt-in (`cbv-views` compara CBV de root e de tabela com SRV root/raw em 17 offsets de 0 a 256, passo 16) para medir as views em todos os offsets; `tuxbox.py check` roda os mesmos casos de antes (+450/−17) | 7 |

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#513` | xmem: report the console title memory budget | `f360038d` (`merged_at` `22:20:08Z`) | Entrou como merge de um commit (`cd71666a`), não squash. O PR prometia reportar o orçamento do título; o diff vai além: **centraliza** o número em um ledger (`title_memory.rs`), faz pools e heaps cobrarem/liberarem dele e substitui as consultas de memória do host em quatro consumidores. O `verify.py` muda a string esperada de `host working set v2` para `title ledger working set`, o que fixa a mudança de contrato |

**Quatro PRs fechadas sem merge, com o conteúdo já na `main`:** `#501` (`22e529cb`, fechada `22:13:28Z`),
`#550` (`038c478d`, `22:13:33Z`), `#539` (`beed153e`, `22:13:38Z`) e `#540` (`6bab5478`, `22:13:42Z`). Em
todas, `state: closed`, `merged: false`, `merged_at` vazio, e o `merge_commit_sha` que a API devolve
(`d5110b59`, `b065d730`, `4488b45a`, `43626677`) **não existe no head** — é o resultado hipotético do
merge, não um commit publicado. O squash direto é do mesmo autor e tem o mesmo assunto; os horários dos
squashes (`22:03:22Z`–`22:03:38Z`) são anteriores ao fechamento das PRs.

## Cruzamento com o catálogo

- **Corrige `D-xx`? Não por hash.** Os 12 hashes e o `merge_commit_sha` de `#513` foram conferidos contra
  os 262 tokens de `catalogo/defeitos.csv`: zero interseção, inclusive por prefixo.
- **Por área, hipótese e não catálogo:** `22e529cb` mexe no encaminhamento de *aliasing* de view privada e
  no import de buffer misto — a mesma região de `D-17` (liberação do backing de descritor) e `D-18`
  (aliasing de textura posicionada), mas o defeito descrito é o import recusar `E_NOTIMPL`, não a falha de
  MMU. `038c478d` invalida cache de *placement* quando o rearm do watch viu escrita: vizinho de `D-18`,
  sem correspondência de hash.
- **Abre defeito novo? Nenhum identificado.** `6bab5478` adiciona 126 arquivos de fixture e um gerador
  Python que depende de `llvm-mc`/`llvm-objdump`; se o CI não tiver LLVM, o teste novo falha em vez de
  pular — verificado no diff (`record.py` documenta os dois binários como entrada, e não há guarda de
  ausência no teste Rust lido). Não é defeito do produto, é dependência de ambiente de teste.

## Confiança

**Verificado por API:** `compare` `ahead_by` 12 e `behind_by` 0; os 12 hashes com autor, data, pais,
`stats`, lista de arquivos e patch (as fixtures de `6bab5478` foram lidas por nome e pelo `README`, não
arquivo a arquivo); `merged_at`/`merge_commit_sha` de `#513`; para `#501`/`#550`/`#539`/`#540`, o estado
`closed`, `merged: false`, `closed_at` e o `merge_commit_sha` que **não está** no head; as três PRs
abertas com corpo e contagem de arquivos.

**Não verificado:** nada foi compilado nem executado — inclusive o corpus de conformidade e o teste de
`format_stats`, que dependem de LLVM e não foram rodados aqui. Não comparei byte a byte o squash de cada
PR fechada com o diff da PR: a igualdade afirmada é de assunto, autor e arquivos/contagens (12 arquivos e
`+775/−102` em `#501` contra 12 arquivos e `+775/−102` no commit `22e529cb`; `#550` 3 arquivos e
`+41/−19`; `#539` 4 e `+306/−0`; `#540` 126 e `+2.674/−1` contra `+2.673/−1`), não de conteúdo integral.
O commit `f482572a` tem data de autor `23:00:00Z` e entrou na coleta; commits posteriores a `23:18Z` não
estão nesta janela.

