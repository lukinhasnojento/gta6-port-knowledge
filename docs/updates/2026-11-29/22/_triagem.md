# Triagem de 2026-11-29 22:00

Coleta de `2026-11-29T22:07Z` a `22:16Z` (UTC real; 19:07–19:16 local, UTC-3). Diretório:
`docs/updates/2026-11-29/22/`. Estado lido: `baselined: true`, `runs: 40`, **15 entradas** em `repos` no
início e no fim (nenhuma removida nem acrescentada).

`default_branch` reconferida nos 15: treze responderam com a branch já gravada (inclusive `master` no
`holdmysocks/SixNG`); nenhuma divergiu, nada precisou ser corrigido antes do delta. Nenhum `last_commit`
nulo, portanto **não houve baseline**. **Um `compare` devolveu `diverged`**: `brcly/TuxBox`, cujo histórico
foi reescrito às `21:53Z` (ver abaixo) — o novo head foi gravado como cursor e os 24 commits da cadeia nova
foram documentados, como manda a regra 3. Nenhum 403 de rate limit (core 4.807/5.000 no início, 4.832 no
fim).

| repo | commits atrás | PRs abertas | PRs mescladas | sinal | prioridade |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **24** (`compare` **`diverged`**: 24 à frente, **37 atrás** de `39463ea5`; head `97f21fad`) | **5** (`#546`–`#551`) | **16** (`#510`, `#514`, `#516`, `#518`, `#521`, `#524`, `#528`, `#529`, `#531`, `#537`, `#538`, `#541`, `#543`, `#544`, `#545`, `#547`) | **SIM** (crit. 2 e histórico reescrito) | **1 – deep dive** |
| `R0Y00/Xbox2Windows` | **15** (`ahead` de `5b86df1d`; head `2ff74a6a`) | **5** (`#3515`, `#3516`, `#3519`, `#3520`, `#3521`) | **1** (`#3300`, `2ff74a6a` às `22:06:34Z`) | **SIM** (crit. 2) | **2 – deep dive** |
| `holdmysocks/SixNG` | **1** (`a93398f2`; head `a93398f2`) | 0 | 0 na janela (**`#647` mesclado às `21:12:40Z`, antes do `last_run`**) | **SIM** (crit. 2) | **3 – deep dive** |
| `trustno1-coder/VIctory-NVIDIA` | **1.263** (`ahead` de `c7ad22ab`; 250 posições no JSON; **3 novos** desde `21:25Z`) | **21** (`#3265`–`#3336`) | 0 | **SIM** (crit. 4: 1.263 > 200) | **4 – deep dive** |
| `Marvisak/VIctory` | 0 (`identical`) | 3 acima de `#3856` (`#3858`, `#3860`, `#3861`; `#3860`/`#3861` novas) | 0 | SIM fraco (crit. 2 só por título de PR) | fila |
| `DexNom/VIctory` | 0 (`identical`) | 3 acima de `#229` (`#230`, `#231`, `#232` nova) | 0 | SIM fraco (crit. 2 por título) | fila |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 3 acima de `#136` (`#137`–`#139`) | 0 | SIM fraco (crit. 2 por título) | fila |
| `ivall/xcl` | **2** (`22d04549`, `b94adbe4`; head `b94adbe4`) | 0 acima de `#3462` (100 devolvidas, máxima `#3462`) | 0 | NAO (só README) | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima de `#66` (2 abertas, ≤ `#66`) | 0 | NAO | — |
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima de `#1532` (100 devolvidas, máxima `#1532`) | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima de `#395` (25 abertas, máxima `#395`) | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | — |
| `stellarr-studio/kelvaroq` | 4 (os mesmos README de `28/11`, já lidos) | 0 | 2 (`#39`, `#40` — já lidos; `last_run` parado em `27/11`) | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | **NAO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | **NAO VERIFICADO** (HTTP 404 em `repos/`) | bloqueado |

## Leitura da hora

**O achado é o `TuxBox`.** Às `21:53:54Z`–`21:54:01Z` a `main` foi reescrita: os 37 commits documentados
na execução de 21:00 (`edf498f0` `13:24Z` até `39463ea5` `21:07Z`) não estão mais no head, e no lugar
deles há 24 commits novos com hashes novos em cima de `4198b48c` (`19:21:46Z`). As mensagens de assunto e
os números de PR se conservam; os SHAs não. Detalhe em `TuxBox.md` e em `_falhas.md`.

**`Xbox2Windows` fecha a fila da hora anterior** (`ff9dcef0` era o pendente) e ganha `#3300`
(`2ff74a6a`, `v_sin_f16`/`v_cos_f16` no compute direto) às `22:06:34Z`, dentro da coleta.

**`SixNG`** tem 1 commit e 0 merges na janela apesar de o commit ser o squash de `#647`: o `merged_at` é
`21:12:40Z`, doze minutos antes do `last_run` de 21:25Z — a PR foi lida como aberta pela execução anterior
e fechou durante ela. Contagem de commits ≠ contagem de merges por esse motivo, não por falha de coleta.

**`VIctory-NVIDIA`** segue com o cursor de commits parado em `c7ad22ab`; entraram 3 commits de workflow
anti-spam desde `21:25Z` e 21 PRs abertas acima de `#3263`.

**Critério 1 não acionou:** os 45 hashes de commit da janela e os 17 `merge_commit_sha` das PRs mescladas
foram conferidos contra os 262 tokens de `catalogo/defeitos.csv` (colunas `introduzido`/`corrigido`),
zero interseção, inclusive por prefixo. O critério 3 continua não avaliável: a "tabela de pistas" que o
procedimento cita não existe em `docs/automacao/ANALISE_HORARIA.md`.

Commits na janela: **45** medidos (TuxBox 24, Xbox2Windows 15, VIctory-NVIDIA 3, xcl 2, SixNG 1).
Documentados um a um: **43** (45 − 2 do `xcl`, que não tem sinal). Merges na janela: **17** (TuxBox 16,
Xbox2Windows 1). PRs abertas catalogadas: **37** (NVIDIA 21, TuxBox 5, Xbox2Windows 5, Marvisak 3,
DexNom 3 — as duas últimas só na triagem).
