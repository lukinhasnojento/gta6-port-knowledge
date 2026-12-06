# Execução de 2026-12-06 00:00

## Data e hora

Coleta de `2026-12-06T00:07:10Z` a `2026-12-06T00:10:42Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Diretório de documentos: `docs/updates/2026-12-06/00/`. Estado lido:
`baselined: true`, `runs: 58`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-06T00:08:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um veio
`ahead` (`SixNG`, 1 commit) e o outro `identical` (`xbox-emulator`). `repos` continua com **2**
entradas do início ao fim da execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.971** de 5.000 no fim. Nenhum 403, nenhum retry em
laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/00/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **1** (`ahead`, `04e806c0`, de `2026-12-05T23:56:26Z`; head anterior `5b3f259c` de `2026-12-05T23:03:25Z`) | 0 | **1** — `#827` em `2026-12-05T23:56:26Z`, `merge_commit_sha` `04e806c0` (squash, `commits: 1`) | **SIM** (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z` e nenhuma tem `merged_at`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **1 commit**. Merges na janela: **1**. PRs abertas novas acima dos
cursores: **0**. A contagem de PRs mescladas (1) e a de commits (1) reconciliam — `#827` é squash de
um único commit, e o merge commit é o próprio head.

**Critério 1** não acionou: `04e806c0` não está em nenhuma das 24 linhas do `SixNG` em
`catalogo/defeitos.csv`, e nenhum desses defeitos trata de stitch/UDIM de tecido, de blend pós-LUT de
chromophore ou de albedo sRGB de guarda-roupa. **Critério 2** acionou: pelo diff, o commit corrige o
clamp de `U` no stitch atlas, a ausência do blend `v69` no skin overlay e a origem do albedo de peça
preset. **Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe em nenhum arquivo do acervo (vigésima terceira
execução); o `SixNG` não tem PR aberta e as duas do `xbox-emulator` são as mesmas de
`2026-12-03T00:55Z`, já triadas pelo diff em horas anteriores. **Critério 4** não acionou: maior
atraso 1.

## Deep dive (passo 3)

**1 de 4 slots usado: `holdmysocks/SixNG`.** Arquivo: `docs/updates/2026-12-06/00/SixNG.md`.

- **1 commit documentado** (`04e806c0`, o único da janela; teto de 40 não foi tocado), +325/−123 em
  5 arquivos: `sixng-cli/src/main.rs` (+19/−6), `sixng-core/src/export.rs` (+102/−66),
  `sixng-core/src/fabric.rs` (+45/−15), `sixng-core/src/skinoverlay.rs` (+142/−31) e
  `sixng-gui/src/model_view.rs` (+17/−5).
- **1 PR mesclada** (`#827`), 0 abertas.
- **0 hash de catálogo.**
- O que o diff faz: `StitchAtlas::sample` perde o `clamp(0,1)` em `U` e passa a usar `rem_euclid` nas
  duas coordenadas (o comentário novo diz que os samplers retail `0x52`/`0x4b` são `WRAP` e que a
  coluna direita de `ped_stitches_d` é debrum opaco), e o teste que exigia clamp em `U2 < 0` vira um
  de wrap (`u ∈ [1.45,1.55]` e `u ∈ [-0.55,-0.45]` devem pintar os mesmos 64 pixels); o skin overlay
  separa Modo 4 e Modo 5, acumula `v69 *= 1-weight` em ambos e aplica
  `final = lut(cur) + v69*(lut(base_m4) - lut(cur))`, que antes era `lut(cur)/lut(base)` a 100 %;
  `BAKE_VERSION = 3` invalida os `*_skinov_*.png`; o bake de tecido vai de `v6:` a `v7:` e a GUI de
  `#fabric2_` a `#fabric3_`; e o albedo de peça preset passa a sair só do próprio `skins[0]` quando é
  sRGB > 8×8, ligado direto como `diffusetex` em shader MUV sem albedo existente, com o bloco de
  `metallicRoughnessTexture` deixando de ser `else if` para rodar também depois de
  `head_skin_shaders`.
- Observações de diff, sem juízo de gravidade: a asserção do teste de sarda foi afrouxada de `< 145`
  para `< 150`; `base_rgb` continua sendo amostrado sem clamp enquanto os novos numeradores
  clampam; e o fator `v69` só altera o resultado quando existe camada de Modo 5.
- `omonkeyz/xbox-emulator` ficou com o cursor **parado** (sem delta); o próximo ciclo decide.

Nenhum `_falhas.md` foi escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 00:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `5b3f259c` → **`04e806c0`** | `819` (parado — nenhuma PR aberta) | `2026-12-05T23:03:26Z` → **`2026-12-05T23:56:26Z`** |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 58 → **59**. `updated` = `2026-12-06T00:10:42Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-06T00:08:00Z`.
JSON revalidado: 2 chaves em `repos`, 13 em `gone`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima terceira vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina. Os testes e a paridade visual citados no corpo da `#827`
   são afirmação da PR, não medição desta rotina.
4. **Janela de merges do `xbox-emulator`**: a página de 100 fechadas por `updated` descendente não
   tem nenhum `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`; a
   cobertura da janela é uma inferência pela ordenação, não uma listagem de merges.
5. O commit `04e806c0` foi lido pelo diff de 615 linhas; os números de teste do corpo da PR não foram
   reproduzidos.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`86fba3c`** — `docs(updates): 2026-12-06 00:00`, **4 arquivos**
  (`docs/updates/2026-12-06/00/_triagem.md`, `docs/updates/2026-12-06/00/SixNG.md`,
  `docs/updates/INDEX.md` e `state/watch.json`), 123 inserções e 20 remoções.
- `git push origin public:main`: **`dab4734..86fba3c  public -> main`** — aceito; `git ls-remote`
  confirma `refs/heads/main` em `86fba3cda5a952c2e589d8ca5213ae0aa7a5f762`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. Um único merge `--no-ff` de `public` na `main` nesta execução.

### Fechamento

- `state/last-run.md` (este arquivo) foi gravado depois do push de conteúdo, como nas horas
  anteriores; entra num segundo commit `docs(state): fechamento da execucao 2026-12-06 00:00` na
  `public`, empurrado para `origin main` antes do merge.
- Merge de fechamento na `main` e push para `private main`: comandos executados conforme o
  procedimento, sem mesclar `main` na `public`.
