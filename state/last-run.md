# Execução de 2026-12-06 01:00

## Data e hora

Coleta de `2026-12-06T01:07:09Z` a `2026-12-06T01:10:16Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Diretório de documentos: `docs/updates/2026-12-06/01/`. Estado lido:
`baselined: true`, `runs: 59`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`,
  `trustno1-coder`, `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro:
  `avatarmanz`, `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum
  voltou; as entradas só tiveram o `checked_at` atualizado para `2026-12-06T01:08:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um veio
`ahead` (`SixNG`, 2 commits) e o outro `identical` (`xbox-emulator`). `repos` continua com **2**
entradas do início ao fim da execução: a regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.975** de 5.000 no fim. Nenhum 403, nenhum retry em
laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/01/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** (`ahead`, `71c0a0b5` de `00:43:37Z` e `b541c74f` de `00:49:30Z`; head anterior `04e806c0`) | 0 | **2** — `#828` (`00:43:38Z`, `merge_commit_sha` `71c0a0b5`) e `#829` (`00:49:30Z`, `b541c74f`), as duas squash de 1 commit | **SIM** (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z` e nenhuma tem `merged_at`) | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **2 commits**. Merges na janela: **2**. PRs abertas novas acima dos
cursores: **0**. A contagem de PRs mescladas (2) e a de commits (2) reconciliam — as duas são squash de
um commit e os dois `merge_commit_sha` são os dois hashes do head.

**Critério 1** não acionou: `71c0a0b5` e `b541c74f` não estão em nenhuma das 24 linhas do `SixNG` em
`catalogo/defeitos.csv`, e nenhum desses defeitos trata de UV de raiz de groom, de alinhamento UDIM de
fio ou de parâmetro de material de pelo de roupa. `D-02` (TOC do RPF9 nunca lido) é o vizinho mais
próximo, porque o fallback novo existe justamente para instalação sem TOC, mas o commit não passa a ler
TOC nenhum. **Critério 2** acionou: o assunto declara `Fix` e o diff mostra as duas correções (UV de
costura e parâmetros de fallback). **Critério 3** segue **não avaliável** — a "tabela de pistas" citada
em `docs/automacao/ANALISE_HORARIA.md:232` não existe em nenhum arquivo do acervo (vigésima quarta
execução); o `SixNG` não tem PR aberta e as duas do `xbox-emulator` são as mesmas de `2026-12-03T00:55Z`,
já triadas pelo diff em horas anteriores. **Critério 4** não acionou: maior atraso 2.

## Deep dive (passo 3)

**1 de 4 slots usado: `holdmysocks/SixNG`.** Arquivo: `docs/updates/2026-12-06/01/SixNG.md`.

- **2 commits documentados** (teto de 40 não foi tocado), +207/−12 em
  `sixng-core/src/hairexport.rs` (+148/−3) e `sixng-gui/src/model_view.rs` (+59/−9); mais o bump de
  versão, +4/−4 em `Cargo.toml`/`Cargo.lock`.
- **2 PRs mescladas** (`#828`, `#829`), 0 abertas.
- **0 hash de catálogo.**
- O que o diff faz: `coat_uvs` deixa de misturar às cegas as três UVs de raiz e passa a medir as
  arestas entre as guias com peso `> 1e-4` sob `SEAM_THRESHOLD = 0.15`; se a maior aresta crua cabe no
  limiar, mistura baricentricamente; se não, alinha cada canto ao canto de maior peso por módulo
  inteiro e mistura as coordenadas alinhadas quando elas cabem no limiar (triângulo que atravessa
  tiles UDIM); se nem alinhado cabe, devolve o canto de maior peso em vez do baricentro, que caía no
  vão entre ilhas. Em `model_view.rs`, `garment_fur_fallback_params` emite
  `[0.78, 1.0, 0.90, largura, 2.0, 0.0]` com largura presa em `[0.00025, 0.0006]` (padrão `0.00036`)
  e taper que fica em `1.0` até `f = 0.8` e desce a `0.15`; o seletor `params_fn` passa a devolver
  `Some(&garment_pf)` para peça de guarda-roupa com superfície quando não há param set, e o ramo
  antigo `(_, None)` — que chamava `coat_glb_with` e produzia fita larga, plana e sem rampa — vira
  `_ if groom_garment.contains_key(...) && garment_surf.is_some()` chamando `coat_glb_ramped` com
  esses parâmetros. Dois testes novos.
- Observações de diff, sem juízo de gravidade: o bloco `///` que documentava `strand_lod` ficou
  imediatamente acima de `garment_fur_fallback_params` e agora documenta a função errada; o
  catch-all novo também alcança `(None, Some(d))` sem tons e sem `fur_sets`, caso sem teste; os
  valores `0.78`/`1.0`/`0.90` são constantes sem referência à tabela de origem; `coat_uvs` desempata
  o canto dominante pelo índice menor.
- `omonkeyz/xbox-emulator` ficou com o cursor **parado** (sem delta); o próximo ciclo decide.

Nenhum `_falhas.md` foi escrito — não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 01:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `04e806c0` → **`b541c74f`** | `819` (parado — nenhuma PR aberta) | `2026-12-05T23:56:26Z` → **`2026-12-06T00:49:30Z`** |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 59 → **60**. `updated` = `2026-12-06T01:10:16Z`. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at` de `2026-12-06T01:08:00Z`.
JSON revalidado: 2 chaves em `repos`, 13 em `gone`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima quarta vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido; o acervo
   opera com dois repositórios vivos. O pedido fala em "triagem dos 14", mas o estado só tem dois
   acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina. Os `703`/`9`/`160` testes e a verificação visual citados no
   corpo da `#828` são afirmação da PR, não medição desta rotina.
4. **Janela de merges do `xbox-emulator`**: a página de 100 fechadas por `updated` descendente não tem
   nenhum `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`; a cobertura
   da janela é uma inferência pela ordenação, não uma listagem de merges.
5. O diff de `71c0a0b5` foi lido por inteiro (os dois hunks de código e os dois testes); o restante do
   arquivo não foi auditado.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`8d534cc`** — `docs(updates): 2026-12-06 01:00`, **4 arquivos**
  (`docs/updates/2026-12-06/01/_triagem.md`, `docs/updates/2026-12-06/01/SixNG.md`,
  `docs/updates/INDEX.md` e `state/watch.json`), 130 inserções e 20 remoções.
- `git push origin public:main`: **`9f0b806..8d534cc  public -> main`** — aceito; `git ls-remote`
  confirma `refs/heads/main` em `8d534cc7369e756021b029789ca85231976c6f74`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. Um único merge `--no-ff` de `public` na `main` nesta execução.

### Fechamento

- `state/last-run.md` (este arquivo) é gravado depois do push de conteúdo, como nas horas anteriores;
  entra num segundo commit `docs(state): fechamento da execucao 2026-12-06 01:00` na `public`,
  empurrado para `origin main` antes do merge.
- Merge de fechamento na `main` e push para `private main`: comandos executados conforme o
  procedimento, sem mesclar `main` na `public`.
