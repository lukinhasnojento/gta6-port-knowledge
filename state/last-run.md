# Execução de 2026-11-29 17:00

## Data e hora

Coleta de `2026-11-29T17:07Z` a `17:34Z` (UTC real; 14:07–14:34 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/17/`. Estado lido: `baselined: true`, `runs: 35` (gravado como 36), **15 entradas**
em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já gravada**,
inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido antes do delta.
**Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem HTTP
404 em `repos/` pela **décima oitava hora** — cursores parados, triagem NAO VERIFICADO. Nenhum
`last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged`. Nenhum 403 de rate limit
(`remaining: 4999` de `5000` no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **25** (0 sem documento) | 1 (`#635`) | **2** | SIM (crit. 2) | sim |
| `R0Y00/Xbox2Windows` | **197** (157 sem documento) | 6 (`#3469`–`#3476`) | **1** | SIM (crit. 2) | sim |
| `ivall/xcl` | **8** (0 sem documento) | 2 (`#3436`, `#3437`) | **4** | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.248** (250 no JSON; 1 novo) | 50 (`#2655`–`#2773`, teto da página) | 0 | SIM (crit. 4) | sim |
| `brcly/TuxBox` | **6** (6 sem documento) | 7 (`#493`–`#499`) | 0 | SIM (crit. 2) | não (teto) |
| `Marvisak/VIctory` | 0 | 45 (`#3788`–`#3852`) | 0 | SIM fraco (crit. 3) | não |
| `DexNom/VIctory` | 0 | 25 (`#202`–`#229`) | 0 | SIM fraco (crit. 2/3) | não |
| `fxceless/victory-fork` | 0 | 5 (`#1522`–`#1532`) | 0 | SIM fraco (crit. 2) | não |
| `uiliannn/VItoriaBr` | 0 | 2 (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | não |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00) | 0 | 2 (`#39`, `#40`) | NAO | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

Critério 1 (defeito do catálogo) **não acionou**: 262 tokens contra 241 hashes de commit e 9 hashes de merge,
zero interseção, por prefixo de 7 nos dois sentidos. Critério 2 acionou em cinco (`SixNG`, `Xbox2Windows`,
`xcl`, `TuxBox`, `NVIDIA` residual); o teto de quatro foi resolvido pelo trabalho novo da janela — o `TuxBox`
não tem nenhum commit posterior ao `last_run` de 16:12Z (o mais novo é `7d68f82f`, 16:09:41Z) e o `NVIDIA`
entrou pelo critério 4 (1.248). Critério 3 (PR em área da tabela de pistas) segue não aplicável.

## Deep dives (passo 3)

Quatro, todos decididos pelo diff, com hash em cada afirmação:

- `docs/updates/2026-11-29/17/SixNG.md` — **25 commits**, um por um (`#609`–`#634`).
- `docs/updates/2026-11-29/17/Xbox2Windows.md` — **40 de 197** commits (teto), `b82ba196` a `214ebfa6`.
- `docs/updates/2026-11-29/17/xcl.md` — **8 commits** (4 merges + 4 de ramo), `d04a172e` a `0fe06eb0`.
- `docs/updates/2026-11-29/17/VIctory-NVIDIA.md` — **1 commit novo** (`55d06914`) e **50 PRs abertas** lidas.

Total: **74 commits descritos** e **59 PRs abertas** lidas por API. As PRs abertas tiveram arquivos, tamanho e
corpo lidos, **nenhum patch**. As mescladas foram conferidas por `merged_at` e pelo diff do commit de merge.

## Registro (passo 4)

- `docs/updates/2026-11-29/17/_falhas.md`: os dois 404, a tabela de pistas inexistente, a fila inalcançável
  do NVIDIA e o `TuxBox` fora do teto.
- `docs/updates/INDEX.md`: linha `| 2026-11-29 | 17:00 | 4 |` inserida no topo da tabela.
- `state/watch.json`: `runs` de 35 para 36; `updated` para `2026-11-29T17:22:00Z`; cursores avançados em
  `holdmysocks/SixNG` (`c931221e`), `R0Y00/Xbox2Windows` (`214ebfa6`), `ivall/xcl` (`0fe06eb0`) e
  `trustno1-coder/VIctory-NVIDIA` (**parado** em `c7ad22ab`); `last_pr_number` para 635, 3476, 3437 e 2773;
  `last_run` para `2026-11-29T17:12:00Z` **só nesses quatro** (nos demais fica parado junto com o cursor de
  commits, como o procedimento manda); `commit_cursor`/`head_at_run` gravados nos três que ficaram com fila
  (`SixNG` zerado, `Xbox2Windows` e `NVIDIA`); `repos` continua com **15** entradas.
- `state/last-run.md`: este arquivo.

## Publicação (passo 5)

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`fff7791`** — `docs(updates): 2026-11-29 17:00` (9 arquivos: os 6 da
  pasta da hora — `SixNG.md`, `VIctory-NVIDIA.md`, `Xbox2Windows.md`, `xcl.md`, `_triagem.md`, `_falhas.md` —
  mais `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`), 553 inserções e 134 remoções.
- `git push origin public:main`: **sucesso** — `202816e..fff7791  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `fff779194bcf8fc088098f9817f62b54fc4db5c3`.
- `git switch main` + `git merge --no-ff public`: **um conflito**, em `state/last-run.md` (o `public` tinha
  o parágrafo de fechamento da execução das 16:00 de um lado e o `main` o mesmo parágrafo já cherry-pickado
  do outro). Resolvido com a versão desta execução; merge **`8bd2b82`** — `merge updates 2026-11-29 17:00`,
  dois pais (`329251b` e `fff7791`).
- `git push private main`: **sucesso** — `329251b..8bd2b82  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `8bd2b828962fe3820a3584eedc310980db88974a`.
- `git diff --stat public main` = **um arquivo**, `docs/plano/PROMPT_WINDOWS_PHASE.md` (48.206 bytes) — o
  prompt continua só na `main`, nada dele vazou para a `public`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O push aconteceu com o estado já avançado, como o procedimento exige: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na
  execução, a `main` o recebe por cherry-pick, como nos ciclos anteriores.

## O que não foi possível seguir

Duas coisas do procedimento não puderam ser cumpridas, e uma terceira ficou declarada como limite:

1. **A "tabela de pistas" do passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md` — só a menção da
   linha 233. As áreas do critério 3 foram tomadas das seções D de `catalogo/defeitos.md`, como nas horas
   anteriores.
2. **A fila de 1.248 commits do `VIctory-NVIDIA` não fecha.** O `compare` devolve 250 dos mais recentes e os
   ~998 do começo da faixa não vêm na resposta; avançar o cursor para a ponta pularia commits sem documento,
   então ele ficou parado. O procedimento não define paginação alternativa para isso. A consequência é que a
   fila desse repositório não diminui nesta rotina.
3. **`brcly/TuxBox` ficou fora do teto** com 6 commits medidos e cursor parado — é o limite de quatro deep
   dives funcionando como desenhado, não falha.

Os dois repositórios em 404 pela décima oitava hora também impedem qualquer medição: não há número inventado
para eles em nenhum arquivo desta execução.
