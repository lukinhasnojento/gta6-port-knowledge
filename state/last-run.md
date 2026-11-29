# Execução de 2026-11-29 23:00

## Data e hora

Coleta de `2026-11-29T23:07Z` a `23:18Z` (UTC real; 20:07–20:18 local, UTC-3). Diretório de documentos:
`docs/updates/2026-11-29/23/`. Estado lido: `baselined: true`, `runs: 41` (gravado como 42), **15
entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

O relógio da máquina está em UTC-3: `[DateTime]::UtcNow` deu `23:07:07Z` quando a coleta começou e
`23:18Z` quando ela terminou; a hora do rótulo sai daí, não de `Get-Date -Format` com `Z` literal.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada**, inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido
antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima quarta hora** — cursores
parados, triagem NÃO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. **Nenhum `compare`
devolveu `diverged`.** Nenhum 403 de rate limit (core 4.825/5.000 no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `ivall/xcl` | **40** | **6** (`#3464`–`#3471`) | **19** | SIM (crit. 2) | sim |
| `brcly/TuxBox` | **12** | **3** (`#552`, `#553`, `#555`) | **1** (`#513`) | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.286** (250 no JSON; 23 novos) | **31** (`#3347`–`#3417`) | **10** | SIM (crit. 2 e 4) | sim |
| `holdmysocks/SixNG` | **1** | 0 | **1** (`#649`) | SIM (crit. 2) | sim |
| `Marvisak/VIctory` | 0 | 7 | 0 | SIM fraco (só título de PR) | fila |
| `DexNom/VIctory` | 0 | 8 | 0 | SIM fraco (só título) | fila |
| `R0Y00/Xbox2Windows` | 0 | 5 | 0 | SIM fraco (PRs novas; crit. 3 não avaliável) | fila |
| `uiliannn/VItoriaBr` | 0 | 3 | 0 | SIM fraco (só título) | fila |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (já lidos) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NÃO | — |
| `fxceless/victory-fork` | 0 | 0 | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | NÃO VERIFICADO | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | NÃO VERIFICADO | bloqueado |

Commits medidos na janela: **80** (`xcl` 40, `NVIDIA` 23, `TuxBox` 12, `kelvaroq` 4 já lidos, `SixNG` 1).
Documentados um a um: **76**. Merges na janela: **31** (`xcl` 19, `NVIDIA` 10, `TuxBox` 1, `SixNG` 1).
PRs abertas catalogadas: **63** acima dos cursores — 40 com corpo lido no deep dive (`NVIDIA` 31, `xcl` 6,
`TuxBox` 3) e 23 só na triagem (`DexNom` 8, `Marvisak` 7, `Xbox2Windows` 5, `VItoriaBr` 3).

**Critério 1 não acionou:** os 76 hashes de commit da janela e os 31 `merge_commit_sha` das PRs mescladas
foram conferidos contra os 262 tokens de `introduzido`/`corrigido` de `catalogo/defeitos.csv`, zero
interseção, inclusive por prefixo. Critério 2 acionou nos quatro escolhidos pelo diff; critério 4 no
`NVIDIA` (1.286). Critério 3 continua não avaliável: a "tabela de pistas" não existe no procedimento.

## Deep dive (passo 3)

Quatro documentos, no formato do procedimento, com hash em cada afirmação:

- `xcl.md` — 40 commits descritos um a um (22 de ramo, 18 merges) e 19 PRs mescladas. **A hora é a
  drenagem da fila:** `#1878` (`53e85fb1`) troca o digest MD5 do container por `as_chunks::<64>()` sem
  `Vec` por bloco; `#2148` (`c9b03784`) colapsa phi trivial e trata bloco sem predecessor no SSA; `#2398`
  (`873cdef1`) satura `v_*_u16` com `CLAMP=1` em 32 bits; `#2369` (`7b8e20e6`) single-flight do stand-in e
  `E_NOINTERFACE` nos métodos COM; `#2060` (`3db0ee4e`) **recusa** `gather4h`/`gather8h_pck`; `#3264`
  (`5dd0bdb3`) implementa a barreira segura multi-onda no DXIL direto e apaga o teste que exigia o caminho
  HLSL; `#3261`/`#3263` mudam os limiares da forma compacta. No runtime: `XCL_GPU_AWAKE` (`4dec235c`),
  `XCL_RAM_MB` (`ad366641`), barreiras enhanced do slot 146 (`e58042aa`) e depth UAV twins ligados por
  padrão (`702c2d9d`).
- `TuxBox.md` — 12 commits, 1 merge, 3 PRs abertas. **A hora é das PRs fechadas sem merge:** `#501`,
  `#550`, `#539` e `#540` estão `closed`/`merged: false` (`22:13:28Z`–`22:13:42Z`) e o conteúdo já estava
  na `main` como squash direto (`22e529cb`, `038c478d`, `beed153e`, `6bab5478`,
  `22:03:22Z`–`22:03:38Z`); os `merge_commit_sha` da API (`d5110b59`, `b065d730`, `4488b45a`, `43626677`)
  **não existem no head**. O único merge real é `#513` (`f360038d`), que centraliza o orçamento do título
  em `title_memory.rs`. Depois: CI em `--workspace --tests` e `batch/**`, linha `Evidence:` com o commit
  testado, rota do DXC por programa, job de tradução pelo DXC da Microsoft e `check --changed`.
- `SixNG.md` — 1 commit (`372403f6`, squash de `#649`, `22:23:29Z`): `OnceLock<Result<T,_>>` vira
  `WorkCache` com geração, e a GUI deixa de gravar o work dir padrão no `settings.json`.
- `VIctory-NVIDIA.md` — 23 commits (10 merges em `22:54:42Z`–`22:54:43Z`, 3 diretos), 31 PRs abertas, 0
  merges fora do lote. O cursor de commits segue parado em `c7ad22ab`: 1.286 à frente, 250 posições no
  JSON, 166 sem documento.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 23:00. `state/watch.json`: cursores avançados em `xcl`
(`53e85fb1`, 40 documentados, `last_pr_number` `#3471`), `TuxBox` (`f482572a`, 12 documentados,
`last_pr_number` `#555`), `SixNG` (`372403f6`, 1 documentado) e `NVIDIA` (`last_pr_number` `#3417`,
`head_at_run` `41adb551`, cursor de commits **parado** em `c7ad22ab`); `last_run` avançou nos quatro
(`23:18Z`); `runs` 41 → 42; `updated` `23:18:00Z`; `backlog` reconstruído com 7 entradas. Os outros onze
repositórios mantêm cursor parado, como manda o procedimento. `last_error` registra os 404, a fila do
`NVIDIA`, a dívida do `xcl`, o caso das PRs fechadas do `TuxBox` e a ausência da tabela de pistas.

## Falhas e limites (resumo)

1. **`Belobug` e `avatarmanz` em 404 pela vigésima quarta hora** — sem leitura, sem delta, sem baseline.
2. **`VIctory-NVIDIA` não fecha a fila** (166 sem documento, ~998 fora do alcance do `compare`).
3. **A dívida do `xcl`** (449 commits de 23/11 a 28/11) continua inalcançável pelo `compare`.
4. **`TuxBox`: quatro PRs fechadas sem merge** com `merge_commit_sha` que não está no head; a contagem de
   merges por `mergedAt` vê 1, não 5.
5. **A tabela de pistas do critério 3 não existe** — sexta execução seguida.
6. **Tetos de paginação**: listas de PRs abertas devolveram 300 em `xcl`, `NVIDIA` e `victory-fork`; o
   `compare` do `NVIDIA` devolveu 250 de 1.286.

Detalhe completo em `docs/updates/2026-11-29/23/_falhas.md`.

## Publicação (passo 5)

Um commit de conteúdo e um de fechamento, um merge por execução, na ordem do procedimento:

- Commit de conteúdo na `public`: **`97c5334`** — `docs(updates): 2026-11-29 23:00`, 9 arquivos
  (`xcl.md`, `TuxBox.md`, `SixNG.md`, `VIctory-NVIDIA.md`, `_triagem.md`, `_falhas.md`,
  `docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`), **697 inserções e 212 remoções**.
- `git push origin public:main`: **sucesso** — `11b60da..97c5334  public -> main`, conferido por
  `git ls-remote origin refs/heads/main` = `97c5334ea522c6e5b5d3184f1ba4963f8a608465`, igual ao
  `git rev-parse HEAD` da `public` no momento do push.
- Este parágrafo é o commit de fechamento na `public`, que a `main` recebe no mesmo merge
  (`git switch main && git merge --no-ff public`, depois `git push private main`).
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O `state/watch.json` foi empurrado **junto** com os documentos: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta. O push passou, então os cursores valem.
