# Execução de 2026-12-06 20:00

## Data e hora

Coleta de `2026-12-06T20:33:07Z` a `2026-12-06T20:37:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `17:33` quando o header marcava `20:33Z`). Diretório de documentos:
`docs/updates/2026-12-06/20/`. Estado lido: `baselined: true`, `runs: 68`, **2 entradas** em `repos` e
13 em `gone`.

**Intervalo desde a execução anterior: 88 min** (`updated` `2026-12-06T19:09:00Z` → coleta `20:33:07Z`;
a coleta da hora 19:00 foi às `19:07:02Z`). O slot das 20:00 rodou com ~33 min de atraso; nenhuma janela
foi perdida, porque o cursor `b861d665` do `SixNG` cobriu os dois commits do intervalo.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `Marvisak`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
  `californiaAlmonds/OpenScarlett`, `DexNom`, `fxceless`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
  `trustno1-coder`) e **404** (quatro: `Belobug`, `uiliannn`, `avatarmanz`, `walkthestars`), exatamente o
  que o estado grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado para
  `2026-12-06T20:34:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um `ahead` e um
`identical`. `repos` continua com **2** entradas do início ao fim da execução: a regra de aborto por
redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.999** de 5.000 no início, **4.943** no fim. Nenhum 403.
Nenhuma falha de rede.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/20/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** (`ahead`, `ahead_by` 2 / `behind_by` 0; head `32441a00` de `2026-12-06T20:10:22Z`, `pushed_at` `20:22:22Z`) | **1** acima do cursor `#840` (`#846`, de `20:22:24Z`, +113/-10 em 3 arquivos; 1 issue aberta, `#806`) | **2** desde `2026-12-06T17:55:35Z` (`#844` `19:57:41Z` em `d6951117`; `#845` `20:10:23Z` em `32441a00`; a página de 100 fechadas termina em `2026-12-01T03:26:51Z`, abaixo do `last_run`) | SIM (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` ainda `2026-12-06T16:25:43Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | não |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **2 commits**. Merges na janela: **2**. PRs abertas novas acima dos
cursores: **1** (`#846`). Issues novas na janela: a `#843` (`19:20:43Z`, "packed/baked rma textures not
exporting") foi aberta e fechada — é a origem dos dois merges; no `xbox-emulator` nenhuma nova (a mais
recente segue `#400`, de `2026-12-05T09:56:56Z`).

**Contagem reconciliada.** 2 commits no `compare` = 2 merges na página de fechadas, um por squash
(`merge_commit_sha` igual ao SHA do commit em ambos). Sem divergência a registrar.

**Critério 1** não acionou: nenhum dos dois SHAs aparece em `catalogo/defeitos.csv` (grep = 0), e o
catálogo do `SixNG` não tem nenhuma linha com `metallic`/`roughness`/`MUV`/`Asset.Material`. **Critério
2** acionou: `#845` muda exportação existente para cobrir o que não saía (DDS sem PNG, `muv_pbr_spec` em
`--raw-textures`, `metallic_roughness` em `materials.json`, fallback pintado no `extract` standalone).
**Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe como tabela em nenhum arquivo do acervo (trigésima
terceira execução). **Critério 4** não acionou: maior atraso **2**.

## Deep dive (passo 3)

**1 de 4 slots usado: `holdmysocks/SixNG`.** Documento em `docs/updates/2026-12-06/20/SixNG.md`, 2 de 2
commits (o teto de 40 não cortou), 1 PR aberta e 2 merges.

Verificação executada, além da leitura dos patches:

- árvore de `32441a00` baixada por `codeload` para `%TEMP%` (tarball de 4.285.713 bytes, somente leitura)
  e lida em `crates/sixng-core/src/export.rs` e `crates/sixng-core/src/ttpf.rs` (`best_mip` em :351-362);
- `scripts/blender_raw_materials.py` e `scripts/tests/test_blender_raw_materials.py` baixados de
  `raw.githubusercontent.com/.../d6951117` e a suíte rodada com Python 3.15.2: **7 testes, OK**;
- `grep` do catálogo: 0 linhas para os dois SHAs e 0 para o assunto.

Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 20:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `b861d665` → **`32441a00`** | `840` → **`846`** | `2026-12-06T17:55:35Z` → **`2026-12-06T20:10:23Z`** |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 68 → **69**. `backlog` = `["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13
entradas, só com `checked_at` de `2026-12-06T20:34:00Z`. O campo `note` recebeu o parágrafo da execução
20:00 e os dois campos `pendencia` foram reescritos. O JSON foi revalidado com `ConvertFrom-Json` depois
das edições: válido, `repos` com 2 chaves, `gone` com 13, sem BOM.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela trigésima terceira vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): o pedido fala em "triagem dos 14", mas o
   estado só tem dois acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **`state/watch.json` foi esvaziado por engano e reconstruído.** Uma chamada `[System.IO.File]` em
   PowerShell 5.1 resolve caminho relativo pelo diretório do processo, não pelo `$PWD`: a leitura falhou
   e a escrita gravou string vazia. O arquivo foi restaurado com `git checkout -- state/watch.json` (volta
   ao HEAD da `main`) e **todas as edições desta execução foram reaplicadas** com a ferramenta de edição;
   o resultado foi conferido com `ConvertFrom-Json` e `git diff --stat` (21 inserções / 21 remoções) e
   não há BOM. Nenhum conteúdo perdido.
4. **Verificação incompleta do deep dive** — `cargo test --workspace`, o E2E Blender 5.3/Cycles OPTIX em
   RTX 4080 (corpo de `#844`) e o E2E retail (corpo de `#845`) são **NAO VERIFICADO** nesta hora.
5. **Atraso de 33 min** no slot das 20:00 (intervalo de 88 min). Nenhuma janela perdida.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`aef6ef0`** — `docs(updates): 2026-12-06 20:00`, **5 arquivos**
  (2 novos em `docs/updates/2026-12-06/20/`, `docs/updates/INDEX.md`, `state/watch.json` e este
  `state/last-run.md`), **242 inserções e 83 remoções**.
- `git push origin public:main`: **`80fbd0b..aef6ef0  public -> main`** — aceito (`exit=0`; o `git`
  escreve o resumo em stderr, o que o PowerShell reporta como `NativeCommandError`).
- Merge `--no-ff` de `public` na `main`: **`bc2f250`** — `merge updates 2026-12-06 20:00`. Houve
  **conflito em `state/last-run.md`**: a `main` carregava a seção de publicação da hora 19:00, que a
  `public` não tem, e os dois lados reescreveram o fim do arquivo. Resolvido com `git checkout --theirs
  state/last-run.md` (a versão desta execução) e conferido depois: 0 marcadores (`<<<<<<<`, `=======`,
  `>>>>>>>`) e `git diff public main --stat` mostra só `docs/plano/PROMPT_WINDOWS_PHASE.md`.
- `git push private main`: **`15039c9..bc2f250  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.

### Fechamento

- Este fechamento (que muda só este arquivo) vai para a `public` em um commit e é levado à `main` por
  **cherry-pick**, porque o limite da execução é **um merge por execução** e ele já foi usado em
  `bc2f250`.

