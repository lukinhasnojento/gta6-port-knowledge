# Triagem de 2026-12-13 23:00

Coleta iniciada em `2026-12-13T23:07:26Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 23:07:26 GMT` em `api.github.com`; o relógio local da máquina está em UTC-3 e não
serve de referência). Slot de **23:00 de 2026-12-13**. Estado lido: `baselined: true`, `runs: 107`,
**2 entradas** em `repos` e 13 em `gone`. Execução anterior publicada com `updated` em
`2026-12-13T22:09:25Z` (slot de 22:00, coleta às `22:07:22Z`): intervalo de **~58 min**.

`default_branch` reconferido nos dois: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. O total continua **15 repositórios** = 2 ativos +
13 em `gone`, e os 13 foram reconferidos por HTTP (`gh api -i repos/<repo>`): **nove 451**
(`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`,
`DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
`trustno1-coder/VIctory-NVIDIA`) e **quatro 404** (`avatarmanz/VIctory-7900XTX`,
`Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`, `walkthestars/GTA6-Asset-Info`). Os mesmos treze
status da execução anterior; nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `e78164c64b51d4f181111f82b998549ff60f6aae` reconferido por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-12T14:24:15Z`, inalterado desde o merge da `#918`; `updated_at` subiu para `2026-12-13T22:48:02Z` **sem escrita** — é o `WatchEvent` de `lynxnathan` exatamente às `22:48:02Z`, primeiro item de `events?per_page=15`, e o `PushEvent` mais recente segue o de `2026-12-12T13:56:16Z`; `open_issues_count` **6** | **1**, nenhuma nova — `#919` "Fix skin tattoo melanin blending and per-record transparent compositing", `created_at` `2026-12-12T14:24:17Z`, `updated_at` `2026-12-12T15:05:36Z`, head `efbd51e3c2f2c9e654ef21a28cc203793d87e98b`, base `e78164c6`, `mergeable_state` `blocked`, 2 arquivos, +221/−30, já documentada em 12-12 21:00; `last_pr_number` já em **919**. As outras 5 entradas de `issues` abertas são issues: `#858` (`updated_at` `2026-12-12T17:33:10Z`), `#833` e `#806` (`14:29:57Z` de 12-12), `#903` (`14:24:19Z` de 12-12), `#917` | **0** depois de `2026-12-12T13:56:15Z` — a página de 100 PRs fechadas por `updated` desc tem a mais recente na `#918` (`updated_at` `2026-12-12T13:56:17Z`, `merged_at` `2026-12-12T13:56:15Z`, `merge_commit_sha` `e78164c64b51d4f181111f82b998549ff60f6aae`, o próprio head e exatamente o `last_run`), o merge anterior é `#916` (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a0d38d965a54b5bd75f4b6c1cb56ee551`) e a página termina em `2026-12-03T07:33:04Z`, abaixo do cursor | **NÃO** | fila |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`, inalterado; `updated_at` segue `2026-12-13T19:18:39Z`, o mesmo valor das horas 21:00 e 22:00 e **sem escrita** (o `WatchEvent` de `lh631` em `2026-12-13T14:15:02Z` é anterior ao `updated_at` e não há `PushEvent` depois de `2025-11-25`; atribuição **NAO VERIFICADO**); `open_issues_count` **57** | **27**, nenhuma nova — as únicas acima do cursor `#395` continuam `#398` (head `58006613285590b8c7bf9f11381fb9e5ddc1a163`, base `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:27Z`) e `#397` (head `5796a0498f09d82ef84afba11823963c6a90dfd6`, `00:55:24Z`), ambas já conferidas pelo diff contra o catálogo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` — a página de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido, tem a mais recente em `2026-11-27T11:42:43Z` (`#277`, fechada sem merge) e termina na `#269` (`updated_at`/`closed_at` `2025-11-25T13:08:42Z`), abaixo do `last_run` | **NÃO** | fila |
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

- **Soma de `ahead_by` mensurável: 0 commits** nos dois ativos. Nenhum `diverged`, nenhum histórico
  reescrito, nenhum cursor de commit a mover.
- **Critério 1** (hash de defeito do catálogo): não acionou — nenhum SHA e nenhum merge na janela, logo
  não há hash a cruzar com `catalogo/defeitos.csv` (306 linhas, 305 defeitos; 24 citam `SixNG` e 24
  citam `xbox-emulator`).
- **Critério 2** (correção/regressão/reversão): não acionou — nenhum commit novo em nenhum dos dois.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela é citada em
  `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir (a busca por "pistas" em
  `docs/automacao/*.md` e `docs/*.md` devolve apenas essa linha; **septuagésima execução**). A única
  PR aberta do `SixNG` (`#919`) e as duas do `xbox-emulator` acima do cursor (`#397`/`#398`) já foram
  lidas pelo diff e não casam com `D-01`/`D-13`/`D-15`/`D-22`.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** nenhum. **0 de 4 slots** usados; cursores **parados nos dois** (`SixNG`:
`e78164c64b51d4f181111f82b998549ff60f6aae`, `2026-12-12T13:56:15Z`, 919; `xbox-emulator`:
`a618736df799d21d9a565d08893355fc3c96fdf5`, `2026-11-26T04:15:00Z`, 395).

Issues: `SixNG` com `open_issues_count` **6** (1 PR + 5 issues; a mais recente em `updated_at` segue
`#858`, de `2026-12-12T17:33:10Z`); `xbox-emulator` com **57** = 30 issues + 27 PRs, o item mais
recente em `updated_at` seguindo a `#396` (`closed`, `updated_at` `2026-12-08T12:22:30Z`). Nenhuma issue
nova nesta hora. Eventos públicos: `SixNG` com `WatchEvent` de `lynxnathan` em `2026-12-13T22:48:02Z`
(o `updated_at` do repositório) e `PushEvent` mais recente em `2026-12-12T13:56:16Z` (o merge da
`#918`); `xbox-emulator` sem `PushEvent` depois de `2025-11-25`.

**Falhas:** nenhuma de coleta — nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit autenticado
**4.975/5.000 restantes** (`X-RateLimit-Remaining`) na primeira leitura, às `23:07:26Z`; a janela
reiniciou no meio da coleta (`reset` `1797206895`, 23:08:15Z) e a última leitura, já na janela nova,
marcava **4.999/5.000** (`used` 1). Nenhum pedido recusado.
