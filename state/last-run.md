# Execução de 2026-12-05 01:00

## Data e hora

Coleta de `2026-12-05T01:07Z` a `2026-12-05T01:11Z` (UTC real, conferido no header `Date` do GitHub —
`Sat, 05 Dec 2026 01:10:53 GMT`; o relógio local está em UTC-3 e `Get-Date` com `Z` literal mente).
Diretório de documentos: `docs/updates/2026-12-05/01/`. Estado lido: `baselined: true`, `runs: 49`,
**2 entradas** em `repos` e 13 em `gone`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos **2** ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos **13** de `gone` a mesma chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o
  estado grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged`: `SixNG` vem
`ahead` com `behind_by = 0`, `xbox-emulator` vem `identical`. `repos` continua com 2 entradas — a
regra de aborto por redução não foi acionada.

**Rate limit.** A coleta usou só a via autenticada do `gh` (4.999 de 5.000 no início, 4.886 no fim).
Nenhum 403, nenhum retry em laço, nenhuma sondagem anônima.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/01/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **58** (`2485d807`→`8f8114d4`) | 0 | **58** desde `2026-12-01T21:08:47Z` | **SIM** (crit. 2) | sim |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 2 (`#397`, `#398`) | 0 | SIM fraco | fila |
| `DexNom/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `fxceless/victory-fork` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `Marvisak/VIctory` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `ivall/xcl` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `brcly/TuxBox` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `uiliannn/VItoriaBr` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO (404) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |

Soma de `ahead_by` mensurável: **58 commits**, todos devolvidos pelo `compare` (sem corte de 250).
Merges na janela real: **58 em `SixNG`**, 0 em `xbox-emulator`. A razão 1:1 entre commits e PRs se
mantém porque todo commit da `master` é squash de PR.

**Critério 1 não acionou por hash.** Os 58 hashes de commit e os 58 `merge_commit_sha` contra os **24**
tokens de `catalogo/defeitos.csv` da seção `SixNG`, inclusive por prefixo de 7 nos dois sentidos: zero
interseção. **Critério 2 acionou** por termo na fila e foi confirmado pelo diff em onze commits.
**Critério 3 continua não avaliável** (tabela de pistas inexistente, décima quarta execução).
**Critério 4 não acionou**: maior atraso 58, abaixo de 200.

## Deep dive (passo 3)

Um documento, no formato do procedimento, com hash e leitura de patch em cada afirmação:

- `SixNG.md` — **40 commits de 58**, `c0c9b001` a `a3ba76c4` (2026-12-01T21:14Z a 2026-12-03T07:33Z),
  todos squashes de PR (`#734`–`#819`, numeração fora de ordem de merge: `#727` entrou depois de
  `#738`). A faixa é a camada de personagem: escritor Alembic próprio para UE5/MetaHuman Groom v1.5
  (`0913c861`, `.abc` Z-up por padrão depois de `c18465b2`), skin overlays da biblioteca de aparência
  (`4d766789`), conformação de groom genérico no crânio esculpido (`ba1e86b4`, corrigida em
  `5cc770e7`), shape keys faciais nomeadas pelo solver (`3b4c3c0c`) e transferidas para cabeça de NPC
  (`8b09f00d`), dentes com `Mouth_Shapes`/`Teeth_Shapes` (`802d1d60`), `MatMap` de variante de fio
  (`14862461`) e fios faciais presos à malha (`c016b133`).

**As onze correções, pelo diff:** `34975284` (prévia do viewer em branco — `invalidate_post` ao recriar
o alvo HDR, fallback sRGB quando não há 4× MSAA em `Rgba16Float`, `frame_bbox` recusa bbox não finita);
`6654dbde` (`is_head_hair_slot` impede camada de pelo corporal no difuso da cabeça; hides só das partes
exportadas); `5cc770e7` (modo 16 de groom: repartição determinística por densidade em vez de sorteio de
4 tentativas — 13–37 % dos cílios de contagem baixa ficavam sem fio — e conformação indexada pela
classe de rig do groom); `802d1d60` (rig float do PSO `890b5009`, campo `f8586c9e`, tipo `0x1856a200`);
`a3ba76c4` (juntas classificadas pelo esqueleto da parte antes da unificação, sem colisão com
`FB_*`/`GM_*`/`MH_*_Foot`); `0be60055` (mip BC arredondado por dimensão de texel: `960×540`,
`512×1056`, `2048×128`); `a49c6548` (`mask_scale` × `tile_scale` no overlay; spec map de acessório MUV
em `metallicRoughness`); `4510cef4` (painel Archives com `size_range` e Index dentro da linha);
`1d2cda3a` (binding de atmosfera só em compute; `max_storage_buffers_per_shader_stage` consultado);
`c890ffe4` (cache de tecido `v6`, `SELF_HIDE_LAYER` fora de parte manual, unha acompanha o pé) e
`d5869dfc` (`StitchAtlas` com U clampado e `blend = 0` para preset sem `stitchtint`).

**Cruzamento com o catálogo:** nenhum hash; **D-02** (TOC do RPF9 nunca lido) tocado por mecanismo em
`82d48558` (redes faciais resolvidas pelo `asset_id` de 64 bits do TOC) e `6654dbde` (nomes por
`packparts`). `0be60055` fica na área de **D-22** e `802d1d60` na classe de **D-11**, sem fechar
nenhum dos dois por dedução.

**`xbox-emulator` não entrou**: `identical`, 0 commits e 0 merges desde 2026-11-26; as duas PRs abertas
acima do cursor não mudaram desde `2026-12-03T00:55Z` e o critério 3 não é avaliável. Cursor parado.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 01:00. `state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `2485d807` → **`a3ba76c4`** | `819` (parado) | `2026-12-01T21:08:47Z` → **`2026-12-03T07:33:02Z`** |
| `xbox-emulator` | parado | `395` | parado |

`last_run` do `SixNG` avançou **até o `mergedAt` de `#795`**, o último merge documentado, e não até a
hora da execução: as 18 PRs seguintes (`#796`–`#819`) ainda não foram documentadas e precisam aparecer
na janela do próximo ciclo. `head_at_run` grava `8f8114d4`. `runs` 49 → **50**. `backlog` =
`["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at`
de `2026-12-05T01:10:00Z`.

## Falhas e limites (resumo)

1. **18 dos 58 commits do `SixNG` ficaram pendentes** pelo teto de 40 por deep dive (`#796`–`#819`).
2. **Tabela de pistas inexistente** — critério 3 não avaliável pela décima quarta vez.
3. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido, e o acervo
   opera com dois repositórios vivos.
4. **`xbox-emulator` na fila**: `identical`, 2 PRs abertas sem enquadramento no critério 3.
5. **Nada foi executado**: nenhum `cargo build`, `cargo test`, GUI ou asset do jogo. Nenhum número de
   struct/offset dos documentos foi conferido contra o install — veio do código e dos comentários dos
   próprios commits.
6. Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório nesta execução.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`ee5aead`** — `docs(updates): 2026-12-05 01:00`, **5 arquivos**
  (`docs/updates/2026-12-05/01/SixNG.md`, `docs/updates/2026-12-05/01/_triagem.md`,
  `docs/updates/INDEX.md`, `state/watch.json` e este `state/last-run.md`), 302 inserções e 92 remoções.
- `git push origin public:main`: **sucesso** — `91c71eb..ee5aead  public -> main`; `origin/main` =
  `ee5aead` (conferido por `git ls-remote` e pela API).
- Este parágrafo é o commit de fechamento na `public`, empurrado na mesma branch e recebido pela `main`
  no **merge único** da execução (`git switch main && git merge --no-ff public`, depois
  `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
