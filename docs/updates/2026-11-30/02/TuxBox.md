# brcly/TuxBox — atualização de 2026-11-30 02:00

## Resumo

Zero commits e zero merges desde `f482572a` (`identical`). Sete PRs abertas acima do cursor `#555`,
cinco delas criadas nesta janela. Duas são consertos com medição antes/depois dentro do corpo: `#563`
fecha a lacuna do bitmap de escrita de heap para stores por descritor de tabela, e `#562` explica e
conserta a falha real do teste `package_progress_writes_the_full_32_byte_layout` (padding implícito).
As outras são desempenho de tradução e um conserto de teste Python.

## Commits novos (0)

Nenhum. `compare` de `f482572a` com o `head` devolveu `status=identical`, `ahead_by=0`. O último
empurrão do repositório é de `2026-11-29T23:01:11Z`.

## Pull requests abertas (7)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#557` | acphal: room for SHAPE contexts on top of a title's non-cached heap, so ProjectScarlett starts | Refs `#554`/`#556`. Desde `#527` o título pede um heap APU não-cacheado de `0x226e00`, toma 350 contextos XMA (`0x5780`) e um bloco de `0x222e00` alinhado a `0x800`; o `ApuAlloc` é recusado por `0x1800` e o título limpa o bloco nulo que recebeu. A PR soma o 1 MiB do heap padrão por cima do tamanho declarado pelo título (a primeira versão arredondava para 64 KiB e falhava quando o tamanho já era múltiplo). Testes: unitário com essas chamadas, `check --no-gpu` (10 passam), check completo em RTX 5090 (`200 pass, 0 fail`) e AMD iGPU (`199 pass, 0 fail`); o autor diz que com a versão de arredondamento o jogo passou do arranque e rodou 40 min em telas de carregamento. **Não sabe** onde o console guarda os contextos. | Não — `#527` é regressão de arranque sem entrada no catálogo |
| `#558` | xshader: skip uniform scalar arithmetic and bitcounts in scc_from_mask | Separada de `#523` a pedido da revisão. `hlsl::driver::abi::scc_from_mask` deixa de tratar `s_add_*`, `s_sub_*`, `s_min_*`, `s_max_*`, `s_abs_i32` e `s_bcnt1_*` como máscara por lane quando as fontes não leem `exec`/`vcc`. Autor: 258 requests gravados, 213/213 traduzidos compilam sem segfault do DXC; 89/89 HLSL e DXIL idênticos byte a byte contra a linha de base. GPU não rodada nesta separação. | Não |
| `#559` | xshader: make every read of ds_permute_b32 in every lane | Draft, baixa prioridade (nenhum programa gravado usa a instrução). O lowering de `#451` lia o valor da lane k dentro do teste de "a lane k envia para esta lane", que só é tomado quando a lane envia para si: a leitura nomeava lane que não participa e a API deixa isso indefinido. Flag, alvo e valor passam a ser lidos antes do teste. Autor: 0 de 48.314 requests usam a instrução; num simulador de 32 lanes o lowering antigo diverge em 323 de 336 casos e o novo casa em todos. GPU não rodada. | Não |
| `#560` | Fix python tests. | Conserta a suíte Python. Corpo é o formulário padrão de contribuição; `python tuxbox.py check --no-gpu` passa os 10 estágios. Não detalha qual teste falhava nem por quê. | Não |
| `#561` | d3d12: report whether table constant buffers are read at 16-byte offsets | Draft, peça 1 de uma pilha: o perfil de host ganha `cbv-offset=exact\|rounded\|unknown`, medido lendo um CBV de tabela nos offsets 0/16/32/48 pela implementação D3D12 em uso, com `TUXBOX_HOST_PROFILE=cbv-offset=...` para forçar. Só mede, nada escolhe caminho; mede só com log ligado. AMD iGPU mede `exact`; RTX 5090 mede `rounded` sem a camada. | Não |
| `#562` | xgameruntime: name the padding of the progress and caption records | `package_progress_writes_the_full_32_byte_layout` falha em `main` com `left: [23,0,0,0,0,0]`: o registro de 32 bytes é zerado e depois `PackageInstallationProgress` é escrito por valor, e os dois `bool` no fim fazem os bytes 26..32 de padding copiarem lixo da pilha para o título. `captions_get_properties` tem o mesmo problema em 25..28. A mudança nomeia as caudas como `reserved: [u8; 6]` / `[u8; 3]` zerados nos literais, então não sobra padding implícito. Autor: em `main` 29 de 30 execuções padrão falhavam e 10 de 10 com `--test-threads=1`; com a mudança 0 de 30 e 0 de 10. | Não — defeito introduzido pelo próprio teste em `323f4c3b`, sem entrada |
| `#563` | d3d12: publish textures stored through a table beside the heap write bitmap | Fecha lacuna ao lado do bitmap de `#462`: um store por **descritor de tabela** não marca bit, e com o resource index map ligado o heap inteiro conta como somente-leitura, então textura escrita pela tabela nunca é publicada na memória do título. Três commits: a decisão sobre os conjuntos de views vai para uma função, um cenário Lanes, e o conserto com testes. Autor mediu `verify --only lanes-bindless-compute` em AMD iGPU: antes 24 passam e 2 falham em 2 de 2 execuções (a palavra do store aparece 0 de 65.536 vezes na memória do título); com o conserto 26 passam e 0 falham em 2 de 2; RTX 5090 confirma os mesmos números. Custo: até 4 texturas publicadas a mais por dispatch. **Não corrigido:** átomos de imagem em heap também não marcam bit. | Não — a entrada mais próxima do catálogo (D-13, slot 62) é outra coisa |

## Pull requests mescladas (0)

Nenhuma. A API REST de pulls fechados devolveu os mesmos registros históricos, com `merged_at`
anterior ao `last_run` de 29/11 23:18Z; as quatro PRs fechadas sem merge de 29/11 (`#501`, `#550`,
`#539`, `#540`) continuam documentadas em `docs/updates/2026-11-29/23/TuxBox.md`.

## Cruzamento com o catálogo

- Os 29 defeitos do `TuxBox` (D-01 a D-29) não são tocados por nenhuma das 7 PRs. `#563` fica perto
  tematicamente de D-13 (slot 62 como upload de CPU) e de D-17 (liberação de backing de descritor),
  mas o mecanismo é outro: publicação de textura escrita via tabela, com o resource index map ligado.
- **Abre defeito novo?** `#562` documenta um bug real de `main` que o catálogo não tem: padding
  implícito em escrita por valor de `PackageInstallationProgress`/`ClosedCaptionProperties` chega ao
  título como bytes não definidos. Está num teste, mas a estrutura é de produção.
- `#559` e `#561` são drafts que declaram não ter rodado em GPU; `#563` declara que o efeito na
  imagem "é um palpite".

## Confiança

**Verificado.** Zero commits e zero merges: `compare` (`status=identical`) e a paginação de pulls
fechados até `updated_at < last_run`. As 7 PRs acima do cursor foram confirmadas por
`pulls?state=open&per_page=100` (31 abertas no total, 7 com número > 555). Corpos das 7 lidos — os de
`#557`, `#558`, `#559`, `#561`, `#562` e `#563` na íntegra (900 caracteres ou o corpo inteiro), o de
`#560` inteiro.

**Não verificado.** (1) **Nada foi executado**: os números de `verify`/`check` são dos autores. (2) O
efeito de `#563` na imagem do jogo é explicitamente desconhecido pelo autor ("the game hasn't run with
this"). (3) `#557` e `#563` dizem que o jogo terminou em outro crash (cena de raio recusada, em
`#557`) — esse crash não foi investigado nem por mim nem, pelo que o corpo diz, pelo autor. (4) Não
abri o diff de nenhuma PR; o que afirmo é o que o corpo descreve, não o que o código faz.
