# Última execução — 2026-12-10 23:00

**Hora da coleta:** `2026-12-10T23:58:33Z` a `2026-12-11T00:00:36Z` (UTC real pelo header `Date` do
GitHub, que marcava `Thu, 10 Dec 2026 23:58:33 GMT` no primeiro pedido HTTP e
`Fri, 11 Dec 2026 00:00:36 GMT` na conferência final). A coleta **atravessou a virada do dia UTC**: o
rótulo é o slot de 23:00 de 2026-12-10, o mesmo critério da hora 03:00 (que começou às `03:04:45Z` e
ficou rotulada 03:00). Intervalo de **20 h 44 min** desde a execução anterior (`updated` era
`2026-12-10T03:14:12Z`): os slots 04:00 a 22:00 de 2026-12-10 **não rodaram** — `docs/updates/2026-12-10/`
tinha só `03/` e `runs` estava em 88. É buraco de **agendamento**, não de coleta: o cursor antigo
recuperou a janela inteira pelo `compare` (`ahead_by` 11, `behind_by` 0, nenhum `diverged`).

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da execução de
2026-12-10 03:00; nenhum voltou). O procedimento fala em "os 14", mas `state/watch.json` tem **2
entradas em `repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03 — 15 nomes conhecidos, 2
acessíveis.

**Repositórios documentados:** 1 (`holdmysocks/SixNG`). **1 de 4 slots** de deep dive usados — o
critério 2 acionou; os critérios 1, 3 e 4 não.

**Commits na janela:** **11**, todos no `SixNG` (`+3.805/−498`). **Merges na janela:** **11**, um por
commit (squash). **PRs abertas novas:** 0. **Issues abertas:** 0 — `open_issues_count` caiu de **1 para
0**, com três issues fechadas por PR desta janela.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
Head do `SixNG` confirmado por `git ls-remote` em `refs/heads/master`:
`2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7`.

**O que entrou (SixNG):** 11 commits, do `0.46.0` ao `0.48.0`, com três releases (`v0.47.0`
`04:11:19Z`, `v0.47.1` `15:34:03Z`, `v0.48.0` `22:33:52Z`). `#900` cria a view **Shops & Catalog** da
Library (`View::Shops`, `ShopsState` com kind/loja/slot/fit/busca, `start_shops_load` em
`std::thread::spawn` com spinner e retry, `open_shops_filter`), o badge `🛍 Sold in N store(s)` no Model
Viewer (`sold_in_badge_ui`, faixa min/max de preço, clique devolve `(shop_type, store)`),
`detect_nested_game_root` em `pages.rs` (só resolve quando **exatamente um** subdiretório imediato tem
`levels.rpf` + `data/ttdb`) e casamento case-insensitive de asset/SHA-256 no updater (`asset_lower`,
`eq_ignore_ascii_case`); `#904` troca o `settle` de pelo por bounds de cápsula/caixa (`surface_for_clear`,
`is_facial_groom`) e **remove** `character_surface` inteira; `#905` cria `Space::Tiled2X`
(`(2·u).rem_euclid(1.0)`), sobe `BAKE_RULE` 19→20 e restringe o override `is_sheet()` a `Space::BodyUpper`;
`#907` faz `read_all` contar `read_entry` falho em `errors` (antes `.ok()?` descartava a tabela em
silêncio) e dá `value_delimiter = ','` ao `ttpf --hash`; `#908` tira o `get_or_build` do caminho de UI
(`CATALOG_CACHE` por `(work_dir_gen, work)`, `get_if_loaded` com `try_lock`), resolve `tex_remap` de
catálogo contra `texture_users.jsonl.gz` e extrai `part_skin_allows_linear_muv`/`clothskin_should_run`
em `export.rs`; `#909` adiciona `AsyncGenSlot` (token de geração; `complete` só grava se a geração ainda
é a ativa; `run_catching` com `catch_unwind`) e migra os três slots de variante; `#910` troca o binding
de pelo de roupa por skinning baricêntrico (`FurTri`, `fur_closest_point_on_tri`, `blend_tri_skin`,
desempate de 5 mm por normal); `#911` preserva/colapsa `GM_*` conforme skinning real e **liga
`--gm-orbits` por padrão** nos scripts Blender, com as mesmas funções espelhadas em Python.

**Sinal e critérios:** critério 1 **não acionou por hash** (busca dos 11 SHA em `catalogo/defeitos.csv`
= 0), mas `#909` é **candidata** a `D-04` ("modelo antigo exibido sob o nome novo — corrida de
carregamento assíncrono", `corrigido` vazio): `AsyncGenSlot::complete` existe exatamente para descartar
conclusão fora de ordem. Registrada como **não confirmada** — o commit fecha `#806`, não o defeito, e
sem rodar a GUI o sintoma não foi observado. `D-16` e `D-22` são vizinhas de assunto e não foram
tocadas. Critério 2 **acionou** (6 `fix(...)`: `#904`, `#907`, `#908`, `#909`, `#910`, `#911`); critério
3 **segue não avaliável** (a tabela de pistas é citada em `docs/automacao/ANALISE_HORARIA.md` linha 232
e não existe como tabela em nenhum arquivo do acervo — quinquagésima primeira execução; além disso não
há PR aberta no `SixNG`); critério 4 não acionou (maior atraso **11**).

**xbox-emulator:** `compare/a618736d...main` = `identical`; `pushed_at` `2025-11-25T13:47:56Z` e
`updated_at` `2026-12-10T22:09:12Z` (metadado novo, sem escrita; atribuição **NAO VERIFICADO**). 27 PRs
abertas, só `#397`/`#398` acima do cursor `#395`; 0 merges desde `2026-11-26T04:15:00Z` (a página de 100
fechadas por `updated` desc termina em `2025-11-25T13:08:42Z` e nenhuma tem `merged_at`);
`open_issues_count` 57 = 30 issues + 27 PRs. Cursor parado.

**Backlog zerado (decisão registrada):** estava `["omonkeyz/xbox-emulator"]`. Ele não tinha trabalho
pendente (0 commits, 0 merges, e as duas PRs acima do cursor já foram conferidas pelo diff em
2026-12-05 22:00) e **nenhum repositório ficou de fora do deep dive pelo teto de 4** — 1 de 4 slots
usado. Manter a entrada faria o campo significar "repositório sem sinal", que não é a definição do
procedimento ("o que passa do limite fica para a hora seguinte"). Registrado aqui porque é mudança de
estado, não efeito automático da coleta.

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`.

**Rate limit:** 4.960/5.000 às `2026-12-11T00:00:36Z` (`used` 40), nenhum 403.

**Estado:** `runs` 88 → **89**; `updated` **`2026-12-11T00:02:31Z`**; `last_error` `null`. Cursores do
`SixNG`: `last_commit` `0bfaefb7924dff4c2676ccef46741d4d8988bb54` →
**`2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7`**, `last_run` `2026-12-10T03:04:08Z` →
**`2026-12-10T22:33:24Z`** (`mergedAt` de `#912`), `last_pr_number` parado em **872**. `xbox-emulator`
parado em `a618736d` / `2026-11-26T04:15:00Z` / 395. Os 13 `gone` tiveram `checked_at` atualizado para
`2026-12-11T00:02:31Z`.

## Resultado da publicação

- `git switch public` (estava na `main`) → `git add docs/updates state` → commit **`3840685`**
  `docs(updates): 2026-12-10 23:00` (5 arquivos, **+290/−143**: `docs/updates/2026-12-10/23/_triagem.md`
  novo com 82 linhas, `docs/updates/2026-12-10/23/SixNG.md` novo com 111, uma linha no `INDEX.md`,
  este arquivo e `state/watch.json`).
- `git push origin public:main` → **`7ec2183..3840685  public -> main`**, sem force.
- Esta seção é gravada em um commit **anterior** ao merge, de propósito: é o que permite registrar o
  resultado do push sem um segundo ciclo de publicação. O fechamento — `git switch main`,
  `git merge --no-ff public -m "merge updates 2026-12-10 23:00"`, `git push private main` — é executado
  imediatamente em seguida; o hash do merge fica no histórico da `main` (`git log -1 main`). **Um único
  merge nesta execução.** Nenhum `reset --hard`, nenhum force-push, `main` nunca foi mesclada na `public`.

**NAO VERIFICADO:** nada foi compilado nem executado — `cargo test --workspace`,
`cargo test -p sixng-core --lib`, `pytest scripts/tests/test_blender_helper_constraints.py`,
`scripts/tests/test_blender_simplify_armature.py` (que ganharam testes novos em `#911`, só lidos),
`check_metal_rust_pin.py`, o E2E com `packs.rpf` real e os checks de CI das 11 PRs ficaram de fora.
Nenhuma medição visual: se `Tiled2X` elimina o decalque esticado em 2× no jogo real, se o binding
baricêntrico de `#910` remove a calvície ao levantar o braço, se o novo padrão `--gm-orbits` de `#911`
melhora a deformação no Blender e se o badge "Sold in" mostra preços corretos de um `shops_v1.json`
construído de `packs.rpf`. A afirmação de `#910` de cobrir `#833` e a de `#905` sobre `SIX-268`
são **alegações do autor** — a issue `#833` fechou junto com o merge, sem verificação de cobertura.
