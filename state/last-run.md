# Execução de 2026-11-29 19:00

## Data e hora

Coleta de `2026-11-29T19:07Z` a `19:22Z` (UTC real; 16:07–16:22 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/19/`. Estado lido: `baselined: true`, `runs: 37` (gravado como 38), **15
entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada**, inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser
corrigido antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima hora** — cursores parados,
triagem NAO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu
`diverged`. Nenhum 403 de rate limit (`remaining: 4718` de `5000` no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **35** (todos novos) | 11 (`#510`–`#520`) | **11** (#480, #490, #494, #495, #496, #498, #499, #500, #502, #506, #508) | SIM (crit. 2) | sim |
| `R0Y00/Xbox2Windows` | **129** (`ahead`; 61 sem documento) | 11 (`#3498`–`#3509`) | **1** (`#3411`) | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **4** (3 + versão 0.19.0) | 0 | **4** (`#637`–`#640`) | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.257** (250 no JSON; **9 novos**) | 71 (`#2776`–`#2971`) | 0 | SIM (crit. 2 e 4) | sim |
| `Marvisak/VIctory` | 0 (`identical`) | 3 (`#3854`–`#3856`) | 0 | SIM (crit. 2) | não (teto) |
| `ivall/xcl` | 0 | 13 (`#3438`–`#3453`) | 0 | SIM fraco (crit. 2) | não |
| `DexNom/VIctory` | 0 | 25 (`#202`–`#229`) | 0 | SIM fraco (crit. 2) | não |
| `fxceless/victory-fork` | 0 | 5 (`#1522`–`#1532`) | 0 | SIM fraco (crit. 2) | não |
| `uiliannn/VItoriaBr` | 0 | 2 (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | não |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00) | 0 | 2 (`#39`, `#40`, os mesmos já lidos) | NAO | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

Critério 1 (defeito do catálogo) **não acionou**: os **177 commits** das janelas de `compare`
(129+35+4+9) e os **16 merge shas** da janela foram conferidos contra os hashes de `corrigido` dos 305
defeitos de `catalogo/defeitos.csv`, zero interseção. Critério 2 acionou em oito; o 4 em dois (`NVIDIA`
1.257 e `Xbox2Windows` 129 — este abaixo de 200). O teto de quatro foi resolvido pelo trabalho novo:
os dois com atraso grande e os dois com correção explícita no diff (`TuxBox`, `SixNG`).

## Deep dives (passo 3)

Quatro, todos decididos pelo diff, com hash em cada afirmação:

- `docs/updates/2026-11-29/19/TuxBox.md` — **35 de 35** commits (`0ff12459` a `2d6dc338`), as 11 PRs
  abertas e as 11 mescladas.
- `docs/updates/2026-11-29/19/Xbox2Windows.md` — **40 de 61** commits sem documento (`97fcd1eb` a
  `d396c1e1`), as 11 PRs abertas e a 1 mesclada.
- `docs/updates/2026-11-29/19/VIctory-NVIDIA.md` — **9 de 9** commits novos e **71 PRs abertas**
  catalogadas.
- `docs/updates/2026-11-29/19/SixNG.md` — **4 de 4** commits (`9c507f55` a `6cbc102b`), incluindo o
  merge de versão que entrou às `19:09:59Z`, depois do `compare`.

Total: **88 commits descritos** e **93 PRs abertas** catalogadas. Nenhum patch de PR foi lido; as 93
são descritas por título, corpo e tamanho da API.

## Registro (passo 4)

- `docs/updates/2026-11-29/19/_falhas.md`: os dois 404, a tabela de pistas inexistente, a fila
  inalcançável do NVIDIA, a divergência do atraso do `Xbox2Windows` (291 → 129), os 21 commits acima do
  teto, os cinco repositórios só com PR e o head que mudou durante a coleta.
- `docs/updates/INDEX.md`: linha `| 2026-11-29 | 19:00 | 4 |` inserida no topo da tabela.
- `state/watch.json`: `runs` de 37 para 38; `updated` para `2026-11-29T19:30:00Z`; cursores avançados
  em `brcly/TuxBox` (`2d6dc338`, fila zerada), `holdmysocks/SixNG` (`6cbc102b`, fila zerada) e
  `R0Y00/Xbox2Windows` (`d396c1e1`, com `commit_cursor` e `head_at_run` = `d3e306a7`); `last_pr_number`
  avançou em `Marvisak` (3856), `xcl` (3453), `Xbox2Windows` (3509), `DexNom` (229), `VItoriaBr` (136),
  `victory-fork` (1532), `TuxBox` (520), `SixNG` (640) e `NVIDIA` (2971); `last_run` para
  `2026-11-29T19:30:00Z` **só nos quatro documentados**; `TuxBox` perdeu `commit_cursor`/`head_at_run`
  (fila zerada); `NVIDIA` manteve o cursor de commits em `c7ad22ab` com `head_at_run` `f889bb07`;
  `backlog` sem o `TuxBox`; `repos` continua com **15** entradas.
- `state/last-run.md`: este arquivo.

## Publicação (passo 5)

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`5a9e91f`** — `docs(updates): 2026-11-29 19:00` (9 arquivos: os 6
  da pasta da hora — `TuxBox.md`, `Xbox2Windows.md`, `VIctory-NVIDIA.md`, `SixNG.md`, `_triagem.md` e
  `_falhas.md` — mais `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`), 641 inserções
  e 116 remoções.
- `git push origin public:main`: **sucesso** — `f67e108..5a9e91f  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `5a9e91f858115fd54d198f97ac16b2589868c171`.
- `git switch main` + `git merge --no-ff public`: **um conflito**, em `state/last-run.md` (o `main`
  tinha o parágrafo de fechamento da execução das 18:00; o `public` tinha este arquivo). Resolvido com
  a versão desta execução; merge **`5254be6`** — `merge updates 2026-11-29 19:00`, dois pais
  (`e3f5d74` e `5a9e91f`).
- `git push private main`: **sucesso** — `e3f5d74..5254be6  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `5254be696592ac75f8b70ecb34f15e4797047cac`.
- `git diff --stat public main` = **um arquivo**, `docs/plano/PROMPT_WINDOWS_PHASE.md` (48.206 bytes) —
  o prompt continua só na `main`, nada dele vazou para a `public`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O push aconteceu com o estado já avançado, como o procedimento exige: se o push falhasse, os cursores
  desta hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na
  execução, a `main` o recebe por cherry-pick.

## O que não foi possível seguir

1. **A "tabela de pistas" do passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md` — só a menção
   da linha 233. O critério 3 foi tratado como não avaliável.
2. **A fila de 1.248 commits do `VIctory-NVIDIA` não fecha.** O `compare` devolve 250 dos mais recentes
   e os ~998 do começo da faixa não vêm na resposta; avançar o cursor para a ponta pularia commits sem
   documento.
3. **O atraso de 291 do `Xbox2Windows` medido às 18:07Z não se reproduz.** Com o mesmo cursor o
   `compare` devolve 129 e as medidas parciais fecham nele (`c4e5785a...77d63db8` = 122, `77d63db8...main`
   = 14). A fila real é de 61 commits sem documento, não 98; o motivo da diferença não foi estabelecido
   e está registrado como NAO VERIFICADO. O head também andou depois do `compare` (`5b86df1d`, 19:12Z).
4. **O `SixNG` mudou de head durante a coleta**: a #640 mesclou às `19:09:59Z`. O commit de versão foi
   lido e documentado, mas o `compare` desta hora não o inclui.
5. Cinco repositórios com sinal (`Marvisak`, `xcl`, `DexNom`, `victory-fork`, `VItoriaBr`) ficaram fora
   do teto de quatro; cursores parados, atraso registrado em `_triagem.md`.

Os dois repositórios em 404 pela vigésima hora também impedem qualquer medição: não há número
inventado para eles em nenhum arquivo desta execução.
