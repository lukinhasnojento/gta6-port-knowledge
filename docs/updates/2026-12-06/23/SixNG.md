# holdmysocks/SixNG — atualização de 2026-12-06 23:00

## Resumo

Nenhum commit e nenhum merge nesta janela: `compare/c2f586be...master` devolve `identical`. O delta é
uma PR aberta às `23:00:45Z`, a `#849`, que devolve à barra de exportação do Model Viewer os controles
`Rig:`, `+Cloth` e `+Hair .abc` (o gate olhava `source`, que para outfit vem formatado, em vez de
`base`/`look`) e move a barra para uma linha `horizontal_wrapped` própria. No mesmo intervalo, as issues
`#806` e `#833` foram reabertas (`22:20:58Z` e `22:20:57Z`), depois de as `#847` e `#841` as terem
fechado. Nada no catálogo.

## Commits novos (0)

`repos/holdmysocks/SixNG/compare/c2f586be35bccbaba17faddefe1971296085ccf0...master` = `identical`
(`ahead_by` 0, `behind_by` 0, `total_commits` 0). O head continua `c2f586be`
(`2026-12-06T21:43:07Z`, o squash da `#848`), já documentado na hora 22:00.

O `pushed_at` do repositório mudou para `2026-12-06T23:00:43Z` **sem** commit no `master`: é o envio do
branch da `#849`, cujo `created_at` é `23:00:45Z` e cujo único commit é `61878499`
(`2026-12-06T23:00:42Z`, autor Brandon, mensagem `gui: show Rig, +Cloth, and +Hair .abc on the Model
Viewer export bar`). O `updated_at` segue `2026-12-06T15:08:40Z`, sétima hora sem acompanhar.

## Pull requests abertos (1)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#849` | gui: restore Rig, +Cloth, and +Hair .abc on the Model Viewer export bar | head `61878499`, `2026-12-06T23:00:45Z`, `updated_at` `23:01:20Z`, não draft, base `master`, **+164/-85 em 2 arquivos** (`crates/sixng-gui/src/library.rs` +7/-1 e `crates/sixng-gui/src/model_view.rs` +157/-84), corpo diz `Fixes #806` | Não — `61878499` não está em `catalogo/defeitos.csv`; nenhuma `D-xx` do repositório trata desta barra |

Pelo diff (não pela mensagem):

- **`model_view.rs:395`** — novo `impl Loaded { pub(crate) fn is_outfit(&self) -> bool }` devolvendo
  `self.look.is_some() || self.base.contains("#outfit:") || self.source.contains("#outfit:")`, com
  comentário dizendo que `source` é formatado como `"<prefixo> (outfit, N parts)"` enquanto `base` guarda
  `"<arquivo>#outfit:<prefixo>[#look=N]"` e `look` é `Some(...)`.
- **`model_view.rs:1670` e `:1751`** — `rig_mode_combo_ui` e `tex_format_combo_ui` perdem o
  `ui.horizontal(|ui| { ... })` interno e passam a desenhar `Rig:`/`Tex:` + `ComboBox` direto no `ui`
  recebido; quem chamar dentro de um `horizontal_wrapped` ganha a quebra de linha, e é isso que a Library
  e a barra nova fazem (a linha de personagem da Library já era `horizontal_wrapped` em `library.rs:862`).
- **`model_view.rs:1692`** — novo `outfit_export_options_ui(ui, id_prefix, rig_mode, cloth, hair_abc)`
  que chama `rig_mode_combo_ui(ui, (id_prefix, "rig_mode"), …)` e desenha `+Cloth` e `+Hair .abc` com os
  mesmos `on_hover_text` que existiam soltos na barra (`.cloth.glb` com Verlet/pin weights/colisão por
  osso; `.hair.abc` Groom v1.5 UE5 Z-up cm com `groom_width`/`groom_root_uv`/`groom_group_id`/…).
- **`model_view.rs:1867`** — `loaded_drawable_name` passa a recusar também `source.contains("(outfit,")`
  além de `#outfit:`.
- **`model_view.rs:3738`** — `drawable_ped_users_ui` retorna `None` cedo quando `self.game.is_empty()`
  **ou** `l.is_outfit()`; antes só a string `#outfit:` barrava.
- **`model_view.rs:7864` / `:7987`** — a linha de navegação continua um `ui.horizontal` comum (query,
  `Open`, `Open .glb…`, spinner, LOD, câmera, `Screenshot`, `FG 2×`); os controles de exportação saem
  dela e vão para um `ui.horizontal_wrapped` novo logo abaixo: `⬇ Export`, `🏠 Assembled` (quando há
  interior), `+OBJ`, `+Raw tex`, `Tex:` e, se `Loaded::is_outfit`, o bloco `Rig:`/`+Cloth`/`+Hair .abc`.
  O `can_export` do botão `Export` troca `l.look.is_some() || primeiro token conter '@'` por
  `l.is_outfit() || primeiro token conter '@'`. Os dois `ui.separator()` que cercavam o bloco antigo
  saem; sobra o `ui.separator()` depois da linha de status.
- **`library.rs:881`** — a linha de exportação de personagem deixa de chamar `rig_mode_combo_ui` logo
  depois do seletor de LOD e passa a chamar `outfit_export_options_ui(ui, "lib_char_export", …)` no fim
  da linha, depois do combo `Tex:`; com isso a Library ganha `+Cloth` e `+Hair .abc`, que antes só
  existiam no Model Viewer. O combo de `Rig` muda de posição (antes de `+ OBJ`, agora no fim).
- **Testes** — `loaded_drawable_name` ganha o caso `"cs_ali (outfit, 13 parts)"` → `None`; novo
  `loaded_is_outfit_matches_formatted_outfit_source_and_base` monta um `Loaded` com `source` formatado,
  `base` `"packs.rpf#outfit:cs_ali#look=0"` e `look: None`, exige `is_outfit()` verdadeiro, depois troca
  para `"packs.rpf@1234 shirt_fr1_000"`/`"packs.rpf@1234"` e exige falso; o teste headless que desenhava
  `rig_mode_combo_ui` agora desenha `outfit_export_options_ui` dentro de `horizontal_wrapped` e afirma que
  `cloth` e `hair_abc` continuam `true`.

## Pull requests mescladas (0)

A página de 100 fechadas por `updated` descendente termina em `2026-12-01T04:08:50Z`, abaixo do
`last_run` `2026-12-06T21:43:07Z`, e o merge mais recente continua sendo a `#848` em `21:43:07Z` —
exatamente o cursor. Nenhuma reconciliação pendente: 0 commits no `compare` = 0 merges na janela.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. `grep` de `61878499` em `catalogo/defeitos.csv` devolve 0 linhas. As 24 linhas
  `D-xx` do `SixNG` não têm entrada sobre a barra de exportação da GUI, gate de controles de personagem
  ou layout da linha de navegação; `D-18` (foco de teclado na lista de modelos) e `D-19`
  (`extract --force` e texturas compartilhadas) são as vizinhas mais próximas por assunto e não são
  tocadas. Os hashes de correção registrados seguem `b7fbe3a` (D-01) e `839e852` (D-03).
- **Abre defeito novo?** Não há entrada para criar. Duas leituras de diff ficam registradas na seção
  Confiança; a primeira tem consequência prática.

## Confiança

**Verificado pelo diff:** o diff inteiro da `#849` foi baixado com `gh pr diff` (33.716 bytes) e lido; os
`+164/-85`, os 2 arquivos e o `changed_files` vieram de `repos/holdmysocks/SixNG/pulls/849` e `/files` e
batem com os patches. O arquivo `model_view.rs` no head `61878499` foi baixado de
`raw.githubusercontent.com` (907.053 bytes) e usado para conferir as linhas citadas (`:395`, `:1670`,
`:1692`, `:1751`, `:1867`, `:3738`, `:7864`, `:7987`) e o caminho de montagem por nome; `library.rs` no
`master` (56.248 bytes) foi lido para confirmar que a linha de personagem é `horizontal_wrapped`. O
`compare` devolve `identical`, o `default_branch` foi reconferido como `master`, e o único commit da PR
(`61878499`, `23:00:42Z`) foi lido pela API de commits.

**NAO VERIFICADO:** `cargo test --workspace` e o `python scripts/check_metal_rust_pin.py` que o corpo da
PR alega terem passado; a verificação visual em janelas de 1280–1600 px que a PR alega (controles
visíveis, sem clipping); o comportamento do `horizontal_wrapped` no egui real; e o E2E com `packs.rpf`
real. Nada disso foi executado aqui. Também NAO VERIFICADO se a reabertura de `#806`/`#833` às `22:20Z`
tem relação causal com a `#849` — os eventos só mostram `reopened`, sem comentário associado.

**Observações de diff (leitura do código, não achados de catálogo):**

1. `is_outfit` não cobre a terceira construção de `Loaded`, em `model_view.rs:13253-13271` do head: no
   ramo em que a lista de outfits falha (`look_err`, "não está na lista de outfits do jogo"), `source` é
   `format!("{} (outfit, {} parts)", prefix, names.len())`, `base` é `String::new()` e `look` é
   `look_info` — `None` nesse ramo. Resultado: `is_outfit()` devolve falso, o `can_export` também (o
   primeiro token do `source` é o prefixo, sem `@`), e o botão `Export` fica desabilitado com os
   controles escondidos — exatamente o sintoma que a PR diz restaurar. O teste novo só cobre o caminho em
   que `base` carrega `#outfit:`; o `loaded_drawable_name` já reconhece o `source` formatado, o que mostra
   que o autor viu o formato, mas o `is_outfit` não o usa para isso.
2. A checagem `source.contains("(outfit,")` é substring do `source` inteiro: um drawable isolado cujo
   nome contenha esse trecho perderia o link de usuários; é improvável, mas o teste não cobre o caso.
3. `source.contains("#outfit:")` dentro de `is_outfit` é inalcançável para outfit carregado pela GUI
   (`source` sempre formatado, `#outfit:` só em `base`) e serve a outros caminhos; inofensivo.
4. Em `drawable_ped_users_ui` o `is_outfit()` novo é defesa redundante para o caso comum: o nome que o
   parser antigo extraía de `"cs_ali (outfit, 13 parts)"` era `"(outfit,"`, que não é nome de peça de ped
   e não satisfaz `packs.rpf@`, então a lista já voltava vazia. O defeito visível era a barra, não a lista.
5. O bloco de exportação saiu de dentro do `ui.horizontal` da navegação e vive agora num
   `horizontal_wrapped` sempre desenhado, mesmo sem modelo carregado (só com `Export` desabilitado);
   `Screenshot` e `FG 2×` continuam na linha de cima, que segue sem wrap.
6. `rig_mode_combo_ui`/`tex_format_combo_ui` agora dependem de o chamador estar num contêiner que quebre
   linha; os três chamadores atuais estão em `horizontal_wrapped`, mas a dependência não está documentada
   na assinatura e o teste headless cobre só o novo helper.

## Estado após a execução

`last_commit` fica em **`c2f586be35bccbaba17faddefe1971296085ccf0`** (0 commits na janela); `last_run`
fica em **`2026-12-06T21:43:07Z`** (nenhum merge novo; o cursor só anda até o `mergedAt` do último merge
documentado); `last_pr_number` avança de `846` para **`849`**, a PR aberta documentada. 0 de 0 commits
documentados: o teto de 40 não cortou.
