# holdmysocks/SixNG — atualização de 2026-12-06 18:00

## Resumo

**2 commits e 2 PRs mescladas**, `#841` → `85493c36` e `#842` → `b861d665`. O primeiro inverte a
precedência da cor de cabelo: o `strand_colours` do outfit (e o `hair_colour_set` do item) passa a
ganhar do `hair_preset` do template nos três caminhos que pintam ou exportam fio — under-paint do couro
cabeludo/corpo, viewer ao vivo e `hairexport::slot_colour` — e ganha um fallback por *família* de cor
(tag `0x7b0e292d`) para instalação sem TOC, onde o `hair_tables.json` não existe. O segundo é só o bump
0.38.1 → 0.39.0. Zero PR aberta, zero hash de catálogo. **O teste novo foi executado nesta execução e
passa** (ver Confiança).

## Commits novos (2)

`compare/1b30a99b...master` = `ahead` (`ahead_by` 2, `behind_by` 0, `total_commits` 2). O teto de 40 não
foi alcançado: **2 de 2 documentados**.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `85493c36` | `Brandon Villar` | `Honor outfit strand_colours in scalp under-paint and non-TOC hair fallback (#841)` | `+319/−27` em **7 arquivos**. **`sixng-core/src/wardrobe.rs`** (+7/−1): `Part` ganha `strand_colour_family: Option<String>` e `variations` o preenche com o **primeiro** valor de `tags(c, 0x7b0e_292d)` achado na cadeia de itens (`chain.iter().find_map(...).next()`, formato hex de 8 dígitos), ao lado do `strand_colour` que já lia `0xb28c_2b3f`. **`sixng-core/src/pedlook.rs`** (+18/−6): `Outfit` ganha `strand_colour_families: Vec<(String, String)>` (`#[serde(default, skip_serializing_if = "Vec::is_empty")]`), coletado em `look_row` dentro do laço que deduplica categorias; as seis construções de `Outfit` espalhadas no arquivo (e a de `pedset.rs`, +1/−1) passam a preencher o campo. **`sixng-core/src/hairtone.rs`** (+221/−8): novas `slot_category_hex(slot)` (mapa `hair`→`864b03ae`, `brows`→`7c50ad43`, `lashes`→`83a664e7`, `beard`→`44d2709f`, `body hair`→`a228cc57`), `family_fallback_preset(u32)` (família → preset: `grey`/`gray`/`white`→`gray_light_000`, `blonde`/`blond`→`blonde_golden_000`, `red`/`ginger`/`redhead`/`auburn`→`red_light_000`, `black`→`black_jet_000`, resto `None`) e `srgb_to_lin`; `under_paints_for_zone` vira invólucro e o corpo real passa para a nova `under_paints_for_outfit_zone`, que resolve `(a, b)` por precedência — (1) `StrandData::colour_set` do `hair_tables.json`, tirando `a` do root da **rampa do slot** e `b` do root da rampa **primária** (ou, se forem iguais, do stop 0,25 da rampa do slot), com `srgb_to_lin` nos dois; (2) `Table::slot_preset(set, slot)` direto; (3) preset da família do outfit; (4) `hair_preset` do template. Nova `under_paints_for_outfit` roda as três zonas. Um teste novo. **`sixng-core/src/hairexport.rs`** (+17/−2): `slot_colour` deixa de resolver `set = outfit_set.or(item_set).or(preset)` de uma vez e passa a separar `override_set = outfit_set.or(item_set)` de `preset`; com `override_set` presente e `tables.colour_set` ausente tenta `presets.variants(override_set)` e depois o preset da família, antes de cair no preset do template. **`sixng-cli/src/main.rs`** (+14/−5): carrega `strand_colours`/`strand_colour_families` do outfit escolhido (e do outfit 0 no fallback), carrega `hairtables::load_or_build` → `StrandData` e chama `under_paints_for_outfit`. **`sixng-gui/src/model_view.rs`** (+41/−4): mesmo encadeamento no viewer; `presets` passa a ser carregado também quando só o outfit tem `strand_colours`; a resolução do tom virou `override_variants` (variantes do set do outfit/item, senão da família) e o `HairTone` só é montado com `override_set` **e** variantes; `slot_category_hex` substitui o mapa inline que existia aqui. **`sixng-core/src/pedset.rs`** (+1/−1) e fixtures de teste: só o campo novo. |
| `b861d665` | `Brandon Villar` | `chore: bump version to 0.39.0 (#842)` | `+4/−4` em 2 arquivos: `[workspace.package] version` em `Cargo.toml` e as três entradas `sixng-cli`/`sixng-core`/`sixng-gui` em `Cargo.lock`, de `0.38.1` para `0.39.0`. Nada de código. |

### O que isso muda de comportamento (pelo diff)

1. **Precedência invertida.** Antes, `under_paints_for_zone` só olhava `p.hair_preset` (o preset do item
   template) e ignorava `strand_colours`. Agora `outfit_set.or(item_set)` vem primeiro, e o
   `hair_preset` do template é o **último** recurso.
2. **Instalação sem TOC deixa de cair no preset do template.** Sem `hair_tables.json`, o caminho agora é
   `Table::slot_preset(set)` → preset da família → template. `family_fallback_preset` traduz a tag
   booleana de família (`grey`, `blonde`, `red`, `black`) num preset concreto, com nomes de preset
   *hardcoded* e sem referência à tabela que os originou.
3. **`strand_colours` do outfit passou a valer também na exportação** (`hairexport::slot_colour`), não só
   no viewer: o mesmo outfit agora pinta igual no `sixng outfit` e na GUI.

### Observações de diff (inspeção do código em `b861d665`, sem juízo de gravidade)

1. **A família só é gravada na primeira ocorrência da categoria.** Em `pedlook.rs:3637-3643` o
   `push` da família está **dentro** do `if !strand_colours.iter().any(|x| x.0 == c.0)`: se a primeira
   variação da categoria não trouxer `strand_colour_family` e uma posterior trouxer, a família é
   descartada; se trouxer outra família, também. O comentário do bloco diz que "a later item wins", o que
   deixa de valer para a família.
2. **Um set de override marcado com `flag` agora pinta com outra cor em vez de não pintar.** Em
   `hairtone.rs:655-668`, quando `override_set` existe mas `table.slot_preset(set, slot)` devolve um
   preset com `flag` (a convenção documentada é "desenha a cor da própria pele: nada a pintar"), o
   `.filter(!flag)` rejeita, o código **cai para a família e depois para o template** e pinta. O ramo
   `else` (sem override) preserva o `continue` antigo. É mudança de semântica do flag, não coberta por
   teste.
3. **Dois mapas de slot duplicados.** `hairtone::slot_category_hex` e `hairexport::SLOT_CATEGORY`
   (`hairtone.rs:561` e `hairexport.rs:145`) têm exatamente as mesmas cinco entradas; o commit poderia
   reusar o segundo. `hairexport.rs` continua usando o próprio (linha 158).
4. **Duas funções ficaram sem chamador de produção.** Com `main.rs:2983` e `model_view.rs:12581` migrados
   para `under_paints_for_outfit`, `under_paints_for_zone` e `under_paints_for_all_zones` só são
   chamadas por testes (`hairtone.rs:1498-1507`) e por `under_paints_for_parts`, que por sua vez não tem
   chamador nenhum (verificado por varredura de `*.rs` na árvore de `b861d665`). A API pública antiga
   ficou sem uso, mantida por compatibilidade.
5. **Espaço de cor diferente entre os dois caminhos.** O caminho `StrandData` aplica `srgb_to_lin`
   (sRGB peça a peça, com o trecho linear abaixo de 0,04045) sobre `ColourRamp::at`, que já devolve valor
   *display-referred*; o caminho `Table` usa `byte / 255` cru. Ou seja, a mesma cor de cabelo chega ao
   `UnderPaint` por duas transferências diferentes — e `ColourRamp::at` internamente usa `powf(2.4)` puro
   (`hairtone.rs:401-405`), não a curva sRGB, então não há cancelamento exato. Qual das duas o jogo usa no
   atlas de fio não foi verificado.
6. **Rótulo do tom pode não corresponder às cores no viewer.** `model_view.rs:12653` monta
   `HairTone { name, set: override_set.unwrap_or(name), … }` no ramo de fallback: quando há
   `override_set` mas as variantes vieram do `hair_preset` do template, o campo `set` anuncia o set do
   outfit e as cores são as do template.
7. **`b` é o root da rampa primária, não o "segundo" stop da rampa do slot.** `hairtone.rs:647-653`
   escolhe `root_primary` (rampa 0 da colour set) para `b` e só usa `slot_ramp.at(0.25)` quando as duas
   coincidem. É decisão de projeto, mas não está no doc-comment nem no teste além dos dois valores
   asseridos.

## Pull requests abertos (0)

Nenhuma. A lista `state=open` do repositório devolve 0 PRs, e `issues?state=open&per_page=100` devolve 0
itens (a `#833` foi fechada pelo merge, ver abaixo).

## Pull requests mescladas (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#841` | `Honor outfit strand_colours in scalp under-paint and non-TOC hair fallback` | `85493c36`, `merged_at` `2026-12-06T17:50:10Z` | Squash de 1 commit (`head` `ac9ef48d`), base `master`, `merge_commit_sha` igual ao SHA do head. **Estatística idêntica à que a API de PR declara** (`7` arquivos, `+319/−27`, `1` commit) — aqui a igualdade é de número e de lista de arquivos. Fecha a `#833` (`general visual issues with some npc's`), que passou a `closed` em `2026-12-06T17:50:11Z`. Os três itens do corpo aparecem no diff: extração da família em `wardrobe`/`pedlook`, `under_paints_for_outfit*` com a precedência declarada, e a paridade CLI/viewer/export. **O corpo diz "Fixes #833", mas o que o diff conserta é a precedência de cor** — a `#833` é uma issue de "problemas visuais em alguns NPCs", sem lista de sintomas, então a ligação defeito↔correção não é verificável pelo diff. O corpo também afirma `cargo test --workspace` com `165` testes do `sixng-gui` e verificação visual em RTX 4080: os testes de `sixng-core`, `sixng-cli` e `sixng-gui` foram **executados nesta hora e passam** (ver Confiança); a parte de GPU não foi executada. |
| `#842` | `chore: bump version to 0.39.0` | `b861d665`, `merged_at` `2026-12-06T17:55:35Z` | Squash de 1 commit, `2` arquivos, `+4/−4` — confere com `0.38.1` → `0.39.0` em `Cargo.toml` e nas três entradas do `Cargo.lock`. O corpo cita `#838`, `#839`, `#840` e `#841` como o release; a `#838`/`#839`/`#840` já estavam documentadas nas horas 16:00 e 17:00. |

## Cruzamento com o catálogo

- **Corrige D-xx?** **Não por hash.** Nem `85493c36` nem `b861d665` aparecem nas 24 linhas do `SixNG` em
  `catalogo/defeitos.csv`; os hashes de correção registrados seguem `b7fbe3a` (D-01), `839e852` (D-03),
  `08e7457` (D-09), `8e8cb9b` (D-13), `3b50a33` (D-14), `4c2fe2a` (D-15), `2ef8b8c` (D-23) e `2f67255`
  (D-24).
- **Vizinho declarado: D-24** ("cor da configuração tratada como linear quando é valor de display —
  pintura escura"). É a mesma classe de erro — espaço de cor de um valor de display — e este commit
  introduz a conversão explícita `srgb_to_lin` onde antes não havia conversão nenhuma. Mas é cabelo, não
  pintura de veículo, e a linha do D-24 em `catalogo/defeitos.csv` não ganha hash. **Vizinhança de
  classe, não fechamento.**
- **D-02** (TOC do RPF9 nunca lido) é tocado *indiretamente*: o novo `StrandData` vem de
  `hairtables::load_or_build`, e o fallback por família existe justamente para o caso "sem TOC". O commit
  **não** lê TOC nem muda o D-02.
- **Abre defeito novo?** Nenhum registrado no catálogo. As observações acima (flag ignorado, família só na
  primeira ocorrência, rótulo divergente) são de inspeção de código; nenhuma foi reproduzida em execução.

## Confiança

**Verificado nesta execução, com o código em mãos.** A árvore de `b861d665` foi baixada
(`codeload`, `4.268.172` bytes, só leitura, em `%TEMP%`) e inspecionada localmente:

- `cargo test -p sixng-core --lib` → **706 passed, 0 failed, 7 ignored** (713 testes), incluindo
  `hairtone::tests::under_paints_for_outfit_honors_strand_colours_and_family_fallback` → **ok** quando
  rodado isolado. O teste novo compila e passa no head.
- `cargo test -p sixng-cli` → **5 + 3 + 1 = 9 passed, 0 failed**.
- `cargo test -p sixng-gui` → **165 passed, 0 failed, 3 ignored** (168 testes). É exatamente o número
  que o corpo da `#841` alega, agora contado aqui.
- Varredura de `*.rs` na árvore: `under_paints_for_zone` só tem chamadores em testes e em
  `under_paints_for_parts`; `under_paints_for_all_zones` só em teste; `under_paints_for_parts` não tem
  chamador algum. `SLOT_CATEGORY` (hairexport) e `slot_category_hex` (hairtone) são mapas duplicados.
- Leitura integral de `hairtone.rs:596-723`, `hairexport.rs:140-194`, `pedlook.rs:3625-3654` e
  `model_view.rs:12620-12664` no head.

**Não verificado.**

- **Execução visual.** Nada de GUI, asset do jogo ou GPU: o diff foi lido e os testes unitários rodados,
  mas o resultado na tela (cabelo cinza prata em TOC e não-TOC, regressão de couro cabeludo escuro) é
  **NAO VERIFICADO**. A verificação em RTX 4080 que o corpo da `#841` alega não foi reproduzida.
- **`cargo test -p sixng-gui`** → **165 passed, 0 failed, 3 ignored**, executado nesta hora. A contagem
  bate com a que o corpo da `#841` declara, mas a igualdade foi obtida por execução própria no head
  `b861d665`, não pela alegação da PR.
- **Qual curva de transferência o jogo usa no atlas de fio.** `srgb_to_lin` é sRGB padrão e `ColourRamp::at`
  usa `powf(2.4)` puro; a escolha entre as duas não tem fonte citada no diff.
- **Os `hash`es de preset do `family_fallback_preset`** (`gray_light_000`, `blonde_golden_000`,
  `red_light_000`, `black_jet_000`) existem na tabela do jogo? O teste inventa `gray_light_000` no
  `Table` sintético, então prova a **mecânica** do fallback, não que o nome exista nos dados retail.
- **Igualdade byte a byte PR×squash**: conferida por estatística, lista de arquivos e corpo, não por
  comparação de patch (`head` `ac9ef48d` não foi baixado).
