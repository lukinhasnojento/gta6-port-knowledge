# Triagem de 2026-12-07 23:00

Coleta iniciada em `2026-12-07T23:07:05Z` (UTC real pelo header `Date` do GitHub, que marcava
`Mon, 07 Dec 2026 23:07:05 GMT` no primeiro pedido e `23:13:32 GMT` no último; o relógio local está em
UTC-3 e marcava `2026-12-07 20:07`). Estado lido: `baselined: true`, `runs: 75`, **2 entradas** em
`repos` e 13 em `gone`. A execução anterior registrada é a de 2026-12-07 22:00 (`updated`
`2026-12-07T22:17:14Z`): **50 min de intervalo**, sem slot perdido. O cursor de commits estava em
`76d90bf7` e o de merges em `2026-12-07T22:11:38Z`.

`default_branch` reconferido nos dois ativos: `holdmysocks/SixNG` = `master` (igual ao gravado) e
`omonkeyz/xbox-emulator` = `main` (igual ao gravado). Nenhuma correção de branch foi necessária. A
contagem de `repos` (2) é igual à lida no início; não houve redução, logo a escrita é legítima. Nenhum
`last_commit` nulo, portanto **não houve baseline**. Os 13 repositórios em `gone` foram reconferidos por
HTTP: **nove 451** (`Marvisak/VIctory`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
`californiaAlmonds/OpenScarlett`, `DexNom/VIctory`, `fxceless/victory-fork`, `brcly/TuxBox`,
`stellarr-studio/kelvaroq`, `trustno1-coder/VIctory-NVIDIA`) e **quatro 404**
(`avatarmanz/VIctory-7900XTX`, `Belobug/VIctory-Belobug-AMD`, `uiliannn/VItoriaBr`,
`walkthestars/GTA6-Asset-Info`). O `ivall/xcl` continua respondendo `301` no endpoint antigo e `451`
depois do redirect (`xcl-dev/xcl` também `451`). Nenhum voltou.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** — `compare/76d90bf7...master` = `ahead` (`ahead_by` 2, `behind_by` 0, `total_commits` 2); head `014196fbab8fd6e48acf19584d8eea2608a4bdf2` (`2026-12-07T23:06:59Z`), confirmado por `git ls-remote` (`refs/heads/master` = `014196fb`); `pushed_at` `2026-12-07T23:07:04Z`, `updated_at` `2026-12-07T22:54:01Z` | **0** — a lista `state=open` devolve 0 PRs; nenhuma acima do cursor `#868` | **2** desde `2026-12-07T22:11:38Z` — `#868` (`merged_at` `22:31:10Z`, merge `8ce00055`) e `#869` (`23:06:59Z`, merge `014196fb`). A página de 100 fechadas por `updated` desc termina em `2026-12-01T21:14:36Z`, abaixo do `last_run`, então a janela inteira foi coberta | **SIM** (critério 2: `#868` é correção de retenção de rig — ver “Sinais”) | alta |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`, `updated_at` `2026-12-07T20:30:55Z`, o mesmo valor da hora 22:00) | **2** acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`, head `58006613`) e `#397` (`00:55:24Z`, head `5796a049`), `updated_at` igual ao `created_at`; nenhuma criada nesta janela (27 abertas no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 (`301` → `451`) | NAO VERIFICADO | NAO VERIFICADO | — | fora |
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

- **Soma de `ahead_by` mensurável: 2 commits.** Merges na janela: **2**. O par reconcilia 1:1: os dois
  commits do `compare` são, na ordem, os `merge_commit_sha` de `#868` (`8ce00055`) e `#869`
  (`014196fb`), ambos squash de pai único (`76d90bf7` → `8ce00055` → `014196fb`).
- **Os dois squash não reescreveram nada:** o diff de `commits/8ce00055` e o de `pulls/868` têm o mesmo
  SHA-256 (`4494ac769396a876…`, 5.344 bytes); o de `commits/014196fb` e o de `pulls/869` também
  (`ce21d322fe164fdc…`, 972 bytes). Estatísticas dos dois pares: +69/-1 e +4/-4.
- **Um dos dois commits é só bump:** `#869` (`0.43.0` → `0.43.1`, `Cargo.toml` +1/-1 e três linhas do
  `Cargo.lock` +3/-3). Nada de código.
- **Mudança de head dentro da janela:** a `#868` foi mesclada às `22:31:10Z`, depois da coleta das 22:00
  (que a documentou **aberta**, head `bec27c96`, base `803e63cf`); o merge tem pai `76d90bf7` — o GitHub
  reaplicou o patch sobre o master novo e o conteúdo ficou idêntico ao da PR. A `#869`, criada às
  `22:43:51Z`, foi de mergulho direto às `23:06:59Z`, um segundo antes do `pushed_at` `23:07:04Z`.
- **Critério 1** (hash de defeito do catálogo): não acionou — `grep` de `8ce00055` e `014196fb` em
  `catalogo/defeitos.csv` = **0 linhas**; `grep` de `Trapezius` também = 0. As 24 linhas `D-xx` do
  `SixNG` são de decode (RPF/TOC, BC1/BC6H/BCPack, eixo de posição, material, meshlet, UV de ground):
  nenhuma trata de retenção de osso de rig na exportação.
- **Critério 2** (correção/regressão/reversão): **acionou** — `#868` existe para consertar o corte do
  `BM_*_Trapezius` no `--rig helpers` (o osso era colapsado no `BM_*_Clavicle` mesmo com peso ativo);
  o diff confirma (ver `SixNG.md`).
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md` (linha 232) e não existe como tabela em nenhum arquivo
  do acervo (trigésima oitava execução). Nesta hora não há PR aberta para ler.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **2**.

**Deep dive nesta execução:** 1 de 4 slots — `holdmysocks/SixNG`, pelo critério 2 (merge de correção de
rig). `omonkeyz/xbox-emulator` fica com o cursor parado (sem delta e sem sinal).
