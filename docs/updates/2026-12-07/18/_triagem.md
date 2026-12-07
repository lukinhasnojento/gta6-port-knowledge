# Triagem de 2026-12-07 18:00

Coleta iniciada em `2026-12-07T18:24:00Z` (UTC real pelo header `Date` do GitHub, que marcava
`Mon, 07 Dec 2026 18:25:02 GMT` no primeiro pedido; o relógio local está em UTC-3 e marcava
`2026-12-06 15:25`). Estado lido: `baselined: true`, `runs: 73`, **2 entradas** em `repos` e 13 em
`gone`. A execução anterior registrada foi a de 2026-12-07 01:00 (`updated` `2026-12-07T01:14:06Z`):
**17 h 10 min de intervalo** — o slot das 02:00 até as 17:00 não rodou. Nenhuma janela foi perdida: o
cursor de commits só avança até o último commit documentado (`9328b03b`) e o de merges é o `mergedAt`
do último merge documentado (`2026-12-07T00:22:58Z`), então todo o intervalo entra nesta execução.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos
por HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). Nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **9** — `compare/9328b03b...master` = `ahead` (`ahead_by` 9, `behind_by` 0, `total_commits` 9); head `ba3b9baa8ec77f3b08d9298f1b41e3992f925d48` (`2026-12-07T14:20:17Z`); `pushed_at` `2026-12-07T18:07:29Z` e `updated_at` `2026-12-07T13:36:55Z` | **2** acima do cursor `#851`: `#862` ("Expand Blender --mode helpers, add --mode clean, and add native helper constraints script", `created_at` `2026-12-07T17:57:49Z`, head `9ccf82e6`, base `ba3b9baa`, **+1296/-69** em 5 arquivos, `Fixes #858`) e `#864` ("Expand --rig helpers bend-joint GM volume helpers and add --rig clean mode", `created_at` `2026-12-07T18:07:31Z`, head `f6080379`, base `ba3b9baa`, **+358/-31** em 3 arquivos). Ambas `mergeable_state` `blocked`; `#862` tem `build (ubuntu-latest)` e `build (windows-latest)` `success` e `build (macos-latest)` **`cancelled`**; `#864` tem ubuntu/windows `success` e macOS `in_progress` | **9** desde `2026-12-07T00:22:58Z` — `#851` (`01:24:32Z`), `#852` (`02:26:13Z`), `#853` (`02:32:01Z`), `#855` (`10:34:45Z`), `#856` (`11:29:24Z`), `#857` (`11:35:10Z`), `#859` (`13:34:16Z`), `#860` (`14:14:09Z`), `#861` (`14:20:17Z`). Todos squash: os nove `merge_commit_sha` são exatamente os nove SHA do `compare`, 1:1. A página de 100 fechadas por `updated` desc termina em `2026-12-01T20:46:09Z`, abaixo do `last_run`, logo a janela inteira foi coberta | **SIM** (critério 2: cinco dos nove merges se declaram correção — `#851` "Fix accessory garment-rig deformation", `#852` "Fix garment fur surface alignment, Blender rigging, and facial stubble/lashes", `#855` "add core bake resolution override plumbing and RAM guardrails", `#860` "Refine --rig helpers bone allowlist"; — e as duas PRs abertas reformulam o rig `helpers`, área que o catálogo não cobre; ver "Sinais") | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`, head `58006613`) e `#397` (`00:55:24Z`, head `5796a049`), `updated_at` igual ao `created_at` (27 abertas no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 9 commits.** Merges na janela: **9**. O par reconcilia 1:1: os nove
  commits do `compare` são, na ordem, os `merge_commit_sha` de `#851`, `#852`, `#853`, `#855`, `#856`,
  `#857`, `#859`, `#860` e `#861` (todos squash de pai único). Nenhum `diverged`; nenhum `commit_cursor`
  em uso (o teto de 40 não corta 9).
- **Três dos nove commits são só bump de versão:** `#853` (`0.40.0` → `0.40.1`, `Cargo.toml` +1/-1,
  `Cargo.lock` +3/-3), `#857` (`0.41.0`) e `#861` (`0.42.0`), 972 bytes de diff cada. O salto de versão
  marca três entregas distintas no mesmo dia: resolução de bake (`#855`/`#856`), paridade Blender
  (`#859`) e facegraph/rig (`#860`).
- **O `pushed_at` `18:07:29Z` é o envio do branch da `#864`** (criada `18:07:31Z`); o `master` não se
  moveu depois de `ba3b9baa` (`14:20:17Z`). O `updated_at` `13:36:55Z` é o comentário/edição da `#858`
  aberta às `12:24:57Z`, não escrita em código.
- **Issues abertas do SixNG:** três — `#762` (`2026-12-02T14:11:35Z`), `#858` ("simplified armature
  export with helpers still is too cluttered + improvements", `2026-12-07T12:24:57Z`) e `#863` ("Bug
  Report: Skin normal maps aren't being baked, and they are still their raw game version",
  `2026-12-07T18:03:53Z`). A `#854` ("Texture Resolution Override/Increase at Bake, Export or Both",
  aberta `09:20:48Z`) foi **fechada às `11:29:25Z`**, um segundo depois do merge da `#856` que
  implementa `--bake-res`. A `#858` continua aberta apesar de `#859` dizer `Fixes #858` (o squash não
  fechou, igual ao padrão das horas anteriores); as duas PRs abertas (`#862`/`#864`) se declaram a
  continuação dela.
- **Critério 1** (hash de defeito do catálogo): não acionou — `grep` dos nove SHA e do head
  `ba3b9baa` em `catalogo/defeitos.csv` = **0 linhas**. Nenhuma das 24 linhas `D-xx` do `SixNG` trata de
  rig de armadura, `helpers`, `GM_*`/`MH_*`/`FB_*`, pelo de roupa ou resolução de bake: as linhas do
  repositório são de decode (RPF, textura BCn, metalness, UV de ground). Vizinhos de assunto, não de
  defeito: `D-03` (normal map em frame tangente errado, corrigido em `839e852`) e `D-06`/`D-07`/`D-08`
  (BC6H/BCPack). A issue `#863` (normal map de pele não assado) é vizinha de `D-03` pelo assunto e não
  casa com nenhum defeito listado.
- **Critério 2** (correção/regressão/reversão): **acionou** — `#851`, `#852` e `#860` se declaram
  correção/reﬁnamento de deformação e rig; `#855` se declara guardrail de RAM. O diff confirma (ver
  `SixNG.md`): `#852` conserta raiz enterrada de stubble e UV de `Deform Curves on Surface`; `#860`
  troca o allowlist de ossos do `--rig helpers` e adiciona fallback de facegraph sem TOC.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e não existe como tabela em nenhum arquivo do
  acervo (trigésima oitava execução). As duas PRs abertas foram lidas pelo diff de qualquer forma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **9**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2 (cinco merges de
correção/reﬁnamento + duas PRs abertas na mesma área). `omonkeyz/xbox-emulator` fica com o cursor parado
(sem delta e sem sinal).
