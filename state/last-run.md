# Última execução — 2026-12-12 22:00

**Hora da coleta:** `2026-12-12T22:07:04Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sat, 12 Dec 2026 22:07:04 GMT` no primeiro pedido HTTP). Slot de **22:00 de 2026-12-12**. Intervalo de
**~27 min** desde a execução anterior (`updated` era `2026-12-12T21:39:47Z`, slot de 21:00) — a primeira
hora em sequência depois de um buraco de 27 h.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da execução anterior;
nenhum voltou). O procedimento fala em "os 14" (e a tabela de nomes tem 15), mas `state/watch.json` tem
**2 entradas em `repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03.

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
  `2026-12-12T06:15:15Z`, ambos inalterados desde a hora 21:00. **0 PRs novas**: 1 aberta, a `#919`
  (`created_at` `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), já
  documentada às 21:00, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas são
  issues, não PRs (`#917` de `2026-12-12T13:18:14Z`, `#903`, `#858`, `#833`, `#806`);
  `open_issues_count` **6**. **0 merges** depois de `2026-12-12T13:56:15Z`: a PR mais recente da página
  de 100 fechadas por `updated` desc é a `#918`, cujo `mergedAt` é **exatamente** o `last_run`, e a
  página termina em `2026-12-03T07:33:04Z`, abaixo do cursor, cobrindo a janela. Cursor parado.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z` e `updated_at`
  `2026-12-12T00:31:10Z`, inalterados. **0 PRs novas**: 27 abertas, e só `#397` (head `5796a049`, base
  `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, `00:55:27Z`)
  estão acima do cursor `#395` — ambas de 2026-12-03 com `updated_at` igual ao `created_at`, já
  conferidas pelo diff contra o catálogo em 2026-12-05 22:00. **0 merges** desde `2026-11-26T04:15:00Z`:
  a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido e termina
  em `2025-11-25T13:08:42Z`, abaixo do `last_run`. `open_issues_count` 57 = 30 issues + 27 PRs; a issue
  mais recente segue a `#400`, de `2026-12-05T09:56:56Z`. Cursor parado.

**Critérios de priorização:** o **1** (hash de defeito do catálogo) não acionou — não há commit nem merge
na janela, logo não há hash a cruzar com `catalogo/defeitos.csv`. O **2** (correção/regressão/reversão)
não acionou: nenhum commit novo em nenhum dos dois. O **3** (PR aberto em área da tabela de pistas)
**segue não avaliável**: a tabela é citada em `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem
existir; a busca por "pistas" em `docs/automacao/` devolve só essa linha (quinquagésima oitava execução),
e as três PRs abertas acima dos cursores (`#919`, `#397`, `#398`) já foram lidas pelo diff. O **4** não
acionou (maior atraso 0).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit `4.983/5.000`
(`used` 17) às `2026-12-12T22:08Z`.

**Verificação executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos (branch,
`pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as branches default;
lista de PRs abertas (`pulls?state=open&per_page=100`) e página de 100 PRs fechadas ordenada por `updated`
desc para a janela de merges; `issues?state=open&sort=created&direction=desc` nos dois; 13 requisições
`gh api -i` para o status HTTP dos `gone`. Nada foi compilado, baixado por codeload ou executado nesta
hora — não havia código novo para ler.

**NAO VERIFICADO:** nada além do acima. Não há afirmação nesta execução que dependa de diff, build ou
teste; as afirmações de estado são todas de API/HTTP e estão com hash ou número.

## Resultado da publicação

- `git switch public` (estava na `main`) → `git add docs/updates state` → commit **`02f6953`**
  `docs(updates): 2026-12-12 22:00` (4 arquivos, **+119/-90**: `docs/updates/2026-12-12/22/_triagem.md`
  novo com 59 linhas, uma linha no `INDEX.md`, este arquivo reescrito e `state/watch.json`).
- `git push origin public:main` → **`7831005..02f6953  public -> main`**, sem force.
- `git switch main` → `git merge --no-ff public -m "merge updates 2026-12-12 22:00"` → merge
  **`5a11eaa`** (pais `9509b0e` e `02f6953`). Houve **um conflito**, em `state/last-run.md`: a `main`
  ainda carregava o arquivo da execução das 21:00 com a seção "Resultado da publicação" e a `public`
  trazia o arquivo reescrito por inteiro. Resolvido com **`git checkout --theirs -- state/last-run.md`**
  (em um merge feito na `main`, o "theirs" é a `public`); conferido depois que o arquivo é a versão das
  22:00 (primeira linha `# Última execução — 2026-12-12 22:00`) e que não sobrou marcador de conflito.
- `git push private main` → **`9509b0e..5a11eaa  main -> main`**. Um único merge nesta execução, nenhum
  `reset --hard`, nenhum force-push, `main` nunca foi mesclada na `public`.
- `git diff public main -- docs/updates state` = **vazio** no merge `5a11eaa`.

**Fechamento:** esta seção é gravada em um commit **posterior** ao push, de propósito: registra o
resultado verificado sem precisar de force-push. Esse commit (só `state/last-run.md`) vai para
`origin/main` (branch `public` → `main` público) e é alinhado na `main` privada por um commit de estado
equivalente, para que `docs/updates` e `state` continuem idênticos nas duas branches.
