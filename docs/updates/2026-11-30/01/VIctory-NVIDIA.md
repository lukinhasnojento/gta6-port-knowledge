# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-30 01:00

## Resumo

Sem commit novo: head segue em `41adb551`, último push `2026-11-29T22:54:50Z`. O `compare` de `ae92a8cc`
devolve `ahead_by: 1.281`, mas **só 57 desses commits estão na linha principal** — os outros ~1.224
entraram por merge de ramos de wave. Esta execução paga dívida: documenta os **40 primeiros commits da
linha principal depois do cursor** (`69c7746d` a `cec481f4`, autores de `03:39Z` a `19:36Z` de 29/11) e
move o cursor para `cec481f4`. Restam **17 commits de linha principal** sem documento. Nenhuma PR foi
mesclada na janela; **20 PRs abriram acima do cursor `#3500`**, 15 delas depois de `00:16Z`.

**Correção de medida em relação à execução anterior:** o estado dizia "218 commits sem documento" e
"538 na linha principal". Medido agora com clone local de `41adb551`: `git rev-list --first-parent
ae92a8cc..41adb551` = **57**; `--reverse` sem first-parent = 1.281. O número 218 não se reproduz por
nenhum dos dois caminhos e fica registrado como erro de contagem anterior, não como dívida real.

## Commits novos (40)

**Não são da janela desta hora.** São a faixa de dívida herdada: o cursor estava em `ae92a8cc` desde a
execução de `00:00`. Cada linha foi lida pelo **diff do commit contra seu primeiro pai** (`git diff <sha>^1
<sha>`, clone bare de `41adb551` em `%TEMP%\opencode\nvidia.git`), não pela mensagem. Commits 1–40 da
cadeia `--first-parent --reverse`; horários em UTC.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `69c7746d` | trustno1-coder | Merge branch `wave-1` into combined (`03:39:14Z`) | Merge da `wave-1` (**216 commits** de ramo): 99 arquivos, +16.977/−1.504. `bcpack.rs` +2697/−693 (decodificador BCPack), `emit/oracle_tests.rs` +2214 (novo, fuzzing diferencial contra interpretador RDNA2), `gameinput/generic.rs` +1164 (novo), `host/membench.rs` +899 (novo), `host.rs` +600/−67, `shadow.rs` +584/−46. Novos ainda: `host/lazy.rs`, `port_cbv.rs`, `start_notice.rs`, `streamline/probe{,/combined,/fg,/io}.rs`, `emit/branch_state.rs`, `audio/output.rs`. |
| `49cec75b` | trustno1-coder | Merge branch `wave-2` into combined (`03:46:40Z`) | Merge da `wave-2` (**174 commits**): 99 arquivos, +20.197/−1.092. `loader/heap_sites.rs` +2882 (novo: sítios de heap do título), `pipeline/host.rs` +1388/−6, `heap_hooks.rs` +1270 (novo), `heap_sites/frame_users.rs` +1111, `descriptor/slots.rs` +1028 (novo), `texback.rs` +782/−62, `list.rs` +760/−15. Novos: `AGENTS.md`, `Get-D3D12.cmd`, `loader/descriptor_sites.rs`, `gameinput/stadia.rs`, `scripts/get-mfg-unlocker.sh`. |
| `1a1edece` | trustno1-coder | shader: `#479`'s scalar-split widen calls take `#1006`'s `WidenMode` (`03:47:40Z`) | 2 arquivos, +3/−3. `emit/mod.rs` e `oracle_tests.rs`: a chamada `widen(..., false, wide_on)` (o `bool` posicional antigo) vira `WidenMode::All` — `false` significava `All` no enum novo. Resolução de conflito entre dois PRs. |
| `5236744d` | trustno1-coder | ahead: `#884`'s test module renamed `card_tests` beside `#502`'s tests (`03:47:40Z`) | 1 arquivo, +1/−1: `crates/victory-gpu/src/ahead.rs` — `mod tests` → `mod card_tests`, para não colidir com o módulo de testes do `#502`. |
| `4e109ff5` | trustno1-coder | host: `Deferred::clear` (`#347`) gives `#884`'s pooled UAV scratch back (`03:47:59Z`) | `host.rs` +5: `Deferred::clear` passa a drenar `retired_uavs` e `between_uavs` para `uav_pool::retire_uavs`, como o `Drop` já fazia; antes os buffers de scratch do dispositivo ficavam presos no pool. |
| `c777d871` | trustno1-coder | Merge branch `wave-3` into combined (`03:52:33Z`) | Merge da `wave-3` (**170 commits**): 91 arquivos, +8.943/−869. `scripts/bench.ps1` +974 (novo), `host.rs` +585/−194, `apps/victory/src/run.rs` +336/−6, `xmem.rs` +281/−45, `streamline/fsr.rs` +277/−23, `fidelityfx/pc.rs` +286 (novo). Novos: `apps/victory/src/heap_budget.rs` (+248, os dois orçamentos de memória do título a 3840×2160, `VICTORY_RT_HEAP_MB`), `host/gaps.rs`, `host/pacing.rs`, `fsr/camera.rs`, `gameinput/menu_pad.rs`, `docs/crash-addresses.md`. |
| `91475d45` | trustno1-coder | Merge branch `wave-5` (`04:05:05Z`) | Merge da `wave-5` (**194 commits**): 72 arquivos, +10.745/−716. `host.rs` +734/−120, `shadow.rs` +781/−40, `pipeline/make.rs` +713/−42, `compilemem.rs` +543 (novo), `cardmeter.rs` +413 (novo), `pipeline/loose_trace.rs` +377, `facewatch.rs` +358. Novos: `fetchmem.rs`, `hot.rs`, `land/reads.rs`, `memguard.rs`, `memprobe.rs`, `pipeline/refused.rs`, `procmem.rs`, `emit/lower/memory.rs`. |
| `3650fcda` | trustno1-coder | descriptor: `#704`'s `release_dynamic_batch` passes `#1627`'s `retire_resources` on (`04:05:28Z`) | `descriptor.rs` +9/−8: `release_dynamic_batch(ranges)` ganha o parâmetro `retire_resources: bool` e o repassa a `host.release_batch(...)`; o teste passa `true`. Acompanha a mudança de assinatura do `#1627`. |
| `04c0a9be` | trustno1-coder | Merge branch `wave-6` (`04:16:50Z`) | Merge da `wave-6` (**193 commits**): 90 arquivos, +11.758/−2.482. `emit/lower.rs` +201/−1624 (extração para submódulos), `host.rs` +1435/−108, `emit/lower/tests.rs` +1143 (novo), `draw.rs` +665/−56, `alias_rt.rs` +658/−2, `emit/descriptor_data.rs` +557 (novo). `apps/victory/build.rs` +24/−6 e `bindings.ini` +2: `/EXPORT:`/`/DELAYLOAD:` também num linker GNU via arquivo de definição, senão o diretório de export fica vazio e o Windows 10 recusa o jogo antes do primeiro frame. |
| `08973436` | trustno1-coder | host: `Deferred::clear` also resets `#1848`'s constants and `#1775`'s `batch_writes` (`04:17:13Z`) | `host.rs` +2: `self.constants.clear(); self.batch_writes = None;` — o `clear` que já devolvia UAVs deixa de deixar constantes e ranges de batch velhos atravessarem o reset. |
| `f604c6ff` | trustno1-coder | shadow: `#1756`'s late window card side keeps its staging as `#1823`'s `CardCpu::Shared` (`04:19:58Z`) | `shadow.rs` +1/−1: `staging: old.buffer.clone()` → `staging: CardCpu::Shared(old.buffer.clone())`, alinhando a janela tardia ao tipo compartilhado introduzido pelo `#1823`. |
| `c430f1ec` | trustno1-coder | indirect: `#728`'s WARP budget tests pass `#1776`'s new wait argument to `batch::record` (`04:22:12Z`) | `indirect.rs` +2/−2: os dois `batch::record(...)` dos testes de orçamento WARP passam a levar o argumento `true` que o `#1776` acrescentou (espera antes do record). |
| `edfbe806` | trustno1-coder | ahead: `#1725`'s test module renamed `retry_tests` beside `#502`'s tests (`04:29:42Z`) | `ahead.rs` +1/−1: `mod tests` → `mod retry_tests`. Resolução de nome duplicado. |
| `6f5e4e10` | trustno1-coder | compose: one `Composer::format`, which `#1709` and `#1837` both added (`04:29:43Z`) | `compose.rs` −5: remove a segunda definição de `Composer::format` que os dois PRs acrescentaram (só apaga o duplicado). |
| `cab11cbd` | trustno1-coder | draw: `#1789`'s write-set walk reads `#1204`'s `RootViewBinding` slots (`04:36:02Z`) | `draw.rs` +2/−2: o walk de write-set passa a desestruturar `RootViewBinding { slot, .. }` e a comparar `b.slot` (o tipo virou struct no `#1204`; antes era tupla). |
| `dcb413f6` | trustno1-coder | descriptor: test's `release_dynamic` passes `#1627`'s `retire_resources` (`04:36:03Z`) | `descriptor.rs` +1/−1: `release_dynamic(addr1, id1, keep1, 3)` → `(..., 3, true)` no teste. |
| `562e7397` | trustno1-coder | pipeline: `#506`'s loose compute passes no `#1681` loose trace to `hand_out` (`04:36:03Z`) | `pipeline.rs` +2: sob `#[cfg(windows)]`, o argumento de trace vira `None` — o pipeline de compute solto não entrega trace que o `#1681` passou a esperar. |
| `b84622f9` | trustno1-coder | shadow: `#1756`'s idle sweep counts references of `#1823`'s shared `CardCpu` only (`04:36:03Z`) | `shadow.rs` +1/−1: a condição de referência única passa a testar `c.staging.shared().is_none_or(|b| crate::host::references(b) == 1)` em vez de `references(&c.staging) == 1`. |
| `9f0d29c0` | trustno1-coder | shadow: `#1705`'s census runs in diagnostics builds only (`04:36:03Z`) | `shadow.rs` +1: `#[cfg(feature = "diagnostics")]` no censo de memória (as funções que ele chama já eram só de diagnostics/testes). |
| `5624d66b` | trustno1-coder | streamline: `#527`'s probes pass wave 6's `mfg_loaded` and fill `#1106`'s `Noted` pose and scale (`04:36:25Z`) | 2 arquivos, +4/−4: `probe.rs`/`probe/fg.rs` — `load_and_init(&asked, false)` ganha o terceiro argumento `mfg_loaded()`, e as duas construções de `Noted` ganham `view_space_to_meters: 1.0, pose: None`. |
| `c5639bdb` | trustno1-coder | pipeline/host tests: `#1839`'s `empty_root` returns the `Arc` blob… (`04:36:32Z`) | `pipeline/host.rs` +4/−2: `empty_root` devolve `Arc<[u8]>` em vez de `Vec<u8>`; os shaders sintéticos preenchem `writes`/`mirror`; `state.tables_done()` vira `tables_done(true)`. |
| `263815fd` | trustno1-coder | card_steps: `#1137`'s read spans take `#1757`'s forwarded reads too (`04:37:27Z`) | `host/card_steps.rs` +1/−1: `let reads` → `let mut reads`, porque o caminho de leituras encaminhadas do `#1757` agora estende o vetor. |
| `a347c633` | trustno1-coder | known: `#1268`'s recipes ignore `#1651`'s `walk_pipelines` result (`04:39:12Z`) | `pipeline/known.rs` +2/−1: `let _ = walk_pipelines(dir, …)` com o comentário "a failed read leaves the entries read before it" — o erro de leitura de cache deixa de ser propagado, e o que foi lido até ali vale. |
| `1d5e66a8` | trustno1-coder | Merge branch `wave-4` into combined (`05:29:11Z`) | Merge da `wave-4`, **o maior**: 160 arquivos, +39.294/−3.804, **303 commits**. Novos: `victory-shader/src/fold.rs` +1695 (folding wave64), `emit/lower/analysis.rs` +1250, `docs/unified-memory-audit.md` +1177, `core/src/pad.rs`, `formats/src/gfx.rs`, `game/src/prompts/{,font.rs,hook.rs}`, `gpu/host/{bus,frame_log,recycle}.rs`, `pairmiss.rs`, `rangelock.rs`. Modificados: `lower.rs` +236/−1435, `gameinput.rs` +1384/−44, `host.rs` +1184/−196, `dstorage.rs` +971/−362. |
| `4aef7607` | trustno1-coder | Merge PR `#1892` (openragee): a mods folder (`05:29:36Z`) | 2 arquivos, +30: `main.rs` +5 e `play.rs` +25 — toda DLL em `%LOCALAPPDATA%\victory\mods` é carregada antes de o título rodar, no caminho do `play` e também no de um script que rode o título direto. |
| `cb696070` | trustno1-coder | Combine fix-ups: controller prompts, F1 descriptions, merge and test repairs (`08:13:53Z`) | 28 arquivos, +521/−102. `host/menu.rs` +338/−11 (itens de F1: `VICTORY_ADAPTER`, lista de adaptadores via factory própria, textos `ABOUT_SAVE_RESTART`/`ABOUT_SAVE_NEXT`/`ABOUT_RESET`), `descriptor.rs` +9/−5, `descriptor/host.rs` +6/−4, `shadow.rs` +9/−4, `list.rs` −22. Comentários registram três switches religados e desligados de novo ("Off again (2026-11-28) while foliage flickers in play"). |
| `a1fe8350` | trustno1-coder | Revert "Merge remote-tracking branch `pr/479` into wave-1" (`08:13:53Z`) | **Reversão**: 15 arquivos, +28/−3832. Apaga `host/membench.rs` (−899), `emit/branch_state.rs` (−178), `emit/lower.rs` −148, `host.rs` −125, `list.rs` −34, `residency.rs` −11. É o `pr/479` saindo da `wave-1` depois do merge. |
| `4d98ca87` | trustno1-coder | Merge the fork's main (README update) into the combine (`08:16:43Z`) | Merge de 2 pais **com diff vazio contra o primeiro pai** (0 arquivos): o conteúdo do README já estava na árvore. Registrado por completude do `--first-parent`. |
| `829188e9` | trustno1-coder | Controller prompts: no key or mouse window message reaches the title in gamepad mode (`08:26:13Z`) | 2 arquivos, +16/−2: `gameinput.rs` +2/−2 e `lifecycle.rs` +14, com `fn keys_or_mouse(message: u32) -> bool` e `#[cfg(windows)]` sobre a chamada padrão da janela. Em `CONTROLS GAMEPAD` (ou `AUTO` sem teclado/mouse) o título deixa de receber mensagem de tecla, caractere ou mouse — ele tomava isso como "há teclado em uso" e mostrava prompts de tecla. |
| `33e9fed2` | trustno1-coder | Native output: size the UI pool for 2560×1440 UI targets at every output size (`#2055`) (`14:38:21Z`) | `native_1440p.rs` +4/−2: os alvos de UI ficam em 2560×1440 em qualquer tamanho de saída; dimensionados para uma saída mais larga (3440×1440: 12,25 MiB a mais), sobrava mais de `0x1FFFFF` e **todo start parava no assert** (`int3` em `0x247AF2D`). |
| `5c262d7b` | trustno1-coder | Shaders: wave64 folding is off unless `VICTORY_WAVE_FOLDED=1` (`14:38:21Z`) | `fold.rs` +5/−3: o padrão do folding wave64 vira desligado, atrás da variável. |
| `1b4b6cd4` | trustno1-coder | GPU memory: restore idle list trimming, scratch release at landing and fetch buffer shrinking (stops tree flashing) (`15:30:37Z`) | 9 arquivos, +1184/−15 — **religa o que a reversão `a1fe8350` tinha tirado**: `membench.rs` volta com +899, `host.rs` +125 (`idle_reclaim()`, `scratch_at_landing()`, `spare_what_fits`), `list.rs` +34, `resize_fetch` em `texture.rs`, `docs/shader-memory-validation.md` +102 (novo). |
| `3222c1eb` | trustno1-coder | Prompts follow the F1 settings only: Xbox pictures by default, keys only with `CONTROLS=KEYBOARD` or `MOUSE AND KEYBOARD` (`15:30:37Z`) | `run.rs` +33, `README.md` +4/−4: `keyboard_selected()`/`keyboard_selected_by(controls, mnk)` decidem o conjunto de prompts só pela configuração; havia detecção implícita e quem jogava no controle via teclas. Testes em `prompt_choice_tests`. |
| `4ffb47bb` | trustno1-coder | Render targets: aliasing off by default and depth twins made at once (block artifacts) (`17:42:22Z`) | `alias_rt.rs` +3/−3 e `resource.rs` +13: `lazy_twins()` passa a ser `false` por padrão — o gêmeo de depth feito tarde começava de conteúdo velho e produzia artefato de bloco; feito na primeira pergunta, nenhuma sincronização para o gêmeo é pulada. |
| `b214e008` | trustno1-coder | Descriptor slots: the plain next-fit scan is the default again (`17:42:22Z`) | `descriptor/slots.rs` +75: `plain()` volta a ser o padrão e ganha `plain_alloc`/`plain_release` ao lado do caminho novo; a mudança de alocador do commit anterior em `slots.rs` fica atrás do switch. |
| `d7c2d8a7` | trustno1-coder | Descriptor heap: 393.216 dynamic slots on a capped host (draws dropped as an area streams in) (`18:14:07Z`) | `descriptor/host.rs` +12/−5: `PORTABLE_DYNAMIC_DEFAULT = DYNAMIC + (DYNAMIC >> 1)` — num host com heap limitado, o orçamento de slots dinâmicos sai de 262.144 para **393.216**, porque os draws caíam quando uma área entrava em streaming. |
| `1082df39` | trustno1-coder | Input: pad readings recorded to a file and replayed from one, for unattended test runs (`18:14:07Z`) | `gameinput.rs` +131: módulo `padtape` com `Record`/`Replay`, `START: OnceLock<Instant>`, `line(text) -> Option<(u64, usize, Option<PadState>)>`, leitura no máximo 4×/s. Grava e reproduz leituras de controle para teste sem operador. |
| `f889bb07` | trustno1-coder | Merge main (spam workflow) into the v2026.11.29.02 hotfix (`18:17:08Z`) | Merge de 1 commit: `.github/workflows/spam.yml` +32/−2. Regras novas de link: `HOSTS` (Dropbox, Mediafire, mega, gofile, pixeldrain, Drive, 1drv, wetransfer, catbox, transfer.sh, bit.ly…), `PROGRAM` (`.exe`, `.dll`, `.bat`, `.ps1`, `.vbs`, `.jar`, `.iso`…), `ARCHIVE` (`.zip`, `.7z`…), `TOOLISH` (`fix|patch|tool|unlock|crack|loader|setup|installer`), e `RELEASES_OK` limitando releases permitidos aos repositórios que o próprio fork busca. |
| `05d1c564` | trustno1-coder | Shaders: a wave64 compute program is folded before the wave-wide and approximate forms (`19:30:12Z`) | `emit/mod.rs` +33 e `fold.rs` +8: `last_resort()` — folding entra **antes** das formas que custam barreira de grupo e das aproximadas, só para o programa que nenhuma outra forma aceita. Motivo no comentário: três programas de compute em `v2026.11.29.02` ficavam sem tradução, o cache de shader ficava vazio e a folhagem piscava. |
| `cec481f4` | trustno1-coder | F1 menu: SAVE AND CLOSE GAME, and the two save rows at the bottom of the list (`19:36:40Z`) | `host/menu.rs` +45/−16, `README.md` +2/−1: `ACTIONS` passa a 9 itens, com `CLOSE=5`, `SAVE_QUIT=6`, `SAVE_RESTART=7`, `SAVE_NEXT=8`; item novo `ABOUT_SAVE_QUIT`; o processo é encerrado na hora, como o restart o encerra. |

## Pull requests abertas (20 acima do cursor `#3500`; 15 na hora)

| # | Autor | Título | Proposta (corpo/arquivos) |
|---|---|---|---|
| `#3565` | Monard2033 | Perf: retire in batches per thread, and skip decoding declared constant buffers | `01:08:03Z`. Aposentadoria dos recursos de slots de descritor em lotes de `RETIRE_BATCH` (256) por thread, publicados no `bury()`; antes era um lock por objeto e 15% do tempo de tradução de lista. 3 arquivos, +49/−9. |
| `#3561` | edge2labs | GPU allocation latency, memory queries and descriptor allocation optimizations | `01:02:51Z`. 7 commits rebaseados em `41adb551`: latência de alocação de staging −99,39%, tempo acumulado −90,17%, queries de memória mapeada −91,17%, seleção de pool −80,72%, alocação de descritor −26,97%; conserta três testes BC7. 7 arquivos, +1114/−95. |
| `#3560` | Gauss999 | ci: fix workspace clippy `-D warnings` failures across default and diagnostics builds | `01:02:43Z`. Conserta os erros de clippy já existentes em `41adb551` nos dois builds (braço `b'%'` inalcançável em `host/font.rs`, `items-after-test-module`, etc.). 23 arquivos, +61/−42. |
| `#3553` | paales | Soft views: DirectStorage reads into memory the title mapped write through the section's view | `00:53:59Z`. Com `VICTORY_SOFT_VIEWS=1`, uma requisição de DirectStorage com destino em memória abria o destino via `kernel_writing` **antes** de o kernel escrever, materializando as soft views como mapeamento do host (custo de map+unmap). 2 arquivos, +89/−9. |
| `#3551` | ghptc | gpu: requeue remapped textures after their table grace period | `00:51:54Z`. Um draw pode ler textura posicionada por tabela e depois pelo índice do shader; se as páginas mudam, tirar o slot da seleção de remap deixava o draw por índice lendo texels velhos. Mantém o slot na fila com a carência de tabela de 8 quadros. 1 arquivo, +19/−10. |
| `#3535` | PavelKhabusov | docs/linux-proton: the NVIDIA cache file stops being indexed past 4 GiB | `00:36:58Z`. Documenta que, com `__GL_SHADER_DISK_CACHE_SKIP_CLEANUP=1`, o cache do driver passa de 4 GiB e o `.toc` para de ser atualizado — todo pipeline novo é anexado e nunca achado. Receita de três linhas. 1 arquivo, +43. |
| `#3533` | ALENCARTE | gpu: make the soft-budget idle time configurable | `00:36:09Z`. `VICTORY_TEXTURE_SOFT_IDLE_MS` define por quanto tempo a cópia host de uma textura pode ficar ociosa antes de o orçamento soft (`VICTORY_TEXTURE_SOFT_MB`) soltá-la; padrão 5 s. 1 arquivo, +17/−2. |
| `#3531` | mrDeShock | fix(gpu): clear last-use stamp when releasing streamed-out textures | `00:34:19Z`. `let_go_idle()` zera `host.wanted` e solta a cópia, mas deixava `host.used` — o carimbo velho fazia a textura ser considerada de novo. 1 arquivo, +1. |
| `#3530` | wrq2007 | ci: fix default and diagnostics Clippy failures | `00:32:57Z`. Segundo conserto de clippy, 27 arquivos, +370/−369: gate de `unwind_copy` pela feature, imports mortos, braços de glifo duplicados, entradas obsoletas de switch de cache, e a correção do oráculo BC7 (índice do pixel 0 vem do word de largura). |
| `#3524` | Maverick0351a | formats, texback, host: GF(2) XOR tiling, dedup de texbacks em voo, fills tardios no split send | `00:26:52Z`. `texture.rs` +103/−19: `xor_offset` como mapa linear sobre GF(2), runs de coluna pré-computados por subrecurso; `host.rs` +86/−15; `texback.rs` +15/−2; `card_steps.rs` +4/−2. 4 arquivos, +208/−38. |
| `#3523` | lexical-scope | Guards: a waiter tries the guards' lock again a while before it sleeps (`VICTORY_GUARD_SPIN=<us>`, off) | `00:26:35Z`. O lock dos guards é pego com `try_lock` e quem acha ocupado dorme; com o switch tenta de novo por até 1000 µs. Medição citada: lock preso ~11 µs, ~1.160 vezes por quadro. 1 arquivo, +40/−1. |
| `#3520` | chosenundeadsz | AMD FSR files: the PC upscaler is fetched too, and `scripts/get-amd-fsr.sh` works under Wine/Proton | `00:25:11Z`. `victory get-fsr` não baixava `amd_fidelityfx_upscaler_dx12.dll` (SDK v2.4.0, SHA-256 conferido); e o fetcher roda PowerShell, que um prefixo Proton não tem — entra um `.sh` de 69 linhas. 5 arquivos, +114/−12. |
| `#3519` | chosenundeadsz | Frame generation: FSR 3 without DLSS through the PC FidelityFX upscaler | `00:25:07Z`. Fecha #1153: FSR 3 exige um upscaler host na frente e só o DLSS servia, então em PC sem arquivos da NVIDIA o FSR 3 escolhido no F1 ficava desligado; passa a usar o caminho `VICTORY_PC_FSR=1` como o FSR 4. 4 arquivos, +63/−13. |
| `#3514` | danielibabet | gpu: fila maior por padrão (−75% de locks no TextureQueue) + min-heap opt-in | `00:19:21Z`. `VICTORY_QUEUE_BATCH_MAX` de 64 para 256 e `VICTORY_QUEUE_HEAP=1` para `due_and_census`. Cita `docs/findings.md`: espera do lock de 226–278 ms por janela de 5 s, 34.000–78.591 aquisições por janela. 1 arquivo, +186/−12. |
| `#3513` | autogenes-sudo | Cores: `VICTORY_SPLIT_CCD`, o título num CCD e a camada no outro | `00:18:14Z`. Em Ryzen de dois CCDs iguais (≥6 núcleos cada, sem V-Cache), uma thread `victory-ccd` reaplica `SetThreadSelectedCpuSets` a cada segundo por nome de thread. 1 arquivo, +187. |
| `#3509` | erickgarciasoftensistemas-commits | Dev/seriesx memory | `00:13:39Z`. **Corpo é o template vazio.** Dos arquivos: `allocation_census.rs` novo (+82), `copystat.rs` +83/−16, `host.rs` +25/−2, `alias_rt.rs` +3/−3. 16 arquivos, +986/−115. |
| `#3508` | Aseoriy | Diagnostics for finding what paces a frame: causal profiling switches, a capture trigger, a multi-lane stress harness | **Draft**, `00:12:01Z`. `VICTORY_SLOW_SUBMIT` (120 µs por submissão) e `VICTORY_SLOW_LISTS` (80 µs por gravação), com `VICTORY_SLOW_US`; usados com `VICTORY_AB` dizem qual estágio dita o ritmo do quadro. `shadow.rs` +161, `capture.rs` +10, `list/thin.rs` +5. |
| `#3503` | Rulemore | victory-gpu/hle: ReBAR opt-in, VRAM LRU, `SEC_COMMIT` L0, skip de `skin_hair` em RT e correções de vazamento | `00:08:13Z`. Modos **strictly opt-in**, com correções de vazamento de VRAM, L0 compartilhado e RAM host; `inplace.rs` +278/−8, `descriptor.rs` +43. 16 arquivos, +2247/−249. |
| `#3502` | Rulemore | victory-gpu: elimina o engasgo de 60 ms do sweep de `let_go_idle`, caminhos quentes lock-free, contenção de gravação | `00:08:10Z`. `host.rs` +166/−61, `draw.rs` +81/−45, `descriptor/host.rs` +53/−7. 17 arquivos, +1292/−336. |
| `#3501` | Rulemore | victory-shader: GVN+LICM em RO-SRV/`SLOT_STRIDES`, dedup de `SLOT_SAMPLED`, `PORT_CBV` sem branch, codegen Wave32/BFE/RCP | `00:08:07Z`. Só `crates/victory-shader/`: `bitcode/opt.rs` +300/−36, `lower.rs` +396/−138, `bitcode.rs` +121/−13. 9 arquivos, +977/−209. |

As cinco últimas (`#3501`–`#3503`, `#3508`, `#3509`) foram criadas entre `00:08:07Z` e `00:13:39Z`, **antes**
do corte da coleta anterior, e não aparecem no documento de `00:00` — a página de 100 do `pulls?state=open`
daquela execução parou em `#3500`. Registradas aqui como pendência da hora anterior, não desta.

## Pull requests mescladas (0)

Nenhum `merged_at` acima de `2026-11-30T00:16:00Z`. As 32 PRs que fecharam em `08:16:53Z`–`08:16:55Z` de
29/11 continuam fora de qualquer janela desta rotina.

## Cruzamento com o catálogo

- **O catálogo não tem entrada para este repositório.** `catalogo/defeitos.csv` cobre 13 repositórios e
  `trustno1-coder/VIctory-NVIDIA` não é um deles, então **critério 1 não é avaliável** aqui por hash.
- **Família, sem hash:** `#3513`/`#3502`/`#3503` tocam slots dinâmicos, sweep ocioso e residência de
  VRAM, que é a família de **D-01**/**D-02** do catálogo de `Marvisak/VIctory` (o fork de que este
  deriva). Nenhum hash do catálogo aparece em nenhum dos 40 commits ou das 20 PRs.
- **Abre defeito novo?** Não avaliável nesta execução: 40 commits de dívida foram lidos pelo diff contra o
  primeiro pai, mas os ~1.224 commits internos das seis waves **não** foram documentados um a um — o que
  se afirma sobre elas é o que o merge trouxe, não o que cada commit interno fez.

## Confiança

- **Verificado por `git`, não por API**: clone bare de `41adb551` em `%TEMP%\opencode\nvidia.git`;
  `rev-list --first-parent --reverse ae92a8cc..41adb551` = **57**; `rev-list --count` = **1.281**; os 40
  commits acima são os 40 primeiros dessa cadeia na ordem, e o 40º é `cec481f4`; sobra **17**. Cada linha
  da tabela vem de `git diff <sha>^1 <sha>` (numstat + patch), e os merges, de `git rev-list --count
  <sha>^1..<sha>^2` (216, 174, 170, 194, 193, 303, 1, 1, 0).
- **Verificado por API**: as 20 PRs abertas acima de `#3500` (corpo, arquivos, estatísticas, `created_at`);
  zero `merged_at` na janela; o head e o `pushed_at` por `repos/`.
- **NÃO VERIFICADO**: os testes e as medições que as PRs citam (nenhuma build rodada aqui); o conteúdo
  interno dos 1.224 commits das waves (documentados só pelo diff do merge); e a qualidade do `#3509`, cujo
  corpo é o template vazio e cujo título ("Dev/seriesx memory") não descreve a mudança.
- **Divergência registrada**: a execução de `00:00` afirmou "218 commits sem documento" e "538 na linha
  principal". As duas contas não se reproduzem (`57` e `1.281`); a diferença está anotada no topo e no
  `state/last-run.md`, e o cursor agora é `cec481f4`, não o head.
- **Cobertura**: 40 commits documentados de 57 na linha principal, 20 PRs lidas, 0 merges.
