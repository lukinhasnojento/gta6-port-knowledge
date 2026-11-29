# Execução de 2026-11-29 18:00

## Data e hora

Coleta de `2026-11-29T18:07Z` a `18:15Z` (UTC real; 15:07–15:15 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/18/`. Estado lido: `baselined: true`, `runs: 36` (gravado como 37), **15 entradas**
em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já gravada**,
inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido antes do delta.
**Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem HTTP
404 em `repos/` pela **décima nona hora** — cursores parados, triagem NAO VERIFICADO. Nenhum `last_commit`
nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged`. Nenhum 403 de rate limit
(`remaining: 4424` de `5000` no início; a cota zerou durante a hora e voltou a `4718` no fechamento).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **50** (48 sem documento) | 13 (`#494`–`#508`) | **4** (`#489`, `#492`, `#493`, `#497`) | SIM (crit. 2) | sim |
| `R0Y00/Xbox2Windows` | **291** (`ahead`; 250 no JSON, 98 sem documento) | 17 (`#3480`–`#3497`) | **4** (`#3366`, `#3384`, `#3121`, `#3401`) | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **2** (2 sem documento) | 0 | **2** (`#635`, `#636`) | SIM (crit. 2) | sim |
| `Marvisak/VIctory` | 0 (`identical`) | 46 (`#3788`–`#3853`) | 0 | SIM (crit. 2 por ramo `fix/`) | sim (PRs) |
| `trustno1-coder/VIctory-NVIDIA` | **1.248** (250 no JSON; **0 novos**) | 32 (`#2776`–`#2851`) | 0 | SIM só crit. 4 | não (teto) |
| `ivall/xcl` | 0 | 7 (`#3438`–`#3446`) | 0 | SIM fraco (crit. 2) | não |
| `DexNom/VIctory` | 0 | 25 (`#202`–`#229`) | 0 | SIM fraco (crit. 2) | não |
| `fxceless/victory-fork` | 0 | 5 (`#1522`–`#1532`) | 0 | SIM fraco (crit. 2) | não |
| `uiliannn/VItoriaBr` | 0 | 2 (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | não |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00) | 0 | 2 (`#39`, `#40`) | NAO | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

Critério 1 (defeito do catálogo) **não acionou**: os **306 commits** das janelas de `compare` e os **707
merge shas** das páginas de PRs fechadas foram conferidos contra os 381 tokens de `catalogo/defeitos.csv`,
zero interseção, por prefixo nos dois sentidos. Critério 2 acionou em quatro (`TuxBox`, `Xbox2Windows`,
`SixNG`, `VIctory`); o critério 4 em dois (`NVIDIA` 1.248, `Xbox2Windows` 291) e o teto de quatro foi
resolvido pelo trabalho novo: o `NVIDIA` não tem nenhum commit posterior ao head anterior (`55d06914`,
16:17Z) e ficou de fora. Critério 3 segue não aplicável (a tabela de pistas não existe no procedimento).

## Deep dives (passo 3)

Quatro, todos decididos pelo diff, com hash em cada afirmação:

- `docs/updates/2026-11-29/18/TuxBox.md` — **40 de 48** commits (teto), `aa05fcd6` a `4dc7b6aaa5`, mais as
  13 PRs abertas e as 4 mescladas na janela.
- `docs/updates/2026-11-29/18/Xbox2Windows.md` — **40 de 98** commits sem documento, `d578e06e` a
  `46689ac3`, mais as 17 PRs abertas e as 4 mescladas.
- `docs/updates/2026-11-29/18/SixNG.md` — **2 de 2** commits, `aa518e3f` e `4e8ac780`.
- `docs/updates/2026-11-29/18/VIctory.md` — zero commits e **46 PRs abertas** catalogadas, 15 com corpo,
  tamanho e arquivos lidos por API.

Total: **82 commits descritos** e **76 PRs abertas** catalogadas. Nenhum patch de PR foi lido linha a linha
(as 46 do `VIctory` são descritas pelo que o corpo declara, e 31 delas só por metadados). As 12 merges da
janela foram conferidas por `merged_at` e pelo commit de merge.

## Registro (passo 4)

- `docs/updates/2026-11-29/18/_falhas.md`: os dois 404, a tabela de pistas inexistente, a fila inalcançável
  do NVIDIA, os quatro repositórios fora do teto, os 8 commits do `TuxBox` acima do teto e os 58 do
  `Xbox2Windows`.
- `docs/updates/INDEX.md`: linha `| 2026-11-29 | 18:00 | 4 |` inserida no topo da tabela.
- `state/watch.json`: `runs` de 36 para 37; `updated` para `2026-11-29T18:28:00Z`; cursores avançados em
  `brcly/TuxBox` (`4dc7b6aa`), `R0Y00/Xbox2Windows` (`c4e5785a`), `holdmysocks/SixNG` (`4e8ac780`) e
  `Marvisak/VIctory` (só `last_pr_number`, para 3853); `last_pr_number` também para 508 (`TuxBox`) e 3497
  (`Xbox2Windows`); `last_run` para `2026-11-29T18:28:00Z` **só nesses quatro** (nos demais fica parado junto
  com o cursor de commits, como o procedimento manda); `commit_cursor`/`head_at_run` gravados em `TuxBox`,
  `Xbox2Windows` e `NVIDIA` (parado); o `SixNG` zerou a fila e perdeu os dois campos; `backlog` sem o
  `Marvisak`; `repos` continua com **15** entradas.
- `state/last-run.md`: este arquivo.

## Publicação (passo 5)

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`40af59d`** — `docs(updates): 2026-11-29 18:00` (9 arquivos: os 6 da
  pasta da hora — `TuxBox.md`, `Xbox2Windows.md`, `SixNG.md`, `VIctory.md`, `_triagem.md`, `_falhas.md` —
  mais `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`), 577 inserções e 97 remoções.
- `git push origin public:main`: **sucesso** — `970d778..40af59d  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `40af59d259e68a7ad8d30d9e4e52c20b6ecf697d`.
- `git switch main` + `git merge --no-ff public`: **um conflito**, em `state/last-run.md` (o `main` tinha o
  parágrafo de fechamento da execução das 17:00 já cherry-pickado de um lado e o `public` o texto desta
  execução do outro). Resolvido com a versão desta execução; merge **`736c32c`** — `merge updates 2026-11-29
  18:00`, dois pais (`1b4b51b` e `40af59d`).
- `git push private main`: **sucesso** — `1b4b51b..736c32c  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `736c32c8f6ff394a2c26fe6505efa239aca6943c`.
- `git diff --stat public main` = **um arquivo**, `docs/plano/PROMPT_WINDOWS_PHASE.md` (48.206 bytes) — o
  prompt continua só na `main`, nada dele vazou para a `public`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O push aconteceu com o estado já avançado, como o procedimento exige: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na
  execução, a `main` o recebe por cherry-pick, como nos ciclos anteriores.

## O que não foi possível seguir

1. **A "tabela de pistas" do passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md` — só a menção da
   linha 233. O critério 3 foi tratado como não avaliável e os candidatos só de PR foram julgados pelo
   critério 2.
2. **A fila de 1.248 commits do `VIctory-NVIDIA` não fecha.** O `compare` devolve 250 dos mais recentes e os
   ~998 do começo da faixa não vêm na resposta; avançar o cursor para a ponta pularia commits sem documento.
3. **O recorte do `Xbox2Windows` não é por data.** O cursor não é ancestral de tudo o que já foi documentado,
   então o `compare` devolve commits já escritos; a fila foi montada por hash (98 sem documento dentro dos
   250 devolvidos, 40 descritos). Os 41 commits que a API não devolve não foram lidos nesta execução.
4. **O `TuxBox` bateu o teto**: 8 commits ficaram sem documento, incluindo o head `ad551d44`, escrito às
   `18:07:35Z`, depois do `compare`.

Os dois repositórios em 404 pela décima nona hora também impedem qualquer medição: não há número inventado
para eles em nenhum arquivo desta execução.
