# Última execução — 2026-12-13 00:00

**Hora da coleta:** `2026-12-13T00:07:12Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 00:07:12 GMT` no primeiro pedido HTTP). Slot de **00:00 de 2026-12-13**, primeira hora
do dia UTC. Intervalo de **~58 min** desde a execução anterior (`updated` era `2026-12-12T23:09:23Z`,
slot de 23:00).

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404, os mesmos status da execução anterior; nenhum voltou; o
`ivall/xcl` responde 301 no endpoint antigo e 451 depois do redirect). O procedimento fala em "os 14" (e
a tabela de nomes tem 15), mas `state/watch.json` tem **2 entradas em `repos`** e 13 em `gone` desde a
segunda leva DMCA de 2026-12-03.

**Repositórios documentados:** **nenhum**. **0 de 4 slots** de deep dive usados — hora vazia.

**Commits na janela:** **0**. **Merges na janela:** **0**. **PRs abertas novas:** **0**. **Issues novas:**
**0**.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
Heads confirmados por `git ls-remote`: `SixNG` `e78164c64b51d4f181111f82b998549ff60f6aae` em
`refs/heads/master`, `xbox-emulator` `a618736df799d21d9a565d08893355fc3c96fdf5` em `refs/heads/main`.

**Por repositório:**

- `holdmysocks/SixNG` — `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2026-12-12T14:24:15Z` e `updated_at`
  `2026-12-12T06:15:15Z`, ambos inalterados desde a hora 22:00. **0 PRs novas**: 1 aberta, a `#919`
  (`created_at` `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), já
  documentada às 21:00, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas são
  issues, não PRs (`#917` de `2026-12-12T13:18:14Z`, `#903` de `2026-12-10T12:05:26Z`, `#858`, `#833`,
  `#806`); `open_issues_count` **6**. **0 merges** depois de `2026-12-12T13:56:15Z`: a página de 100 PRs
  fechadas por `updated` desc termina em `2026-12-03T07:33:04Z`, abaixo do cursor, e nenhuma tem
  `merged_at` acima dele; `pulls/918` confirma `merged_at` `2026-12-12T13:56:15Z` com `merge_commit_sha`
  `e78164c64b`, que é o próprio head. Cursor parado.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z` e `updated_at`
  `2026-12-12T00:31:10Z`, inalterados. **0 PRs novas**: 27 abertas, e só `#397` (head `5796a049`, base
  `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, base
  `a618736d`, `00:55:27Z`) estão acima do cursor `#395` — ambas de 2026-12-03 com `updated_at` igual ao
  `created_at`, já conferidas pelo diff em 2026-12-05 22:00. **0 merges** desde `2026-11-26T04:15:00Z`: a
  página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at`, tem a mais recente na
  `#277` (`2026-11-27T11:42:43Z`, fechada sem merge) e termina na `#269`
  (`updated_at`/`closed_at` `2026-11-25T13:08:42Z`), abaixo do `last_run`. Cursor parado.

**Triagem:** `docs/updates/2026-12-13/00/_triagem.md` (15 linhas de repositório, das quais 13 marcadas
`gone` / `NAO VERIFICADO`). **Falhas:** nenhuma de coleta — nenhum 403, nenhum retry, nenhum
`_falhas.md`. Rate limit lido duas vezes: `4.994/5.000` (`used` 6) no início da coleta e `4.998/5.000`
(`used` 2) às `2026-12-13T00:08:14Z` no fechamento — as duas leituras são do endpoint `rate_limit` e não
reconciliam entre si; nenhum pedido foi recusado em nenhuma delas.

**Critérios de deep dive:** o 1 não acionou (nenhum SHA e nenhum merge na janela; `catalogo/defeitos.csv`
com 306 linhas, 305 defeitos, 24 citando `SixNG`); o 2 não acionou (nenhum commit novo); o **3 segue não
avaliável** (a tabela de pistas é citada em `docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe —
a busca por "pistas" em `docs/automacao/` devolve só essa linha; **sexagésima execução**); o 4 não
acionou (maior atraso 0).

**Verificação executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos (`default_branch`,
`pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as branches default;
lista de PRs abertas (`pulls?state=open&per_page=100`) nos dois; página de 100 PRs fechadas ordenada por
`updated` desc para a janela de merges, mais `pulls/918` e `pulls/398` para a borda superior; lista de
issues abertas (`issues?state=open`) nos dois; 13 requisições HTTP para o status dos `gone`; `Date` do
GitHub em duas chamadas (início e fechamento). Nada foi compilado, baixado por codeload ou executado
nesta hora — não havia código novo para ler.

**NAO VERIFICADO:** nada além do acima. Não há afirmação nesta execução que dependa de diff, build ou
teste; as afirmações de estado são todas de API/HTTP e estão com hash ou número.

## Resultado da publicação

- `git switch public` (estava na `main`) → `git add docs/updates state` → commit **`1013b15`**
  `docs(updates): 2026-12-13 00:00` (4 arquivos, **+115/−75**: `docs/updates/2026-12-13/00/_triagem.md`
  novo com 60 linhas, uma linha no `INDEX.md`, este arquivo reescrito e `state/watch.json`).
- `git push origin public:main` → **`4e67689..1013b15  public -> main`**, sem force.
- `git switch main` → `git merge --no-ff public -m "merge updates 2026-12-13 00:00"` → **conflito**
  `CONFLICT (content)` em `state/last-run.md` (a `main` carregava a versão das 23:00 com a seção de
  publicação daquela hora; o `ort` não auto-mesclou porque as duas versões divergem no mesmo trecho).
  Resolvido com `git checkout --theirs state/last-run.md` — a versão da `public` desta hora, sem
  preservar o bloco das 23:00, para o arquivo não atribuir a esta hora hashes da hora anterior. Merge
  **`b4a1766`** (pais `3fb1d0d` e `1013b15`).
- `git push private main` → **`3fb1d0d..b4a1766  main -> main`**. Um único merge nesta execução, nenhum
  `reset --hard`, nenhum force-push, `main` nunca foi mesclada na `public`, nenhum comando
  `git reset --hard origin/main`.

**Fechamento:** este bloco substitui o marcador e registra o resultado verificado sem force-push. O
commit de estado equivalente é replicado na `public` logo depois, para que `docs/updates` e `state`
continuem idênticos nas duas branches.
