# Execução de 2026-12-05 20:00

## Data e hora

Coleta de `2026-12-05T20:07:24Z` a `2026-12-05T20:08:36Z` (UTC real via header `Date` do GitHub em
`20:08:12Z` e `[DateTime]::UtcNow` em `20:07:19Z`; o relógio local está em UTC-3 e `Get-Date` com
`Z` literal mente). Diretório de documentos: `docs/updates/2026-12-05/20/`. Estado lido:
`baselined: true`, `runs: 54`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado,
  nada a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o estado
  grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado para
  `2026-12-05T20:08:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois
vêm `identical` (`ahead_by = 0`, `behind_by = 0`, `total_commits = 0`). `repos` continua com **2**
entradas do início ao fim da execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; 5.000 de 5.000 no início e 4.980 no fim. Nenhum 403,
nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/20/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, head `8d110da6`, de `2026-12-05T14:33:42Z`; `pushed_at` ainda `14:33:48Z`) | 0 | **0** (o merge mais recente, `#824`, é de `14:33:43Z`, igual ao `last_run`) | NÃO | não |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, de `2025-11-25T13:19:29Z`) | 2 acima do cursor `#395` (`#397`/`#398`, `updated_at` igual ao `createdAt`; 27 no total) | 0 desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2026-11-25T13:08:42Z`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. Nada a reconciliar — a
contagem de PRs mescladas e a de commits são ambas zero.

**Critério 1** não acionou: não há SHA na janela para cruzar com as 270 linhas de
`catalogo/defeitos.csv`. **Critério 2** não acionou: nenhum commit novo. **Critério 3** segue **não
avaliável** — a "tabela de pistas" citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe em
nenhum arquivo do acervo (décima nona execução); além disso o `SixNG` não tem PR aberta e as duas
do `xbox-emulator` são as mesmas de `2026-12-03T00:55Z`, já triadas. **Critério 4** não acionou:
maior atraso 0.

## Deep dive (passo 3)

**0 de 4 slots usados.** Nenhum repositório tem sinal nem atraso acima de 200 commits, então não
há o que documentar: os dois cursores ficam **parados** e o próximo ciclo decide. Nenhum
`_falhas.md` foi escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 20:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `8d110da6` (parado) | `819` (parado) | `2026-12-05T14:33:43Z` (parado) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 54 → **55**. `updated` = `2026-12-05T20:08:36Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de
`2026-12-05T20:08:00Z`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela décima nona vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina.
4. Segunda hora consecutiva sem delta (a de 19:00 também foi vazia; a última com conteúdo foi a de
   18:00, com os 5 commits do `SixNG`).

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`e4c2e74`** — `docs(updates): 2026-12-05 20:00`, **4 arquivos**
  (`docs/updates/2026-12-05/20/_triagem.md`, `docs/updates/INDEX.md`, `state/watch.json` e
  `state/last-run.md`), 103 inserções e 46 remoções.
- `git push origin public:main`: **sucesso** — `803596f..e4c2e74  public -> main`.
- Este parágrafo é o commit de fechamento na `public` (`docs(state): fechamento da execucao
  2026-12-05 20:00`), empurrado na mesma branch e recebido pela `main` no **merge único** da
  execução (`git switch main && git merge --no-ff public`, depois `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
