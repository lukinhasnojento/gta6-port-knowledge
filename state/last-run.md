# Execução de 2026-12-05 22:00

## Data e hora

Coleta de `2026-12-05T22:07:06Z` a `2026-12-05T22:09:40Z` (UTC real pelo header `Date` do GitHub em
`22:07:06Z` e `22:09:17Z`; o relógio local está em UTC-3). Diretório de documentos:
`docs/updates/2026-12-05/22/`. Estado lido: `baselined: true`, `runs: 56`, **2 entradas** em `repos`
e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-05T22:09:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — os dois vêm
`identical` (`ahead_by = 0`, `behind_by = 0`). `repos` continua com **2** entradas do início ao fim da
execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; 5.000 de 5.000 no início e **4.964** no fim (36
requisições). Nenhum 403, nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/22/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **0** (`identical`, head `8d110da6`, de `2026-12-05T14:33:42Z`; `pushed_at` ainda `14:33:48Z`) | 0 | **0** — o merge mais recente é `#824`, de `14:33:43Z`, igual ao `last_run`; a página de 100 fechadas por `updated` descendente termina em `2026-11-30T21:28:08Z` | NÃO | não |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, de `2025-11-25T13:19:29Z`) | 2 acima do cursor `#395` (`#397`/`#398`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2025-11-25T13:08:42Z`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **0 commits**. Merges na janela: **0**. PRs abertas novas acima dos
cursores: **0**. Nada a reconciliar — a contagem de PRs mescladas e a de commits são ambas zero.

**Critério 1** não acionou: não há SHA na janela para cruzar com as 306 linhas de
`catalogo/defeitos.csv`. **Critério 2** não acionou: nenhum commit novo. **Critério 3** segue **não
avaliável** — a "tabela de pistas" citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe em
nenhum arquivo do acervo (vigésima primeira execução); o `SixNG` não tem PR aberta e as duas do
`xbox-emulator` são as mesmas de `2026-12-03T00:55Z`. **Critério 4** não acionou: maior atraso 0.

**Conferência extra nesta hora**, pelo diff e não pela mensagem, das duas PRs abertas do
`xbox-emulator` contra o catálogo daquele repositório (`D-01`…`D-22`):

- `#397` (`xcrd: accept the GDK 2504 DirectStorage factory IID`) — diff em
  `crates/compat/xcrdapi/src/abi.rs` (novo `IID_FACTORY_X_GDK2504` =
  `{62959d11-d45f-4884-a0a3-f7862ea243ae}`), `src/objects.rs` (o `factory_qi` passa a aceitar esse
  IID devolvendo o mesmo objeto) e `src/tests.rs` (teste
  `gdk_2504_factory_iid_reaches_the_same_factory`); é identidade de `QueryInterface` de fábrica de
  DirectStorage, não o layout de leitura de `D-01` nem o footprint de `D-13`;
- `#398` (`d3d12_xs: map the GDK 2504 graphical command list IID to the PC list`) — diff em
  `crates/compat/d3d12_xs/src/device_wrap.rs`: `pc_list_iid()` reconhece o IID
  `{c3827890-4024-474c-98cf-645b51dc4874}` e, quando `CreateCommandList` devolve `E_NOINTERFACE`,
  a chamada é repetida com `IID_GRAPHICS_COMMAND_LIST` do PC, com log de remapeamento; é mapeamento
  de IID, não as flags de fila só-do-console de `D-13` nem a remoção de device de `D-15`.

Nenhuma das duas casa com um defeito do catálogo, logo o sinal continua NÃO para o repositório.

## Deep dive (passo 3)

**0 de 4 slots usados.** Nenhum repositório tem sinal nem atraso acima de 200 commits, então não há o
que documentar: os dois cursores ficam **parados** e o próximo ciclo decide. Nenhum `_falhas.md` foi
escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 22:00 (0 repositórios com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `8d110da6` (parado) | `819` (parado) | `2026-12-05T14:33:43Z` (parado) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 56 → **57**. `updated` = `2026-12-05T22:09:17Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-05T22:09:00Z`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima primeira vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina.
4. Quarta hora consecutiva sem delta (19:00, 20:00 e 21:00 também vazias; a última com conteúdo foi a
   de 18:00, com os 5 commits do `SixNG`).

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`81c7d32`** — `docs(updates): 2026-12-05 22:00`, **3 arquivos**
  (`docs/updates/2026-12-05/22/_triagem.md`, `docs/updates/INDEX.md` e `state/watch.json`),
  64 inserções e 18 remoções.
- `git push origin public:main`: **`dff60ce..81c7d32  public -> main`** — aceito.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. Um único merge `--no-ff` de `public` na `main` nesta execução.

### Fechamento

- `state/last-run.md` (este arquivo) foi gravado depois do push de conteúdo, como nas horas
  anteriores; entra num segundo commit `docs(state): fechamento da execução 2026-12-05 22:00` na
  `public`, que é empurrado para `origin main` antes do merge.
- Merge de fechamento na `main` e push para `private main`: registrados no campo `updated` do estado
  da próxima hora se necessário; comandos executados conforme o procedimento, sem mesclar `main` na
  `public`.
