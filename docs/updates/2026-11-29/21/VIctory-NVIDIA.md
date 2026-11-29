# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 21:00

## Resumo

Um commit novo desde o `last_run` de `20:15Z` — `f72cec77`, `20:35:10Z` — e **19 PRs abertas** acima do
cursor `#3129`. Nenhum merge na janela. O commit é a reserva preventiva de espaço de endereço para o
título: 8 GiB guardados antes de qualquer outra reserva e devolvidos quando o `XMemVirtualAlloc` do heap
de 6,5 GB é recusado, com nova tentativa depois da devolução. A fila de commits **não** fecha: o
`compare` de `c7ad22ab` devolve `ahead_by` 1.260 e só 250 posições, das quais 163 seguem sem documento.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `f72cec77` | trustno1-coder | XMem: keep 8 GiB of the title's window spare at start, give it back if the 6.5 GB heap is refused | 2 arquivos, +121/−1. `crates/victory-hle/src/modules/xmem.rs` ganha `reserve_title_spare()`, chamada no começo de `main` sob `#[cfg(windows)]` em `apps/victory/src/main.rs`: reserva `VICTORY_TITLE_SPARE_MB` (8.192 por padrão, 0 desliga) com `VirtualAlloc2(MEM_RESERVE \| MEM_TOP_DOWN, PAGE_NOACCESS)` dentro de `MEM_ADDRESS_REQUIREMENTS` restrita a `address_range(0)` — o mesmo intervalo [4 GiB, 2^37) que o título usa —, guardada num `Mutex<usize>`. Em `XMemVirtualAlloc`, quando a alocação restrita falha (ou quando `VICTORY_TEST_REFUSE_MB` finge a falha, para teste), `release_title_spare()` libera a reserva e a alocação é tentada **de novo**; o log novo diz "no room at first in the title's window". O comentário do diff nomeia o sintoma medido: `XMemVirtualAlloc refused size=6538919936 ... os error 8` seguido do crash em `+0x1e6c284`, porque reservas feitas depois da nossa tomavam a janela. É reserva de espaço de endereço, não commit de memória. |

## Pull requests abertos (19)

Todas acima do cursor `#3129`, com corpo lido por API; nenhum patch foi baixado.

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3131` | gpu(host): close Win32 event handle in `Host::read_defrag_counters` | 1 arquivo, +7/−3, `RanoGames`. O `CreateEventW` de `read_defrag_counters` (`crates/victory-gpu/src/host.rs`) vazava um `HANDLE` de kernel a cada leitura quando a fence já estava completa. | Não por hash. Vazamento de handle. |
| `#3138` | World start: no 1.6 s stall (heap buffer views made while the title loads), plus DirectStorage, detiler and pipeline-crash ports | 15 arquivos, +2.797/−27, `duckey-dev`. Medido em RX 7900 XTX + 7800X3D, perfil Series X, abertura da prisão: adia a criação de views de buffer no heap para fora da carga do título e porta DirectStorage, detiler e consertos de crash de pipeline. | Não. |
| `#3140` | hle(files): signal `overlapped.hEvent` when `bounced_read` completes | 1 arquivo, +70/−9, `RanoGames`. Com `VICTORY_READ_BOUNCE=1` e `overlapped` não nulo, `bounced_read` usava um evento local: quem esperava pelo `hEvent` do título nunca era acordado. | Não. |
| `#3145` | hle(dstorage): clean up `WALLS_FILES` on `File` drop and fix `open_file` checks | 1 arquivo, +38/−4, `RanoGames`. `open_file` empilhava `(file as usize, kept)` em `WALLS_FILES` sem remover no `drop`, e as checagens de abertura estavam frouxas. | Não. |
| `#3148` | shader: exact float guard simplification (`VICTORY_FLOAT_GUARDS`) | 6 arquivos, +1.576/−11, `nidea1`. Passo novo de faixa de valor e liveness de sinal de zero em DXIL (`bitcode::zero_sign`), independente de host, ligado por padrão. | Não. |
| `#3154` | hle: validate null out pointers before allocating in dstorage and xgamesave | 2 arquivos, +63/−0, `RanoGames`. `out.is_null()` antes de alocar objetos, eventos Win32 ou lanes em `dstorage::create_status_array` e equivalentes: devolve `E_INVALIDARG` em vez de alocar e vazar. | Não. |
| `#3168` | Support explicit-LOD texture samples with offsets | 4 arquivos, +175/−3, `masteraapjes`, **draft**. `image_sample_l_o` falhava com `Unsupported { what: "image_sample_l_o" }` embora o decodificador já conhecesse a instrução. | Não. É recusa de tradução nomeada. |
| `#3210` | gpu(shader_cache): drop stale `VICTORY_SCALAR_SPLITS` from `KEYED` | 1 arquivo, +1/−2, `RanoGames`. Remove a entrada obsoleta de `KEYED`, que recompilava shaders quando um switch já não existia. Diz "Fixes #3189". | Não por hash. |
| `#3215` | victory play: a start below Medium integrity says why it cannot write, and the icacls fix (#706) | 2 arquivos, +82/−2, `kibagami-nc`. `victory play` morria em `Access is denied (os error 5)` ao criar `AppData\Local\victory\logs`; passa a dizer que a integridade do processo é menor que Medium e mostrar o `icacls`. | Não. |
| `#3219` | Docs: `+0x1dac734` and `+0x29defb1` came from incomplete game files (#790, #1250) | 1 arquivo, +17/−6, `kibagami-nc`. Duas entradas de `docs/crash-addresses.md` passam de "causa desconhecida" para o que os relatórios acharam: arquivos de jogo incompletos. | Não. Só documentação. |
| `#3225` | XG: every tail mip names its position, 3D tail mips are placed by it, element offsets count from the plane | 1 arquivo, +104/−10, `dyshay`. Em `crates/victory-hle/src/modules/xg.rs`: todo mip de tail passa a nomear `tail_position` (x em bits 0–10, y em 11–21), e os mips de tail 3D passam a ser colocados por ele; offsets de elemento contam a partir do plano. Diz "Fixes #3224". | Não por hash. Área idêntica à que o `TuxBox` fechou nesta mesma hora (`55274872`). |
| `#3229` | F3: a second panel, translucent bars over the picture | 9 arquivos, +3.576/−19, `M4gnif1cus`. O F3 passa a ciclar contador de FPS → painel atual → segundo painel → contador. | Não. |
| `#3235` | gpu(panel): retire old `Buffer`s on format/scale change instead of `mem::forget` | 1 arquivo, +1/−1.095, `RanoGames`. `Panel::draw`, `Notice::draw` e o caminho do conselheiro F2 usavam `std::mem::forget` nos buffers: vazamento permanente de recurso GPU/COM a cada mudança de formato ou escala. | Não. |
| `#3242` | xmem: large reservations are said before the host is asked, not only after | 1 arquivo, +20/−0, `vanatorr`. `VirtualAlloc2` de um range grande pode demorar e todas as linhas em volta só aparecem depois: um run que para dentro da chamada não deixa sinal de qual reserva era. | Não. Só diagnóstico. |
| `#3245` | DirectStorage: a zlib request that fails is tried again, the last time past the file cache | 1 arquivo, +121/−2, `ve3xone`. Falha de inflate (`0x8007000d`) passa a ser tentada de novo antes de avisar o título. Diz mitigar `#1272`, com a causa raiz ainda aberta. | Não. |
| `#3248` | F1: a frame generation choice made with DLSS off is kept, and the game says why it is off (#1810) | 2 arquivos, +92/−4, `hussainmussa`. FSR 3 com geração de quadros em 3× voltava a OFF a cada reinício numa GTX 1660 SUPER; a escolha passa a ser mantida e o menu diz por que está desligada. | Não por hash. |
| `#3257` | fix: keep XOR textures on CPU detiling | 2 arquivos, +21/−7, `igorevv`. Layouts com XOR configurado entravam no detiler de GPU sem as tabelas de cálculo de endereço; passam a ficar no caminho de CPU. | Não. |
| `#3258` | Keep tiled mip levels opt-in on 8 GB cards | 5 arquivos, +45/−20, `Armi1014`. Mantém o caminho de níveis retidos como padrão e deixa os níveis tiled atrás de `VICTORY_LEVELS_ON_DEMAND=1` em placas de 8 GB. Diz "Refs #2658". | Não. |
| `#3263` | Fix BC7 reference oracle dictionary index ordering | 1 arquivo, +29/−3, `edge2labs`. Sincroniza o oráculo BC7 com o decodificador de produção depois de `f9de61c5`: a referência ainda pulava a palavra imediatamente após o índice. | Não por hash, mas o corpo nomeia o commit de produção que a referência precisa seguir. |

## Pull requests mesclados (0)

Nenhum PR com `merged_at > 2026-11-29T20:15:00Z`. A paginação de `pulls?state=closed&sort=updated`
para na primeira página cujo `updated_at` mais antigo cai abaixo do cursor, e não houve merge na janela.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não avaliável por hash: o repositório **não tem seção** em `catalogo/defeitos.csv`
  (as 13 seções são dos outros repositórios). Nenhum hash foi comparado.
- **Abre defeito novo?** Nada verificado. O commit novo é aditivo (reserva e devolução de espaço de
  endereço) e tem caminho de teste (`VICTORY_TEST_REFUSE_MB`); o risco que ele introduz é o inverso do
  que conserta — 8 GiB de *espaço de endereço* ficam indisponíveis para o resto do processo enquanto a
  reserva existir, e o diff só a devolve no caminho de falha do `XMemVirtualAlloc`.

## Confiança

Verificado: a faixa de patch inteira de `f72cec77` por `repos/.../commits/f72cec77` (2 arquivos), o
`compare` de `c7ad22ab...main` (`status` `ahead`, `ahead_by` 1.260, 250 posições no JSON, head
`f72cec77`) e as 19 PRs abertas por `repos/.../pulls/<n>` (título, corpo, tamanho, `draft`, ramo).

Não verificado: execução do jogo — a recusa de 6,5 GB e o crash em `+0x1e6c284` são os que o comentário
do commit declara, não uma reprodução desta execução. **A fila não fecha:** 163 das 250 posições
devolvidas pelo `compare` (o lote de combinação de *waves* de `02:48Z` a `05:29Z`) continuam sem
documento, e ~998 commits do `ahead_by` não vêm na resposta da API; o cursor de commits fica **parado**
em `c7ad22ab` e só o que é posterior a `f889bb07` foi documentado. O `last_pr_number` avança para `3263`.
