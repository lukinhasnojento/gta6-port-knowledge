# Execução de 2026-12-05 00:00

## Data e hora

Coleta de `2026-12-05T00:07Z` a `2026-12-05T00:10Z` (UTC real, conferido no header `Date` do GitHub —
`Sat, 05 Dec 2026 00:10:05 GMT`; o relógio local está em UTC-3 e `Get-Date` com `Z` literal mente).
Diretório de documentos: `docs/updates/2026-12-05/00/`. Estado lido: `baselined: true`, `runs: 48`,
**2 entradas** em `repos` e 13 em `gone`.

A execução anterior fechou às `23:56Z` de 2026-12-04, cerca de 11 minutos antes desta coleta. É a
primeira hora em que a rotina roda logo depois da anterior desde a segunda leva DMCA.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos **2** ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos **13** de `gone` a mesma chamada devolveu **451** (nove) e **404** (quatro), exatamente o que o
  estado grava. Nenhum voltou; as entradas só tiveram o `checked_at` atualizado.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged`: `SixNG` vem
`ahead` com `behind_by = 0`, `xbox-emulator` vem `identical`. `repos` continua com 2 entradas — a regra
de aborto por redução não foi acionada.

**Rate limit.** A primeira sondagem foi feita por HTTP sem token e esgotou o balde **anônimo** de 60/h
do IP (12 respostas 403 no meio da checagem dos `gone`, depois de dois 404 legítimos). A coleta foi
refeita pelo `gh` autenticado, que usa outro balde (4.900 de 5.000 restantes), e **todos os números
deste documento vêm da via autenticada**. Não houve retry em laço e nenhum dado foi tirado de resposta
403.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-05/00/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **98** (`dca17106`→`8f8114d4`) | 0 | **98** desde `2026-11-30T16:37:55Z` | **SIM** (crit. 2) | sim |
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

Soma de `ahead_by` mensurável: **98 commits**, todos devolvidos pelo `compare` (sem corte de 250).
Merges na janela real: **98 em `SixNG`**, 0 em `xbox-emulator`. A razão 1:1 entre commits e PRs se
mantém porque todo commit da `master` é squash de PR.

**Critério 1 não acionou por hash.** Os 98 hashes de commit e os 40 `merge_commit_sha` contra os **270**
tokens de `catalogo/defeitos.csv`, inclusive por prefixo de 7 nos dois sentidos: zero interseção.
**Critério 2 acionou pelo diff** em cinco correções do `SixNG` (`0cbcda88`, `e3cd99de`, `1b934cab`,
`9f2016a2`, `18656f16`). **Critério 3 continua não avaliável** (tabela de pistas inexistente, décima
terceira execução). **Critério 4 não acionou**: maior atraso 98, abaixo de 200.

## Deep dive (passo 3)

Um documento, no formato do procedimento, com hash em cada afirmação:

- `SixNG.md` — **40 commits de 98**, de `3ae079d1` a `2485d807` (2026-11-30T19:44Z a 2026-12-01T21:08Z).
  A faixa é a virada do repositório para **exportação de cena montada**: interior MLO completo em
  GLB/OBJ com salas, entity sets, `KHR_lights_punctual`, portais, colisão e probes (`3ae079d1`,
  `7709ac32`), veículo montado com tint de vidro, suspensão e rodas (`48ce3f8b`, `dfcb86a0`,
  `bbf7f6d5`), arma modular montada com `matlib` assado (`074a8ef9`), e a leva de decodificadores —
  MoVE v19 (`1575ee98`), `WaterData` (`25510653`), população e GameShapes (`b9773320`), car parks e
  elevadores (`e4c7e342`), Schema 18 de fala (`5b327f71`), fontes BMFont e presets `SPS1`
  (`a7ca0c5a`).

**As cinco correções, pelo diff:** `0cbcda88` resolve o campo de PSO por hash/nome com fallback
`"enable"` (sem o dicionário de nomes, toda referência de textura era lida como desligada e voltava
hash `0`) e dilata as gutters de UV do bake de decoração; `e3cd99de` faz os rigs de cull-volume
(`CullCollar*`, `Cull*_Dress`, `GarmentSurface*Cull*`) rodarem nos garments `_cull_NN`, não só os de
`generated@source`; `1b934cab` desinverte os três slots de parallax de interior
(`interiordiffusemap`, `interiorlayerdiffusemap` e `interiordiffusemaskmap` estavam nomeados um pelo
outro); `9f2016a2` passa a assar `SV_Target1` (normal), `SV_Target2` (spec/MR) e `SV_Target4` (spec2)
em vez de só o difuso, com `VERSION` 8→9 e `BAKE_RULE` 17→18; `18656f16` põe a matriz
`world_posed × inverseBind` da junta no nó do cabelo, que antes nascia em bind neutro e desalinhava em
personagem com body-shape.

**Cruzamento com o catálogo:** nenhum hash; **D-02** (TOC do RPF9 nunca lido) tocado por mecanismo em
`296cbaab`, que lê o `COL_FILE_ID` do TOC pela tabela `0x5000_0060` em `packs.rpf` para parear garment
e `phVerletCloth` — dependência por GUID, não nome de arquivo, então não é o conserto do decodificador
em geral. `0cbcda88` e `1b934cab` são a mesma **classe** de D-11 (parâmetro de material lido no lugar
errado), sem ser o defeito descrito.

**`xbox-emulator` não entrou**: `identical`, 0 commits e 0 merges desde 2026-11-26; as duas PRs abertas
acima do cursor não mudaram desde `2026-12-03T00:55Z` e o critério 3 não é avaliável. Cursor parado.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 00:00. `state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `dca17106` → **`2485d807`** | `819` (parado) | `2026-11-30T16:37:55Z` → **`2026-12-01T21:08:47Z`** |
| `xbox-emulator` | parado | `395` | parado |

`last_run` do `SixNG` avançou **até o `mergedAt` de `#739`**, o último merge documentado, e não até a
hora da execução: as 58 PRs seguintes (`#741`–`#819`) ainda não foram documentadas e precisam aparecer
na janela do próximo ciclo. `head_at_run` grava `8f8114d4`. `runs` 48 → **49**. `backlog` =
`["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13 entradas, só com `checked_at`
de 2026-12-05T00:10:00Z.

## Falhas e limites (resumo)

1. **Rate limit anônimo esgotado** na sondagem inicial (12 respostas 403); refeita pelo `gh`
   autenticado, sem perda de dado. Registrado como desvio de método, não como falha de repositório.
2. **58 dos 98 commits do `SixNG` ficaram pendentes** pelo teto de 40 por deep dive.
3. **Tabela de pistas inexistente** — critério 3 não avaliável pela décima terceira vez.
4. **13 repositórios inacessíveis** (nove 451, quatro 404): nada deles pode ser medido, e o acervo
   opera com dois repositórios vivos.
5. **`xbox-emulator` na fila**: `identical`, 2 PRs abertas sem enquadramento no critério 3.
6. **Nada foi executado**: nenhum `cargo build`, `cargo test`, GUI ou asset do jogo.
7. Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório nesta execução.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`bc9aa49`** — `docs(updates): 2026-12-05 00:00`, **5 arquivos**
  (`docs/updates/2026-12-05/00/SixNG.md`, `docs/updates/2026-12-05/00/_triagem.md`,
  `docs/updates/INDEX.md`, `state/watch.json` e este `state/last-run.md`), 344 inserções e 100
  remoções.
- `git push origin public:main`: **sucesso** — `3ea700a..bc9aa49  public -> main`; `origin/main` =
  `bc9aa49`.
- Este parágrafo e o parágrafo acima são o commit de fechamento na `public`, empurrado na mesma branch
  e recebido pela `main` no **merge único** da execução (`git switch main && git merge --no-ff public`,
  depois `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
