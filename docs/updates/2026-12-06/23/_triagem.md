# Triagem de 2026-12-06 23:00

Coleta de `2026-12-06T23:06:58Z` a `2026-12-06T23:14:20Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `20:06` quando o header marcava `23:06Z`). Estado lido:
`baselined: true`, `runs: 70`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 22:00 (`updated` `2026-12-06T22:14:35Z`): **52 min de intervalo**, cadência horária respeitada.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** — `compare/c2f586be...master` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `c2f586be` (`2026-12-06T21:43:07Z`), `pushed_at` novo `2026-12-06T23:00:43Z` (é o push do branch da PR `#849`, `created_at` `23:00:45Z`), `updated_at` ainda `2026-12-06T15:08:40Z` | **1** acima do cursor `#846`: `#849` ("gui: restore Rig, +Cloth, and +Hair .abc on the Model Viewer export bar", `2026-12-06T23:00:45Z`, head `61878499`, **+164/-85** em 2 arquivos, `Fixes #806`; `updated_at` `23:01:20Z`) | **0** desde `2026-12-06T21:43:07Z` — a página de 100 fechadas por `updated` descendente termina em `2026-12-01T04:08:50Z`, abaixo do `last_run`, e o merge mais recente segue a `#848` em `21:43:07Z`, exatamente o cursor | **SIM** (critério 2: o diff da `#849` conserta o gate que escondia `Rig:`/`+Cloth`/`+Hair .abc` — casava `source` em vez de `base`/`look` — e devolve a barra de exportação a uma linha própria `horizontal_wrapped`; as issues `#806` e `#833` foram **reabertas** em `22:20:58Z`/`22:20:57Z`, ou seja, o que as `#847`/`#841` fecharam não se sustentou) | **alta** |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical`; head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`); `updated_at` segue `2026-12-06T16:25:43Z` (sem escrita) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 (o endpoint antigo responde 301 e o redirecionado 451) | NAO VERIFICADO | NAO VERIFICADO | — | fora |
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

- **Soma de `ahead_by` mensurável: 0 commits.** Merges na janela: **0**. A única mudança de metadado é
  `pushed_at` `23:00:43Z`, que corresponde ao envio do branch da PR `#849` (`created_at` `23:00:45Z`,
  head `61878499`, autor Brandon, mensagem `gui: show Rig, +Cloth, and +Hair .abc on the Model Viewer
  export bar`); `compare` segue `identical`, então nada entrou no `master`.
- **Issues no `SixNG`: 3 abertas, e duas reabriram nesta janela.** `#806` foi reaberta às `22:20:58Z` e
  `#833` às `22:20:57Z` — depois da coleta da hora 22:00 (que as viu fechadas por `#847` às `21:37:36Z` e
  `#841` às `17:50:11Z`), logo a reabertura está dentro desta janela. A `#843` continua fechada
  (`20:34:42Z`). A `#811` (`2026-12-04T16:58:56Z`) segue aberta.
- **Critério 1** (hash de defeito do catálogo): não acionou — `61878499` não aparece em
  `catalogo/defeitos.csv` (grep = 0 linhas) e nenhuma das 24 linhas `D-xx` do `SixNG` trata da barra de
  exportação da GUI (as mais próximas são `D-18`, foco de teclado na lista de modelos, e `D-19`,
  `extract --force`). Os hashes de correção do repositório seguem `b7fbe3a` (D-01) e `839e852` (D-03).
- **Critério 2** (correção/regressão/reversão): **acionou** — pelo diff, a `#849` troca o gate dos
  controles de personagem de `source.contains("#outfit:")` por `Loaded::is_outfit()`
  (`look.is_some() || base.contains("#outfit:") || source.contains("#outfit:")`); como outfit carregado
  formata `source` como `"<nome> (outfit, N parts)"` e guarda `"<arquivo>#outfit:<nome>[#look=N]"` em
  `base` (e preenche `look`), o gate antigo nunca casava e os três controles sumiam. O diff também move
  Export/Assembled/+OBJ/+Raw tex/Tex:/Rig:/+Cloth/+Hair para uma linha `horizontal_wrapped` própria e
  espelha `+Cloth`/`+Hair .abc` na linha de personagem da Library.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é citada
  em `docs/automacao/ANALISE_HORARIA.md` e não existe como tabela em nenhum arquivo do acervo
  (trigésima quinta execução). A PR `#849` foi lida pelo diff de qualquer forma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **0**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2.
`omonkeyz/xbox-emulator` fica com o cursor parado (sem delta e sem sinal).
