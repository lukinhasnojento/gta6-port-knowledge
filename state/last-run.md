# Última execução — 2026-12-08 21:00

**Hora da coleta:** `2026-12-08T21:29:30Z` a `2026-12-08T21:35:48Z` (UTC real pelo header `Date` do
GitHub, que marcava `Tue, 08 Dec 2026 21:29:30 GMT` no primeiro pedido HTTP e `21:35:48 GMT` na
conferência do rate limit). Intervalo de **14 h 19 min** desde a execução anterior (`updated` era
`2026-12-08T07:10:00Z`): os slots das 08:00 às 20:00 não rodaram — buraco de **agendamento**, não de
coleta, porque o cursor de commits (`0c216c3d`) e o de merges (`2026-12-08T01:54:29Z`) cobrem todo o
intervalo e o `compare` recuperou os 7 commits.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da hora 07:00; nenhum
voltou).

**Repositórios documentados:** 1 — `holdmysocks/SixNG` (**7 de 7 commits**, o teto de 40 não cortou).
**1 de 4 slots** de deep dive usados.

**Commits na janela:** 7. **Merges na janela:** 7. **PRs abertas novas:** 0. **Issues novas no SixNG:**
4 (#883, #880, #878, #875). **Issues fechadas fora do deep dive:** 1 no `xbox-emulator` (#396, "Git
still active?", `closed_at` `2026-12-08T12:22:30Z`), que explica a contagem cair de 31 para 30 issues
abertas.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
`compare/0c216c3d...master` = `ahead` (`ahead_by` 7, `behind_by` 0, `total_commits` 7) e
`compare/a618736d...main` = `identical`. Nenhum `diverged`, nenhum histórico reescrito.

**`SixNG` com delta:** head `0af362f14a980db8da5429aaf277f75ff81629c2`, `pushed_at`
`2026-12-08T18:16:28Z`, `updated_at` `2026-12-08T18:25:58Z` (este último de `WatchEvent` de
`Cyberon1ck` em `18:25:57Z`, não de escrita). Os 7 SHA de `compare` são exatamente os 7
`merge_commit_sha` das PRs `#873` (`76e1e33b`, 13:48:19Z), `#874` (`1f52a552`, 15:08:03Z), `#876`
(`7010e884`, 15:33:03Z), `#877` (`ae3eeea4`, 16:59:46Z), `#879` (`096010a6`, 17:14:07Z), `#881`
(`6c8800cd`, 17:31:33Z) e `#882` (`0af362f1`, 18:16:22Z), cada um com **um único pai** — cadeia linear
`0c216c3d` → `76e1e33b` → `1f52a552` → `7010e884` → `ae3eeea4` → `096010a6` → `6c8800cd` → `0af362f1`,
squash sem reescrita. `pulls?state=open` devolve **lista vazia**; a página de 100 fechadas por `updated`
desc termina na `#738` (`2026-12-01T21:43:06Z`), abaixo do cursor, e a PR imediatamente acima dele
(`#872`) tem `mergedAt` exatamente igual ao `last_run`, logo **7 merges = 7 commits**, sem divergência de
contagem. `open_issues_count` 6, todas issues.

**Sinal e critérios:** critério 1 **não acionou** (`grep` dos 7 SHA de commit e dos 7 `merge_commit_sha`
em `catalogo/defeitos.csv` = 0; nenhuma das 24 linhas `D-xx` do `SixNG` trata de tecido/UDIM, Toksvig,
constraints de Blender ou peso de helper — `D-03` e `D-22` são vizinhas de assunto e não são tocadas);
critério 2 **acionou** (cinco dos sete commits são correção declarada: #873 `Fixes #870`, #877 `Fixes
#858`, #874 `Fixes #762`, #881 `Fixes #833` item 2, #879 `Refs #833`; as issues #870 e #858 fecharam no
mesmo minuto dos merges); critério 3 **não avaliável** (a tabela de pistas é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe como tabela em nenhum arquivo do acervo —
quadragésima sétima execução; nesta hora não há PR aberta em nenhum dos dois repositórios); critério 4
não acionou (maior atraso 7).

**`xbox-emulator` sem delta e sem escrita:** `compare` `identical` em `a618736d`
(`a618736df799d21d9a565d08893355fc3c96fdf5`), `pushed_at` parado em `2025-11-25T13:47:56Z`. O
`updated_at` mudou para `2026-12-08T19:12:19Z` (era `2026-12-07T23:11:13Z`) sem commit novo — movimento
de metadado, atribuição **NAO VERIFICADO**. 27 PRs abertas, com `#397` (head `5796a049`) e `#398` (head
`58006613`) como as únicas acima do cursor `#395` e `updated_at` igual ao `created_at` (já conferidas
pelo diff contra o catálogo em 2026-12-05 22:00). 0 merges desde `2026-11-26T04:15:00Z`: a página de 100
fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das
100 tem `merged_at`. 30 issues + 27 PRs = **57**, o `open_issues_count` lido; a issue mais recente segue
a `#400` (`2026-12-05T09:56:56Z`). Cursor parado.

**Falhas:** nenhuma de coleta. Nenhum 403 autenticado, nenhum retry, nenhum `_falhas.md`.

**Rate limit:** 4.998/5.000 no início (`used` 2) e 4.938/5.000 às `21:35:48Z` (`used` 62).

**O que ficou de fora:** os outros 3 slots de deep dive (livres). O `xbox-emulator` mantém o cursor
parado na triagem; o próximo ciclo decide.

**NAO VERIFICADO:** `cargo test --workspace` completo — só `cargo test -p sixng-core --lib` foi
executado (**739 passed / 0 failed / 7 ignored**, exit 0, com os três testes novos de `sixng-core`
passando). O `crates/sixng-gui` **não** foi compilado, então o teste novo do #879
(`rig_character_preserves_parented_helpers_and_falls_back_only_for_root_orphans`) não rodou. Também
seguem não verificados os números que as PRs alegam (`cargo test --workspace` com 917 passed na #874,
`check_metal_rust_pin.py`), o E2E de exportação com `packs.rpf` real, a verificação visual em GPU
alegada pela #881 e os checks de CI das sete PRs. O que **foi** executado além disso:
`python -m unittest scripts.tests.test_blender_helper_constraints` na árvore do head — 8 testes OK.

**Estado:** `runs` 84 → **85**; `updated` **`2026-12-08T21:40:00Z`**; `last_error` `null`.
`SixNG`: `last_commit` `0c216c3d` → **`0af362f14a980db8da5429aaf277f75ff81629c2`**, `last_run`
`2026-12-08T01:54:29Z` → **`2026-12-08T18:16:22Z`** (`mergedAt` da #882) e `last_pr_number` **parado em
872** (nenhuma PR aberta; não existe PR de número maior que a #882 na listagem de fechadas).
`xbox-emulator`: tudo parado (`a618736d`, `2026-11-26T04:15:00Z`, `395`). Os 13 `gone` tiveram
`checked_at` atualizado para `2026-12-08T21:40:00Z`. `backlog` segue `["omonkeyz/xbox-emulator"]`,
consumido por nenhum deep dive.

## Resultado do push

**Commit de documentos `602b22c` (`docs(updates): 2026-12-08 21:00`): sucesso.** Cinco arquivos
(`docs/updates/2026-12-08/21/_triagem.md` e `docs/updates/2026-12-08/21/SixNG.md` novos,
`docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`), 264 inserções e 96 remoções. A
`public` foi enviada como `0e128a4..602b22c public -> main` para `origin` (repositório público) e
`git ls-remote origin main` devolveu `602b22cb72462dc274734fc432348551f08f8ab1`, igual ao `HEAD` da
`public` no momento do push. A `main` recebeu **um** `git merge --no-ff public`
(`60c80bc`, `merge updates 2026-12-08 21:00`) e foi enviada como `501250d..60c80bc main -> main` para
`private`; `git ls-remote private main` devolveu `60c80bc0a2dc20b298031afda11b83aa02c22ca2`, igual ao
`HEAD` local da `main`.

Este parágrafo de fechamento foi escrito **depois** do merge único do ciclo. Para não abrir um segundo
merge na mesma execução, ele é enviado só para a `public` (segundo push a `origin main`, na mesma
rodada); a `main` privada fica em `60c80bc` e recebe este commit junto do delta do próximo ciclo, no
merge único daquela execução.
