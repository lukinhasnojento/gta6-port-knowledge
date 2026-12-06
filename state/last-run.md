# Execução de 2026-12-06 19:00

## Data e hora

Coleta de `2026-12-06T19:07:02Z` a `2026-12-06T19:09:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `16:07` quando o header marcava `19:07Z`). Diretório de documentos:
`docs/updates/2026-12-06/19/`. Estado lido: `baselined: true`, `runs: 67`, **2 entradas** em `repos` e
13 em `gone`.

**Intervalo desde a execução anterior: 58 min** (`updated` `2026-12-06T18:32:00Z` → coleta `19:07:02Z`;
a coleta da hora 18:00 foi às `18:07:10Z`). Cadência horária respeitada, nenhuma janela perdida — os
cursores `b861d665` do `SixNG` e `a618736d` do `xbox-emulator` foram consultados por `compare`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `Marvisak`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
  `californiaAlmonds/OpenScarlett`, `DexNom`, `fxceless`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
  `trustno1-coder`) e **404** (quatro: `Belobug`, `uiliannn`, `avatarmanz`, `walkthestars`), exatamente o
  que o estado grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado para
  `2026-12-06T19:08:00Z`. Nenhum 502 nesta hora.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois vieram
`identical`. `repos` continua com **2** entradas do início ao fim da execução: a regra de aborto por
redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.957** de 5.000 no início, **4.979** no fim (o limite
renovou no meio da coleta). Nenhum 403. Nenhuma falha de rede ou de coleta.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/19/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, `ahead_by` 0, `behind_by` 0; head `b861d665` de `2026-12-06T17:55:34Z`, `pushed_at` ainda `17:55:59Z`, `updated_at` ainda `15:08:40Z`) | **0** acima do cursor `#840` (0 no total; 0 issues+PRs abertas) | **0** desde `2026-12-06T17:55:35Z` (a página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:18:52Z`, abaixo do `last_run`; o merge mais recente é a `#842`, exatamente o cursor) | NÃO | não |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` ainda `2026-12-06T16:25:43Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | não |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. PRs abertas novas acima dos
cursores: **0**. Issues novas na janela: **0** — o `SixNG` ficou com **0** issues+PRs abertas e o
`xbox-emulator` mantém `#400` (`2026-12-05T09:56:56Z`) como a mais recente.

**Contagem reconciliada.** 0 commits no `compare` = 0 merges na página de fechadas. Sem divergência a
registrar.

**Critério 1** não acionou: não há SHA na janela para cruzar com as 24 linhas do `SixNG` em
`catalogo/defeitos.csv` (os hashes de correção seguem `b7fbe3a` e `839e852`, fora da janela). **Critério
2** não acionou: nenhum commit e nenhum merge novos. **Critério 3** segue **não avaliável** — a "tabela
de pistas" citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe como tabela em nenhum arquivo do
acervo (trigésima segunda execução); além disso o `SixNG` não tem PR aberta e as duas do `xbox-emulator`
já foram conferidas pelo diff contra o catálogo em horas anteriores, sem casar com
`D-01`/`D-13`/`D-15`/`D-22`. **Critério 4** não acionou: maior atraso **0**.

## Deep dive (passo 3)

**Nenhum dos 4 slots usado.** Nenhum critério acionou: não há SHA nem merge na janela (critérios 1 e 2
sem objeto), o critério 3 não é avaliável por falta da tabela de pistas, e o maior atraso é 0.

Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 19:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `b861d665` (parado) | `840` (parado) | `2026-12-06T17:55:35Z` (parado) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 67 → **68**. `backlog` = `["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13
entradas, só com `checked_at` de `2026-12-06T19:08:00Z`. O campo `note` recebeu o parágrafo da execução
19:00 e os dois campos `pendencia` foram reescritos para esta hora. O JSON foi revalidado com
`ConvertFrom-Json` depois das edições: válido, `repos` com 2 chaves, `gone` com 13.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela trigésima segunda vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): o pedido fala em "triagem dos 14", mas o
   estado só tem dois acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado** — hora sem delta, nenhum código novo para inspecionar ou testar.
4. **`updated_at` do `xbox-emulator` sem atribuição.** O valor (`2026-12-06T16:25:43Z`) não mudou nesta
   hora e continua mais novo que o último `pushed_at` (`2025-11-25T13:47:56Z`); a origem do evento é
   NAO VERIFICADO, mas `compare` `identical` e `pushed_at` parado provam que não houve escrita.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`662a2f8`** — `docs(updates): 2026-12-06 19:00`, **4 arquivos**
  (`docs/updates/2026-12-06/19/_triagem.md`, `docs/updates/INDEX.md`, `state/watch.json` e este
  `state/last-run.md`), **127 inserções e 125 remoções**.
- `git push origin public:main`: **`d991cf2..662a2f8  public -> main`** — aceito (`exit=0`; o `git`
  escreve o resumo em stderr, o que o PowerShell reporta como `NativeCommandError`).
- Merge `--no-ff` de `public` na `main`: **`1b5571b`** — `merge updates 2026-12-06 19:00`. Houve
  **conflito nos três arquivos de conteúdo** (`docs/updates/INDEX.md`, `state/watch.json` e
  `state/last-run.md`): a `main` carregava `ade1f50` ("hashes do complemento 2026-12-06 18:00"), que só
  preencheu dois placeholders na seção de fechamento da hora anterior, e os dois lados reescreveram as
  mesmas linhas. Resolvido com `git checkout --theirs` nos três (a versão da `public`, que é a desta
  execução); conferido depois que não sobrou marcador (`<<<<<<<`, `=======`, `>>>>>>>`: 0 linhas) e que
  `git diff public main --stat` mostra só `docs/plano/PROMPT_WINDOWS_PHASE.md`. O conteúdo descartado do
  lado da `main` eram os dois placeholders `COMMIT_COMPLEMENTO`/`CHERRY_COMPLEMENTO` da hora 18:00, já
  substituídos nesta execução pelos hashes `71e396f`/`3d8a473` que a própria `ade1f50` gravara.
- `git push private main`: **`ade1f50..1b5571b  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.

### Fechamento

- Este fechamento (que muda só este arquivo) vai para a `public` em um commit e é levado à `main` por
  **cherry-pick**, porque o limite da execução é **um merge por hora** e ele já foi usado em `1b5571b`.
- Consequência: o histórico desta hora tem **um** merge (`1b5571b`) e um commit de fechamento aplicado por
  cherry-pick na `main`.
