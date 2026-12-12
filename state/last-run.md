# Última execução — 2026-12-12 23:00

**Hora da coleta:** `2026-12-12T23:07:02Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sat, 12 Dec 2026 23:07:02 GMT` no primeiro pedido HTTP). Slot de **23:00 de 2026-12-12**. Intervalo de
**~59 min** desde a execução anterior (`updated` era `2026-12-12T22:08:06Z`, slot de 22:00) — segunda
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
  `2026-12-12T06:15:15Z`, ambos inalterados desde a hora 22:00. **0 PRs novas**: 1 aberta, a `#919`
  (`created_at` `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), já
  documentada às 21:00, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas são
  issues, não PRs (`#917` de `2026-12-12T13:18:14Z`, `#903`, `#858`, `#833`, `#806`);
  `open_issues_count` **6**. **0 merges** depois de `2026-12-12T13:56:15Z`: a PR mais recente da página
  de 100 fechadas por `updated` desc é a `#918` (`updated_at` `2026-12-12T13:56:17Z`), cujo `mergedAt` é
  **exatamente** o `last_run`, e a página termina em `2026-12-03T07:33:04Z`, abaixo do cursor, cobrindo a
  janela. Cursor parado.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z` e `updated_at`
  `2026-12-12T00:31:10Z`, inalterados. **0 PRs novas**: 27 abertas, e só `#397` (head `5796a049`, base
  `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, `00:55:27Z`)
  estão acima do cursor `#395` — ambas de 2026-12-03 com `updated_at` igual ao `created_at`, já
  conferidas pelo diff contra o catálogo em 2026-12-05 22:00. **0 merges** desde `2026-11-26T04:15:00Z`:
  a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido, tem a mais
  recente na `#277` (`2026-11-27T11:42:43Z`, fechada sem merge) e termina na `#269`
  (`updated_at`/`closed_at` `2026-11-25T13:08:42Z`, `created_at` `2026-11-23T09:08:57Z`, `merged_at`
  nulo), abaixo do `last_run`. `open_issues_count` 57 = 30 issues + 27 PRs; a issue mais recente segue a
  `#400`, de `2026-12-05T09:56:56Z`. Cursor parado.

**Correção de registro:** os documentos das horas anteriores gravaram a data de fechamento da `#269`
como `2025-11-25T13:08:42Z`; a leitura desta hora, feita duas vezes (lista paginada de 100 fechadas e
`pulls/269`), é **`2026-11-25T13:08:42Z`**, consistente com `created_at` `2026-11-23T09:08:57Z`. A
conclusão anterior não muda: qualquer das duas datas está abaixo do `last_run` `2026-11-26T04:15:00Z` e a
página não traz nenhuma PR mesclada.

**Critérios de priorização:** o **1** (hash de defeito do catálogo) não acionou — não há commit nem merge
na janela, logo não há hash a cruzar com `catalogo/defeitos.csv` (306 linhas, 24 delas citam `SixNG`). O
**2** (correção/regressão/reversão) não acionou: nenhum commit novo em nenhum dos dois. O **3** (PR aberto
em área da tabela de pistas) **segue não avaliável**: a tabela é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir; a busca por "pistas" em
`docs/automacao/` devolve só essa linha (quinquagésima nona execução), e as três PRs abertas acima dos
cursores (`#919`, `#397`, `#398`) já foram lidas pelo diff. O **4** não acionou (maior atraso 0).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit `4.994/5.000`
(`used` 6) às `2026-12-12T23:09Z`, com a janela recém-resetada (`5.000/5.000` no primeiro pedido).

**Verificação executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos (branch,
`pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as branches default;
lista de PRs abertas (`pulls?state=open&per_page=100`) e página de 100 PRs fechadas ordenada por `updated`
desc para a janela de merges, mais `pulls/269` e `pulls/277` para conferir a borda inferior; lista de
issues abertas (`issues?state=open&sort=created&direction=desc`) nos dois; 13 requisições `gh api -i` para
o status HTTP dos `gone`. Nada foi compilado, baixado por codeload ou executado nesta hora — não havia
código novo para ler.

**NAO VERIFICADO:** nada além do acima. Não há afirmação nesta execução que dependa de diff, build ou
teste; as afirmações de estado são todas de API/HTTP e estão com hash ou número.

## Resultado da publicação

- `git switch public` (estava na `main`) → `git add docs/updates state` → commit **`7773cfa`**
  `docs(updates): 2026-12-12 23:00` (4 arquivos, **+116/−59**: `docs/updates/2026-12-12/23/_triagem.md`
  novo com 67 linhas, uma linha no `INDEX.md`, este arquivo reescrito e `state/watch.json`).
- `git push origin public:main` → **`05da643..7773cfa  public -> main`**, sem force.
- `git switch main` → `git merge --no-ff public -m "merge updates 2026-12-12 23:00"` → merge
  **`cccc6df`** (pais `90a1a33` e `7773cfa`). Sem conflito, mas o `ort` **auto-mesclou** este arquivo e
  concatenou a versão das 23:00 com a seção "Resultado da publicação" da execução das 22:00, que a `main`
  carregava; a seção velha foi removida e substituída por esta antes do push privado, para o arquivo não
  atribuir a esta hora os hashes da hora anterior.
- `git push private main` → **`90a1a33..cccc6df  main -> main`**. Um único merge nesta execução, nenhum
  `reset --hard`, nenhum force-push, `main` nunca foi mesclada na `public`.

**Fechamento:** o commit que removeu a seção das 22:00 e gravou este bloco é **posterior** ao push, de
propósito: registra o resultado verificado sem precisar de force-push. Ele vai para `origin/main` (branch
`public` → `main` público) e é replicado na `main` privada por um commit de estado equivalente, para que
`docs/updates` e `state` continuem idênticos nas duas branches.
