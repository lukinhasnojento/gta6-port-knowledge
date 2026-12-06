# Execução de 2026-12-06 03:00

## Data e hora

Coleta de `2026-12-06T03:06:40Z` a `2026-12-06T03:09:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Diretório de documentos: `docs/updates/2026-12-06/03/`. Estado lido:
`baselined: true`, `runs: 61`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-06T03:08:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois
vieram `identical`. `repos` continua com **2** entradas do início ao fim da execução: a regra de
aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.991** de 5.000 no meio da coleta e 4.980 no fim.
Nenhum 403, nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/03/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, head `b541c74f` de `2026-12-06T00:49:30Z`, `pushed_at` ainda `00:49:38Z`) | 0 acima do cursor `#819` (0 no total) | **0** desde `2026-12-06T00:49:30Z` — a página de 100 fechadas por `updated` descendente termina em `2026-12-01T02:30:51Z`, abaixo do `last_run`, e a mais recente com `merged_at` é a `#829` em `00:49:30Z`, exatamente o cursor | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. PRs abertas novas acima dos
cursores: **0**. Os dois `pushed_at` não se moveram desde a execução de 02:00, o que confirma a
ausência de escrita nos dois repositórios.

**Ruído de atividade sem código no `SixNG`.** O `updated_at` do repositório mudou para
`2026-12-06T03:00:03Z` sem commit nem PR. O endpoint de eventos mostra que o evento dessa hora é um
`WatchEvent` do usuário `me9rez` em `2026-12-06T03:00:03Z` (favoritar o repositório); o último
`PushEvent` listado é de `2026-12-04T03:50:56Z` e o último `PullRequestEvent` é o de `00:49:30Z`
(`#829`). `compare` `identical` e `pushed_at` parado confirmam que nada foi escrito na branch.

**Issues na janela.** No `xbox-emulator`: `#399` (`2026-12-03T18:44:50Z`) e `#400`
(`2026-12-05T09:56:56Z`), ambas "xbox-emulator: Install failed (see the log)". Título e data vêm da
API; se são relatos automáticos ou humanos **NAO VERIFICADO**. Não são PR e não entram em deep dive.
No `SixNG` a única issue na janela é a `#825` ("Glitch Bake Textures?", `2026-12-05T22:29:32Z`).

**Critério 1** e **critério 2** ficaram **sem objeto**: não há SHA na janela e nenhum merge novo,
então não há diff para cruzar com `catalogo/defeitos.csv` nem assunto de correção/regressão/reversão
a avaliar. **Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe em nenhum arquivo do acervo (vigésima sexta
execução); o `SixNG` não tem PR aberta e as duas do `xbox-emulator` são as mesmas de
`2026-12-03T00:55Z`, já conferidas pelo diff em horas anteriores. **Critério 4** não acionou: maior
atraso 0.

## Deep dive (passo 3)

**Nenhum dos 4 slots foi usado.** Sem delta, sem merge e sem PR aberta nova acima dos cursores, não há
o que documentar; a triagem registra o atraso zero e os dois cursores ficam parados — o próximo ciclo
decide.

Nenhum `_falhas.md` foi escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 03:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `b541c74f` (parado) | `819` (parado — nenhuma PR aberta) | `2026-12-06T00:49:30Z` (parado) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 61 → **62**. `updated` = `2026-12-06T03:12:00Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-06T03:08:00Z`.
JSON revalidado: 2 chaves em `repos`, 13 em `gone`, `runs` 62.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima sexta vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Janela de merges do `xbox-emulator`**: a página de 100 fechadas por `updated` descendente não tem
   nenhum `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`; a cobertura
   da janela é uma inferência pela ordenação, não uma listagem de merges.
4. **Janela de commits**: os dois `compare` devolveram `identical`, o que é resultado direto da API, não
   inferência.
5. **Atividade sem código**: o `updated_at` do `SixNG` mudou nesta hora; a atribuição a um
   `WatchEvent` vem do endpoint de eventos público, que é amostrado (não é histórico completo).
6. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`d8f5d88`** — `docs(updates): 2026-12-06 03:00`, **3 arquivos**
  (`docs/updates/2026-12-06/03/_triagem.md`, `docs/updates/INDEX.md` e `state/watch.json`), 76
  inserções e 19 remoções.
- `git push origin public:main`: **`10f2aaa..d8f5d88  public -> main`** — aceito.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. Um único merge `--no-ff` de `public` na `main` nesta execução.

### Fechamento

- `state/last-run.md` (este arquivo) é gravado depois do push de conteúdo, como nas horas anteriores;
  entra num segundo commit `docs(state): fechamento da execucao 2026-12-06 03:00` na `public`,
  empurrado para `origin main` antes do merge.
- Merge de fechamento na `main` e push para `private main`: comandos executados conforme o
  procedimento, sem mesclar `main` na `public`.
