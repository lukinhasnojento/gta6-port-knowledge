# DexNom/VIctory — atualização de 2026-11-30 01:00

## Resumo

Sem commit novo (head `4ad8692`, `compare` do cursor `identical`), sem PR mesclada. A hora rende 9 PRs
abertas acima do cursor `#229` — `#230` a `#238` — nenhuma delas documentada antes (a última análise do
repositório, de 28/11 16:00, parava em `#200`). A mais nova, `#238` (`00:51:55Z`), restaura parte de
`77053a0` (Marvisak/VIctory), justamente um dos commits que o publish `570a941` removeu. O critério 1
que trouxe o repositório a este ciclo é o `#183` (restaura `274f698` = **D-12**), já documentado em
`docs/updates/2026-11-28/16/VIctory-DexNom.md`; ele continua **aberto** e não é redescrito aqui.

## Commits novos (0)

`compare(4ad869278a348826516e9c3255ff3fd5a947c7c7...4ad869278a348826516e9c3255ff3fd5a947c7c7)` = `identical`,
`ahead_by: 0`. O último push do repositório é de `2026-11-27T19:44:12Z`.

## Pull requests abertos (9 acima do cursor `#229`; 1 criada na hora)

| # | Título | Proposta (diff) | Cobre defeito conhecido? |
|---|---|---|---|
| `#238` | Shaders: a discarded pixel stays a helper of its quad's derivatives (restores part of upstream `77053a0`) | **Nova às `00:51:55Z`**, 5 arquivos, +746/−12. O problema: no console o pixel shader tira a lane descartada do `EXEC` (`s_andn2 live, live, exec`) e depois roda `s_wqm exec, live`, que **religa o quad inteiro** — a lane descartada continua como *helper*, para que as derivadas e leituras de quad dos vizinhos vejam o que ela calcula. A estruturação daqui mandava a lane descartada para o ramo de saída, e as leituras de quad dos sobreviventes liam uma lane que saiu do programa; no RX 7900 XT isso devolve 0 (64 de 256 pixels errados, em wave32 e wave64), enquanto WARP mantém os valores e o teste passaria na `main`. O diff: `structure.rs` (+163/−3) ganha `Lanes::new`/`discard_at` com `kill_exit` (branch sobre SCC de `s_andn2 X, X, exec`, com export `done` a `null`) e `whole_quads` (programa que tem `s_wqm`); `emit/lower.rs` (+50), `emit/mod.rs` (+59/−5), `apps/victory/src/translate.rs` (+4/−4) e `emit/helper_lane_tests.rs` novo (+470). | Não por hash; é restauração de `77053a0`, que `570a941` removeu |
| `#237` | docs: what was found running under Linux and Proton | Página nova `docs/linux-proton.md` (+57), de **documentação apenas**: o que custou mais sob Wine e o que ajudou, de uma máquina (RX 9070 XT, Series X, RT ligado, FSR 4 Quality→4K: 0,3 → ~23 fps), com link para o ramo que tem código e medições (`fsrajner/VIctory-7900XTX linux-belobug2`). Diz que não reivindica Linux como caminho suportado. | Não |
| `#236` | Linux: profiling the runtime under Proton without `perf` or root | `scripts/linux/prof/` novo (10 arquivos, +303): amostrador por `perf_event_open`, simbolizadores para `victory.exe` (PDB), imagens PE (exports) e objetos ELF (`ntdll.so`, `wineserver`, libc), tempo de CPU por thread e estados off-CPU; funciona com `kernel.perf_event_paranoid=2` sem root. Nada do runtime muda. | Não |
| `#235` | Linux: an `LD_PRELOAD` shim that lets amdgpu import Wine's memfd sections as userptr | `scripts/linux/userptr-shim/` (+155, C de 109 linhas): sob Proton o vkd3d-proton abre um heap em memória do título com `VK_EXT_external_memory_host`; a libdrm pede com `AMDGPU_GEM_USERPTR_ANONONLY` e o kernel recusa memfd, então o vkd3d dá memória própria e a placa lê zeros. O shim limpa **só** esse flag em **só** `DRM_AMDGPU_GEM_USERPTR`. O README declara o custo (kernel percorre toda página a cada submissão: 0,9 ms por 185 MB). | Não |
| `#234` | xtask policy: allow `.c` and `.py` for small Linux tools | `xtask/src/policy.rs` +5: dois tipos de fonte de texto entram na allowlist, para as ferramentas Linux acima. `cargo xtask policy` passa, segundo o corpo. | Não |
| `#233` | Shaders: DPP16 row masks name the console's rows in host waves of 32 | `emit/lower.rs` (+12/−2) em `dpp()`: a máscara de linha do DPP16 nomeia linhas de 16 lanes **do console**, mas o código usava `lane_index()` (a lane do host). Em programa compute wave64 rodando em duas waves de host (`halves`), as linhas 2 e 3 do console são as lanes 0–31 da segunda wave, e o código testava os bits 0 e 1 dela — com `row_mask:0x3` escrevia a metade superior, que a RDNA2 não toca, e com `0xC` não escrevia nenhuma. Agora a linha vem de `console_thread() & 63`. Teste novo em `wave64_tests.rs` (+50). | Não |
| `#232` | Shaders: DPP and `ds_swizzle_b32` read nothing from source lanes outside EXEC (port of upstream `b51011a`) | `emit/lower.rs` (+98/−20): na RDNA2 a leitura cross-lane de uma lane fora do `EXEC` é inválida sem FI; o lowering lia o registrador de qualquer jeito. Cria `src_lane_active` (ballot do guard fora de pixel shader) e faz DPP16 devolver 0/ficar sem escrita com `bound_ctrl`, DPP8 e `ds_swizzle_b32` devolverem 0. Testes novos em `emit/crosslane_tests.rs` (+1021); no RX 7900 XT 12 de 18 casos DPP16 falhavam na `main` (ex.: `row_shr:1` com `bound_ctrl` sob `0x55555555`: lane 2 devolvia `0x10010004`, RDNA2 dá `0x00010002`). | Não por hash; mesma família de **D-03** (máscara wave64 restaurada), hash diferente |
| `#231` | Shaders: test the VOP3 modifiers of `v_cvt_f16_f32` and `v_cvt_f32_f16`, and drop their unreachable arms | `emit/lower.rs` (+2/−19): remove os dois braços para `opsel == 0` que liam a fonte sem `abs`/`neg` e escreviam sem `clamp`/`omod` — eles **não são alcançáveis** porque `valu_op` entrega as duas conversões a `valu16` antes. Testes novos em `valu_tests.rs` (+95) rodam as formas VOP3 no adaptador de hardware e em WARP. Upstream: `fc0c736` (Marvisak/VIctory#2159). | Não |
| `#230` | GPU: typed buffer views off their host copy's elements read a copy of their own | `descriptor/host.rs` (+479) e `host.rs` (+47): uma view tipada de buffer do título que cai dentro de uma cópia host maior não pode ser expressa ali quando o offset não é múltiplo do tamanho do elemento — `rebase_srv` devolve `SrvError::Alignment`, o slot fica nulo e o shader **lê zero**. Os casos reais medidos (logs de 29/11, RX 7900 XT) são views `R32G32B32_FLOAT` de 40–50 elementos numa cópia de 182.452.224 bytes, 8 bytes depois de um elemento; a correção dá à view uma cópia própria (`own_copy_srv`). | Não |

## Pull requests mescladas (0)

Nenhum `merged_at` acima de `2026-11-26T04:15:00Z` (o `last_run` do repositório). A coleta REST de
`pulls?state=closed` paginou até `updated_at` cair abaixo dessa data.

## Cruzamento com o catálogo

- **Corrige D-xx?** **D-12** continua coberto apenas pelo `#183` (restaura `274f698`), que já está
  documentado em `2026-11-28/16` e **segue aberto**. Nenhuma das 9 PRs desta hora traz hash de conserto
  registrado no catálogo.
- **Divergência de hash a registrar:** o corpo do `#183` atribui a remoção do conserto ao publish
  `570a941`; o catálogo, na linha de prosa de D-12, atribui a reintrodução a `17de445`
  (`274f698` / `17de445`). As duas afirmações não foram reconciliadas nesta execução — **NÃO VERIFICADO**.
- **Área, sem hash:** `#232` é a família de **D-03** (máscara/EXEC em wave64) e `#230` é a família de
  **D-10** (`subresource_len`/stride em cópia host), sem os hashes do catálogo em nenhuma das duas.
- **Abre defeito novo?** O `#238` mexe em estruturação de fluxo de pixel shader — a área em que o próprio
  repositório já tem histórico de regressão (`D-07`, operações de quad rebaixadas por leitura de lane da
  wave inteira). O diff é aditivo (`discard_at`, `kill_exit`, `whole_quads`) e há 470 linhas de teste
  novo, mas **não foi medido** aqui se ele reintroduz D-07 em program que tenha `s_wqm` e descarte.

## Confiança

- **Verificado por API**: `compare` do cursor = `identical`; os 9 PRs acima de `#229`, com corpo, arquivos
  e estatísticas lidos; nenhuma PR mesclada na janela; o `#238` criado às `00:51:55Z` e atualizado às
  `01:10:12Z` (portanto o corpo pode ter mudado durante a coleta).
- **Verificado por leitura do corpo, não por diff linha a linha**: o detalhe dos 9 diffs vem do corpo e
  da lista de arquivos/estatísticas da API. Só `#238` teve o começo do diff citado no corpo transcrito.
- **NÃO VERIFICADO**: que os testes que os corpos citam (RX 7900 XT para `#232`/`#238`, hardware para
  `#231`) passam hoje — nenhuma build foi feita. Que o `#238` aplica exatamente o trecho de `77053a0`: a
  alegação é do autor, e o commit não foi comparado com o original. A divergência `570a941` × `17de445`
  do item acima.
- **Cobertura**: 0 commits, 9 PRs (todas acima do cursor), 0 merges.
