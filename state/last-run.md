# Execução de 2026-12-05 23:00

## Data e hora

Coleta de `2026-12-05T23:07:08Z` a `2026-12-05T23:09:16Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Diretório de documentos: `docs/updates/2026-12-05/23/`. Estado lido:
`baselined: true`, `runs: 57`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-05T23:08:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um veio
`ahead` (`SixNG`, 1 commit) e o outro `identical` (`xbox-emulator`). `repos` continua com **2**
entradas do início ao fim da execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.978** de 5.000 no fim (o contador reportou 22
requisições na janela corrente). Nenhum 403, nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/23/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** (`ahead`, `5b3f259c`, de `2026-12-05T23:03:25Z`; head anterior `8d110da6` de `14:33:42Z`) | 0 | **1** — `#826` em `2026-12-05T23:03:26Z`, `merge_commit_sha` `5b3f259c` (squash, `commits: 1`) | **SIM** (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, de `2025-11-25T13:10:51Z`) | 2 acima do cursor `#395` (`#397`/`#398`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **1 commit**. Merges na janela: **1**. PRs abertas novas acima dos
cursores: **0**. A contagem de PRs mescladas (1) e a de commits (1) reconciliam — `#826` é squash de
um único commit, e o merge commit é o próprio head.

**Critério 1** não acionou: `5b3f259c` não está em nenhuma das 24 linhas do `SixNG` em
`catalogo/defeitos.csv`, e nenhum desses defeitos trata de influências de skin. **Critério 2**
acionou: pelo diff, o commit corrige a leitura de `WEIGHTS_0` (`u8x4` cru → `weights4` com
`5121`/`5123`/`5126`) e troca a truncagem em 4 influências por mesclagem das 8 com deduplicação e
top-4. **Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe em nenhum arquivo do acervo (vigésima segunda
execução); o `SixNG` não tem PR aberta e as duas do `xbox-emulator` são as mesmas de
`2026-12-03T00:55Z`, já triadas pelo diff nas horas 22:00 e anteriores. **Critério 4** não acionou:
maior atraso 1.

## Deep dive (passo 3)

**1 de 4 slots usado: `holdmysocks/SixNG`.** Arquivo: `docs/updates/2026-12-05/23/SixNG.md`.

- **1 commit documentado** (`5b3f259c`, o único da janela; teto de 40 não foi tocado), +408/−56 em
  `crates/sixng-gui/src/glb.rs` (+165/−13) e `crates/sixng-gui/src/model_view.rs` (+243/−43).
- **1 PR mesclada** (`#826`), 0 abertas.
- **0 hash de catálogo.**
- O que o diff faz: `ExtraSkin { joints1, weights1 }` + `load_with_skin2`/`load_inner` (sem mudar
  `Mesh`/`Vertex`); `Doc::weights4` para pesos `u8`/`u16`/`f32`, aplicado também a `WEIGHTS_0`;
  `apply_pose` normaliza pelas 8 influências; `rig_character` remapeia as 8, funde juntas repetidas,
  ordena e mantém as 4 maiores renormalizadas a 255; `place_attached` e `on_head` passam a olhar as 8;
  3 testes novos. Observação de diff: a string de nota em `load_parts` continua dizendo que só as 4
  primeiras influências são usadas, o que o novo `rig_character` desmente.
- `omonkeyz/xbox-emulator` ficou com o cursor **parado** (sem delta); o próximo ciclo decide.

Nenhum `_falhas.md` foi escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 23:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `8d110da6` → **`5b3f259c`** | `819` (parado — nenhuma PR aberta) | `2026-12-05T14:33:43Z` → **`2026-12-05T23:03:26Z`** |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 57 → **58**. `updated` = `2026-12-05T23:09:16Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-05T23:08:00Z`.
JSON revalidado: 2 chaves em `repos`, 13 em `gone`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima segunda vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina. Os testes citados no corpo da `#826` são afirmação da PR,
   não medição desta rotina.
4. **Datas de commit do `xbox-emulator`**: o head `a618736d` tem autor em `2025-11-25T13:10:51Z` e
   committer em `2025-11-25T13:19:29Z`. A triagem desta hora cita a data de autor; a `pendencia`
   herdada gravava a de committer. Não é divergência de estado — são os dois campos do mesmo commit.
5. Quatro horas vazias (19:00–22:00) terminaram nesta execução; a última com conteúdo tinha sido a de
   18:00.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`d93e253`** — `docs(updates): 2026-12-05 23:00`, **4 arquivos**
  (`docs/updates/2026-12-05/23/_triagem.md`, `docs/updates/2026-12-05/23/SixNG.md`,
  `docs/updates/INDEX.md` e `state/watch.json`), 121 inserções e 20 remoções.
- `git push origin public:main`: **`6528188..d93e253  public -> main`** — aceito; `git ls-remote`
  confirma `refs/heads/main` em `d93e253e279851fc0df0bae9ea6d543978a6a925`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. Um único merge `--no-ff` de `public` na `main` nesta execução.

### Fechamento

- `state/last-run.md` (este arquivo) foi gravado depois do push de conteúdo, como nas horas
  anteriores; entra num segundo commit `docs(state): fechamento da execucao 2026-12-05 23:00` na
  `public`, empurrado para `origin main` antes do merge.
- Merge de fechamento na `main` e push para `private main`: registrados no campo `updated` do estado
  da próxima hora se necessário; comandos executados conforme o procedimento, sem mesclar `main` na
  `public`.
