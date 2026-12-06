# Execução de 2026-12-06 18:00

## Data e hora

Coleta de `2026-12-06T18:07:10Z` a `2026-12-06T18:09:56Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `15:07` quando o header marcava `18:07Z`). Diretório de documentos:
`docs/updates/2026-12-06/18/`. Estado lido: `baselined: true`, `runs: 66`, **2 entradas** em `repos` e
13 em `gone`.

**Intervalo desde a execução anterior: 57 min** (`updated` `2026-12-06T17:10:14Z` → coleta `18:07:10Z`).
Cadência horária respeitada depois da execução duplicada de 17:00; nenhuma janela perdida — o cursor
`1b30a99b` entregou os 2 commits novos pelo `compare`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`, `trustno1-coder`,
  `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro: `avatarmanz`,
  `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum voltou; as entradas
  só tiveram o `checked_at` atualizado para `2026-12-06T18:08:00Z`. Nenhum 502 nesta hora.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um veio
`ahead` (2) e o outro `identical`. `repos` continua com **2** entradas do início ao fim da execução: a
regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.999** de 5.000 no início, **4.957** no fim. Nenhum 403.
Nenhuma falha de rede ou de coleta.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/18/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** (`ahead`, `ahead_by` 2, `behind_by` 0; cursor `1b30a99b` → head `b861d665` de `2026-12-06T17:55:34Z`, `pushed_at` `17:55:59Z`, `updated_at` `15:08:40Z` sem mudança) | **0** acima do cursor `#840` (0 no total) | **2** desde `2026-12-06T17:04:39Z`: `#841` `17:50:10Z` → `85493c36`; `#842` `17:55:35Z` → `b861d665`; a página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:18:52Z`, abaixo do `last_run` | **SIM** (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` ainda `2026-12-06T16:25:43Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | não |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **2 commits**. Merges na janela: **2**. PRs abertas novas acima dos
cursores: **0**. Issues novas na janela: **0** — o `SixNG` ficou com **0** issues+PRs abertas (a `#833`
fechou às `17:50:11Z`) e o `xbox-emulator` mantém `#400` como a mais recente.

**Contagem reconciliada.** 2 commits no `compare` = 2 merges na página de fechadas = 2 squash, cada um
com `merge_commit_sha` igual ao SHA do head. Sem divergência a registrar.

**Critério 1** não acionou: nem `85493c36` nem `b861d665` aparecem nas 24 linhas do `SixNG` em
`catalogo/defeitos.csv`. **Critério 2** acionou: `#841` é `fix(people)` e o diff inverte a precedência da
cor de cabelo em quatro arquivos. **Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe como tabela em nenhum arquivo do acervo (trigésima
primeira execução); nesta hora, além disso, não há PR aberta alguma. **Critério 4** não acionou: maior
atraso **2**.

## Deep dive (passo 3)

**1 dos 4 slots usado: `holdmysocks/SixNG`.**

- Critério 1: não acionou (0 hash de catálogo).
- Critério 2: acionou — precedência de cor de cabelo (`strand_colours` do outfit antes do `hair_preset`
  do template) em under-paint, viewer e export, mais fallback por família de cor para instalação sem TOC.
- Critério 3: não avaliável (tabela de pistas inexistente).
- Critério 4: não acionou (atraso 2).

Documento: `docs/updates/2026-12-06/18/SixNG.md`. **2 commits documentados de 2** — o teto de 40 não foi
alcançado, então não há `commit_cursor`/`head_at_run` novos.

**Verificação executada nesta hora (não só leitura de diff).** A árvore de `b861d665` foi baixada por
`codeload` para `%TEMP%` (`4.268.172` bytes, somente leitura do repositório monitorado) e:

- `cargo test -p sixng-core --lib` → **706 passed, 0 failed, 7 ignored** (713 testes), incluindo o teste
  novo `hairtone::tests::under_paints_for_outfit_honors_strand_colours_and_family_fallback`, que também
  passou isolado;
- `cargo test -p sixng-cli` → **5 + 3 + 1 = 9 passed, 0 failed**;
- `cargo test -p sixng-gui` → **165 passed, 0 failed, 3 ignored**, executado nesta hora no head
  `b861d665`: a alegação de `165` testes de GUI do corpo da `#841` foi confirmada por contagem própria.

Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 18:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `1b30a99b` → **`b861d6657d349d6fea9157447533139bba4e8fc3`** | `840` (parado; nenhuma aberta) | `2026-12-06T17:04:39Z` → **`2026-12-06T17:55:35Z`** (`merged_at` de `#842`) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 66 → **67**. `backlog` = `["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13
entradas, só com `checked_at` de `2026-12-06T18:08:00Z`. O campo `note` recebeu o parágrafo da execução
18:00. O JSON foi revalidado com `ConvertFrom-Json` depois das edições: válido, `repos` com 2 chaves.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela trigésima primeira vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): o pedido fala em "triagem dos 14", mas o
   estado só tem dois acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **`cargo test -p sixng-gui` fora da janela de publicação** — o primeiro disparo em segundo plano
   terminou sem produzir saída e o conjunto só foi executado de fato às `18:31Z`, **depois** do merge
   `da7f657`. O resultado (**165 passed / 0 failed / 3 ignored**) foi registrado em um segundo commit
   desta mesma execução (§ Publicação, complemento); a verificação visual em RTX 4080 continua
   **NAO VERIFICADO**.
4. **Igualdade PR × squash não provada byte a byte** — `#841` tinha head `ac9ef48d`; conferidos
   estatística (7 arquivos, +319/−27), lista de arquivos e corpo, não o patch.
5. **Nomes de preset do fallback não conferidos nos dados retail** — `gray_light_000`,
   `blonde_golden_000`, `red_light_000` e `black_jet_000` são *hardcoded*; o teste prova a mecânica com
   um `Table` sintético, não que os nomes existam nos `hair_presets.json` do jogo.
6. **Nada foi executado do jogo** — nenhum asset, GUI ou GPU reais; não há instalação retail nesta
   máquina.
7. **Escrita fora do acervo** — a árvore baixada e os artefatos de build do `cargo` ficaram em
   `%TEMP%\sixnghead\...`, fora de `gta6-port-knowledge`. Nenhuma escrita nos repositórios monitorados.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`899f76d`** — `docs(updates): 2026-12-06 18:00`, **5 arquivos**
  (`docs/updates/2026-12-06/18/SixNG.md` e `_triagem.md`, `docs/updates/INDEX.md`, `state/watch.json` e
  este `state/last-run.md`), **267 inserções e 93 remoções**.
- `git push origin public:main`: **`a789178..899f76d  public -> main`** — aceito (`exit=0`; o `git` escreve
  o resumo em stderr, o que o PowerShell reporta como `NativeCommandError`).
- Merge `--no-ff` de `public` na `main`: **`da7f657`** — `merge updates 2026-12-06 18:00`. Houve
  **conflito em `state/last-run.md`**: a `main` carregava o fechamento da execução de 17:00 aplicado por
  cherry-pick (`e9f79f6`) e a `public` o equivalente `a789178` — mesmo conteúdo, commits diferentes, e o
  arquivo foi reescrito por inteiro nesta hora, o que basta para o merge ver as duas pontas mudadas.
  Resolvido com `git checkout --theirs`; o arquivo final é o desta execução e foi conferido sem
  marcadores (`<<<<<<<`, `=======`, `>>>>>>>`: 0 linhas). Os outros quatro arquivos entraram sem
  conflito.
- `git push private main`: **`e9f79f6..da7f657  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados. `git switch public` a partir da `main` suja funcionou porque os três arquivos
  alterados eram idênticos nos dois HEADs — a única diferença entre as branches era
  `docs/plano/PROMPT_WINDOWS_PHASE.md`, que só existe na `main`.

### Fechamento

- Este fechamento (que muda só este arquivo) é levado à `main` por **cherry-pick**, porque o limite da
  execução é **um merge por hora** e ele já foi usado em `da7f657`. É o mesmo procedimento das execuções
  anteriores, e a `main` fica com o mesmo conteúdo da `public` sem um segundo merge.
- Consequência: o histórico desta hora tem **um** merge (`da7f657`) e um commit de fechamento aplicado
  por cherry-pick na `main`.

### Complemento (mesma execução, depois do merge)

O `cargo test -p sixng-gui` foi repetido às `18:31Z`, em primeiro plano, ainda na árvore de `b861d665`
em `%TEMP%`, e devolveu **165 passed, 0 failed, 3 ignored**. O primeiro disparo em segundo plano tinha
terminado sem produzir linha alguma (o filtro `Select-String` engoliu o progresso do `cargo` e o arquivo
de destino ficou com 0 byte), o que foi lido como "sem resultado" no fechamento — leitura correta naquele
instante, mas incompleta agora.

Esse resultado foi acrescentado a `docs/updates/2026-12-06/18/SixNG.md`, à linha de 18:00 do
`docs/updates/INDEX.md`, ao `note`/`pendencia` do `state/watch.json` e a este arquivo por **`COMMIT_COMPLEMENTO`** na
`public` e por **`CHERRY_COMPLEMENTO`** na `main` — sem um segundo merge, porque o limite de um merge por
execução já tinha sido usado em `da7f657`.
