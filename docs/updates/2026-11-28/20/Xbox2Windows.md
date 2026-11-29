# R0Y00/Xbox2Windows — atualização de 2026-11-28 20:00

## Resumo

A fila inteira fechou: **23 commits** de `eeb52277` até `8ecd30fe`, e a `main` recebeu **7 PRs** entre
19:19Z e 19:54Z. Dois assuntos se sobrepõem. O primeiro é o caminho direto de compute: as conversões
`v_cvt_f64_i32`/`u32` e a volta `v_cvt_i32_f64`/`u32_f64` passam a ser baixadas com aritmética de 32
bits (sem `DoublePrecisionFloatShaderOps` nem `Int64ShaderOps`), três perfis SDWA de ponto flutuante e
nove inteiros deixam de ser recusados no compute, e o índice de heap por lane passa a ser copiado no
**marco** em vez de lido no `s_load`. O segundo é ferramenta: um inventário de exports do GDK
(`tools/gdk_exports.py` + `tools/gdk_shim_coverage.py`) com matriz medida, e o `slot-19` ganhou seis
razões de recusa distintas em vez de uma.

## Commits novos (23)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `79d3359e` | Roland Edi | tooling: audit GDK export coverage | +564 em 5 arquivos novos: `tools/gdk_exports.py` (lê `dumpbin /exports` ou um PE via `pefile` e escreve inventário com módulo, SHA-256, nome, ordinal e RVA), `tools/gdk_shim_coverage.py` (compara com os `.def` do projeto) e o doc. A tabela medida no próprio doc: `xmem` 13 cobertos de 36, `d3d12_xs` 4 de 28, `xg_xs` 2 de 27; inventário com **89 módulos e 8.035 nomes**. |
| `789ee573` | Roland Edi | ci: retry the Windows smoke test | +0/−0 em **0 arquivos** — commit vazio, só dispara o CI de novo. |
| `0edc189c` | Roland Edi | Merge `origin/main` into `gdk/export-coverage` | Merge +810/−140 em 22 arquivos: integração da `main` na branch do inventário. |
| `74b4ded9` | Cursor Agent | shader: copy a per-lane heap index when its mark is made | +114/−13 em 3 arquivos (fecha `#3304`). `_pin_resheap_index()` copia o índice para um temporário `hN` no marco; `_refuse_overwritten_per_lane()` recusa expressão que ainda nomeie um SGPR escrito depois; `_capture_resheap_desc` recusa SGPR cru em vez de cair no nome do registrador. Teste novo: um `s_mov_b32 s22, 0` entre o marco e o `s_load` mantém a chave do marco; controle negativo `stale_capture` exige a recusa "per-lane resource heap index overwritten before the load". |
| `f6d3396f` | Roland Edi | tooling: harden GDK export coverage checks | +240/−66 em 4 arquivos: testes do parser/cobertura endurecidos. |
| `f75d806a` | Roland Edi | tooling: make the GDK inventory SDK explicit | +18/−9: o SDK (`261000`) passa a ser campo explícito do inventário. |
| `e759b2fc` | Roland Edi | tooling: include GameInput in the default shim matrix | +8: `GameInput` entra na matriz padrão de `.def`. |
| `a5f70cea` | romanv9 | tooling: test remaining GDK export regressions | +44/−2 em `tests/gdk_exports_check.py`: casos de regressão (marcadores `Summary`/`Dump of file` param o parser, SHA-256 do capturado, sufixo `.lib.txt`, linha não parseável vira `error` "1 unparsed export line(s)"). |
| `edb2e131` | ammar | shader: extract main(argv) and harden path/program/error guards in `compile_sampled_pixel_request` | +467/−5 em 4 arquivos: `main(argv)` novo, `_validate_paths` recusa marcador que é symlink/regular ausente, compilador ausente, SDK não-diretório, saída/cache symlink ou arquivo; `write_program` recusa programa vazio e span inválido (`end + size > len(raw)`); os arquivos companheiros `.a`/`.b`/`.root` têm de existir e ser regulares; falha vira `error: …` no stderr com código 1. |
| `af399162` | romanv9 | shader: admit remaining lowered SDWA profiles | +349/−3 em 5 arquivos (corrige `#3303`): `compute_bits` (9 perfis: `v_sub_co_ci_u32`, `v_subrev_co_ci_u32`, `v_mul_i32_i24`, `v_mul_hi_i32_i24`, `v_mul_hi_u32_u24`, `v_ffbh_u32`, `v_ffbl_b32`, `v_ffbh_i32`, `v_sat_pk_u8_i16`) e `compute_floats` (3: `v_sin_f32`, `v_cos_f32`, `v_mul_legacy_f32`) entram **só** com `!graphics`; o gate gráfico continua recusando os doze. `float_profile` substitui `floats.count(name)` nas checagens de `scale`/`clamp`. |
| `c09f7a0f` | romanv9 | Merge current main into GDK export follow-up | Merge +14.878/−951 em 136 arquivos: integração da `main` na branch do inventário. É o maior diff da janela e não foi lido arquivo a arquivo. |
| `7096dc9d` | R0D4X | shader: lower `v_cvt_f64_i32` and `v_cvt_f64_u32` in direct compute path | +315/−1 em 5 arquivos (`#3363`): conversão exata para binary64 com `dx.op.unaryBits.i32 33` (`FirstbitHi`) e ops de 32 bits — `exp = 1023 + msb`, `frac = (mag << lz) & 0x7fffffff`, `hi = (exp << 20) | (frac >> 11)`, `lo = frac << 21`, zero quando `mag == 0`. Recusa destino que não é par `256..511`, fonte inline float e modificadores. `clear_vector_spills` passa a tratar o destino como par. |
| `7d8ada1e` | R0D4X | shader: lower `v_cvt_i32_f64` and `v_cvt_u32_f64` in direct compute path | +327 em 4 arquivos (`#3370`): truncamento saturante da dupla S0 — `exp = (hi >> 20) & 2047`, `mant = (hi & 0xfffff) | 0x100000`, deslocamento conforme `e <= 20`, `ovf = exp >= 1054` (i32) ou `1055` (u32), NaN → 0, negativo → 0 no u32. Recusa fonte que não é par de 64 bits. |
| `89b1a3a2` | saii | startup: name each refused slot-19 output view interval | +144/−4 em 5 arquivos (`#3224`): a mensagem única `an output UAV interval is unaligned, oversized or outside its buffer` vira seis, na ordem `empty`, `not whole dwords`, `over 16 MiB`, `not 16-byte aligned in its buffer`, `starts past its buffer`, `crosses the end of its buffer`. O teste substitui a descrição da view por `X2W_TEST_DISPATCH_UAV` e exige cada razão, com todos os words no sentinela. |
| `1d469a22` | saii | tests: create the slot-19 view at a WARP descriptor and keep reachable intervals | +13/−13 em 3 arquivos: o fixture cria a view no descritor WARP e mantém intervalos alcançáveis. |
| `61bdb434` | saii | docs: record the slot-19 interval fixture results | +8 em 1 arquivo de doc. |
| `61ba40d1` | Leyukaka | Merge `#3367` (`v_cvt_f64_i32`/`u32`) | +315/−1: merge de `7096dc9d`. |
| `0f9401e5` | Leyukaka | Merge `#3371` (`v_cvt_i32_f64`/`u32_f64`) | +327: merge de `7d8ada1e`. |
| `01232666` | Leyukaka | Merge `#3339` (perfis SDWA) | +349/−3: merge de `af399162`. |
| `543c250c` | Leyukaka | Merge `#3387` (razões do intervalo slot-19) | +153/−5: merge de `89b1a3a2` + `1d469a22` + `61bdb434`. |
| `7781a5f0` | Leyukaka | Merge `#3315` (índice de heap por lane) | +114/−13: merge de `74b4ded9`. |
| `d86a848a` | Leyukaka | Merge `#3337` (`compile_sampled_pixel_request`) | +467/−5: merge de `edb2e131`. |
| `8ecd30fe` | Leyukaka | Merge `#3345` (regressões de export do GDK) | +44/−2: merge de `a5f70cea`. É o head. |

## Pull requests abertos (2)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3396` | tooling: translate requests written during a watch pass first | +179/−30 em 6 arquivos: dentro de um passe do `gfx2hlsl.py --watch`, pedidos com marcador mais novo que o início do passe vão primeiro, em lotes de até 4 chaves por worker, com revarredura no máximo 1×/s; `--pending` mantém a ordem. Autor declara `d6c879a1` testado em Windows 11 sobre `543c250c`. | Não. |
| `#3397` | runtime: bind published typed buffer outputs with 32-bit components | +641/−18 em 9 arquivos: manifesto passa a escrever `uav <register> typed table <parameter> <byte> bytes <n>` e o stand-in liga UAV UINT tipado de 32 bits. Corpo mede 32 programas / 2.001.657 dispatches que saem de `typed_buffer_srv` para `typed_buffer_uav`. Empilhado em `#3386` (o diff mostra os commits dele até o merge). | Área da recusa de manifesto e de `#3224`; não é linha de catálogo. |

## Pull requests mesclados (7)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3367` | shader: lower `v_cvt_f64_i32` and `v_cvt_f64_u32` in direct compute path | `61ba40d1` (19:19:07Z) | +315/−1: `7096dc9d`, conferido no diff — a conversão é feita com inteiros de 32 bits e `FirstbitHi`, sem capacidade `Double`/`Int64`. |
| `#3371` | shader: lower `v_cvt_i32_f64` and `v_cvt_u32_f64` in direct compute path | `0f9401e5` (19:27:49Z) | +327: `7d8ada1e`, com saturação em `exp >= 1054`/`1055` e NaN → 0. |
| `#3339` | shader: admit remaining lowered VOP1/VOP2 SDWA profiles | `01232666` (19:30:04Z) | +349/−3: `af399162`; a documentação do PR e o diff dizem a mesma coisa — doze perfis admitidos no compute, gráfico continua recusando. |
| `#3387` | startup: name each refused slot-19 output view interval | `543c250c` (19:34:10Z) | +153/−5: `89b1a3a2` mais o fixture e a nota de doc; o conjunto de views aceitas não muda. |
| `#3315` | shader: pin the per-lane heap index at its waterfall mark | `7781a5f0` (19:44:10Z) | +114/−13: `74b4ded9`; o commit fecha `#3304`. |
| `#3337` | shader: harden path, span, and collision guards in `compile_sampled_pixel_request` with offline CLI suite | `d86a848a` (19:49:09Z) | +467/−5: `edb2e131`. O diff acrescenta guardas de caminho e de span que o título não prometia em detalhe, e um `main(argv)` testável. |
| `#3345` | tooling: test remaining GDK export regressions | `8ecd30fe` (19:54:16Z) | +44/−2: só teste (`tests/gdk_exports_check.py`); nenhuma mudança de ferramenta. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum hash da janela casa com os 270 tokens de `catalogo/defeitos.csv`
  (23 hashes de commit conferidos por prefixo de 7 caracteres; os 7 merges estão entre eles).
- **Por área, como hipótese:** `af399162` (perfis SDWA) está na área de **Xbox2Windows D-21**
  ("checagem device-free das seleções SDWA `movrel` não detectava seleção removida") — o commit
  admite perfis, não mexe na checagem; os três testes novos de GPU usam `SKIP_RETURN_CODE 77`
  (`startup_compute_token_interval`, `native_sdwa_profiles`, `native_cvt_*`), portanto **não**
  repetem **D-11** ("testes de hardware sem `SKIP_RETURN_CODE 77`"); `74b4ded9` está na área de
  **`VIctory` D-06** (descritor de `v_readfirstlane_b32` tratado como per-lane em qualquer lugar),
  sem ser a mesma linha.
- **Abre defeito novo?** Não identifiquei. Duas observações: `789ee573` é um commit vazio (0 arquivos)
  que só reexecuta o CI — inofensivo, mas não documenta nada; e `#3397` está empilhado em `#3386`, de
  modo que o diff do PR carrega commits de outro PR até o merge — quem ler só o diff pode atribuir a
  este PR código que não é dele.

## Confiança

- **Verificado por diff:** os 23 commits, um a um, por `repos/R0Y00/Xbox2Windows/commits/<sha>`.
  Para os dois merges grandes (`c09f7a0f`, +14.878/−951 em 136 arquivos, e `0edc189c`, +810/−140 em 22)
  li apenas a lista de arquivos e a mensagem — **NÃO VERIFICADO** o conteúdo interno.
- **Verificado por API:** `compare eeb52277...8ecd30fe` = `ahead 23`, `behind 0`; sete PRs com
  `merged_at` entre `19:19:07Z` e `19:54:16Z`; o head é o merge do `#3345`.
- **NÃO VERIFICADO:** os números do inventário do GDK (89 módulos, 8.035 nomes, cobertura por módulo)
  vêm do doc acrescentado no próprio commit `79d3359e` — não rodei a ferramenta; os 2.001.657
  dispatches do `#3397` são do corpo do PR; nenhum dos dois PRs abertos foi executado.
- **Data fora de ordem:** `edb2e131` tem data de 27/11 16:33Z e entrou na faixa depois de commits de
  28/11 — é commit de pré-merge, incluído pela ordem de grafo do `compare`, não pela data.
