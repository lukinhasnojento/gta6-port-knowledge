# Triagem de 2026-12-13 21:00

Coleta em `2026-12-13T21:13:36Z` (UTC real pelo header `Date` do GitHub, que marcava
`Sun, 13 Dec 2026 21:13:36 GMT` em `api.github.com`; a Ãºltima conferÃªncia foi Ã s `21:16:50Z`; o relÃ³gio
local da mÃ¡quina estÃ¡ em UTC-3 e nÃ£o serve de referÃªncia). Slot de **21:00 de 2026-12-13**. Estado lido:
`baselined: true`, `runs: 105`, **2 entradas** em `repos` e 13 em `gone`. ExecuÃ§Ã£o anterior publicada
com `updated` em `2026-12-13T20:44:10Z` (slot de 20:00, coleta Ã s `20:38:54Z`): intervalo de
**~29 min** desde a publicaÃ§Ã£o.

`default_branch` reconferido nos dois: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correÃ§Ã£o de branch foi necessÃ¡ria. A
contagem de `repos` (2) Ã© igual Ã  lida no inÃ­cio; nÃ£o houve reduÃ§Ã£o, logo a escrita Ã© legÃ­tima. Nenhum
`last_commit` nulo, portanto **nÃ£o houve baseline**. O total continua **15 repositÃ³rios** = 2 ativos +
13 em `gone`, e os 13 foram reconferidos por HTTP (`gh api -i repos/<repo>`): **nove 451**
(`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`,
`DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
`trustno1-coder/VIctory-NVIDIA`) e **quatro 404** (`avatarmanz/VIctory-7900XTX`,
`Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`, `walkthestars/GTA6-Asset-Info`). Os mesmos treze
status da execuÃ§Ã£o anterior; nenhum voltou.

| repo | commits atrÃ¡s | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** â€” `compare/e78164c64b51d4f181111f82b998549ff60f6aae...master` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `e78164c64b51d4f181111f82b998549ff60f6aae` reconferido por `git ls-remote` em `refs/heads/master`; `pushed_at` `2026-12-12T14:24:15Z` e `updated_at` `2026-12-12T06:15:15Z`, ambos inalterados hÃ¡ mais de 16 h; `open_issues_count` **6** | **1**, nenhuma nova â€” `#919` "Fix skin tattoo melanin blending and per-record transparent compositing", `created_at` `2026-12-12T14:24:17Z`, `updated_at` `2026-12-12T15:05:36Z`, head `efbd51e3c2f2c9e654ef21a28cc203793d87e98b`, base `e78164c6`, `last_pr_number` jÃ¡ em **919**. As outras 5 entradas de `issues` abertas sÃ£o issues: `#858` (Ãºltimo `updated_at` `2026-12-12T17:33:10Z`), `#833` e `#806` (`14:29:57Z` de 12-12), `#903` (`14:24:19Z` de 12-12), `#917` | **0** depois de `2026-12-12T13:56:15Z` â€” a pÃ¡gina de 100 PRs fechadas por `updated` desc tem a mais recente na `#918` (`updated_at` `2026-12-12T13:56:17Z`, `merged_at` `2026-12-12T13:56:15Z`, `merge_commit_sha` `e78164c64b51d4f181111f82b998549ff60f6aae`, o prÃ³prio head e exatamente o `last_run`), o merge anterior Ã© `#916` (`2026-12-11T20:59:45Z`, `merge_commit_sha` `ec47169a0d38d965a54b5bd75f4b6c1cb56ee551`) e a pÃ¡gina termina em `2026-12-03T07:33:04Z`, abaixo do cursor. Janela coberta | **NÃƒO** | fila |
| `omonkeyz/xbox-emulator` | **0** â€” `compare/a618736df799d21d9a565d08893355fc3c96fdf5...main` = `identical` (`ahead_by` 0, `behind_by` 0, `total_commits` 0); head `a618736df799d21d9a565d08893355fc3c96fdf5` reconferido por `git ls-remote` em `refs/heads/main`; `pushed_at` `2025-11-25T13:47:56Z`, inalterado; `updated_at` segue `2026-12-13T19:18:39Z` **sem escrita** (o `WatchEvent` de `lh631` em `2026-12-13T14:15:02Z` continua sendo o primeiro de `events?per_page=5` e nÃ£o hÃ¡ `PushEvent` depois de `2025-11-25`; atribuiÃ§Ã£o do `updated_at` de `19:18:39Z` **NAO VERIFICADO**); `open_issues_count` **57** | **0 novas** â€” 27 abertas no total; as Ãºnicas acima do cursor `#395` continuam `#398` (head `58006613285590b8c7bf9f11381fb9e5ddc1a163`, base `a618736d`, `created_at`/`updated_at` `2026-12-03T00:55:27Z`) e `#397` (head `5796a0498f09d82ef84afba11823963c6a90dfd6`, `00:55:24Z`), ambas jÃ¡ conferidas pelo diff contra o catÃ¡logo em 2026-12-05 22:00 | **0** desde `2026-11-26T04:15:00Z` â€” a pÃ¡gina de 100 fechadas por `updated` desc devolve **zero** PRs com `merged_at` preenchido, tem a mais recente em `2026-11-27T11:42:43Z` (`#277`, fechada sem merge) e termina na `#269` (`updated_at`/`closed_at` `2026-11-25T13:08:42Z`), abaixo do `last_run` | **NÃƒO** | fila |
| `Marvisak/VIctory` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `ivall/xcl` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO â€” `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `DexNom/VIctory` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `uiliannn/VItoriaBr` | NAO VERIFICADO â€” `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO â€” `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `fxceless/victory-fork` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `brcly/TuxBox` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO â€” `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO â€” `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | â€” | fora |

## Sinais

- **Soma de `ahead_by` mensurÃ¡vel: 0 commits** nos dois ativos. Nenhum `diverged`, nenhum histÃ³rico
  reescrito, nenhum cursor de commit a mover.
- **CritÃ©rio 1** (hash de defeito do catÃ¡logo): nÃ£o acionou â€” nenhum SHA e nenhum merge na janela, logo
  nÃ£o hÃ¡ hash a cruzar com `catalogo/defeitos.csv` (306 linhas, 305 defeitos; 24 citam `SixNG` e 24
  citam `xbox-emulator`).
- **CritÃ©rio 2** (correÃ§Ã£o/regressÃ£o/reversÃ£o): nÃ£o acionou â€” nenhum commit novo em nenhum dos dois.
- **CritÃ©rio 3** (PR aberto em Ã¡rea da tabela de pistas): **nÃ£o avaliÃ¡vel** â€” a tabela Ã© citada em
  `docs/automacao/ANALISE_HORARIA.md` linha 232 e continua sem existir (a busca por "pistas" em
  `docs/automacao/*.md` e `docs/*.md` devolve apenas essa linha; **sexagÃ©sima oitava execuÃ§Ã£o**). A
  Ãºnica PR aberta do `SixNG` (`#919`) e as duas do `xbox-emulator` acima do cursor (`#397`/`#398`) jÃ¡
  foram lidas pelo diff e nÃ£o casam com `D-01`/`D-13`/`D-15`/`D-22`.
- **CritÃ©rio 4** (atraso > 200 commits): nÃ£o acionou â€” maior atraso **0**.

**Deep dive nesta execuÃ§Ã£o:** nenhum. **0 de 4 slots** usados; cursores **parados nos dois** (`SixNG`:
`e78164c64b51d4f181111f82b998549ff60f6aae`, `2026-12-12T13:56:15Z`, 919; `xbox-emulator`:
`a618736df799d21d9a565d08893355fc3c96fdf5`, `2026-11-26T04:15:00Z`, 395).

Issues: `SixNG` com `open_issues_count` **6** (1 PR + 5 issues; a mais recente em `updated_at` segue
`#858`, de `2026-12-12T17:33:10Z`); `xbox-emulator` com **57** = 30 issues + 27 PRs, a mais recente
seguindo a `#396` (`closed`, `updated_at` `2026-12-08T12:22:30Z`). Nenhuma issue nova nesta hora.
Eventos pÃºblicos: `SixNG` com `PushEvent` mais recente em `2026-12-12T13:56:16Z` (o merge da `#918`) e
`CreateEvent`/`DeleteEvent` anteriores; `xbox-emulator` com `WatchEvent` de `lh631` em
`2026-12-13T14:15:02Z`, anterior ao `updated_at` do prÃ³prio repositÃ³rio (`19:18:39Z`) e sem `PushEvent`
depois de `2025-11-25`.

**Falhas:** nenhuma de coleta â€” nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit autenticado
**4.996/5.000 restantes** (`used` 4, pelo header `X-RateLimit-Remaining` da chamada Ã s `21:16:50Z`).
