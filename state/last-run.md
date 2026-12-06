# Execução de 2026-12-06 05:00

## Data e hora

Coleta de `2026-12-06T05:07:05Z` a `2026-12-06T05:14:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Diretório de documentos: `docs/updates/2026-12-06/05/`. Estado lido:
`baselined: true`, `runs: 63`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-06T05:10:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois
vieram `identical`. `repos` continua com **2** entradas do início ao fim da execução: a regra de
aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **5.000** de 5.000 lidos no meio da coleta (o teto havia
resetado desde a hora anterior, que terminou em 4.983). Nenhum 403, nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/05/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, head `b541c74f` de `2026-12-06T00:49:30Z`, `pushed_at` ainda `00:49:38Z`, `updated_at` ainda `03:00:03Z`) | 0 acima do cursor `#819` (0 no total) | **0** desde `2026-12-06T00:49:30Z` — a página de 100 fechadas por `updated` descendente termina em `2026-12-01T02:30:51Z`, abaixo do `last_run`, e a mais recente com `merged_at` é a `#829` em `00:49:30Z`, exatamente o cursor | NÃO | fila |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` `2026-12-06T01:06:02Z` sem evento de código na amostra) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. PRs abertas novas acima dos
cursores: **0**. É a **quarta hora vazia em sequência** (02:00, 03:00, 04:00 e 05:00), depois da de
01:00, que teve 2 commits.

**Nenhum metadado novo no `SixNG`.** `pushed_at` (`2026-12-06T00:49:38Z`) e `updated_at`
(`2026-12-06T03:00:03Z`) são os mesmos valores que as horas 03:00 e 04:00 leram. A amostra pública de
eventos não traz nada novo: o item mais recente continua sendo o `WatchEvent` de `me9rez` em
`03:00:03Z` (já atribuído na hora 03:00) e o último `PushEvent` listado é de `2026-12-04T03:50:56Z`.

**Ruído de metadado no `xbox-emulator`.** O `updated_at` do repositório está em
`2026-12-06T01:06:02Z`, sem commit (head e `pushed_at` intactos desde `2025-11-25`) e sem evento de
código correspondente na amostra — o último evento listado é um `WatchEvent` de `vocalmfrancis-alt` em
`2026-12-06T00:34:55Z`, o mesmo da leitura anterior. Se o `01:06:02Z` é outro `WatchEvent` fora da
amostra ou evento de outra natureza **NAO VERIFICADO**; o que está verificado é que não houve escrita:
`compare` `identical` e `pushed_at` parado.

**Issues.** Nenhuma nova: a mais recente do `xbox-emulator` continua sendo a `#400`
(`2026-12-05T09:56:56Z`), anterior à execução de 04:00. O repositório tem **31 issues abertas**
(`#400`, `#399`, `#396`, `#386`, `#5` entre elas) e **27 PRs abertas**, 58 issues+PRs ao todo — os
números fecham. Nenhuma issue tem PR associada; se as `#399`/`#400` são relatos automáticos
**NAO VERIFICADO**. O `SixNG` não tem issue aberta.

**Critério 1** e **critério 2** ficaram **sem objeto**: não há SHA na janela e nenhum merge novo,
então não há diff para cruzar com `catalogo/defeitos.csv` nem assunto de correção/regressão/reversão a
avaliar. **Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe como tabela em nenhum arquivo do acervo (vigésima
oitava execução); o `SixNG` não tem PR aberta e as duas do `xbox-emulator` são as mesmas de
`2026-12-03T00:55Z`, já conferidas pelo diff em horas anteriores. **Critério 4** não acionou: maior
atraso 0.

## Deep dive (passo 3)

**Nenhum dos 4 slots foi usado.** Sem delta, sem merge e sem PR aberta nova acima dos cursores, não há
o que documentar; a triagem registra o atraso zero e os dois cursores ficam parados — o próximo ciclo
decide.

Nenhum `_falhas.md` foi escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 05:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `b541c74f` (parado) | `819` (parado — nenhuma PR aberta) | `2026-12-06T00:49:30Z` (parado) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 63 → **64**. `updated` = `2026-12-06T05:14:00Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-06T05:10:00Z`.
JSON revalidado: 2 chaves em `repos`, 13 em `gone`, `runs` 64.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima oitava vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo opera
   com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois acessíveis
   desde a segunda leva DMCA de 2026-12-03.
3. **Janela de merges do `xbox-emulator`**: a página de 100 fechadas por `updated` descendente não tem
   nenhum `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`; a cobertura
   da janela é uma inferência pela ordenação, não uma listagem de merges.
4. **Janela de commits**: os dois `compare` devolveram `identical`, resultado direto da API, não
   inferência.
5. **Atividade sem código**: o `updated_at` do `xbox-emulator` está em `01:06:02Z` sem evento
   correspondente na amostra pública; a causa não foi determinada.
6. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`378fb16`** — `docs(updates): 2026-12-06 05:00`, **4 arquivos**
  (`docs/updates/2026-12-06/05/_triagem.md`, `docs/updates/INDEX.md`, `state/watch.json` e este
  `state/last-run.md`), 117 inserções e 63 remoções.
- `git push origin public:main`: **`a5b61b1..378fb16  public -> main`** — aceito (o `git` escreve o
  resumo em stderr, o que o PowerShell reporta como `NativeCommandError`; o ref foi atualizado,
  `exit=0`).
- Merge `--no-ff` de `public` na `main`: **`4aab9d7`** — `merge updates 2026-12-06 05:00`.
- `git push private main`: **`2cf8db8..4aab9d7  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.

### Fechamento

- **Desvio de ordem, registrado.** O commit de conteúdo foi empurrado e mesclado antes de esta seção
  ser preenchida, ao contrário das horas anteriores, que gravavam o fechamento num segundo commit na
  `public` e só então faziam o único merge. Como o limite da execução é **um merge por hora**, este
  fechamento (que muda só este arquivo) foi levado à `main` por **cherry-pick** do commit de
  fechamento em vez de um segundo `git merge --no-ff`: a `main` fica com o mesmo conteúdo da `public`
  e sem um segundo merge na mesma hora.
- Consequência: o histórico desta hora tem **um** merge (`4aab9d7`) e um commit de fechamento aplicado
  por cherry-pick na `main`.
