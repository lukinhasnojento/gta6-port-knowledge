# Ãšltima execuÃ§Ã£o â€” 2026-12-13 21:00

**Hora da coleta:** `2026-12-13T21:13:36Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 21:13:36 GMT` em `api.github.com`; a Ãºltima conferÃªncia de rate limit foi Ã s
`21:16:50Z`; o relÃ³gio local da mÃ¡quina estÃ¡ em UTC-3 e nÃ£o serve de referÃªncia). Slot de **21:00 de
2026-12-13**. Intervalo de **~29 min** desde a publicaÃ§Ã£o anterior (`updated` era
`2026-12-13T20:44:10Z`, slot de 20:00, cuja coleta foi Ã s `20:38:54Z`). O slot de 20:00 publicou
enquanto esta execuÃ§Ã£o comeÃ§ava: a Ã¡rvore estava suja com `docs/updates/2026-12-13/20/_triagem.md` e a
linha de 20:00 no `INDEX.md` Ã s `21:14Z`, e a publicaÃ§Ã£o dele (`85b9358` na `public`, merge `cb328c0`
na `main`, estado `2e06323` com `runs` 105) terminou Ã s `21:15Z`. Esta execuÃ§Ã£o sÃ³ coletou depois disso,
para nÃ£o misturar as duas horas no mesmo commit.

**RepositÃ³rios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404, os mesmos status da execuÃ§Ã£o anterior; nenhum voltou). O
procedimento fala em "os 14" (e a tabela de nomes tem 15), mas `state/watch.json` tem **2 entradas em
`repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03 â€” 15 no total, todas contabilizadas.

**RepositÃ³rios documentados:** **nenhum**. **0 de 4 slots** de deep dive usados â€” hora vazia.

**Commits na janela:** **0**. **Merges na janela:** **0**. **PRs abertas novas:** **0**. **Issues
novas:** **0**.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correÃ§Ã£o de branch foi necessÃ¡ria. `repos` tem 2 entradas, igual Ã 
leitura inicial â€” sem reduÃ§Ã£o, escrita legÃ­tima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.
Heads confirmados por `git ls-remote`: `SixNG` `e78164c64b51d4f181111f82b998549ff60f6aae` em
`refs/heads/master`, `xbox-emulator` `a618736df799d21d9a565d08893355fc3c96fdf5` em `refs/heads/main`.

**Por repositÃ³rio:**

- `holdmysocks/SixNG` â€” `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2026-12-12T14:24:15Z` e `updated_at`
  `2026-12-12T06:15:15Z`, ambos inalterados hÃ¡ mais de 16 h. **0 PRs novas**: 1 aberta, a `#919`
  (`created_at` `2026-12-12T14:24:17Z`, `updated_at` `15:05:36Z`, head `efbd51e3`, base `e78164c6`), jÃ¡
  documentada, com `last_pr_number` em **919**. As outras cinco entradas de `issues` abertas sÃ£o issues,
  nÃ£o PRs (`#858` com `updated_at` `2026-12-12T17:33:10Z`, `#833` e `#806` em `14:29:57Z` de 12-12,
  `#903` em `14:24:19Z`, `#917`); `open_issues_count` **6**. **0 merges** depois de
  `2026-12-12T13:56:15Z`: a pÃ¡gina de 100 PRs fechadas por `updated` desc tem a mais recente na `#918`
  (`updated_at` `2026-12-12T13:56:17Z`, `merged_at` `2026-12-12T13:56:15Z`, `merge_commit_sha`
  `e78164c6` â€” o prÃ³prio head e exatamente o `last_run`); o merge anterior a ela Ã© a `#916`
  (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a`), e a pÃ¡gina termina em
  `2026-12-03T07:33:04Z`, abaixo do cursor. `PushEvent` mais recente da amostra pÃºblica:
  `2026-12-12T13:56:16Z` (o merge da `#918`). Cursor parado.
- `omonkeyz/xbox-emulator` â€” `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical`
  (`ahead_by` 0, `behind_by` 0, `total_commits` 0). `pushed_at` `2025-11-25T13:47:56Z` e `updated_at`
  `2026-12-13T19:18:39Z` (subiu na hora 20:00 e nÃ£o mudou nesta), sem escrita â€” o `WatchEvent` de
  `lh631` em `2026-12-13T14:15:02Z` continua sendo o primeiro item de
  `repos/omonkeyz/xbox-emulator/events?per_page=5` e nÃ£o hÃ¡ `PushEvent` depois de `2025-11-25`, ou seja,
  metadado sem commit: a atribuiÃ§Ã£o do `19:18:39Z` Ã© **NAO VERIFICADO**. **0 PRs novas**: 27 abertas, e
  sÃ³ `#397` (head `5796a049`, base `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:24Z`) e
  `#398` (head `58006613`, `00:55:27Z`) estÃ£o acima do cursor `#395` â€” ambas de 2026-12-03 com
  `updated_at` igual ao `created_at`, jÃ¡ conferidas pelo diff em 2026-12-05 22:00. **0 merges** desde
  `2026-11-26T04:15:00Z`: a pÃ¡gina de 100 fechadas por `updated` desc devolve **zero** PRs com
  `merged_at`, tem a mais recente na `#277` (`2026-11-27T11:42:43Z`, fechada sem merge) e termina na
  `#269` (`updated_at`/`closed_at` `2026-11-25T13:08:42Z`), abaixo do `last_run`. `open_issues_count`
  **57** = 30 issues + 27 PRs; o item mais recente em `updated_at` segue a `#396` (`closed`,
  `2026-12-08T12:22:30Z`). Cursor parado.

**Triagem:** `docs/updates/2026-12-13/21/_triagem.md` (15 linhas de repositÃ³rio, das quais 13 marcadas
`gone` / `NAO VERIFICADO`). **Falhas:** nenhuma de coleta â€” nenhum 403, nenhum retry, nenhum
`_falhas.md`. Rate limit autenticado **4.996/5.000 restantes** (`used` 4, pelo header
`X-RateLimit-Remaining` da chamada Ã s `21:16:50Z`), janela recÃ©m-reiniciada; nenhum pedido recusado.

**CritÃ©rios de deep dive:** o 1 nÃ£o acionou (nenhum SHA e nenhum merge na janela;
`catalogo/defeitos.csv` com 306 linhas, 305 defeitos, 24 citando `SixNG` e 24 citando `xbox-emulator`);
o 2 nÃ£o acionou (nenhum commit novo); o **3 segue nÃ£o avaliÃ¡vel** (a tabela de pistas Ã© citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e nÃ£o existe â€” a busca por "pistas" em
`docs/automacao/*.md` e `docs/*.md` devolve sÃ³ essa linha; **sexagÃ©sima oitava execuÃ§Ã£o**); o 4 nÃ£o
acionou (maior atraso 0).

**VerificaÃ§Ã£o executada:** `git ls-remote` nos dois heads; `gh api repos/<o>/<r>` de ambos
(`default_branch`, `pushed_at`, `updated_at`, `open_issues_count`); `compare` dos dois cursores contra as
branches default; lista de PRs abertas (`pulls?state=open&per_page=100`) nos dois; pÃ¡gina de 100 PRs
fechadas ordenada por `updated` desc para a janela de merges, com exame de todos os `merged_at` da
pÃ¡gina; lista de issues (`issues?state=all&sort=updated&direction=desc`) nos dois; amostra de 5 eventos
pÃºblicos nos dois; 13 requisiÃ§Ãµes `gh api -i` para o status dos `gone`; `Date` do GitHub em duas
chamadas; headers de rate limit. Nada foi compilado, baixado por codeload ou executado nesta hora â€” nÃ£o
havia cÃ³digo novo para ler.

**NAO VERIFICADO:** a atribuiÃ§Ã£o do `updated_at` `2026-12-13T19:18:39Z` do `xbox-emulator` (metadado sem
`PushEvent` correspondente na amostra de eventos). Nada alÃ©m do acima: nÃ£o hÃ¡ afirmaÃ§Ã£o nesta execuÃ§Ã£o
que dependa de diff, build ou teste; as afirmaÃ§Ãµes de estado sÃ£o todas de API/HTTP e estÃ£o com hash ou
nÃºmero.
