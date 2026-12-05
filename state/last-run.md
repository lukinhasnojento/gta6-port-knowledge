# Execução de 2026-12-05 03:00

## Data e hora

Coleta de `2026-12-05T03:07Z` a `2026-12-05T03:10Z` (UTC real via `[DateTime]::UtcNow`; o relógio
local está em UTC-3 e `Get-Date` com `Z` literal mente). Diretório de documentos:
`docs/updates/2026-12-05/03/`. Estado lido: `baselined: true`, `runs: 51`, **2 entradas** em `repos`
e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos **2** ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado,
  nada a corrigir antes de calcular o delta;
- nos **13** de `gone` a chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o
  estado grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado para
  `2026-12-05T03:09:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois
vêm `identical` com `ahead_by = 0` e `behind_by = 0`. `repos` continua com **2** entradas do início
ao fim da execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; 4.968 de 5.000 restantes no fim. Nenhum 403, nenhum
retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/03/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, head `8f8114d4`) | 0 | **0 novos** (só `#819`, já documentada) | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`) | 2 (`#397`, `#398`) | 0 | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. A única PR devolvida pela
consulta de mesclados do `SixNG` é `#819` (`merged_at = 2026-12-04T22:48:47Z`,
`merge_commit_sha = 8f8114d4` = head), já documentada na hora 02: o `last_run` gravado
(`22:48:46Z`) veio da data do commit de merge e ficou 1 segundo antes do `merged_at`, por isso ela
reaparece. Cursor corrigido para `2026-12-04T22:48:47Z` sem documentar nada de novo.

**Critério 1** não acionou: não há hash na janela para cruzar com `catalogo/defeitos.csv`.
**Critério 2** não acionou: não há commit na janela. **Critério 3** segue **não avaliável** — a
tabela de pistas citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe em nenhum arquivo do
acervo (décima sexta execução). **Critério 4** não acionou: maior atraso 0.

## Deep dive (passo 3)

**Nenhum.** Nenhum dos quatro critérios acionou, então 0 de 4 deep dives foram usados e nenhum
arquivo `<repo>.md` foi escrito nesta hora. Os dois cursores ficam **parados** por decisão do
desenho: não há delta a documentar, e parar preserva a possibilidade de documentar o próximo commit
que chegar. Não houve subagente nem processamento em sequência porque não havia faixa para ler.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 03:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `8f8114d4` (parado) | `819` (parado) | `2026-12-04T22:48:46Z` → **`2026-12-04T22:48:47Z`** (correção de 1 s, `#819`) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 51 → **52**. `updated` = `2026-12-05T03:09:00Z`. `backlog` =
`["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13 entradas, só com
`checked_at` de `2026-12-05T03:09:00Z`.

## Falhas e limites (resumo)

1. **Hora sem delta** — primeira desde 2026-12-04 23:00. Nada a documentar, nada pendente.
2. **Tabela de pistas inexistente** — critério 3 não avaliável pela décima sexta vez.
3. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos.
4. **Fronteira de 1 segundo no `last_run` do `SixNG`** — `#819` reaparecia em toda consulta; foi
   corrigido para o `merged_at` exato. Não foi merge novo e nada foi documentado.
5. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo.
6. Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório nesta execução.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`907ac70`** — `docs(updates): 2026-12-05 03:00`, **3 arquivos**
  (`docs/updates/2026-12-05/03/_triagem.md`, `docs/updates/INDEX.md` e `state/watch.json`),
  71 inserções e 18 remoções.
- `git push origin public:main`: **sucesso** — `8695d9a..907ac70  public -> main`.
- Este parágrafo é o commit de fechamento na `public` (`docs(state): fechamento da execucao
  2026-12-05 03:00`), empurrado na mesma branch e recebido pela `main` no **merge único** da
  execução (`git switch main && git merge --no-ff public`, depois `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
