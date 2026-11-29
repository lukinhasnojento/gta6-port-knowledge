# R0Y00/Xbox2Windows — atualização de 2026-11-29 22:00

## Resumo

A fila que ficou da hora anterior entrou inteira: os 11 commits do ramo `compute/d16-sample-srv-manifest`
(`#3427`, merge `ff9dcef0` às `20:13:06Z`) mais **4 novos**, entre eles o merge de `#3300`
(`2ff74a6a` às `22:06:33Z`), que traz `v_sin_f16`/`v_cos_f16` para o compute direto. Quatro dos 15
commits são merges de `upstream/main` cujos pais são **ancestrais do cursor** — conteúdo que o acervo já
tinha, não trabalho novo. Cinco PRs abertas acima do cursor `#3512`, quatro delas draft.

## Commits novos (15)

`compare/5b86df1d...2ff74a6a` → `ahead_by: 15`, `behind_by: 0`. Ordem do mais antigo ao head.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `8d965924` | Ammar Abdelfattah | compute: publish d16_sample_srv runtime manifests for direct compute | `src/direct_compute_cache.cpp` +2/−1 acrescenta `ComputeViewKind::d16_sample_srv`, e `format_compute_runtime_manifest` publica a linha `srv 1 tex<dim> table 1 64`, a mesma de uma entrada de textura comum. Teste novo `tests/startup_compute_d16_sample_srv_check.py` (+234) com o caso A do `startup_gfx2hlsl_compute_check.py` e uma operação de imagem D16 enxertada antes do store: o texel amostrado em f32 é empacotado em binary16 (RNE) na metade baixa de v12 e XORado em todas as palavras gravadas |
| `315a6bab` | Ammar Abdelfattah | compute: align d16_sample_srv test descriptors to 32 bytes | O compilador nativo recusa descritor em offset de tabela não múltiplo de 32; o teste troca o `s_load_dwordx8` (que punha o UAV de saída no byte 16) por dois `dwordx4` (SRV no byte 0, UAV no byte 32, textura no 64), com `X2W_TEST_RECORDS32=1` no consumidor e o manifesto passando a nomear `uav 0 table 1 32`. `docs/experiments/compute-d16-sample-srv.md` +6 |
| `72c70d48` | Ammar Abdelfattah | compute: read d16_sample_srv texels with image_sample_lz in every dimension | O decodificador nativo só admite D16 em opcode de **sample**, então `image_load` com d16 era recusado; os quatro casos (1d, 2d, 2da, 3d) passam a ser amostra de nível zero no centro do texel. Testes +55/−33, doc +11/−5 |
| `326946e6` | Ammar Abdelfattah | Merge upstream/main into compute/d16-sample-srv-manifest | Merge de `e3f9a64f`, que é **ancestral do cursor** (`compare/5b86df1d...e3f9a64f` → `behind`, 77 atrás): o diff de +16.225/−797 em 196 arquivos é o ramo alcançando conteúdo que o acervo já registrou. O que é novo nele é a resolução de conflito: mantém `requires_identity_dst_sel` de `main` no ramo de SRV de buffer e `d16_sample_srv` ao lado de `texture_srv` no de textura; mantém o `published[]` por binding do `native_compute_manifest_reasons` e acrescenta os positivos de `d16_sample_srv` |
| `a25d1217` | Ammar Abdelfattah | compute: address review feedback on d16_sample_srv manifests | Fixa `assert 'Dispatch(3, 2, 2) translated'` antes de `check_words` nos dois despachos pós-publicação, com as linhas `refused:`/`x2w-d3d12-debug` na mensagem de falha (senão a comparação de palavras esconde a causa); acrescenta amostra `dmask:0x3` do RGBA8_UNORM 2×1, palavra empacotada `0x34043c00` (RNE(1,0) em `0x3c00`, RNE(64/255) = `0x3404` deslocado), fixando o pack de dois canais e o `<< 16`; corrige "sample/load" para "sample". +75/−21 |
| `d6713099` | Ammar Abdelfattah | Merge upstream/main into compute/d16-sample-srv-manifest | Merge de `8a30428a`, também **atrás do cursor** (52 atrás). Conflitos resolvidos em `tests/startup_stream_consumer.cpp` (mantém `mode.rfind("dispatch-cube", 0) == 0` ao lado da cláusula `X2W_TEST_RECORDS32=1` no `dispatch_slot67`) e em `native_compute_manifest_reasons.cpp` (todos os casos `cube_*`/`indexed_atomic_uav` de `main` na ordem `(binding, kind, dim, line)`: 27 casos + 13 publicados + 3 = 43 checks) |
| `5eb5cf4d` | Ammar Abdelfattah | Merge remote-tracking branch 'origin/main' into compute/d16-sample-srv-manifest | Merge de `5de0b114`, **atrás do cursor** (34 atrás). Conflitos em `src/direct_compute_cache.cpp`, `native_compute_manifest_reasons.cpp` e `startup_stream_consumer.cpp`. O conteúdo que aparece no diff é o de entradas/saídas de **buffer tipado** com componentes de 32 bits (`d3d12_compute_dispatch.inl` +141/−23, testes `startup_compute_typed_buffer_{srv,uav}_check.py` novos), que já estava no cursor |
| `2a8131ac` | Ammar Abdelfattah | compute: print refused/debug/draw/census lines on d16_sample_srv failures | `check_words` ganha `result` e, na falha, imprime também a linha `refused:`, as `x2w-d3d12-debug`, as `x2w-draw` de compute e o censo de compute com a primeira recusa e as palavras de descritor — para a falha do WARP 1d do Server 2025 (palavra 0 com o sentinela) dizer se o runtime recusou o despacho ou o rodou sem gravar. +15/−6 |
| `c13fc8d8` | Ammar Abdelfattah | Merge remote-tracking branch 'origin/main' into compute/d16-sample-srv-manifest | Merge de `d3e306a7`, **atrás do cursor** (7 atrás): +4.742/−86 em 34 arquivos, entre eles `tests/cpu/switch_frame_ptr.asm` (+1.119, fixture de ponteiros de frame-slot), `native_pixel_compare_mask_check.py` (+402) e `tools/startup/triage_run.py` (+347) — trabalho de `main` já registrado nas horas anteriores |
| `dfc140ed` | Ammar Abdelfattah | test: dispatch a full 32-thread wave in the d16_sample_srv check | O grupo (2,3,4) do caso A tem 24 threads; sob `WaveSize(32)` é onda parcial e `WaveActiveBallot(true)` falha no WARP 1.0.22 (`#3160`), então nenhum store chegava ao UAV. O fixture passa a grupo (8,4,1) com 3×3×1 grupos e índice `(tgid_x + 3*tgid_y)*32 + (v0 + 8*v1)`, cobrindo as mesmas 288 palavras; `dispatch_slot67` despacha 3×3×1 quando `X2W_TEST_FULL_WAVE=1`. +98/−11 |
| `ff9dcef0` | John Connor | Merge pull request #3427 from Ammmae0x/compute/d16-sample-srv-manifest | Merge do ramo acima, `merged_at` `20:13:06Z` — **anterior ao `last_run` de 20:15Z**, mas posterior ao cursor `5b86df1d`, por isso entra nesta janela. +539/−3 em 7 arquivos: o teste de 418 linhas, `docs/experiments/compute-d16-sample-srv.md` +71, `native_compute_manifest_reasons.cpp` +18, `startup_stream_consumer.cpp` +12/−2 e `direct_compute_cache.cpp` +2/−1 |
| `063d4e1a` | legacy-code-archaeologist | shader: lower v_sin_f16 and v_cos_f16 in direct Compute DXIL | `src/gfx1013_direct_compute.inl` +25/−8: `v_sin_f16`/`v_cos_f16` entram em `binary16_unary()` e compartilham `DirectCompute::trig_turns()` com `v_sin_f32`/`v_cos_f32`, arredondando por `packed_half_rne()` e preservando `D[31:16]`, o `−0,0` de `v_sin_f16`, os zeros exatos de quarto/meio giro e `Inf`/`NaN` → `0x7e00`. Fecha `#3298` (ref. `#2935`). Teste de 326 linhas novo |
| `6a48b7e2` | legacy-code-archaeologist | shader: address v_sin_f16/v_cos_f16 review (#3300) | Modela a redução como `Round_ne` (op 26) no modelo de referência, no interpretador de IR e na doc, e **descarta** a cláusula `|part| == 0,75` do cosseno (impossível com `|part| ≤ 0,5`); compara bit a bit no modo `ir` com host que preserva payload de NaN, responde `Inf − Inf` com NaN negativo padrão e devolve `+0` do seno de zero; acrescenta caso VOP3 com neg e SDWA com ABS/NEG sobre metade negativa; troca a tolerância de 0,001 de hardware por `2^-20` absoluto mais 2 ulp; remove o controle de recusa de `v_sin_f16` do `native_f16_alu_check.py`. +92/−35 |
| `3a8aaf24` | legacy-code-archaeologist | tests: guard native_sin_cos_f16_ir on the native_compute_ir_dump target | Uma linha no `tests/cmake/native_sin_cos_f16.cmake`: o teste `native_sin_cos_f16_ir` só é registrado se `TARGET native_compute_ir_dump` existir, além do `EXISTS ${INTAKE_PYTHON}` |
| `2ff74a6a` | John Connor | Merge pull request #3300 from legacy-code-archaeologist/shader/direct-sin-cos-f16 | Merge de `#3300` às `22:06:33Z`, **é o head atual**. +459/−10 em 6 arquivos: os três commits acima (`063d4e1a`, `6a48b7e2`, `3a8aaf24`) mais a remoção de uma linha em `tests/native_f16_alu_check.py` |

## Pull requests abertas (5 acima do cursor `#3512`; 100 devolvidas pela API, mínima `#1940`)

| # | Autor | Título | Proposta | Arquivos (API) | Cobre defeito conhecido? |
|---|---|---|---|---|---|
| `#3521` | Leyukaka | tools: install the native graphics interface catalog at launch (draft) | `tools/startup/run.ps1` +13/−1 e `run.sh` +20/−4 passam a instalar o catálogo da interface gráfica nativa no arranque; quatro testes de script (+69/+67/+16/+13) e `docs/startup-runtime.md` +40 | 9 | Não |
| `#3520` | Leyukaka | native: accept execz-skipped SGPR pair masked by EXEC at the join (draft) | `gfx1013_compute_native.cpp` +11 e `direct_compute.inl` +59: aceitar o par de SGPR que o `execz` pulou mas que a máscara EXEC cobre no ponto de junção; teste novo de 158 linhas | 4 | Não |
| `#3519` | Leyukaka | startup: keep the wave size in the in-memory compute request (draft) | `frozen_compute_requests.h` +1, `shader_compute_request.cpp` +7/−3 e `.h` +1: o tamanho de onda passa a viajar no pedido de compute em memória; teste +17/−8 | 4 | Não |
| `#3516` | Leyukaka | startup: prepare graphics translations outside draw_lock (draft) | `d3d12_draw.inl` +424/−155 tira a preparação das traduções gráficas de dentro do `draw_lock`; `d3d12_xs_device.cpp` +7, teste novo `startup_graphics_published_load_check.py` +159, `startup_indirect_draw_indexed.cpp` +433 | 7 | Não |
| `#3515` | Ammmae0x | compute: lower sub-DWORD scalar global loads in the direct path | `dxil_module.h` +20/−2 e `direct_compute.inl` +69/−11 para cargas globais escalares menores que DWORD na rota direta; testes novos de 482 e 135 linhas e `dxil_module_invoke_probe.cpp` +145 | 12 | Não |

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3300` | shader: lower v_sin_f16 and v_cos_f16 in direct Compute DXIL | `2ff74a6a` (`merged_at` `22:06:34Z`, `merge_commit_sha` igual ao head) | Entrou como merge de três commits mesmo (`063d4e1a`, `6a48b7e2`, `3a8aaf24`), não squash: o lowering em `gfx1013_direct_compute.inl` (+25/−8), o teste de 326 linhas, a doc `native-sin-cos-f16.md` e o guard de CMake. A promessa do PR (fechar `#3298`) se sustenta no diff: `binary16_unary()` ganha os dois opcodes e o `trig_turns()` compartilhado, com `packed_half_rne()` fechando `0x7e00` para `Inf`/`NaN`. O ajuste de revisão foi além da promessa e **removeu** um controle de recusa (`native_f16_alu_check.py`), o que está explícito no segundo commit |

## Cruzamento com o catálogo

- Corrige `D-xx`? **Não.** Nenhum dos 15 hashes nem o `merge_commit_sha` de `#3300` casa com os 262
  tokens de `catalogo/defeitos.csv`; `R0Y00/Xbox2Windows` não tem linha própria no catálogo (as linhas de
  `AvatarManz`/`VIctory` descrevem outros repositórios).
- Abre defeito novo? **Nenhum identificado.** O padrão do D16 (`image_load` recusado, opcode de sample
  exigido) foi tratado como recusa nomeada no próprio teste, não como caminho silencioso.
- Por área, hipótese e não catálogo: `dfc140ed` conserta um caso de **onda parcial** (`WaveActiveBallot`
  com 24 de 32 lanes), classe que horas anteriores registraram em `xcl`/`TuxBox` sem linha no catálogo.

## Confiança

**Verificado por API:** `compare` `ahead_by` 15 e `behind_by` 0; os 15 hashes, autores, datas de autor e
committer; `stats` e lista de arquivos de cada commit; o patch de cada um; a ancestralidade dos quatro
pais de merge (`e3f9a64f` 77 atrás, `8a30428a` 52, `5de0b114` 34, `d3e306a7` 7 — todos `behind` do
cursor, portanto conteúdo já no acervo); `merged_at` `22:06:34Z` e `merge_commit_sha` `2ff74a6a` de
`#3300`; `merged_at` `20:13:06Z` de `#3427`; lista de arquivos das 5 PRs abertas com as contagens.

**Não verificado:** nada foi compilado nem executado — todas as afirmações de comportamento vêm do patch e
das mensagens de commit/teste, não de execução. O conteúdo exato que cada um dos quatro merges de
`upstream` traz de `main` não foi decomposto commit a commit (o `compare` não os lista porque são
ancestrais do cursor); a afirmação "já estava no acervo" vem da ancestralidade, não de conferência de
documento. O corpo das 5 PRs abertas não foi lido: a coluna "proposta" vem do título e da lista de
arquivos.
