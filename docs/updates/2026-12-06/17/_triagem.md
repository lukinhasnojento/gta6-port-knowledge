# Triagem de 2026-12-06 17:00

Coleta de `2026-12-06T17:07:12Z` a `2026-12-06T17:10:14Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e confirmou `14:07` local = `17:07Z`). Estado lido: `baselined: true`,
`runs: 65`, **2 entradas** em `repos` e 13 em `gone`. A execução anterior registrada foi a de 16:00
(`updated` `2026-12-06T16:56:00Z`): **11 min de intervalo** — a rotina rodou de novo no mesmo quarto de
hora, o menor intervalo observado desde 2026-11-25.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao estado) e
`omonkeyz/xbox-emulator` = `main` (igual ao estado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** — `compare/fecdf487...master` = `ahead` (`ahead_by` 1, `behind_by` 0); head **`1b30a99b`** (`2026-12-06T17:04:38Z`), `pushed_at` `2026-12-06T17:04:40Z` e `updated_at` ainda `2026-12-06T15:08:40Z` | **0** acima do cursor `#840` (0 no total) | **1** depois de `2026-12-06T15:02:15Z` — `#840` (`merged_at` `17:04:39Z` → `1b30a99b`, `merge_commit_sha` igual ao SHA do head); a primeira página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:04:16Z`, abaixo do `last_run`, cobrindo a janela | **SIM** — critério 2: o commit é `fix(people)` e o diff conserta cinco mecanismos distintos (dedupe por LOD real, íris de olho, rig de cós de camisa `_tu_`, presets de acessório entre camadas e cull de calçado), com 5 testes novos | **1** (deep dive) |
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

- **Soma de `ahead_by` mensurável: 1 commit** (todo no `SixNG`). Merges na janela: **1** (`#840`).
  PRs abertas novas acima dos cursores: **0** — a única PR aberta da hora anterior foi mesclada, e o
  total de abertas do `SixNG` é 0.
- **A `#840` foi mesclada 14 minutos depois de ser documentada como aberta.** Às 16:00 ela tinha head
  `6b90cf88` e `+797/−113` em 10 arquivos; o squash `1b30a99b` tem exatamente `+797/−113` em 10
  arquivos, 1 commit e `merge_commit_sha` igual ao SHA do head. Nenhum arquivo mudou na janela entre a
  leitura anterior e o merge, o que é consistente com `mergeable: true` e sem force-push — mas a
  comparação byte a byte do diff da PR com o diff do squash não foi feita, só a de estatística e de
  lista de arquivos.
- **O `updated_at` do repositório não acompanhou o merge.** `pushed_at` foi para
  `2026-12-06T17:04:40Z` e `updated_at` ficou em `2026-12-06T15:08:40Z` — o mesmo valor lido às 16:00.
  É o inverso do que aconteceu na hora anterior (quando `pushed_at` > `updated_at`); aqui o merge não
  tocou `updated_at`. Registrado como observação, não como erro: o `compare` e o head provam a escrita.
- **Relógio e cadência.** A execução anterior gravou `updated` `2026-12-06T16:56:00Z` e esta começou
  `17:07:12Z`: **11 min**. Não há buraco de coleta; o `compare` a partir de `fecdf487` localizou o único
  commit novo, então nada foi perdido entre as duas.
- **Critério 1** (hash de defeito do catálogo): não acionou. `1b30a99b` não aparece nas 24 linhas do
  `SixNG` em `catalogo/defeitos.csv`; os hashes de correção registrados seguem `b7fbe3a` (D-01) e
  `839e852` (D-03).
- **Critério 2** (correção/regressão/reversão): **acionou** — o diff do commit corrige mecanismo em
  cinco frentes e acrescenta 5 testes (ver `SixNG.md`).
- **Critério 3** (PR aberta em área da tabela de pistas): **não avaliável** — não há tabela de pistas em
  nenhum arquivo do acervo (trigésima execução); e nesta hora não há PR aberta alguma.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **1**.
- **`gone` reconferido**: nove respondem 451 e quatro 404, igual ao estado; nenhum voltou. O primeiro
  `GET repos/avatarmanz/VIctory-7900XTX` devolveu **502** (erro de gateway, não de status) e a repetição
  única devolveu 404; o 502 não foi tratado como mudança de estado.
- **Issues**: nenhuma nova em nenhum dos dois. No `SixNG` segue só a `#833`
  (`2026-12-06T12:31:37Z`, aberta) — a `#840` citava `Refs #833` e não a fechou. No `xbox-emulator` a
  mais recente segue `#400` (`2026-12-05T09:56:56Z`).

**Deep dive nesta execução:** `holdmysocks/SixNG` (1 de 4 slots). `omonkeyz/xbox-emulator` fica com o
cursor parado: 0 de atraso e nenhum critério aplicável.
