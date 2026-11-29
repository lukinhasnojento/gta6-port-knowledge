# Execução de 2026-11-29 21:00

## Data e hora

Coleta de `2026-11-29T21:07Z` a `21:24Z` (UTC real; 18:07–18:24 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/21/`. Estado lido: `baselined: true`, `runs: 39` (gravado como 40), **15
entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

O relógio da máquina está em UTC−3 e `Get-Date -Format "…Z"` devolve a hora **local** com o sufixo
errado (`18:07Z`); a hora do rótulo saiu de `Get-Date -Format o` (offset `-03:00`), que dá `21:07Z`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada**, inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido
antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima segunda hora** — cursores
parados, triagem NAO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare`
devolveu `diverged`. Nenhum 403 de rate limit (core 4.942/5.000 no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **42** (head `39463ea5`) | **14** (`#531`–`#545`, sem `#533`) | **7** | SIM (crit. 2) | sim |
| `ivall/xcl` | **14** (head `1bd9cee1`) | **9** (`#3454`–`#3462`) | **7** | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **5** (head `2ed8781d`) | 1 (`#647`) | **5** | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.260** (250 no JSON; **1 novo**) | **19** (`#3131`–`#3263`) | 0 | SIM (crit. 2 e 4) | sim |
| `R0Y00/Xbox2Windows` | **11** (head `ff9dcef0`) | 2 (`#3515`, `#3516`) | 0 | SIM fraco (crit. 2) | não — teto |
| `DexNom/VIctory` | 0 | 2 (`#230`, `#231`) | 0 | SIM fraco (por PR) | não |
| `Marvisak/VIctory` | 0 | 1 (`#3858`) | 0 | SIM fraco (por PR) | não |
| `uiliannn/VItoriaBr` | 0 | 3 (`#137`–`#139`) | 0 | SIM fraco (por PR) | não |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (`#39`, `#40`, já lidos) | NAO | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `fxceless/victory-fork` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

Critério 1 (defeito do catálogo) **não acionou**: os **326 hashes de commit** devolvidos pelos seis
`compare` com delta (`TuxBox` 42, `xcl` 14, `Xbox2Windows` 11, `SixNG` 5, `kelvaroq` 4, `NVIDIA` 250)
foram conferidos por prefixo de 7 contra os tokens de `corrigido`/`introduzido` da seção de cada
repositório no `catalogo/defeitos.csv` (xcl 40, TuxBox 32, SixNG 24, Xbox2Windows 47, kelvaroq 0,
NVIDIA 0): zero interseção. Os 14 shas de merge da janela não foram cruzados contra o catálogo porque
os tokens de lá são hashes de commit.

## Deep dives (passo 3)

Quatro, todos decididos pelo diff:

- `docs/updates/2026-11-29/21/TuxBox.md` — **40 de 42** commits descritos um a um (os 2 restantes são
  merges cujo conteúdo já está descrito por `d4c6d358` e `81d7efab`, e aparecem na tabela de PRs
  mesclados com o sha), **7 merges** e **14 PRs abertas** lidas por API.
- `docs/updates/2026-11-29/21/xcl.md` — **14 de 14** commits (7 de ramo, 7 merges), **7 merges** e **9
  PRs abertas** com corpo lido.
- `docs/updates/2026-11-29/21/SixNG.md` — **5 de 5** commits, **5 merges** (contagem igual) e 1 PR
  aberta com corpo lido e patch não lido.
- `docs/updates/2026-11-29/21/VIctory-NVIDIA.md` — **1 de 1** commit novo e **19 PRs abertas** com corpo
  lido; cursor de commits parado pela fila inalcançável.

Total: **60 commits descritos um a um**, **19 merges na janela** e **43 PRs abertas** catalogadas.

## Registro (passo 4)

- `docs/updates/2026-11-29/21/_falhas.md`: os dois 404, a tabela de pistas inexistente, a fila do
  `NVIDIA`, a dívida antiga do `xcl`, o `last_run` parado do `kelvaroq`, o `Xbox2Windows` fora do teto,
  o head do `TuxBox` que mudou no meio da coleta e o `#533` que não existe.
- `docs/updates/INDEX.md`: linha `| 2026-11-29 | 21:00 | 4 |` inserida no topo da tabela.
- `state/watch.json`: `runs` de 39 para 40; `updated` para `2026-11-29T21:25:00Z`; `TuxBox` cursor e
  head em `39463ea5` com `last_pr_number` 545; `xcl` em `1bd9cee1` com 3462; `SixNG` em `2ed8781d` com
  647; `VIctory-NVIDIA` com `head_at_run` `f72cec77`, cursor de commits **parado** em `c7ad22ab` e
  `last_pr_number` 3263; `last_run` só nesses quatro; `backlog` reescrito; `repos` continua com **15**
  entradas.
- `state/last-run.md`: este arquivo.

## O que não foi possível seguir

1. **A "tabela de pistas" do passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md` — só a menção
   da linha 233. O critério 3 foi tratado como não avaliável, pela quarta execução seguida.
2. **A fila do `VIctory-NVIDIA` não fecha.** O `compare` de `c7ad22ab` devolve `ahead_by = 1.260` e o
   JSON traz 250 posições; **163 delas não têm documento** (o lote de combinação de *waves* de `02:48Z`
   a `05:29Z`) e ~998 nem vêm na resposta. O cursor ficou parado; só o commit posterior a `f889bb07` foi
   documentado.
3. **Onze repositórios não entraram no deep dive**: `Xbox2Windows` tem 11 commits e ficou fora pelo teto
   de 4 (é o primeiro da fila), três têm sinal apenas por mensagem de PR, sete não têm sinal e dois
   estão em 404.
4. **O teto de 40 commits cortou o `TuxBox`** por 2 posições, ambas merges; o documento declara isso na
   primeira linha da seção de commits em vez de omitir as duas em silêncio.

## Publicação (passo 5)

Executado com um merge por execução:

- Commit de conteúdo na `public`: **`5991d0e`** — `docs(updates): 2026-11-29 21:00`, 9 arquivos
  (`TuxBox.md`, `xcl.md`, `SixNG.md`, `VIctory-NVIDIA.md`, `_triagem.md`, `_falhas.md`,
  `docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`), **530 inserções e 93 remoções**.
- `git push origin public:main`: **sucesso** — `d9314e2..5991d0e  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `5991d0e477ec243e2d92681d82d3beb2b50675d3`.
- `git merge --no-ff public` na `main`: um único merge (`merge updates 2026-11-29 21:00`), seguido de
  `git push private main`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O estado (`state/watch.json`) foi empurrado **junto** com os documentos, como o procedimento exige: se
  o push falhasse, os cursores desta hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento); a `main` o recebe no mesmo merge.
