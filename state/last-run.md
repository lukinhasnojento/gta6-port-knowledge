# Última execução — 2026-12-13 17:00

**Hora da coleta:** `2026-12-13T17:14:48Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 17:14:48 GMT` em `api.github.com`; o relógio local da máquina está em UTC-3 e não
serve de referência), com a última conferência às `17:16:37Z`. Slot de **17:00 de 2026-12-13**. Intervalo
de **~14 h 05 min** desde a execução anterior (`updated` era `2026-12-13T03:09:24Z`, slot de 03:00): os
slots de 04:00 a 16:00 não rodaram. Nada ficou para trás — os dois cursores já estavam nos heads desde as
03:00, então o buraco é de agendamento, não de coleta.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404, os mesmos status da execução anterior; nenhum voltou). O
procedimento fala em "os 14" (e a tabela de nomes tem 15), mas `state/watch.json` tem **2 entradas em
`repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03 — 15 no total, todas contabilizadas.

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
  `2026-12-12T06:15:15Z`, ambos inalterados há mais de 15 h. **0 PRs novas**: 1 aberta, a `#919`
  (`created_at` `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), já
  documentada às 21:00, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas são
  issues, não PRs (`#917` de `2026-12-12T13:18:14Z`, `#903` de `2026-12-10T12:05:26Z`, `#858` — último
  comentário de `dtw35` em `2026-12-12T17:32:08Z`, antes desta janela —, `#833`, `#806`);
  `open_issues_count` **6**. **0 merges** depois de `2026-12-12T13:56:15Z`: a página de 100 PRs fechadas
  por `updated` desc tem a mais recente na `#918` (`updated_at` `2026-12-12T13:56:17Z`, `merged_at`
  `2026-12-12T13:56:15Z`, `merge_commit_sha` `e78164c6` — o próprio head e exatamente o `last_run`); o
  merge anterior a ela é a `#916` (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a`), e a página
  termina em `2026-12-03T07:33:04Z`, abaixo do cursor. Cursor parado.
- `omonkeyz/xbox-emulator` — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z`, inalterado;
  `updated_at` subiu para `2026-12-13T14:15:02Z` **sem escrita**: é o `WatchEvent` de `lh631` em
  `2026-12-13T14:15:02Z`, primeiro item de `repos/omonkeyz/xbox-emulator/events?per_page=30`, e não há
  `PushEvent` depois de `2025-11-25`. **0 PRs novas**: 27 abertas, e só `#397` (head `5796a049`, base
  `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e `#398` (head `58006613`, `00:55:27Z`)
  estão acima do cursor `#395` — ambas de 2026-12-03 com `updated_at` igual ao `created_at`, já conferidas
  pelo diff em 2026-12-05 22:00. **0 merges** desde `2026-11-26T04:15:00Z`: a página de 100 fechadas por
  `updated` desc devolve **zero** PRs com `merged_at`, tem a mais recente na `#277`
  (`2026-11-27T11:42:43Z`, fechada sem merge) e termina na `#269` (`updated_at`/`closed_at`
  `2026-11-25T13:08:42Z`), abaixo do `last_run`. `open_issues_count` **57** = 30 issues + 27 PRs; a issue
  mais recente segue a `#400` de `2026-12-05T09:56:56Z`. Cursor parado.

**Triagem:** `docs/updates/2026-12-13/17/_triagem.md` (15 linhas de repositório, das quais 13 marcadas
`gone` / `NAO VERIFICADO`). **Falhas:** nenhuma de coleta — nenhum 403, nenhum retry, nenhum
`_falhas.md`. Rate limit autenticado `5.000/5.000` (`used` 0, `remaining` 5.000) às
`2026-12-13T17:14:48Z`; nenhum pedido recusado.

**Critérios de deep dive:** o 1 não acionou (nenhum SHA e nenhum merge na janela; `catalogo/defeitos.csv`
com 306 linhas, 305 defeitos, 24 citando `SixNG` e 24 citando `xbox-emulator`); o 2 não acionou (nenhum
commit novo); o **3 segue não avaliável** (a tabela de pistas é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe — a busca por "pistas" em `docs/automacao/`
devolve só essa linha; **sexagésima quarta execução**); o 4 não acionou (maior atraso 0).

**Verificação executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos
(`default_branch`, `pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as
branches default; lista de PRs abertas (`pulls?state=open&per_page=100`) nos dois; página de 100 PRs
fechadas ordenada por `updated` desc para a janela de merges, mais o exame de todos os `merged_at` da
página; lista de issues (`issues?state=all&sort=updated&direction=desc`) nos dois; amostra de 30 eventos
públicos nos dois repositórios; 13 requisições `gh api -i` para o status dos `gone`; `Date` do GitHub em
três chamadas; `rate_limit`. Nada foi compilado, baixado por codeload ou executado nesta hora — não havia
código novo para ler.

**NAO VERIFICADO:** nada além do acima. Não há afirmação nesta execução que dependa de diff, build ou
teste; as afirmações de estado são todas de API/HTTP e estão com hash ou número.

**Nota de ferramenta:** a escrita de `state/watch.json` foi feita por substituição de string em UTF-8 sem
BOM (o diff toca só `updated`, `runs`, os 13 `checked_at` e as duas `pendencia`). Na primeira tentativa a
substituição das duas `pendencia` engoliu a aspa de fechamento do valor JSON; o arquivo foi reparado na
mesma execução e reconferido por `ConvertFrom-Json` (`updated` `2026-12-13T17:16:37Z`, `runs` 102,
`repos` 2, `gone` 13, `backlog` 0, `last_error` null), e o `git diff` mostra 17 linhas trocadas por 17, só
os campos previstos.

## Resultado da publicação

Preenchido depois do push, em commit de estado próprio na `main` (este arquivo é gravado antes de
publicar, para não inventar hash).
