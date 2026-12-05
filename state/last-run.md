# Execução de 2026-12-05 21:00

## Data e hora

Coleta de `2026-12-05T21:07:14Z` a `2026-12-05T21:09:40Z` (UTC real pelo header `Date` do GitHub em
`21:07:14Z` e `[DateTime]::UtcNow` em `21:09:04Z`; o relógio local está em UTC-3). Diretório de
documentos: `docs/updates/2026-12-05/21/`. Estado lido: `baselined: true`, `runs: 55`, **2 entradas**
em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado,
  nada a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-05T21:09:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois vêm
`identical` (`ahead_by = 0`, `behind_by = 0`). `repos` continua com **2** entradas do início ao fim da
execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; 5.000 de 5.000 no início e **4.975** no fim (25
requisições). Nenhum 403, nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/21/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, head `8d110da6`, de `2026-12-05T14:33:42Z`; `pushed_at` ainda `14:33:48Z`) | 0 | **0** — o merge mais recente é `#824`, de `14:33:43Z`, igual ao `last_run`; a página de 100 fechadas por `updated` descendente termina em `2026-11-30T21:28:08Z` | NÃO | não |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, de `2025-11-25T13:19:29Z`) | 2 acima do cursor `#395` (`#397`/`#398`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2026-11-25T13:08:42Z`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. PRs abertas novas acima dos
cursores: **0**. Nada a reconciliar — a contagem de PRs mescladas e a de commits são ambas zero.

**Critério 1** não acionou: não há SHA na janela para cruzar com as 270 linhas de
`catalogo/defeitos.csv`. **Critério 2** não acionou: nenhum commit novo. **Critério 3** segue **não
avaliável** — a "tabela de pistas" citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe em
nenhum arquivo do acervo (vigésima execução); além disso o `SixNG` não tem PR aberta e as duas do
`xbox-emulator` são as mesmas de `2026-12-03T00:55Z`, já triadas. **Critério 4** não acionou: maior
atraso 0.

## Deep dive (passo 3)

**0 de 4 slots usados.** Nenhum repositório tem sinal nem atraso acima de 200 commits, então não há o
que documentar: os dois cursores ficam **parados** e o próximo ciclo decide. Nenhum `_falhas.md` foi
escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 21:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `8d110da6` (parado) | `819` (parado) | `2026-12-05T14:33:43Z` (parado) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 55 → **56**. `updated` = `2026-12-05T21:09:04Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-05T21:09:00Z`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina.
4. Terceira hora consecutiva sem delta (19:00 e 20:00 também vazias; a última com conteúdo foi a de
   18:00, com os 5 commits do `SixNG`).

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`b7d65fa`** — `docs(updates): 2026-12-05 21:00`, **3 arquivos**
  (`docs/updates/2026-12-05/21/_triagem.md`, `docs/updates/INDEX.md` e `state/watch.json`),
  55 inserções e 18 remoções.
- `git push origin public:main` e `git push private main`: resultados na seção abaixo.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. Um único merge `--no-ff` de `public` na `main` nesta execução.
