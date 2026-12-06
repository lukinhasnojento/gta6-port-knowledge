# Execução de 2026-12-06 17:00

## Data e hora

Coleta de `2026-12-06T17:07:12Z` a `2026-12-06T17:10:14Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `14:07` quando o header marcava `17:07Z`). Diretório de documentos:
`docs/updates/2026-12-06/17/`. Estado lido: `baselined: true`, `runs: 65`, **2 entradas** em `repos` e
13 em `gone`.

**Intervalo desde a execução anterior: 11 min** (`updated` `2026-12-06T16:56:00Z` → coleta `17:07:12Z`).
É o menor intervalo observado no acervo: a execução das 16:00 terminou às `16:56Z` e esta começou `17:07Z`,
no mesmo quarto de hora. Não houve perda de janela — o cursor `fecdf487` entregou o único commit novo pelo
`compare`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`, `trustno1-coder`,
  `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro: `avatarmanz`,
  `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum voltou; as entradas
  só tiveram o `checked_at` atualizado para `2026-12-06T17:08:00Z`. O primeiro `GET` de
  `avatarmanz/VIctory-7900XTX` devolveu **502** (erro de gateway) e a repetição **única** devolveu 404; o
  502 não foi tratado como mudança de estado nem houve retry em laço.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um veio
`ahead` (1) e o outro `identical`. `repos` continua com **2** entradas do início ao fim da execução: a
regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.953** de 5.000 no início, **4.926** no fim. Nenhum 403.
Nenhuma falha de rede além do 502 em `gone`.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/17/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** (`ahead`, `ahead_by` 1, `behind_by` 0; cursor `fecdf487` → head `1b30a99b` de `2026-12-06T17:04:38Z`, `pushed_at` `17:04:40Z`, `updated_at` `15:08:40Z` sem mudança) | **0** acima do cursor `#840` (0 no total) | **1** desde `2026-12-06T15:02:15Z`: `#840` `17:04:39Z` → `1b30a99b`; a página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:04:16Z`, abaixo do `last_run` | **SIM** (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` ainda `2026-12-06T16:25:43Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | não |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **1 commit**. Merges na janela: **1**. PRs abertas novas acima dos
cursores: **0**. Issues novas na janela: **0**.

**O `updated_at` do `SixNG` não acompanhou o merge.** `pushed_at` foi para `17:04:40Z` e `updated_at`
ficou em `15:08:40Z`, o mesmo valor lido às 16:00. É o inverso da hora anterior (quando `pushed_at` >
`updated_at` por causa do envio do branch da `#840`); aqui a escrita existiu — `compare` e head provam —
mas o campo de metadado ficou parado. Registrado como observação, não como erro.

**A `#840` foi mesclada 14 min depois de documentada aberta.** Às 16:00: head `6b90cf88`, `+797/−113`
em 10 arquivos. O squash `1b30a99b` tem `+797/−113` em 10 arquivos, 1 commit e `merge_commit_sha` igual
ao SHA do head. A igualdade conferida é de estatística e de lista de arquivos; o diff byte a byte do head
da PR contra o squash **não** foi comparado.

**Critério 1** não acionou: `1b30a99b` não aparece nas 24 linhas do `SixNG` em `catalogo/defeitos.csv`.
**Critério 2** acionou: o commit é `fix(people)` e o diff conserta cinco mecanismos, com 5 testes novos.
**Critério 3** segue **não avaliável** — a “tabela de pistas” citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe como tabela em nenhum arquivo do acervo (trigésima
execução); nesta hora, além disso, não há PR aberta alguma. **Critério 4** não acionou: maior atraso **1**.

## Deep dive (passo 3)

**1 dos 4 slots usado: `holdmysocks/SixNG`.**

- Critério 1: não acionou (0 hash de catálogo).
- Critério 2: acionou — `dedupe_lod0` (escolha da cópia LOD 0 real), `should_apply_part_skin` (íris
  sobrescrita por `part_skins`), `ensure_lower_surface_source` (cós de camisa `_tu_`), presets de
  acessório entre camadas e `cull_footwear_masks` (borda da bota).
- Critério 3: não avaliável (tabela de pistas inexistente).
- Critério 4: não acionou (atraso 1).

Documento: `docs/updates/2026-12-06/17/SixNG.md`. **1 commit documentado de 1** — o teto de 40 não foi
alcançado, então não há `commit_cursor`/`head_at_run` novos.

Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 17:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `fecdf487` → **`1b30a99bc8a8514eb23ffcb27d0623ff0aeb718b`** | `840` (parado; nenhuma aberta) | `2026-12-06T15:02:15Z` → **`2026-12-06T17:04:39Z`** (`merged_at` de `#840`) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 65 → **66**. `backlog` = `["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13
entradas, só com `checked_at` de `2026-12-06T17:08:00Z`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela trigésima vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): o pedido fala em “triagem dos 14”, mas o
   estado só tem dois acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Igualdade PR × squash não provada byte a byte** — só estatística e lista de arquivos.
4. **Janela de merges do `xbox-emulator`**: a página de 100 fechadas por `updated` descendente não tem
   nenhum `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`; a cobertura é
   inferência pela ordenação, não listagem de merges.
5. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina. Os 705/165/9 testes que o corpo da `#840` declara são
   **NAO VERIFICADO**.
6. **Intervalo de 11 min**: a cadência horária não foi respeitada (execução duplicada no mesmo quarto de
   hora). Não houve perda de delta, mas duas execuções seguidas no mesmo ciclo podem dividir a mesma
   janela de merges; aqui não dividiram, porque a de 16:00 fechou em `15:02:15Z` e a `#840` só foi
   mesclada às `17:04:39Z`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`0ed04c9`** — `docs(updates): 2026-12-06 17:00`, **5 arquivos**
  (`docs/updates/2026-12-06/17/SixNG.md` e `_triagem.md`, `docs/updates/INDEX.md`, `state/watch.json` e
  este `state/last-run.md`), **230 inserções e 99 remoções**.
- `git push origin public:main`: **`bc229f7..0ed04c9  public -> main`** — aceito (`exit=0`; o `git` escreve
  o resumo em stderr, o que o PowerShell reporta como `NativeCommandError`).
- Merge `--no-ff` de `public` na `main`: **`db65cff`** — `merge updates 2026-12-06 17:00`. Houve
  **conflito em `state/last-run.md`**: a `main` carregava o fechamento da execução de 16:00 aplicado por
  cherry-pick (`23b2be9`) e a `public` o equivalente `bc229f7` — mesmo conteúdo, commits diferentes, o
  que basta para o merge ver as duas pontas mudadas. Resolvido com `git checkout --theirs`; o arquivo
  final é o desta execução e foi conferido sem marcadores (`<<<<<<<`, `=======`, `>>>>>>>`: 0 linhas).
  Os outros quatro arquivos entraram sem conflito.
- `git push private main`: **`23b2be9..db65cff  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.

### Fechamento

- Este fechamento (que muda só este arquivo) é levado à `main` por **cherry-pick**, porque o limite da
  execução é **um merge por hora** e ele já foi usado em `db65cff`. É o mesmo procedimento das execuções
  anteriores, e a `main` fica com o mesmo conteúdo da `public` sem um segundo merge.
- Consequência: o histórico desta hora tem **um** merge (`db65cff`) e um commit de fechamento aplicado
  por cherry-pick na `main`.
