# Execução de 2026-12-05 02:00

## Data e hora

Coleta de `2026-12-05T02:07Z` a `2026-12-05T02:12Z` (UTC real, conferido no header `Date` do GitHub —
`Sat, 05 Dec 2026 02:07:13 GMT` e `02:12:15 GMT`; o relógio local está em UTC-3 e `Get-Date` com `Z`
literal mente). Diretório de documentos: `docs/updates/2026-12-05/02/`. Estado lido: `baselined:
true`, `runs: 50`, **2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos **2** ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada
  a corrigir antes de calcular o delta;
- nos **13** de `gone` a chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o
  estado grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado para
  `2026-12-05T02:12:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged`: `SixNG` vem
`ahead` com `behind_by = 0`, `xbox-emulator` vem `identical`. `repos` continua com 2 entradas — a
regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; 4 939 de 5 000 restantes no fim. Nenhum 403, nenhum
retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/02/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **18** (`a3ba76c4`→`8f8114d4`) | 0 | **18** desde `2026-12-03T07:33:02Z` | **SIM** (crit. 2, `82d89ea3`) | sim |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 2 (`#397`, `#398`) | 0 | NÃO | fila |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **18 commits**, todos devolvidos pelo `compare` (sem corte de 250).
Merges na janela: **18 em `SixNG`**, 0 em `xbox-emulator`; a razão 1:1 entre commits e PRs se mantém
porque todo commit da `master` é squash de PR.

**Critério 1 não acionou por hash.** Os 18 hashes de commit e os 18 `merge_commit_sha` contra os
**382** tokens hexadecimais de `catalogo/defeitos.csv`, inclusive por prefixo de 7 nos dois sentidos:
zero interseção. **Critério 2 acionou** pelo assunto de `82d89ea3` ("Fix 3-row ped clothing
tinting…", `Fixes #811`) e foi confirmado pelo diff. **Critério 3 continua não avaliável** (tabela
de pistas inexistente, décima quinta execução). **Critério 4 não acionou**: maior atraso 18.

## Deep dive (passo 3)

Um documento, no formato do procedimento, com hash e leitura de patch em cada afirmação:

- `SixNG.md` — **18 de 18 commits**, `d7aec65c` a `8f8114d4` (2026-12-03T07:36Z a 2026-12-04T22:48Z),
  todos squashes de PR (`#796`–`#819`). A hora é a camada de roupa de ped: `030fd4fa` cria
  `clothskin.rs` (catálogo de PSO + wardrobes `0x7a`, herança `TemplateName`, `Material`→`skinspec`,
  ranking de variante e cache JSON); `82d89ea3` corrige o tint de 3 linhas (`Fixes #811`), o fallback
  de clothskin MUV e trata `[0,0,0]` como preto real em paleta explícita; `2ca15992`/`13b1dde4`
  montam o coletor `raw_textures/` com manifesto e as fontes nativas; `3d8964c9`/`c8846f8f`
  carregam e inferem cabelo-em-roupa **sem o TOC**; `9f294bab` reempacota `metallicRoughnessTexture`
  e corrige o papel de `c6f46e79`/`2bb2ede8`; `b4353c0b` traz `ped-users` e `--rig helpers`;
  `f7257634` é o gerador Python de board facial; `db256851` e `a5b83a3f` são GUI; cinco commits são
  bump de versão.

**Cruzamento com o catálogo:** nenhum hash; **D-02** (TOC do RPF9 nunca lido) tocado por mecanismo
em `030fd4fa` e `c8846f8f`, sem fechar; nenhum defeito novo aberto por leitura de diff.

**`xbox-emulator` não entrou**: `identical`, 0 commits e 0 merges desde 2026-11-26; as duas PRs
abertas acima do cursor não mudaram desde `2026-12-03T00:55Z` e o critério 3 não é avaliável.
Cursor parado.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 02:00. `state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `a3ba76c4` → **`8f8114d4`** | `819` (parado) | `2026-12-03T07:33:02Z` → **`2026-12-04T22:48:46Z`** |
| `xbox-emulator` | parado | `395` | parado |

`last_run` do `SixNG` avançou até o `mergedAt` de `#819`, o último merge documentado — a fila
zerou, então não há merge pendente para trás. `commit_cursor` e `head_at_run` foram removidos porque
o cursor alcançou o head (o teto de 40 não foi atingido). `runs` 50 → **51**. `backlog` =
`["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13 entradas, só com
`checked_at` de `2026-12-05T02:12:00Z`.

## Falhas e limites (resumo)

1. **Nada pendente no `SixNG`**: os 18 commits da fila foram todos documentados; o teto de 40 não
   foi atingido.
2. **Tabela de pistas inexistente** — critério 3 não avaliável pela décima quinta vez.
3. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido, e o acervo
   opera com dois repositórios vivos.
4. **`xbox-emulator` na fila**: `identical`, 2 PRs abertas sem enquadramento no critério 3.
5. **Nada foi executado**: nenhum `cargo build`, `cargo test`, Blender, GUI ou asset do jogo. Nenhum
   número de struct/offset dos documentos foi conferido contra o install — veio do código e dos
   comentários dos próprios commits.
6. Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório nesta execução.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`8695d9a`** — `docs(updates): 2026-12-05 02:00`, **4 arquivos**
  (`docs/updates/2026-12-05/02/SixNG.md`, `docs/updates/2026-12-05/02/_triagem.md`,
  `docs/updates/INDEX.md` e `state/watch.json`), 165 inserções e 21 remoções. Este `state/last-run.md`
  entrou no commit de fechamento, junto com o resultado do push.
- `git push origin public:main`: **sucesso** — `abe93dd..8695d9a  public -> main`.
- Este parágrafo é o commit de fechamento na `public` (`docs(state): fechamento da execucao
  2026-12-05 02:00`), empurrado na mesma branch e recebido pela `main` no **merge único** da
  execução (`git switch main && git merge --no-ff public`, depois `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
