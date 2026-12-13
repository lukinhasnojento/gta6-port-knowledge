# Última execução — 2026-12-13 01:00

**Hora da coleta:** `2026-12-13T01:07:35Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 01:07:35 GMT` no primeiro `gh api -i`; o relógio local da máquina está em UTC-3 e não
serve de referência). Slot de **01:00 de 2026-12-13**. Intervalo de **~59 min** desde a execução anterior
(`updated` era `2026-12-13T00:08:14Z`, slot de 00:00).

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404, os mesmos status da execução anterior; nenhum voltou). O
procedimento fala em "os 14" (e a tabela de nomes tem 15), mas `state/watch.json` tem **2 entradas em
`repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03.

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
  `2026-12-12T06:15:15Z`, ambos inalterados. **0 PRs novas**: 1 aberta, a `#919` (`created_at`
  `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), já documentada às
  21:00, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas são issues, não PRs
  (`#917` de `2026-12-12T13:18:14Z`, `#903` de `2026-12-10T12:05:26Z`, `#858`, `#833`, `#806`);
  `open_issues_count` **6**. **0 merges** depois de `2026-12-12T13:56:15Z`: a página de 100 PRs fechadas
  por `updated` desc termina em `2026-12-03T07:33:04Z`, abaixo do cursor; o merge mais recente dela é a
  `#916` (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a`), também abaixo, e a `#918` tem
  `merged_at` `2026-12-12T13:56:15Z` com `merge_commit_sha` `e78164c6`, exatamente o cursor e o próprio
  head. Cursor parado.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z` e `updated_at`
  `2026-12-12T00:31:10Z`, inalterados. **0 PRs novas**: 27 abertas, e só `#397` (head `5796a049`, base
  `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, base
  `a618736d`, `00:55:27Z`) estão acima do cursor `#395` — ambas de 2026-12-03 com `updated_at` igual ao
  `created_at`, já conferidas pelo diff em 2026-12-05 22:00. **0 merges** desde `2026-11-26T04:15:00Z`: a
  página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at`, tem a mais recente na
  `#277` (`2026-11-27T11:42:43Z`, fechada sem merge) e termina na `#269` (`updated_at`/`closed_at`
  `2026-11-25T13:08:42Z`), abaixo do `last_run`. Cursor parado.

**Triagem:** `docs/updates/2026-12-13/01/_triagem.md` (15 linhas de repositório, das quais 13 marcadas
`gone` / `NAO VERIFICADO`). **Falhas:** nenhuma de coleta — nenhum 403, nenhum retry, nenhum
`_falhas.md`. Rate limit autenticado lido em `5.000/5.000` (`used` 0) às `2026-12-13T01:08:35Z` e de novo
`5.000/5.000` (`remaining` 5000) às `01:10:14Z`; as 13 sondagens dos `gone` usaram `curl` sem token e a
cota anônima marcava `38/60` (`used` 22) às `01:09:11Z`. Nenhum pedido recusado.

**Critérios de deep dive:** o 1 não acionou (nenhum SHA e nenhum merge na janela; `catalogo/defeitos.csv`
com 306 linhas, 305 defeitos, 24 citando `SixNG`); o 2 não acionou (nenhum commit novo); o **3 segue não
avaliável** (a tabela de pistas é citada em `docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe —
a busca por "pistas" em `docs/automacao/` devolve só essa linha; **sexagésima primeira execução**); o 4
não acionou (maior atraso 0).

**Verificação executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos
(`default_branch`, `pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as
branches default; lista de PRs abertas (`pulls?state=open&per_page=100`) nos dois; página de 100 PRs
fechadas ordenada por `updated` desc para a janela de merges, mais a lista de todos os `merged_at` da
página; lista de issues abertas (`issues?state=open`) no `SixNG`; 13 requisições HTTP (`curl -L`) para o
status dos `gone`; `Date` do GitHub em quatro chamadas. Nada foi compilado, baixado por codeload ou
executado nesta hora — não havia código novo para ler.

**NAO VERIFICADO:** nada além do acima. Não há afirmação nesta execução que dependa de diff, build ou
teste; as afirmações de estado são todas de API/HTTP e estão com hash ou número.

**Nota de ferramenta:** a substituição de data em `state/watch.json` foi feita por `-replace` de string;
um `ParseExact` com cultura pt-BR falhou e escreveu o campo vazio antes da correção, e o `Set-Content`
acrescentou BOM. Os dois defeitos foram corrigidos no mesmo ciclo (JSON reconferido por `ConvertFrom-Json`
e o diff mostra `15/15` linhas, só `updated`, `runs` e os 13 `checked_at`), e ficam registrados porque
custaram uma reescrita do arquivo de estado.

## Resultado da publicação

- `git switch public` (estava na `main`) → `git add docs/updates state` → commit **`3ca7ece`**
  `docs(updates): 2026-12-13 01:00` (4 arquivos, **+117/−63**: `docs/updates/2026-12-13/01/_triagem.md`
  novo com 59 linhas, uma linha no `INDEX.md`, este arquivo reescrito e `state/watch.json`).
- `git push origin public:main` → **`34f48e7..3ca7ece  public -> main`**, sem force.
- `git switch main` → `git merge --no-ff public -m "merge updates 2026-12-13 01:00"` → **conflito**
  `CONFLICT (content)` em `state/last-run.md` (a `main` carregava a versão das 00:00 com a seção de
  publicação daquela hora; o `ort` não auto-mesclou porque as duas versões divergem no mesmo trecho).
  Resolvido com `git checkout --theirs state/last-run.md` — a versão da `public` desta hora, sem
  preservar o bloco das 00:00, para o arquivo não atribuir a esta hora hashes da hora anterior. Merge
  **`1e4daf8`** (pais `a380a9c` e `3ca7ece`).
- `git push private main` → **`a380a9c..1e4daf8  main -> main`**. Um único merge nesta execução, nenhum
  `reset --hard`, nenhum force-push, `main` nunca foi mesclada na `public`, nenhum comando
  `git reset --hard origin/main`.

**Fechamento:** este bloco substitui o marcador e registra o resultado verificado sem force-push. O
commit de estado equivalente é replicado na `public` logo depois, para que `docs/updates` e `state`
continuem idênticos nas duas branches.
