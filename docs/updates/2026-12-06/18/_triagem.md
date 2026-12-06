# Triagem de 2026-12-06 18:00

Coleta de `2026-12-06T18:07:10Z` a `2026-12-06T18:09:56Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `15:07` quando o header marcava `18:07Z`). Estado lido:
`baselined: true`, `runs: 66`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada
foi a de 17:00 (`updated` `2026-12-06T17:10:14Z`): **57 min de intervalo**, cadência horária respeitada.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao estado) e
`omonkeyz/xbox-emulator` = `main` (igual ao estado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** — `compare/1b30a99b...master` = `ahead` (`ahead_by` 2, `behind_by` 0); head **`b861d665`** (`2026-12-06T17:55:34Z`), `pushed_at` `2026-12-06T17:55:59Z` e `updated_at` ainda `2026-12-06T15:08:40Z` | **0** acima do cursor `#840` (0 no total; a lista `state=open` devolve vazio) | **2** depois de `2026-12-06T17:04:39Z` — `#841` (`merged_at` `17:50:10Z` → `85493c36`) e `#842` (`17:55:35Z` → `b861d665`); a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:18:52Z`, abaixo do `last_run`, cobrindo a janela | **SIM** — critério 2: `#841` é `fix(people)` e o diff inverte a precedência de cor de cabelo em três caminhos (under-paint do couro cabeludo, viewer e export), com 1 teste novo; `#842` só sobe a versão para 0.39.0 | **1** (deep dive) |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`), `updated_at` segue `2026-12-06T16:25:43Z` | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e **nenhuma** das 100 tem `merged_at` preenchido | NÃO | fila |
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

- **Soma de `ahead_by` mensurável: 2 commits** (todos no `SixNG`). Merges na janela: **2** (`#841`,
  `#842`). PRs abertas novas acima dos cursores: **0** — o `SixNG` está com 0 abertas e com 0
  issues+PRs abertas (`issues?state=open` devolve 0).
- **Contagem reconciliada.** 2 commits no `compare` = 2 merges na página de fechadas = 2 squash
  (`merge_commit_sha` igual ao SHA de cada head). Sem divergência a registrar.
- **`#841` fechou a `#833`.** A `#833` (`general visual issues with some npc's`, aberta desde
  `2026-12-06T12:31:37Z`) passou a `closed` em `2026-12-06T17:50:11Z`, um segundo depois do merge. A
  `#840`, da hora anterior, só a referenciava (`Refs #833`).
- **O `updated_at` do repositório continua parado em `2026-12-06T15:08:40Z`** — terceira hora seguida
  sem acompanhar `pushed_at`. Registrado como observação, não como erro: `compare` e head provam a
  escrita.
- **Critério 1** (hash de defeito do catálogo): não acionou. Nem `85493c36` nem `b861d665` aparecem nas
  24 linhas do `SixNG` em `catalogo/defeitos.csv`; os hashes de correção registrados seguem `b7fbe3a`
  (D-01) e `839e852` (D-03).
- **Critério 2** (correção/regressão/reversão): **acionou** — `#841` inverte a precedência de cor de
  cabelo (outfit antes do preset do template) em `hairtone.rs`, `hairexport.rs`, `model_view.rs` e
  `main.rs`, e acrescenta um caminho de fallback por família de cor para instalação sem TOC.
- **Critério 3** (PR aberta em área da tabela de pistas): **não avaliável** — não há tabela de pistas em
  nenhum arquivo do acervo (trigésima primeira execução); e nesta hora não há PR aberta alguma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **2**.
- **`gone` reconferido**: nove respondem 451 e quatro 404, igual ao estado; nenhum voltou.
- **Issues**: nenhuma nova em nenhum dos dois. O `SixNG` fica em 0 abertas depois de fechar a `#833`; no
  `xbox-emulator` a mais recente segue `#400` (`2026-12-05T09:56:56Z`), com 30 itens devolvidos em
  `issues?state=open&per_page=30` (logo o total real é ≥ 30).

**Deep dive nesta execução:** `holdmysocks/SixNG` (1 de 4 slots). `omonkeyz/xbox-emulator` fica com o
cursor parado: 0 de atraso e nenhum critério aplicável.
