# Triagem de 2026-11-30 02:00

Coleta de `2026-11-30T02:07Z` a `02:26Z` (UTC real; 29/11 23:07–23:26 local, UTC-3). 15 entradas em
`state/watch.json`, 15 lidas, nenhuma removida. Dois repositórios seguem em HTTP 404.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `fxceless/victory-fork` | 0 (`identical`) | 0 acima do cursor `#1532`, **13 criadas** na janela | 0 | **SIM** (crit. 1, por mecanismo: `#1522` põe switches no cache key ↔ D-02 do catálogo) | **deep dive 1** |
| `ivall/xcl` | **11** (`53e85fb1`→`9335bc0d`) | **16** (`#3472`–`#3487`), **14 novas** | **5** (`#1192`, `#3154`, `#2694`, `#1082`, `#1322`) | **SIM** (crit. 2: 5 correções mescladas nesta hora) | **deep dive 2** |
| `trustno1-coder/VIctory-NVIDIA` | **27** no `compare` (17 de linha principal) | **35** (`#3566`–`#3627`), **31 novas** | 0 | **SIM** (crit. 2: 7 commits de conserto/perf no `watch`/`shadow`; fecha a dívida dos 17) | **deep dive 3** |
| `brcly/TuxBox` | 0 (`identical`) | **7** (`#557`–`#563`), **5 novas** | 0 | **SIM** (crit. 2: `#563` conserta publicação por tabela, medido antes/depois; `#560` conserta os testes Python) | **deep dive 4** |
| `uiliannn/VItoriaBr` | 0 (`identical`) | **3** (`#137`–`#139`), **8 criadas** na janela | 0 | **SIM** (crit. 2: `#137` desliga o watchdog do título, causa de todo "crash" relatado) | fila (5º) |
| `R0Y00/Xbox2Windows` | 0 (`identical`) | **10** (`#3522`–`#3532`), **2 novas** | 0 | SIM fraco (crit. 2 só por título: `#3531`/`#3532`, slot 57) | fila (6º) |
| `DexNom/VIctory` | 0 (`identical`) | **1** (`#239`), **1 nova** | 0 | SIM fraco (crit. 2: arredondamento f16 empacotado) | fila (7º) |
| `stellarr-studio/kelvaroq` | 4 (READMEs de 28/11, já lidos) | 0 | 2 (`#39`, `#40`, já documentados) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 acima do cursor | 0 | NÃO (`#66`, criada 27/11 22:15, já catalogada) | — |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 acima do cursor | 0 | NÃO (`#395` = cursor, de 26/11) | — |
| `Marvisak/VIctory` | 0 (`identical`) | 0 acima do cursor `#3865` | 0 | NÃO | — |
| `holdmysocks/SixNG` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | **NÃO VERIFICADO** (404 na 27ª hora) | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | **NÃO VERIFICADO** (404 na 27ª hora) | bloqueado |

**Sanidade (passo 1).** `gh api repos/<o>/<r> --jq .default_branch` respondeu nos 13 acessíveis e
devolveu a branch já gravada em todos — `main` em doze, `master` no `holdmysocks/SixNG` —, nenhuma
correção de estado foi necessária. Nenhum `last_commit` nulo: não houve baseline. Nenhum `compare`
devolveu `diverged`, então não há histórico reescrito para registrar. `runs` lido: 44.

**Método.** Commits por `repos/{o}/{r}/compare/{cursor}...{head}` (`ahead_by` e `total_commits`
concordam nos dois repositórios com delta). Mesclados pela API REST de pulls fechados
(`state=closed&sort=updated&direction=desc`, paginando até `updated_at < last_run`, filtrando
`merged_at > last_run`), como o estado manda — o `--search "merged:>="` do texto do procedimento
perde merges nesses repositórios. PRs abertas por `pulls?state=open&per_page=100`.

**Critério 1 (defeito do catálogo) não foi acionado por hash.** Nenhum dos hashes novos — 42
commits, contando os 4 READMEs do `kelvaroq` — aparece em `catalogo/defeitos.csv`; a conferência foi
feita hash a hash. O que acionou o critério 1 foi **mecanismo**: `victory-fork #1522` acrescenta
`VICTORY_WATER_TILE_SLOTS`, `VICTORY_WAVE_LOOP_SKIPS`, `VICTORY_MEMORY_NEAR` e `VICTORY_LDS_START` à
chave do cache de shader, que é a classe do defeito D-02 daquele repositório ("chave do cache não
incluía os switches de wave"). É a mesma falha, não o mesmo hash, e isso está dito na seção
Confiança do documento.

**Critério 3 continua não avaliável** — nona execução sem a "tabela de pistas" em
`docs/automacao/ANALISE_HORARIA.md`. **Critério 4** não foi necessário: o maior atraso real da hora é
27 commits (`NVIDIA`), longe dos 200.

**Fila.** `VItoriaBr` (3 PRs acima do cursor, uma delas a que desliga o watchdog), `Xbox2Windows`
(10, duas novas) e `DexNom` (1 nova) ficaram com o cursor parado porque o teto de 4 foi ocupado por
um critério 1 e três critérios 2. O próximo ciclo começa por eles.

**Commits na janela:** 42 (17 deles merges). **PRs abertas acima dos cursores:** 72.
**PRs criadas na janela:** 76.
