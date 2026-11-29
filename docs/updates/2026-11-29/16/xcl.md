# ivall/xcl — atualização de 2026-11-29 16:00

## Resumo

Cursor `0ecec4dc` → head `bc2cbb72`, `ahead 64` no `compare` (64 commits devolvidos), dos quais **34 sem
documento** — todos descritos abaixo, o que esgota o alcance do cursor. Os 30 restantes já estavam cobertos
pela execução das 15:00 (40 commits) e foram reconhecidos por hash. O conteúdo de código da faixa é
majoritariamente **precisão numérica de shader** (D16 UNORM/SNORM, `v_ldexp_f16`, SNORM de 2 bits,
`ds_permute_b32`, `v_mullit_f32`) e **robustez do D3D12.X** (footprints desalinhados, `Close` de split,
tabelas de descritor supersedidas). No fim da faixa entram duas PRs de **CI anti-spam**, mescladas às
15:29Z e 15:37Z, e quatro PRs de correção abertas depois disso.

## Commits novos (34)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `2970626721` | Kalmarv | XCL_NETWORK=0: IPv4-mapped loopback (::ffff:127.x.x.x) goes through | `hle/netoff.rs` +11/-2: `is_loopback` passa a aceitar `::ffff:127.x.x.x` — testa `a[..10]==0` + `a[10..12]==[0xff,0xff]` + `a[12]==127`, além do `::1` que já aceitava. Antes `connect`/`sendto` devolviam `WSAENETUNREACH` para um par de soquetes local |
| `2a4d3c8baf` | upipibi | Recompiler: D16 format loads of UNORM / SNORM data round once to nearest | `lower_mem.rs` +88/-6: novo `d16_fmt(sel, info)` que decodifica `code/(2^w-1)` em f16 arredondando **uma vez** para o par mais próximo; `emit.rs` +25/-1 troca `f32tof16(asfloat(x))` por essa chamada; 47 linhas de teste em `tests.rs` com 64 lanes |
| `840e19aa59` | joeypercia | Recompiler: v_ldexp_f16 keeps ±0 and ±inf for any exponent (#658) | `emit.rs` +1/-1: `ldexp(x,(float)n)` → `ldexp_f(x,n)`, o helper exato que `v_ldexp_f32` já usava; sem isso `0*inf` de `x*exp2(n)` virava NaN. Teste novo com bordas ±0/±inf/NaN/underflow |
| `32bcaef6fc` | joeypercia | Direct DXIL: v_ldexp_f16 keeps ±0 and ±inf for any exponent | `dxil/lower_wide.rs` +2/-3: mesma correção no backend direto — `sitof`+`EXP`+`un` substituídos por `self.ldexp_f(x,n)` |
| `fc5a8efabe` | upipibi | Recompiler: a 2-bit SNORM store component rounds a half away from zero | `lower_mem.rs` +11/-1 e `emit.rs` +3/-1: o componente de 2 bits de `2_10_10_10_SNORM` passa a usar `abs>=0.5 → ±1` (metade para longe do zero), enquanto os de 8/10/16 bits continuam `round()` par-a-par. Antes `0.5` gravava 0 |
| `00b5eef722` | Decodere | Direct DXIL: reject invalid stage exports and graphics LDS ops | `lower_mem.rs` +132/-0: `Lw::export` recusa `ENC_EXP` em compute (`res` nulo) e em geometry, e `Lw::ds` recusa LDS fora de compute, com erro nomeado em vez de `expect("res")`/`Ok` silencioso |
| `0cab3ef3b4` | upipibi | Recompiler: D16 format loads of float data truncate on every host | `d16_fmt` passa a usar `f16_rtz` para canais float (RDNA2 trunca); `round-to-nearest` do `legacyF32ToF16` variava por driver (trunca no RTX 3070/WARP, arredonda no vkd3d-proton) |
| `d25e85f1b1` | upipibi | Recompiler: a 2-bit SNORM store component below 0.5 stores 0 | Corrige o commit `fc5a8efabe`: `floor(|x|+0.5)` gravava 1 para `0.49999997`; agora compara `|sn| >= 0.5` diretamente nas duas rotas. 12 casos de teste, incluindo `0x3effffff`/`0xbeffffff` |
| `5835139244` | PHeitor1 | Recompiler: LDS ds_sub_u32 hides its negation from the driver | `emit.rs`/`lower_mem.rs`: `ds_sub_u32` emite `InterlockedAdd((0u - v) \| WaveActiveBitOr(0u))` — o OR com 0 esconde a negação do compilador de driver, que em Blackwell recusava o pipeline com `E_OUTOFMEMORY`. Testes em `fuzz_tests.rs` e `tests.rs` |
| `22133f3abd` | NWProgramming00 | Recompiler: translate ds_permute_b32 as RDNA2 runs it | `emit.rs` +27: permute direto por metade de 32 lanes (`((ADDR+offset)>>2)&31`), o maior lane vence em colisão, lane sem remetente recebe 0; +107 linhas de teste com valores medidos em gfx1036 |
| `d7df3f9fae` | NWProgramming00 | Recompiler: translate v_mullit_f32 and v_cvt_off_f32_i4 as RDNA2 runs them | `lower_valu.rs` +27 e `emit.rs` +5: `v_cvt_off_f32_i4` = nibble assinado em dezesseis avos; `v_mullit_f32` = `-MAX_FLOAT` quando S2 não é maior que +0 ou S1 é `-MAX_FLOAT`/`-inf`/NaN. 149 linhas de teste com 2.656 linhas medidas |
| `ef0cb29e0a` | b3IKK | D3D12.X: fix null device allocation info null-deref, overflow, and RowPitch truncation | `hle/d3d12x/null.rs` +69/-20: leituras por `read_unaligned` em vez de desreferência direta, `descs` nulo deixa de ser somado, aritmética de tamanho checada, RowPitch/DepthPitch truncados corretamente |
| `3f4a12913c` | Decodere | D3D12.X: harden PresentX compositor and single-plane sub-rect scaling | `present.rs` +125/-6: libera `ManuallyDrop<Option<ID3D12RootSignature>>` nos dois caminhos de `psos_for` (vazava 2 refs COM por formato de RTV), valida planos antes de ler e limita `plane_count` a `MAX_PLANES` em `raw_plane_words` |
| `98692ec178` | Decodere | DXIL: filter OOB triangles, gate no-store emits, and clamp LDS in lower_geom | `lower_geom.rs` +123/-20: `geom_epilogue` deixa de somar `emitted`/`ntri` de lanes sem store de GS (vértices fantasmas), gate do epílogo sem store e clamp de índice LDS por `max_vertices` |
| `cab89ed546` | Royalflamejlh | Recompiler: direct DXIL makes a pointer to storage again in each block | `dxil/module/opt.rs` +37: `Op::Gep` de ponteiro não-global passa a `Cse::Block` em vez de dominator tree — o `getelementptr` único era reaproveitado em até 136 blocos e o `dxil-spirv` deixava de ter dominância após reestruturar |
| `abcf799a3a` | luckyteagirl | Recompiler: preserve zero sign in HLSL f16 multiplies | `emit.rs` +18/-2 + 35 linhas de teste: `v_mul_f16`/`v_pk_mul_f16` preservam `-0.0` no caminho HLSL (mesma classe do defeito D-08 do catálogo, que é sobre `-0.0`) |
| `71acf1f073` | luckyteagirl | Direct DXIL: lower i64 min/max as compare/select | `dxil/ops.rs` +11: `IMax`/`IMin`/`UMax`/`UMin` de 64 bits viram `cmp`+`select` — os intrinsics removiam o dispositivo RX 6800M no driver 30.0.13002.13003 |
| `bd58663616` | Decodere | D3D12.X: strip console-only root-signature flags in D3D12SerializeRootSignature | `d3d12x/mod.rs` +105/-34: `D3D12SerializeRootSignature` (1.0) passa pelo mesmo `serialize_root_sig` versionado que mascara bits de flag acima de `PC_FLAGS = 0xFFF` (visto `0x3000000` de `XboxBvhBuilder.dll`), em vez de repassar cru ao `d3d12.dll` |
| `f65c9d5b70` | emirduran707 | Recompiler: bridge non-native DPP16/DPP8 VALU ops in the per-lane form | 4 arquivos, +122/-10: `valu()` deixa de rodar `self.dpp()` cedo; `foreign()` em `lower.rs`/`lower_dxil.rs` ganha a forma lane-a-lane com `read_lane_half(sel(...))`, e o erro de DPP passa a sair com prefixo `unsupported ` |
| `45e7018140` | fixgep | Recompiler: honor MSG_GS_DONE emit and cut ops in Direct DXIL and HLSL | `lower_geom.rs`/`emit.rs`: `s_sendmsg` com `msg==3` (`MSG_GS_DONE`) passa a honrar op 1/2/3 como `MSG_GS`, em vez de só `msg==2` — o emit/cut final, que os compiladores dobram no GS_DONE, era descartado. 131 linhas de teste |
| `b80aa57ca1` | Decodere | D3D12.X: use integer RTV format and serialize WARP compositor test | `present.rs` +12/-2: RTV de formato inteiro no teste e um `Mutex` estático que serializa o teste do compositor (WARP devolve dispositivo singleton e deduplica root signatures) |
| `cd1f42261a` | tiagonleal | D3D12.X: copy texture regions with unaligned footprints through scratch | `list_x.rs` +308/-0: novo caminho de cópia por linhas (`RowCopy`) para footprints cujo `Offset` não é múltiplo de 512 ou cujo `RowPitch` não é múltiplo de 256, quando o dispositivo não reporta `UnrestrictedBufferTextureCopyPitchSupported` |
| `a9e51cc4a5` | tiagonleal | D3D12.X: keep logic ops on pipelines whose render targets are all UINT | `real.rs` +144/-16: `sanitize_integer_rt_blend` recebe `logic_op_supported()` e preserva `LogicOpEnable` em RTVs todos UINT (`BlendEnable` e `IndependentBlendEnable` em FALSE), em vez de limpar logic op junto com blend |
| `9f92e8c8fb` | KOLESNiii | D3D12.X: a split whose Close fails leaves only that list out and goes on | `list_x.rs` +239 e `title_list.rs` +73: um `Close` que falha no meio de um split reserva um segmento substituto (`reserve_closed_segment`) e só aquele comando se perde, em vez de fechar o wrapper inteiro e descartar tudo até o próximo `Reset` |
| `df22f108e1` | gefydev | D3D12.X: let independent submits bypass a busy copy pool | `worker_pool.rs` +36/-4: pool compartilhado passa a usar `try_lock` (`ONE: Mutex<()>`) e o submissor independente segue sem esperar o pool ocupado; comentário do autor registra uso de IA (Codex) |
| `0ba1060ca1` | lnqigr | D3D12.X: report UMA DXGI backing and D3D12 heap commit without allocating UMA | `uma.rs` +5 (`existing()`), `memory_report.rs` +76 (`heap_charge`), `real.rs` +21: o relatório de memória deixa de inicializar a janela UMA coerente só para medir; bytes UMA por dispositivo passam a ser rastreados em `UMA_DXGI_BYTES` |
| `2c2bce3650` | NathanOPUS | D3D12.X: remap superseded targets bound through descriptor tables | `bind.rs` +37 e `placements.rs` +53: `note_superseded_in_tables` remapeia alvos supersedidos nomeados nas primeiras 256 slots das tabelas de descritor, quando `placements::any_superseded()`; antes só `note_use` em `ResourceBarrier`/`Copy*` remapeava |
| `cb7fe9bd79` | raylitebull | Recompiler: guard 32-bit raw-buffer OOB wraparound in Direct DXIL | `lower_mem.rs` +25/-6: `addc(voff, imm_off)` com checagem de carry de 32 bits (`off < voff`) antes do guard de OOB, para um `voff` perto de 2^32 não envolver abaixo de `d2` e a `buffer_window()` de 64 bits cair na janela UMA vizinha |
| `f03cd06749` | raylitebull | CI: add deterministic issue spam and malware filter | Três arquivos novos, +875: workflow `issue-spam-filter.yml` (37), `scripts/filter_issue_spam.py` (532) e testes (306). Neutraliza, fecha `not_planned`, trava e rotula issues de contas não confiáveis usando só a API do GitHub, sem checkout de código não confiável |
| `468190c23f` | Kalmarv | tests: update geometry tests for split-ES safe-barrier refusal and no-store epilogue gate | `geometry_tests.rs` +13/-10, `lower_geom.rs` +3/-4, `lower_mem.rs` +7/-1: ajusta o fixture para o caso GS-only e faz o `lower_mem` consultar `safe_barrier_wanted()` para decidir a recusa de split wave64 em geometry |
| `22badc956f` | raylitebull | CI: org-block high-confidence spam authors and add backfill dispatch | +316/-42: `SpamVerdict` ganha `hard_trigger` e `ORG_BLOCK_SCORE_THRESHOLD = 10`; o workflow ganha `workflow_dispatch` com `backfill_hours`, e autores acima do limiar são bloqueados na organização |
| `37be0959cb` | raylitebull | Merge pull request #3425 from raylitebull/ci/spam-org-block | Merge (`parents=2`) de `22badc956f`: o diff do merge é idêntico ao do commit que ele traz (3 arquivos, +316/-42) |
| `9471efe9ab` | raylitebull | CI: add block_users workflow_dispatch input to issue spam filter | +36/-3: input `block_users` (lista separada por vírgula) e `--block-users` na CLI do filtro; o `concurrency.group` deixa de usar o número da issue |
| `bc2cbb72af` | raylitebull | Merge pull request #3428 from raylitebull/ci/spam-block-users | Merge (`parents=2`) de `9471efe9ab`; diff igual ao do commit trazido (+36/-3). É o head atual |

## Pull requests abertos (6)

Janela de abertos acima do cursor `#3422`: `#3426`–`#3434` (6 abertos). O `gh pr list --state open --limit 50`
devolveu 50, ou seja, o total real de abertos é ≥ 50.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `3434` | Recompiler: fix straddling multi-dword rodata loads in Direct DXIL and HLSL | `core_tests.rs`, `dxil/lower_window.rs`, `recomp/emit.rs`, +78/-13 (Kalmarv, `fix/rodata-straddling-multi-dword-loads`): cargas de rodata que cruzam a fronteira de um dword passar a ser lidas em pedaços | NÃO VERIFICADO quanto ao catálogo: nenhuma linha D-xx de XCL descreve carga de rodata que atravessa dword |
| `3432` | D3D12.X: clamp destination rows, slices, and buffer_bytes in footprint plans | `list_x.rs` só, +53/-10 (Kalmarv, `fix/footprint-plan-dest-bounds`): limita linhas/slices/`buffer_bytes` no plano de footprint | NÃO — mesma área de D-24 (`getDimensions`/`textureLoad`), mas o defeito é outro. Provável continuação de `cd1f42261a` (mesma área, mesmo arquivo) |
| `3431` | xcl run: end the title when its launcher is gone | `present/preparation.rs` e `host.rs`, +62/-9 (vakaobr): encerra o título quando o processo lançador desaparece | NÃO |
| `3430` | xcl run: echo log lines on a thread of their own, never blocking a call | `log.rs` só, +68/-2 (vakaobr): linha de log ecoada em thread própria | NÃO |
| `3429` | Direct DXIL: route pixel-shader v_cmp_class_f16 through quad-read ballot | `dxil/lanes.rs` e `lower_valu.rs`, +120/-13 (Kalmarv): `v_cmp_class_f16` em PS passa por ballot de quad | NÃO — vizinho de D-04/D-14 (máscara/EXEC), sem casar com o texto |
| `3426` | D3D12.X: restore coexisting committed aliases and re-queue uncovered CBV/SRV | `title_textures.rs` só, +85/-8 (Kalmarv, `fix/title-textures-uncover-aliases`): restaura aliases comprometidos coexistentes e re-enfileira recursos descobertos | NÃO — mesma área de `2c2bce3650` (alvo supersedido/remapeamento), sem linha D-xx correspondente |

## Pull requests mesclados (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `3425` | CI: org-block high-confidence spam authors and add backfill dispatch | `37be0959cb` (15:29:27Z, `ci/spam-org-block`) | 3 arquivos, +316/-42: limiar de bloqueio de organização, `hard_trigger` no veredito, `workflow_dispatch` com `backfill_hours`. Confere com o que o título promete |
| `3428` | CI: add block_users workflow_dispatch input to issue spam filter | `bc2cbb72af` (15:37:40Z, `ci/spam-block-users`) | 2 arquivos, +36/-3: input `block_users` + flag `--block-users`, e o `concurrency.group` reescrito. Confere com o título |

Os dois merges são **fast-forward de conteúdo**: os commits `22badc956f` e `9471efe9ab` já trazem exatamente o
diff dos merges, o que é esperado no modelo de PR deste repositório.

## Cruzamento com o catálogo

- **Nenhum** dos 34 hashes de commit e dos 2 `merge_commit_sha` desta faixa aparece nas colunas
  `introduzido`/`corrigido` de `catalogo/defeitos.csv` (24 linhas de XCL, 262 hashes no arquivo inteiro).
- **Corrige D-xx?** Nenhum diretamente. Duas proximidades que valem registro, sem afirmar correção:
  - `abcf799a3a` (sinal de zero em multiplicação f16 no HLSL) é a mesma família de D-08 ("O caminho HLSL perde
    `-0.0`"), que no catálogo está **sem hash de correção**. O commit trata `v_mul_f16`/`v_pk_mul_f16`, não o
    caso genérico de D-08: **não fecha a linha**.
  - `468190c23f` mexe na recusa de split-ES em geometry, área de D-19 ("Geometry na forma split: a fase ES
    caía dentro do código do GS"). É atualização de teste e gate de barreira, não a correção de `f3242b2`:
    **não fecha a linha**.
  - `cb7fe9bd79` (carry de 32 bits antes do guard de OOB) é a mesma classe de falha de D-01 ("janela de
    memória UMA escolhida pelo dword alto da base, sem carry/borrow de 32 bits"), mas em outro ponto do
    código (`mubuf`/`buffer_atomic` do DXIL direto, não a escolha da janela UMA). **Não é a correção de D-01.**
- **Abre defeito novo?** Nada verificado como defeito. Dois pontos de atenção honestos, sem confirmação:
  - `df22f108e1` troca espera por `try_lock` no pool de cópias; se o pool estiver ocupado, o submissor
    "independente" segue. Não houve teste de contenção no diff (só 40 linhas, sem teste novo) — **NÃO
    VERIFICADO** se há caminho em que a cópia perde a serialização exigida.
  - `a9e51cc4a5` preserva `LogicOpEnable` em RTVs UINT; a sonda `probe_logic_op(&device)` roda uma vez. Se o
    dispositivo reportar suporte e o driver real recusar, o comportamento fica dependente do driver —
    **NÃO VERIFICADO**.

## Confiança

- **Verificado por API**: `default_branch` = `main` (igual ao estado, nada corrigido); head `bc2cbb72af`;
  `compare` de `0ecec4dc83...bc2cbb72af` com `status=ahead`, `ahead_by=64`, 64 commits no JSON; 34 sem
  documento por prefixo de hash contra 3.411 prefixos presentes em `docs/updates`; 2 PRs mesclados na janela
  por `merged_at > 2026-11-29T15:04:19Z`; 6 PRs abertos acima de `#3422`.
- **Verificado pelo diff**: as colunas "O que o diff faz" das 34 linhas foram escritas a partir do patch
  devolvido por `repos/ivall/xcl/commits/<sha>` (arquivos, adições/remoções e linhas alteradas). O único
  commit que declara uso de IA é `df22f108e1` ("AI use: Codex (gpt-6.2-sol)"), registrado como o autor
  escreveu, sem juízo sobre o código.
- **NÃO VERIFICADO**: (1) se os testes novos de shader passam em hardware — nenhum CI desta faixa foi
  consultado; (2) o efeito de `9f92e8c8fb` no watchdog em uso real, já que o diff não traz medição; (3) a
  cobertura completa de PRs abertos: `gh pr list --limit 50` saturou, então "50 abertos" é piso, não total;
  (4) qualquer afirmação sobre defeito do catálogo fechado — nenhuma foi feita.
- **Dívida que esta hora não resolve**: o estado registrava 449 commits antigos (2026-11-23T18:55Z a
  2026-11-28T19:48Z) fora do alcance do cursor. Esta faixa consumiu 19 deles (1 de 24/11 e 18 de 25/11, até
  `f65c9d5b70`), mas os demais continuam fora do `compare` — o cursor agora é o head, e o próximo ciclo verá
  `identical`.
