# Última execução — 2026-12-12 21:00

**Hora da coleta:** `2026-12-12T21:37:15Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sat, 12 Dec 2026 21:37:15 GMT` no primeiro pedido HTTP). Slot de **21:00 de 2026-12-12**.
Intervalo de **~27 h 28 min** desde a execução anterior (`updated` era `2026-12-11T18:08:54Z`, slot de
18:00) — nenhuma hora executou entre 19:00 de 11-12 e 20:00 de 12-12. O cursor antigo recuperou a janela
inteira: `compare` devolveu `ahead_by` 4 e nenhum `diverged`.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da execução anterior;
nenhum voltou). O procedimento fala em "os 14" (e a tabela de nomes tem 15), mas `state/watch.json` tem
**2 entradas em `repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03.

**Repositórios documentados:** **1** (`holdmysocks/SixNG`). **1 de 4 slots** de deep dive usados.

**Commits na janela:** **4**, todos no `SixNG`. **Merges na janela:** **4** (cada `merge_commit_sha`
idêntico ao SHA do commit squash: 4 merges = 4 commits). **PRs abertas novas:** 1 (`#919`). **Issues
abertas novas:** 1 (`#917`); `open_issues_count` do `SixNG` passou de 0 para **6**, o do `xbox-emulator`
segue **57** = 30 issues + 27 PRs.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
Heads confirmados por `git ls-remote`: `SixNG` `e78164c64b51d4f181111f82b998549ff60f6aae` em
`refs/heads/master`, `xbox-emulator` `a618736df799d21d9a565d08893355fc3c96fdf5` em `refs/heads/main`.

**Por repositório:**

- `holdmysocks/SixNG` — `compare/2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7...master` = `ahead`
  (`ahead_by` 4, `behind_by` 0, `total_commits` 4). Head saiu para `e78164c64b51d4f181111f82b998549ff60f6aae`.
  `pushed_at` `2026-12-12T14:24:15Z`, que é o envio do branch da PR `#919` (criada dois segundos depois,
  `14:24:17Z`); `updated_at` `2026-12-12T06:15:15Z`. **4 merges** acima do cursor
  `2026-12-10T22:33:24Z`: `#914` (`9b7c665d`, `2026-12-11T19:44:39Z`, +2212/−0), `#915` (`260f813e`,
  `20:24:11Z`, +965/−1), `#916` (`ec47169a`, `20:59:45Z`, +4/−4) e `#918` (`e78164c6`,
  `2026-12-12T13:56:15Z`, +639/−30). A página de 100 fechadas por `updated` desc termina em
  `2026-12-03T07:33:04Z`, abaixo do cursor anterior, logo a janela inteira foi coberta. **1 PR aberta**:
  `#919` (`Fixes #903`, head `efbd51e3`, base `e78164c6`, `mergeable_state` `blocked` com os três builds
  em `completed success`). Cursors: `last_commit` → `e78164c6…`, `last_run` → `2026-12-12T13:56:15Z`
  (`mergedAt` de `#918`), `last_pr_number` → `919`. 4 de 4 commits documentados; o teto de 40 não cortou,
  não há `commit_cursor`/`head_at_run`.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z`, inalterado;
  `updated_at` `2026-12-12T00:31:10Z`, sem escrita. **0 PRs novas**: 27 abertas, e só `#397`/`#398`
  (`2026-12-03T00:55Z`, heads `5796a049`/`58006613`) estão acima do cursor `#395`. **0 merges** desde
  `2026-11-26T04:15:00Z`: a página de 100 fechadas por `updated` desc devolve **zero** PRs com
  `merged_at` e termina em `2025-11-25T13:08:42Z`. Cursor parado.

**Critérios de priorização:** o **1** (hash de defeito do catálogo) não acionou — `9b7c665d`, `260f813e`,
`ec47169a` e `e78164c6` não aparecem em `catalogo/defeitos.csv`, e nenhuma das 24 linhas do `SixNG` trata
de tecido, tabela de estilo de groom ou composição de tatuagem. O **2** (correção/regressão/reversão)
acionou: `e78164c6` é `fix(groom,blender)` e a `#919` é `Fixes #903`; deep dive feito nas duas. O **3**
(PR aberto em área da tabela de pistas) **segue não avaliável**: a tabela é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir; a busca por "pistas" em
`docs/automacao/` devolve só essa linha (quinquagésima sétima execução). O **4** não acionou (maior
atraso 4).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
`4.970/5.000` (`used` 30) às `2026-12-12T21:39:47Z`.

**Verificação executada:** cinco diffs baixados por `Accept: application/vnd.github.v3.diff` e lidos
(`#916` 1.019 bytes e `#919` 18.142 bytes na íntegra; `#918` 39.189 bytes na íntegra; `#914` 88.513
bytes e `#915` 46.087 bytes por assinaturas, hunks de estrutura e trechos de implementação); estatística
e lista de arquivos de cada PR pela API de `files`; árvore do head `e78164c6` baixada por codeload
(tarball 4.541.492 bytes, somente leitura em `%TEMP%`, sem escrita no repositório monitorado);
`cargo test -p sixng-core --lib` nessa árvore = **771 passed / 0 failed / 8 ignored** (exit 0, 2,77 s),
com o teste novo de groom (`parse_style_records_uses_sys_header_dimensions_for_non_monotonic_curves`) e
os cinco de `clothsim` ok — `live_retail_cloth_sim_smoke` está entre os `ignored`; e
`python -m unittest discover -s scripts/tests -p test_blender_hair_curves.py` = **9 testes OK**.

**NAO VERIFICADO:** `cargo test --workspace` (o `sixng-gui` não foi compilado, então os 2 testes novos da
`#915` não rodaram), `check_metal_rust_pin.py`, o script Blender dentro do `bpy` (o unittest roda sem
Blender e cobre só as funções puras), o E2E com `packs.rpf` real, o comportamento visual da física de
tecido e da tatuagem em GPU e a ligação da `#919` com a issue `#903` (o diff não toca cabelo).

## Resultado da publicação

- `git switch public` (estava na `main`) → `git add docs/updates state` → commit **`0f21d12`**
  `docs(updates): 2026-12-12 21:00` (5 arquivos, **+220/-79**: `docs/updates/2026-12-12/21/_triagem.md`
  e `SixNG.md` novos, uma linha no `INDEX.md`, este arquivo reescrito e `state/watch.json`).
- `git push origin public:main` → **`0364f00..0f21d12  public -> main`**, sem force.
- `git switch main` → `git merge --no-ff public -m "merge updates 2026-12-12 21:00"` → merge
  **`6da59d4`** (pais `d4f9ccd` e `0f21d12`). Houve **um conflito**, em `state/last-run.md`: a `main`
  ainda carregava a seção "Resultado da publicação" da execução de 18:00 de 2026-12-11 e a `public`
  trazia o arquivo reescrito por inteiro. Resolvido com **`git checkout --theirs -- state/last-run.md`**
  (em um merge feito na `main`, o "theirs" é a `public`); conferido depois que o arquivo é a versão das
  21:00 e que não sobrou marcador de conflito.
- `git push private main` → **`d4f9ccd..6da59d4  main -> main`**. Um único merge nesta execução, nenhum
  `reset --hard`, nenhum force-push, `main` nunca foi mesclada na `public`.
- Esta seção é gravada em um commit **posterior** ao push, de propósito: registra o resultado verificado
  sem precisar de force-push. Esse commit (só `state/last-run.md`) vai para `origin/main` (branch
  `public` → `main` público) e é alinhado na `main` privada por um commit de estado equivalente.

**Fechamento:** o conteúdo final de `docs/updates` e `state` é idêntico nas duas branches —
`git diff public main -- docs/updates state` = **vazio** no merge `6da59d4`. Os commits que gravam este
fechamento são posteriores e não alteram nenhum dos fatos acima.
