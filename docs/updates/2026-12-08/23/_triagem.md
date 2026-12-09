# Triagem de 2026-12-08 23:00

Coleta iniciada em `2026-12-08T23:07:09Z` (UTC real pelo header `Date` do GitHub, que marcava
`Tue, 08 Dec 2026 23:07:09 GMT` no primeiro pedido HTTP; o relógio local mostra o mesmo valor numérico
rotulado `-03:00` em `2026-12-08 23:07`, e a leitura vale pelo header). Estado lido: `baselined: true`,
`runs: 86`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada é a de 2026-12-08
22:00 (`updated` `2026-12-08T22:09:32Z`): **58 min de intervalo**, janela praticamente de uma hora.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da hora 22:00, nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/0af362f1...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `0af362f14a980db8da5429aaf277f75ff81629c2`, confirmado por `git ls-remote` em `refs/heads/master` (e o tag `v0.43.1` em `014196fb`); o head é o squash `chore: bump version to 0.44.2 (#882)` de `2026-12-08T18:16:21Z`; `pushed_at` `2026-12-08T18:16:28Z`, o mesmo da hora 22:00 | **0** — `pulls?state=open&per_page=100` devolve lista vazia; `open_issues_count` 6, todas issues (#883, #880, #878, #875, #833, #806) | **0** desde `2026-12-08T18:16:22Z` — a PR mais recente da página de 100 fechadas por `updated` desc é a `#882`, cujo `mergedAt` é **exatamente o cursor** (documentada às 21:00), e a página termina na `#748` (`2026-12-02T01:00:26Z`), abaixo do cursor | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z` e `updated_at` `2026-12-08T19:12:19Z`, os mesmos da hora 22:00 | **0 novas** — **27** abertas no total, das quais só `#397` (`created_at` `2026-12-03T00:55:24Z`, head `5796a049`) e `#398` (`00:55:27Z`, head `58006613`) estão acima do cursor `#395`, ambas com `updated_at` igual ao `created_at`; já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `DexNom/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `uiliannn/VItoriaBr` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `fxceless/victory-fork` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `brcly/TuxBox` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |

## Sinais

- **Soma de `ahead_by` mensurável: 0 commits.** Nenhum `diverged`, nenhum histórico reescrito, nenhum
  cursor a avançar.
- **Hora estática em escrita, com um metadado novo.** Os dois `compare` dão `identical`. O `updated_at`
  do `SixNG` subiu de `2026-12-08T18:25:58Z` para `2026-12-08T23:00:50Z`, e a amostra de 30 eventos traz
  o evento que explica o salto: `WatchEvent` de `shadow9owo` em `2026-12-08T23:00:49Z`. Depois do
  `PushEvent` de `2026-12-08T16:59:47Z` não há **nenhum** `PushEvent` na amostra — só
  `IssueCommentEvent` (`18:42:57Z`, `18:51:17Z`), `IssuesEvent` (`18:50:55Z`) e o `WatchEvent` acima.
  Ou seja: movimento de metadado, **sem escrita** — o `pushed_at` continua em `18:16:28Z` e o `compare`
  em `identical`.
- **`xbox-emulator` sem escrita e sem metadado novo:** `pushed_at` e `updated_at`
  (`2026-12-08T19:12:19Z`) idênticos à hora 22:00. 27 PRs abertas + 30 issues = **57**, igual ao
  `open_issues_count`; a issue mais recente segue a `#400` (`2026-12-05T09:56:56Z`), nenhuma nova.
- **Issues abertas do `SixNG`:** inalteradas — `#883` (`actual hair density on export`, 4 comentários,
  `updated_at` `18:21:54Z`), `#880` (0), `#878` (4), `#875` (1), `#833` (12, `updated_at` `18:51:18Z`) e
  `#806` (11). Todas com `updated_at` anterior ao início desta coleta, nenhuma criada na janela.
- **Critério 1** (hash de defeito do catálogo): não acionou — nenhum SHA e nenhum merge na janela;
  `catalogo/defeitos.csv` tem 306 linhas e 24 delas citam `SixNG`.
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo em nenhum dos dois.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e continua sem existir como tabela em
  nenhum arquivo do acervo (quadragésima nona execução). Nesta hora não há PR aberta no `SixNG`, e as
  duas do `xbox-emulator` acima do cursor já foram conferidas pelo diff contra o catálogo em 2026-12-05
  22:00 (`#397` põe `IID_FACTORY_X_GDK2504` no `factory_qi` do `xcrdapi`; `#398` repete
  `CreateCommandList` com o IID do PC quando a primeira chamada devolve `E_NOINTERFACE`), sem casar com
  `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum — **0 de 4 slots** usados. Ambos os repositórios ficam com o cursor
parado; a triagem registra o atraso (zero) e o próximo ciclo decide.

**Falhas:** nenhuma de coleta nesta hora. Nenhum 403, nenhum retry, nenhum `_falhas.md`.
