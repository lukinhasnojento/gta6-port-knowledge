# Triagem de 2026-12-07 22:00

Coleta iniciada em `2026-12-07T22:07:38Z` (UTC real pelo header `Date` do GitHub, que marcava
`Mon, 07 Dec 2026 22:07:38 GMT` no primeiro pedido; o relógio local está em UTC-3 e marcava
`2026-12-07 19:07`). Estado lido: `baselined: true`, `runs: 74`, **2 entradas** em `repos` e 13 em
`gone`. A execução anterior registrada foi a de 2026-12-07 18:00 (`updated` `2026-12-07T18:32:33Z`):
**3 h 35 min de intervalo** — o slot das 19:00, 20:00 e 21:00 não rodou. Nenhuma janela foi perdida: o
cursor de commits só avança até o último commit documentado (`ba3b9baa`) e o de merges é o `mergedAt` do
último merge documentado (`2026-12-07T14:20:17Z`), então todo o intervalo entra nesta execução.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **5** — `compare/ba3b9baa...master` = `ahead` (`ahead_by` 5, `behind_by` 0, `total_commits` 5); head `76d90bf79883d138f0dc1feba49f77a56f1ca527` (`2026-12-07T22:11:37Z`); `pushed_at` `2026-12-07T22:05:12Z` e `updated_at` `2026-12-07T21:22:26Z` | **1** acima do cursor `#864`: `#868` ("outfit: retain actively skinned BM_*_Trapezius bones in --rig helpers", `created_at` `2026-12-07T22:05:14Z`, head `bec27c96`, base `master`, **+69/-1** em 1 arquivo, `Refs #858`, `mergeable_state` `blocked`) | **5** desde `2026-12-07T14:20:17Z` — `#864` (`18:37:50Z`), `#862` (`19:22:31Z`), `#865` (`19:26:38Z`), `#866` (`19:32:48Z`) e `#867` (`22:11:38Z`, **mesclada durante a coleta**, depois da leitura inicial das PRs abertas). Todos squash e 1:1 com os cinco SHA do `compare`, na ordem. A página de 100 fechadas por `updated` desc termina em `2026-12-01T21:03:43Z`, abaixo do `last_run` | **SIM** (critério 2: `#865` "Fix overlapping UV0 cutout fringe bakes and body skin seam bleed (#762)" e `#864` estende o `--rig helpers` e cria o `--rig clean`; ver "Sinais") | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`, head `58006613`) e `#397` (`00:55:24Z`, head `5796a049`), `updated_at` igual ao `created_at`; nenhuma criada nesta janela (27 abertas no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 5 commits.** Merges na janela: **5**. O par reconcilia 1:1: os cinco
  commits do `compare` são, na ordem, os `merge_commit_sha` de `#864`, `#862`, `#865`, `#866` e `#867`
  (todos squash de pai único). Nenhum `diverged`; nenhum `commit_cursor` em uso (o teto de 40 não corta 5).
- **Um dos cinco commits é só bump de versão:** `#866` (`0.42.0` → `0.43.0`, `Cargo.toml` +1/-1,
  `Cargo.lock` +3/-3, 1.019 bytes de diff). O salto marca a entrega do `--rig clean` (`#864`) mais o
  script de constraints (`#862`) e a correção de UV/cutout (`#865`).
- **O `pushed_at` `22:05:12Z` é o envio do branch da `#868`** (criada `22:05:14Z`). A `#867`, aberta às
  `21:54:02Z`, foi **mesclada às `22:11:38Z`** — entre a leitura de triagem (que a viu aberta) e a
  coleta dos diffs. O head passou de `803e63cf` para `76d90bf7` (`22:11:37Z`) durante a execução; os
  dois valores estão registrados, e o cursor avança até `76d90bf7`, o último commit lido.
- **As duas PRs abertas na hora 18:00 foram mescladas nesta janela:** `#862` estava com head `9ccf82e6`
  e `#864` com head `f6080379`; os squash no `master` saíram como `f0d590d0` e `5c25d01c`.
- **Issues do SixNG:** `#762` foi **fechada às `2026-12-07T19:26:40Z`**, dois segundos depois do merge
  da `#865` (que traz `(#762)` no título do squash) — é a issue de texturas que a correção de UV/cutout
  ataca, mas o evento de fechamento não foi lido, então a atribuição é **NAO VERIFICADO**. `#858`
  ("simplified armature export with helpers still is too cluttered + improvements") foi **fechada às
  `2026-12-07T22:11:39Z`**, um segundo depois do merge da `#867` (cujo corpo diz `Fixes #858`); o
  evento de fechamento em si **NAO VERIFICADO**. Segue aberta `#863` ("Bug Report: Skin normal maps
  aren't being baked, and they are still their raw game version"). `open_issues_count` era **4** na
  leitura das `22:07Z` (duas PRs + `#858` e `#863`); agora são **3** (a `#868` e as issues `#863`).
  Nenhuma issue nova nesta janela.
- **Critério 1** (hash de defeito do catálogo): não acionou — `grep` dos quatro SHA e do head
  `803e63cf` em `catalogo/defeitos.csv` = **0 linhas**; `grep` de `Trapezius`, `cutout` e `UV0` também
  = **0 linhas**. Nenhuma das 24 linhas `D-xx` do `SixNG` trata de rig de armadura, `--rig clean`,
  UV de recorte de tecido ou gutter de costura de pele: as linhas do repositório são de decode (RPF,
  textura BCn, metalness, UV de ground).
- **Critério 2** (correção/regressão/reversão): **acionou** — `#865` se declara correção de bake de
  cutout e sangramento de costura; `#864` estende o allowlist de helpers e cria o modo `clean`. O diff
  confirma (ver `SixNG.md`).
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e não existe como tabela em nenhum arquivo
  do acervo (trigésima nona execução). A PR aberta (`#868`) e a `#867` (mesclada durante a coleta) foram
  lidas pelo diff de qualquer forma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **5**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2 (merge de correção +
modo `clean` novo). `omonkeyz/xbox-emulator` fica com o cursor parado (sem delta e sem sinal).
