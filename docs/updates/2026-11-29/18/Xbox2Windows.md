# R0Y00/Xbox2Windows — atualização de 2026-11-29 18:00

## Resumo

O `compare` a partir do cursor `214ebfa6` devolve **291** commits (`ahead`), dos quais **250** cabem na
resposta da API. Desses 250, **98 não têm documento** em `docs/updates/`; a seleção foi feita por hash
(descartando o que já estava escrito, porque o cursor não é ancestral de tudo o que já foi documentado) e
os **40 primeiros da fila** vão abaixo — `d578e06e` a `46689ac3`, entre 28/11T17:54Z e 29/11T12:26Z.
**58 seguem sem documento**, mais os 41 commits que o teto de 250 não devolve. Na janela de PRs
(pós-`last_run` de `17:12Z`) entraram **quatro** merges — `#3366` (log do caminho de present), `#3384`
(recusas de dispatch na triagem), `#3121` (ponteiros de frame limitados em `cpu_switch_aot`) e `#3401`
(máscaras de comparação com VCC no compute direto) — e há **17 PRs abertas** acima de `#3476`.

## Commits novos (40 de 98)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `d578e06e` | Ammar Abdelfattah | compute: accept VCC destination and VCC/EXEC sources in s_quadmask_b64 | `gfx1013_direct_compute.inl` (+2/−2): a guarda de destino passa de `i.dst > 104` para `(i.dst > 104 && i.dst != 106)`, aceitando `VCC` como par alinhado; `s0_pair` aceita `VCC` (106) e `EXEC` (126). Documento do experimento (+13) e fixture de 189 linhas com controle de mutação. |
| `9d49b8c25d` | lukaslw-lab | startup: opt-in inline descriptors (X2W_D3D12_INLINE_DESCRIPTORS) | Com a variável ligada, o stand-in deixa o byte `+0x18` do device de guest em 0, então o título escreve as CBVs e **copia** descritores CBV/SRV/UAV ele mesmo em vez de chamar os slots 17 e 24 (`#3211` punha o byte). Cópias feitas em memória do título não entram em `retire_view_refs`, então com `X2W_D3D12_RELEASE_RETIRED=1` o recurso aposentado só é liberado quando as fences de release passam e nenhuma lista o segura. +470/−4, com `startup_inline_retire.cpp` (363 linhas) e preset de CMake. |
| `684102ca` | R0D4X | tests: add wave64 refusal control for v_div_fmas_f32 | Só fixture: `compile_program()` ganha `threads` e `wave32`, e o caso de controle passa a exigir a recusa em wave64 com `[WaveSize(64)]` (+13/−3). |
| `a7f202b0` | R0D4X | tests: restore -\|S1\| modifier slot for v_div_fixup_f32 | Só fixture: o caso 0 volta a exercitar `-\|S1\|` (o modificador tinha sido trocado por `\|S1\|`), com o comentário de contagem de palavras ajustado (+7/−6). |
| `530fbee6` | JohnConnorNPC | docs: describe X2W_PIPELINE_COLOUR as a debug switch, not a fallback | O nome do switch fica; nota do experimento, linha da tabela, linha do README e comentários passam a dizer que é **diagnóstico apenas** — draw recusado continua sem desenhar nada, a telha marcadora pode tingir passes posteriores e o switch não faz o título renderizar. |
| `dff83292` | JohnConnorNPC | startup: keep the indirect refusal text in X2W_PIPELINE_COLOUR log lines | O `TranslatedIndirectDraw` guardava uma nota genérica da thread, que vencia **toda** recusa depois do primeiro `set_refusal`. Agora há `unnamed_refusal` como valor inicial, então o texto do gate vai para a linha de cor; gate que só escreve `refusal_code` mantém a nota da thread (+20/−6). |
| `d7486bce` | Leyukaka | tests: pin the s_or_b64 exec identity inside a mesh lane-skip block | Fixture: `s_or_b64 exec, exec` dentro de um bloco de lane-skip tem de ser aceito (a identidade não alarga a guarda), e a forma com EXEC só em `src1`, que alarga, tem de ser recusada (+12). |
| `b6b70491` | Leyukaka | docs: mesh frontend exchange refusals, partial writes and VCC branches | `docs/experiments/native-mesh-frontend-rules.md` novo (58 linhas) descrevendo as regras do frontend de mesh na `main` em `1a0120ba` depois de `#3420`, `#3422` e `#3423`: troca nomeada, escrita parcial de VGPR e branch em VCC. |
| `95143c1b` | Leyukaka | docs: state the mesh frontend conditions precisely | Ajuste de precisão no mesmo documento: a comparação com zero que antecede `s_barrier` inclui campo de fonte que codifica SGPR, `vcc_lo`, `vcc_hi`, `m0`, `exec_lo` e `exec_hi` (+5/−3). |
| `7808ee8f` | Leyukaka | docs: state the operand range the mesh compare mask accepts | Terceiro ajuste de redação no mesmo arquivo, fixando a faixa de operandos da máscara de comparação (+2/−2). |
| `ea68a605` | JohnConnorNPC | startup: hash slot 57 pixel entry records in gfx2hlsl request keys | `pipeline_key` do `gfx2hlsl.py` passa a incluir os 12 bytes de `req_<key>.ps57in`, como o runtime e o leitor nativo já faziam (`71844ba0`); sem isso **todo** pedido de slot 57 era recusado com `shader request source key mismatch`. `load_request` valida `PSI1` e recusa o pedido que traga `.psin` **e** `.ps57in`; os valores do registro não são lidos na tradução. +91/−7, com 45 linhas de teste. |
| `d07afbd9` | Leyukaka | tests: keep the partial-EXEC readfirstlane case inside its lane-skip block | Fixture: escreve `v6` e lê de volta **dentro** do bloco `s_cbranch_execz`, restaurando o EXEC salvo no alvo do branch, em vez de alargar EXEC dentro do bloco antes da leitura; o caso continua dependendo da prova de uniformidade (+6/−6). |
| `6193c5a5` | Leyukaka | tests: refuse DPP sources as mesh uniform readfirstlane proofs | Fixture: fonte DPP não prova uniformidade mesmo com as duas entradas uniformes; o caso novo espera a recusa de `v_readfirstlane_b32` (+5). |
| `3ba4884a` | Leyukaka | tests: count the guest_root layout refusals in the compile_dxil mesh census | O censo de mesh do `compile_dxil` passa a contar `examined == 7` (era 5), somando as duas recusas de layout de `guest_root` (+10/−4). |
| `6c268218` | Leyukaka | mesh: invalidate narrowed partial VGPRs when EXEC may widen | `gfx1013_direct_mesh.inl` (+7): quando uma instrução pode **acrescentar** lanes (`s_or`/`s_andn2` de máscara), os escritos parciais feitos sob EXEC estreito são invalidados — a lane que não executou o escrito não pode herdar o valor. Fixture cobre o OR aninhado (+19). |
| `59f60121` | Leyukaka | Merge main into native-compute-bindings | Merge de integração: +5.144/−360 em 40 arquivos, com `CMakePresets.json`, `CONTRIBUTING.md`, `README.md`, `docs/experiments.md` e o documento de razões de saída de compute. Não é trabalho novo; é a `main` entrando no ramo. |
| `21ccd56e` | Leyukaka | shader: refuse mesh scalar ALU writes to EXEC | `gfx1013_direct_mesh.inl` (+3): escrito escalar em `exec_lo`/`exec_hi` por ALU escalar deixa a predicação de CMPX inconsistente e passa a ser recusado por nome; teste com oito formas `scalar-exec-*` (+20). |
| `0801dd30` | Leyukaka | docs: tighten three mesh frontend rule statements | Redação das três regras de frontend de mesh no documento do experimento (+9/−6). |
| `8ee5b5c6` | Leyukaka | shader: refuse mesh scalar ALU writes to VCC | Par do anterior para `VCC` (+3 no `.inl`), com o caso `scalar-vcc-min-lo` no fixture (+8). |
| `bd3c2785` | Leyukaka | shader: refuse guest roots that deny mesh shader access | `derive_mesh_root_mapping` recusa com `UnsupportedComputeShader` quando a root traz `D3D12_ROOT_SIGNATURE_FLAG_DENY_MESH_SHADER_ROOT_ACCESS`, em vez de montar um mapeamento vazio (+2, teste +6/−3). |
| `75db835a` | Royoo | runtime: default to native shaders and Opus decoding | `CMakeLists.txt` liga opus por padrão no Windows: usa libopus estático instalado ou busca e compila o **1.5.2** fixado; `-DX2W_WITH_OPUS=OFF` desliga. Docs (`startup-runtime.md`, `wine.md`) e os testes de `run.ps1`/`run.sh` acompanham (+101/−23). |
| `a87c6f7e` | Leyukaka | tests: pin the mesh s_min_u32 VCC refusal | Uma linha no fixture: caso `scalar-vcc-min-lo` (`0x83ea8585`) para a recusa de `s_min_u32` escrevendo VCC. |
| `885b29f9` | Cursor Agent | compute: name each input view token a dispatch will not bind | A recusa única `an input view token is not a buffer view of a desktop resource` é partida em oito motivos (token desconhecido, sampler, UAV, RTV/DSV, view truncada, SRV que não é buffer, recurso ausente, recurso colocado/copiado sem backing de desktop), em `input_view_token.h` novo (+49) e no `d3d12_draw.inl` (+27/−8); buffer colocado que faz alias com memória do título passa a ser ligado. Documento +52, fixture de 215 linhas. |
| `d13a3353` | Cursor Agent | compute: publish packed_d16_x_uav runtime manifest | Um `buffer_store_format` D16 de um componente compila como `packed_d16_x_uav`, mas `format_compute_runtime_manifest` não publicava linha nenhuma e o dispatch recusava o kind como desconhecido. Passa a emitir `bufd16x`, nomear o kind e manter a view em `native_buffer_store_view`, recusando elemento que não seja meia-palavra `R16_UINT`. +368/−7, com fixture de 214 linhas. |
| `c4e5785a` | Cursor Agent | compute: keep the identity-mapping refusal ahead of the token table | Correção do anterior: carga por janela de bytes ainda recusa o mapeamento de componente não identidade **antes** de nomear a forma do token; quem não pede esse mapeamento continua passando pela tabela (+5/−2). |
| `d2661c22` | Leyukaka | tests: assert the short mesh57 header refusal | Fixture em `startup_indirect_draw_indexed.cpp` (+46/−3): depois de contar lookups (66) e aberturas (2), reaproveita o nome do perfil indexado com o descritor original e exige `invalid profile header` para o perfil curto. |
| `09bd4ba9` | Leyukaka | tests: assert the truncated mesh57 pixel entry refusal | Caso novo: perfil só com constantes e sem buffers, truncado, tem de ser recusado com `truncated fixed pixel entry` (+4). |
| `cc13a1db` | Leyukaka | tests: assert the unknown mesh57 profile version refusal | Caso novo: assinatura trocada para `X2WM579` tem de ser recusada com `unknown fixed profile version` (+6). |
| `9216ba19` | Leyukaka | tests: assert the empty mesh57 constant mapping refusal | Caso novo: mapeamento de constantes vazio no perfil tem de ser recusado (+11). |
| `1d655fee` | Leyukaka | tests: assert the missing mesh57 guest root mapping refusal | Caso novo: perfil com versão `X2WM572` sem o mapeamento de guest root tem de ser recusado (+7). |
| `8b94fb02` | Leyukaka | tests: check slot 70 null destination census | `startup_memory_srv_diag.cpp` (+16): confere a linha `memory SRV refusals (slot 70): total N; null_destination 1, unreadable_resource 0, unreadable_view 0` depois de uma chamada com destino nulo. |
| `f4b9b137` | Leyukaka | tests: check slot 70 unreadable resource census | Confere o contador `unreadable_resource` subindo com recurso ilegível (+4). |
| `b517f095` | Leyukaka | tests: check slot 70 unreadable view census | Confere o contador `unreadable_view` com view ilegível (+4). |
| `0d62b5d0` | Leyukaka | tests: cover malformed pixel UAV indices | Fixture de `startup_pixel_uav_check.py` (+2): linha `uav x tex2d table 0 0` tem de ser recusada com `malformed view index`. |
| `819ef6ef` | Leyukaka | tests: cover missing pixel UAV view kinds | Linha `uav 0` tem de ser recusada com `missing view kind` (+2). |
| `b6f04366` | Leyukaka | tests: cover legacy untyped pixel UAV views | Linha `uav 0 table 0 0` (view de buffer sem tipo) tem de ser recusada com `legacy untyped buffer view is not bound` (+2). |
| `7ce79cac` | Leyukaka | tests: cover non-table pixel UAV sources | Linha `uav 0 tex2d root 0 0` tem de ser recusada com `view source is not a table` (+2). |
| `f324ecaf` | Leyukaka | tests: cover missing pixel UAV offsets | Linha `uav 0 tex2d table 0` tem de ser recusada com `missing table parameter or offset` (+2). |
| `c1878814` | Leyukaka | tests: cover malformed PSO recipe state | `startup_pso_recipe_check.cpp` (+10): `state` corrompido tem de ser recusado com `rejected == 1` e nenhuma receita lida. |
| `46689ac3` | Leyukaka | tests: cover malformed PSO recipe translation | Mesmo arquivo: `translation` inválida tem de ser recusada, não ignorada (+10). |

## Pull requests abertos (17)

Todas acima do cursor `#3476`, com corpo lido por API nesta execução. Nenhuma casa com hash do catálogo.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3480` | startup: snapshot pool totals and per-reason memory SRV overflow | Só contagem e log (refs `#3477` itens 2 e 4): `SnapshotPoolTotals` para o pool de snapshots de entrada, sob `allocator_lock`, com sufixo na linha periódica de upload ring e os motivos de recusa (`invalid_size`, `no_unused_capacity`, `no_device`, `create_failed`, `map_failed`…). Decisões de alocação inalteradas. +164/−37. | Não. |
| `#3481` | startup: copy compute input snapshots after the output checks | Corrige `#3479`: `indirect_table_buffer` copiava entrada só-de-guest para o pool de snapshots **antes** de checar as saídas, então dispatch recusado já gastava bytes do pool. A cópia e a reserva dos 16 bytes nulos passam para `record_translated_dispatch`, depois das checagens; a faixa de guest continua checada antes. +150/−25. | Não por hash; defeito declarado por issue (`#3479`). |
| `#3482` | startup: census of direct draws not drawn and of clears | Só contagem: `note_draw_refusal` deixa de sair cedo quando `X2W_PIPELINE_COLOUR` está desligado e passa a registrar `(chave de pipeline, motivo)`; `count_direct_draw` substitui os dois blocos idênticos de `draw_startup_direct` e `list_draw_indexed`. +198/−22. | Não. |
| `#3483` | startup: count native slot 57 preparation outcomes | Cada criação de slot 57 soma um no contador do **primeiro** return que tomou (`disabled`, `unsupported_stage_or_descriptor`, …), sem mudar retornos nem mensagens — numa execução longa não havia linha nenhuma dizendo qual saída precoce ocorreu. +120/−29. | Não. |
| `#3484` | compute: publish every compute pack record across numbered parts | Corrige `#3473`: `compile_dxil --prepare-compute-pack` perdia todo registro além de 256 MiB. O pack passa a ser escrito em partes numeradas (`compute-<entry>.pack`, `compute-<entry>.<n>.pack`), cada uma com cabeçalho de 72 bytes (contagem de partes, de registros, id da próxima). O teto de 256 MiB do `lookup` compartilhado não muda. +311/−35. | Não. |
| `#3485` | shader: lower v_subrev_f32_dpp and more v_writelane_b32 shapes | `v_subrev_f32_dpp` já tinha lowering (dá `F(v2) − F(v256)`); o que recusava era um `s_mov_b64 exec, exec` entre `s_wqm` e a leitura, que passa a não contar como escritor de EXEC. Aceita `v_writelane_b32` nas lanes `k` e `k+32` do mesmo VGPR. +146/−16. | Não. |
| `#3486` | shader: prove formatted load descriptor words across a join | `buffer_load_format_*` fora do bloco de entrada só era aceito com a carga de descritor no mesmo bloco; novo `formatted_descriptor_from_predecessor` aceita quando um `s_load_dwordx4/8/16` literal é o último escritor das quatro palavras e domina o uso. +104/−21. | Não. |
| `#3487` | shader: name the failing proof stage in slot 57 execz refusals | 300+ recusas de slot 57 traziam só `s_cbranch_execz skips code with effects outside active lanes`, sem offset. A mensagem mantém o prefixo e ganha sufixo com estágio da prova e offsets do branch, alvo e instrução. +134/−35. | Não. |
| `#3488` | shader: accept a literal source in gfx2hlsl v_pk_mul_f16 | Aceita literal hexadecimal de 32 bits como fonte (as metades escolhidas por `op_sel`/`op_sel_hi` como num VGPR); segue recusando SGPR, `0` inline, float inline, literal como destino, hex de 9 dígitos e `clamp`/`neg`. +22/−4. | Não. |
| `#3490` | startup: log the sampled presented colour when it changes | Em render mode, `x2w-present sampled colour: present=<n> rgba=…` na primeira amostra e a cada mudança de cor do plano 0; `X2W_PRESENT_SIGNATURE_EVERY=0` desliga. Motivo: numa execução longa a imagem passou de preenchimento uniforme a preto e nenhuma linha dizia. +139/−41. | Não. |
| `#3491` | startup: log video memory and process commit every 5 s | Linha `x2w-d3d12 video memory (bytes, usage/budget): local=… nonlocal=… process_commit=…` logo depois da linha de views/buffers colocados, sempre ligada; `n/a` quando o adaptador recusa a consulta. +141/−12. | Não. |
| `#3492` | tooling: list input view token refusals in the triage summary | `COMPUTE_DISPATCH_REASONS` do `triage_run.py` tinha 1 dos 12 motivos de `input_view_token_refusal`; ganha os 11 restantes, e o teste de cobertura passa a varrer o corpo da função. +14/−1. | Não. |
| `#3493` | shader: admit PS-less slot 57 mesh pipelines with a reviewed profile | Numa execução longa, as 12 requisições de slot 57 registradas não tinham estágio de pixel, e a preparação nativa retorna antes de procurar perfil. Criação com PS nulo e comprimento zero passa a ser tratada como depth-only, admitida **só** com perfil revisado que case exatamente (descritor normalizado, estados fixos, root). +317/−94, empilhada em `#3483`. | Não. |
| `#3494` | startup: totals for native shader compiles and refusals | Só contagem e tempo: 84 programas de compute traduzidos nativamente e ~270 recusados numa execução, com 16 recusas logadas (teto do `refuse_native`) e o resto sem contador por motivo. Uma linha nova junto das linhas periódicas de render. +193/−6. | Não. |
| `#3495` | startup: name the failed lookup in fixed native graphics refusals | As 46 tentativas de gráfico nativo foram recusadas com `fixed graphics entry requires matching stage interfaces`, texto único para toda causa; ganha sufixo `: reason` por ramo de `prepare_direct_graphics` (sem cache, estágio DXBC, `load_interfaces`, …). +66/−6. | Não. |
| `#3496` | shader: SampleLevel(0) for constant-coordinate nonuniform IMAGE_SAMPLE | Corrige `#3489` (falha de `native_fixed_mesh57_waterfall_fine_hardware` numa placa): o shader emitido em `26df1826` é válido (`dxc -dumpbin` confere coordenadas 0.5, gradientes zero, `nonUniformIndex`), mas o driver da placa devolve mip errado no topo de cada quad 2×2; a emissão passa a `SampleLevel(0)` onde a coordenada é constante. +54/−16. | Não por hash; defeito declarado por issue. |
| `#3497` | tooling: build slot 57 mesh profiles from runtime captures | `X2W_MESH57_CAPTURE_STATE=1` já grava conjuntos de captura (134 numa execução); `tools/startup/mesh57_profile.py` novo lê o arquivo `.s57` com os três companheiros (`.m57`, `.ps57`, `.root`) mais um JSON de estado revisado e escreve `<variant>.mesh57-state`. +249/−24. | Não. |

## Pull requests mesclados (4)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3366` | Runtime: add present-path diagnostic logging | `26df1826` (`17:18:19Z`) | Log do caminho de present; os commits de conteúdo são `6270b60d` (tira uma checagem que não podia disparar e dá orçamento próprio a cada mensagem de present, 16:38Z) e `c000fa71` (teste da linha de recusa e do orçamento de quatro chamadas, 17:03Z). |
| `#3384` | tooling: report compute dispatch refusals in triage summary | `1b8e2fee` (`17:42:41Z`) | Commit único `1b8e2fee` (17:42Z): a triagem passa a reportar recusas de dispatch de compute. O `#3492` aberto completa essa lista com os 11 motivos de token de view que faltavam. |
| `#3121` | cpu: pass bounded frame-slot pointers to internal callees in cpu_switch_aot | `0ff17e2c` (`17:48:30Z`) | Commit único `0ff17e2c`: callees internos do `cpu_switch_aot` recebem ponteiros de frame slot limitados, em vez de ponteiro sem limite. |
| `#3401` | shader: lower pixel compare masks composed with VCC in a whole-quad tail (Part of #3309) | `77d63db8` (`17:52:20Z`) | Commit único `77d63db8`, que é o head: máscaras de comparação de pixel compostas com VCC numa cauda de quad inteiro. Parte de `#3309`, não a issue inteira. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum dos 40 hashes nem dos quatro merges aparece em `catalogo/defeitos.csv`
  (381 tokens, conferência por prefixo nos dois sentidos). O catálogo tem 30 entradas para
  `Xbox2Windows`; nenhuma nomeia commit desta faixa.
- **Abre defeito novo?** Nada observado. O ponto que a hora expõe é de comportamento, não de diff: `#3121`
  e `#3401` entraram direto na `main` e mexem em caminho quente (ponteiro de frame e máscara de
  comparação), mas nenhum teste de GPU do repositório foi executado aqui para dizer se algo regrediu.

## Confiança

Verificado por API: `default_branch`, head (`77d63db8`), `compare 214ebfa6...77d63db8` (`ahead 291`,
250 commits no JSON, 235 arquivos), a lista de PRs abertas e `merged_at`/`merge_commit_sha` das fechadas.
Cada um dos 40 commits foi lido por `repos/R0Y00/Xbox2Windows/commits/<sha>`. **O recorte não é por
data**: o cursor não é ancestral de tudo o que já foi documentado, então o `compare` devolve commits já
escritos (histórico paralelo) e a fila foi montada descartando os hashes que aparecem em
`docs/updates/`. Sobram 58 commits sem documento dentro dos 250 devolvidos, e 41 commits da faixa de 291
que a API não devolve — nenhum dos dois grupos foi lido. Não verificado: build, testes, ou qualquer
execução do título; as medições citadas (2.335 pipelines, 84/270 programas nativos, 46 tentativas de
gráfico) são as que os corpos dos PRs declaram.
