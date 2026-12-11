# Triagem de 2026-12-11 18:00

Coleta em `2026-12-11T18:07:17Z` (UTC real pelo header `Date` do GitHub, que marcava
`Fri, 11 Dec 2026 18:07:17 GMT` — o relógio local da máquina marca `18:07` com rótulo de fuso
`-03:00`, e é o header que manda). Slot de 18:00 de 2026-12-11. Estado lido: `baselined: true`,
`runs: 93`, **2 entradas** em `repos` e 13 em `gone`. Execução anterior publicada às
`2026-12-11T17:09:03Z` (slot de 17:00): intervalo de **~58 min**.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP com `gh api -i`: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Os mesmos treze status da execução anterior; nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` confirmado por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-10T22:33:29Z` (o mesmo das horas 01:00, 16:00 e 17:00); `updated_at` mudou para `2026-12-11T18:00:44Z` **sem escrita** (nenhum evento público na amostra de 30 cobre o horário — o mais recente é o `WatchEvent` de `BossDaily` em `2026-12-11T03:49:08Z` — e as releases mais recentes são `v0.48.0` `2026-12-10T22:33:52Z` e `v0.47.1` `2026-12-10T15:34:03Z`, `updated_at` `22:52:18Z` e `17:17:52Z`; atribuição **NAO VERIFICADO**); `open_issues_count` **0** | **0** — `pulls?state=open&per_page=100` devolve lista vazia | **0** — a PR mais recente da página de 100 fechadas por `updated` desc é a `#912`, com `merged_at` **`2026-12-10T22:33:24Z`, exatamente o `last_run`** (já documentada às 23:00 de 2026-12-10); a página termina em `2026-12-03T00:30:36Z` | **NÃO** | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` confirmado por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`; `updated_at` `2026-12-11T14:44:37Z`, **inalterado desde a hora 16:00** e sem escrita (a amostra de 20 eventos públicos termina no `WatchEvent` de `mfandino94` em `2026-12-10T22:09:12Z` e não cobre o horário; atribuição **NAO VERIFICADO**); `open_issues_count` **57** | **0 novas** — 27 abertas no total; só `#397` (`created_at` `2026-12-03T00:55:24Z`, head `5796a0498f09d82ef84afba11823963c6a90dfd6`, `updated_at` igual ao `created_at`) e `#398` (`00:55:27Z`, head `58006613285590b8c7bf9f11381fb9e5ddc1a163`, `updated_at` igual ao `created_at`) estão acima do cursor `#395`, ambas com base `a618736d` e já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run` | **NÃO** | fila |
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
  merge na janela. Os dois cursores de commit apontam para os heads atuais, reconfirmados por
  `git ls-remote`. Os dois `pushed_at` não mudaram.
- **Critério 1** (hash de defeito do catálogo): não acionou — não há commit nem merge na janela.
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir; a busca por "pistas" em
  `docs/automacao/` devolve apenas essa linha (quinquagésima sexta execução). Além disso **não há PR
  aberta** no `SixNG` (`pulls?state=open` vazio) e nenhuma PR nova no `xbox-emulator` nesta janela — as
  duas acima do cursor `#395` já foram lidas pelo diff.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum — **0 de 4 slots**, hora vazia. Cursores **parados nos dois**:
`SixNG` em `2d2b4f78e7068d3e1cfdd6d732e8937f0855daf7` / `2026-12-10T22:33:24Z` / 872 e `xbox-emulator`
em `a618736df799d21d9a565d08893355fc3c96fdf5` / `2026-11-26T04:15:00Z` / 395.

Issues: nenhuma nova nos dois. `SixNG` com `open_issues_count` **0** (a issue mais recente por
`updated_at` é a `#858`, última atividade em `2026-12-10T22:52:55Z`); `xbox-emulator` com **57** = 30
issues + 27 PRs, o mesmo número da hora 16:00 (a mais recente segue a `#400`, de
`2026-12-05T09:56:56Z`, anterior à janela).

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
`4.973/5.000` (`used` 27) às `2026-12-11T18:08:54Z` — a consulta a `ratelimit` respondeu `404` (esse
endpoint não está disponível com o token atual), então o número vem dos headers de
`repos/holdmysocks/SixNG`.
