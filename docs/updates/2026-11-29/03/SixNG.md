# holdmysocks/SixNG — atualização de 2026-11-29 03:00

## Resumo

Nove commits e nove pull requests mesclados (`#557`–`#566`), todos squash do próprio `holdmysocks`. A hora
tem dois temas: o export deixar de pintar roupa com a cor errada (preset de tecido, cores planas, mapa por
face da cabeça) e as tatuagens passarem a ser assadas pela malha de projeção que o registro nomeia — cabeça
(`#558`), tronco (`#561`) e pernas (`#563`). No fim da janela entrou um leitor de scripts compilados
(`#565`, 490 linhas) e foi **revertido quinze minutos depois** (`#566`): o recurso não está no `main`.

Cursor `cff3f31b` → head `41816ab5`; `compare` devolve `ahead 9`, `behind 0`, `status=ahead`, e as nove
posições foram lidas. Fila zerada no fim da execução.

## Commits novos (9)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `8b252ef5` | holdmysocks | Export: clothing in the viewer's colours: preset fabric (prints, trims), per-vertex colours in the texture, stored flat colours (#556) (#557) | +591/−394 em 12 arquivos. `crates/sixng-core/src/fabric.rs` nasce com 444 linhas e `crates/sixng-gui/src/fabric.rs` perde 381: o bake da superfície de tecido sai da GUI e passa a viver no core, usado pelo viewer e pelo exportador. `ExportOptions` ganha `part_presets` (hash do preset de vestuário por nome de drawable em minúsculas) e `part_flat_colours` (cor plana armazenada, sRGB). O comentário do módulo descreve a composição que o diff implementa: textura de tile de cada sub-material sob o gradiente de cor, depois as camadas de tint-mask (barrados, lavagens, estampas), com cada texel tomando o tile no mip do seu footprint. Cinco `ExportOptions { … }` de outros arquivos (bench, headdelta, outfit, livery_ui, map3d, model_view) só recebem os dois campos novos. |
| `fe1cf1ad` | holdmysocks | Decorations: place head layers through the record's tattoo projection mesh (#558) | +283/−39 em 5 arquivos. `crates/sixng-core/src/tattooproj.rs` (novo, 111 linhas) declara `UV_SLOTS: [u32; 6] = [3, 4, 14, 15, 16, 17]` — as malhas de projeção têm seis conjuntos de UV onde as partes de ped têm quatro — e carrega o drawable pelo id de asset que o registro nomeia. `drawable::decode_uv_stream` decodifica um stream de UV por slot (2×s16 com 1,0 = 8192, formato `0x28`, ou 2×f32, `0x42`). Em `export.rs`, `bake_decorations` monta `projected` só para registros de cabeça com `projection != 0` e camada cujo `mode` difere do `record_uv`. O comentário novo em `peddeco.rs` registra a leitura feita do shader de bake: posição pelo UV set do registro, decal pelo UV set da camada. |
| `bf2c792b` | holdmysocks | Export: the undecoded per-face map (key `7afafb01`, paired with the face normal map) on head exports (#556) (#559) | +132/−10 em 3 arquivos. `material.rs` acrescenta `("7afafb01", FACE_MAP_ROLE)` à tabela `SLOTS` com o comentário de que **não** é parâmetro de shader e que o export o escreve sob a chave do registro. `skinspec.rs` ganha `record_face_map`, que lê o par `Key`/`Item` do registro da face e devolve `(normal, mapa)`, mais um teste com o JSON de um registro (`guid 2c820043ed0baac7`, mapa `6efec26070052ff5`) e um controle negativo com registro de pele. `export.rs` passa a levar o mapa para os `extras` do export de cabeça. |
| `9019eb03` | holdmysocks | Version 0.15.1 (#560) | Quatro linhas: `Cargo.toml` (`workspace.package.version`) e `Cargo.lock` de 0.15.0 para 0.15.1. Sem código. |
| `a5140e18` | holdmysocks | Decorations: bake upper body records on their projection mesh (#561) | +111/−35 em 3 arquivos. Generaliza o que `#558` fez só para a cabeça: o `match` por `skin_slot` passa a devolver o set do registro (cabeça 0, tronco 1) e a projeção por camada. `peddeco.rs` documenta que só malhas de projeção masculinas existem no pacote (`a head`, `hand_…`, `feet_…`) e que o segundo nome do registro (`772977a7`, +128) nomeia uma malha que nenhum arquivo guarda; `tattooproj.rs` ganha `pub const OUTSIDE: f32 = -10.0`, porque os sets 2 a 5 do tronco guardam −20 a −21,1 nos vértices que deixam de fora. |
| `f6e00a6a` | holdmysocks | Bake leg tattoos on the legs projection mesh (#385) (#563) | +78/−30 em 3 arquivos. Pernas passam a usar `feet_mr1_000_nude_full_tattooprojection` no set 1, com a mesma regra do tronco; as solas vêm marcadas fora dos sets 3 a 5 em `u = −4.9`, então `OUTSIDE` desce de −10,0 para **−4,5** (alteração de limiar que afeta os dois casos anteriores). |
| `61b23b92` | holdmysocks | Version 0.15.2 (#564) | Quatro linhas: 0.15.1 → 0.15.2 em `Cargo.toml` e `Cargo.lock`. |
| `a39af4d7` | holdmysocks | Read the compiled story scripts: disassembler and script-code command (#385) (#565) | +490/−1 em 6 arquivos. `crates/sixng-core/src/scriptcode.rs` (320 linhas) lê o recurso tipo `0x59` da parte protegida de `story000_script.rpf`/`script.rpf` pelo `rpf9toc`; o cabeçalho documentado no arquivo traz `+0x10` id do script, `+0x18` versão `0x6f`, `+0x24` `rotr(x, 12) ^ id` = RVA de uma função fixa do executável (usada para achar a base dos alvos de chamada nativa), `+0x28` contagem de tipos com registros de `0x88` bytes. `crates/sixng-cli/src/script_code.rs` (113 linhas) escreve `script_code/index.jsonl` por script e, com `--script`, um disassembly. O README diz 746 scripts, 32,7 M instruções decodificadas, comprimento de operando conhecido para os 530 opcodes e significado só para chamadas, desvios, retornos e constantes inteiras. |
| `41816ab5` | holdmysocks | Revert the script-code reader (#565) (#566) | −490: desfaz o commit anterior por inteiro. `script_code.rs` e `scriptcode.rs` apagados, o comando `ScriptCode` sai de `main.rs`, a linha do README sai e `scriptdoc.rs` volta a dizer que o código compilado "não está em forma legível na instalação". Nada do leitor de scripts está no head. |

## Pull requests abertos (0)

Nenhum PR aberto no repositório nesta janela (a listagem `state=open` volta vazia).

## Pull requests mesclados (9)

Todos com `merged_at` entre `2026-11-28T23:46:21Z` e `2026-11-29T02:43:28Z`, e todos com o commit de merge
igual ao commit squash que está na tabela acima.

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#557` | Export: clothing in the viewer's colours (#556) | `8b252ef5` | O bake de tecido inteiro (444 linhas) mais os dois campos de `ExportOptions`; o export deixa de usar a cópia da GUI. |
| `#558` | Decorations: place head layers through the record's tattoo projection mesh | `fe1cf1ad` | Módulo `tattooproj` novo e colocação das camadas de cabeça pela malha de projeção. |
| `#559` | Export: the per-face map on head exports, raw and marked undecoded (#556) | `bf2c792b` | Chave `7afafb01` na tabela de material e `skinspec::record_face_map`; o mapa sai cru, marcado como não decodificado. |
| `#560` | Version 0.15.1 | `9019eb03` | Só versão. |
| `#561` | Decorations: bake upper body records on their projection mesh | `a5140e18` | Tronco pela projeção, `OUTSIDE` = −10,0. |
| `#563` | Bake leg tattoos on the legs projection mesh (#385) | `f6e00a6a` | Pernas pela projeção; `OUTSIDE` desce para −4,5. |
| `#564` | Version 0.15.2 | `61b23b92` | Só versão. |
| `#565` | Read the compiled story scripts: disassembler and script-code command (#385) | `a39af4d7` | O leitor de scripts compilados; **revertido** por `#566`. |
| `#566` | Revert the script-code reader (#565) | `41816ab5` | A reversão completa de `#565`. |

## Cruzamento com o catálogo

- **Nenhum hash do catálogo na janela.** Os nove hashes e os nove `merge_commit_sha` foram conferidos contra
  os 262 valores das colunas `introduzido`/`corrigido` de `catalogo/defeitos.csv`: zero interseção.
- **`D-24`** (cor da configuração tratada como linear quando é valor de display) é a área mais próxima de
  `#557`, mas o diff **não** corrige o defeito: ele leva a cor plana armazenada como sRGB até a textura e a
  multiplica pelo sombreado do tecido, sem conversão de espaço de cor. Nada no diff afirma fechar `D-24`.
- **`D-03`** (normal map em frame tangente errado e flip duplo de verde) é a área de `#559`, que só transporta
  o mapa por face ao lado do normal map; o frame tangente não é tocado.
- **Nenhum defeito novo do catálogo é aberto** por estes nove commits: dois alteram só versão e um é reversão.
- `#385` aparece como issue de origem de `#563` e `#565`; ela não é defeito de catálogo e não foi lida nesta
  execução.

## Confiança

- **Verificado:** as nove posições da faixa (`compare cff3f31b...41816ab5`, `status=ahead`, `ahead_by 9`),
  cada uma com o diff completo lido (arquivos, contagens e hunks) e nenhum hash repetido de execuções
  anteriores — o `docs/updates` não continha nenhum dos nove. As nove linhas de PR mesclado foram lidas de
  `repos/holdmysocks/SixNG/pulls?state=closed` filtrando `merged_at > 2026-11-28T17:41:36Z`, e o
  `merge_commit_sha` de cada uma coincide com o commit squash na faixa.
- **Verificado:** `#557` move `fabric.rs` de `sixng-gui` para `sixng-core` (o arquivo novo e a remoção estão
  no diff, 444 linhas adicionadas contra 381 removidas), então não é código duplicado.
- **Verificado:** o `head` não contém o leitor de scripts — `scriptcode.rs` e `script_code.rs` aparecem como
  `removed` no diff de `41816ab5`.
- **NÃO VERIFICADO:** o efeito em runtime de qualquer um dos commits. Nada foi compilado nem executado
  (o repositório é somente leitura para esta rotina), e nenhum log ou medida de GPU acompanha os diffs.
- **NÃO VERIFICADO:** se a cor de vestuário exportada bate com a do viewer em jogo. `#557` argumenta por
  leitura de shader (gradiente no canal verde do tile, ordem de camadas, lerp por máscara × opacidade ×
  alfa do tint), não por comparação de imagem.
- **NÃO VERIFICADO:** a afirmação do README de `#565` (746 scripts, 32,7 M instruções, todos os alvos de
  desvio caindo em instrução). Ela foi lida no diff do README e não reproduzida.
- O número `#562` não existe na lista de mesclados desta janela; não há lacuna de leitura, é lacuna de
  numeração.
