# Execução de 2026-11-30 02:00

## Data e hora

Coleta de `2026-11-30T02:07Z` a `02:19Z` (UTC real; 29/11 23:07–23:19 local, UTC-3). Diretório de
documentos: `docs/updates/2026-11-30/02/`. Estado lido: `baselined: true`, `runs: 44` (gravado como
45), **15 entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada** — `main` em doze e `master` no `holdmysocks/SixNG` — nenhuma divergiu, então nada precisou
ser corrigido antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD`
e `avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima sétima hora**. Nenhum
`last_commit` nulo: **não houve baseline**. **Nenhum `compare` devolveu `diverged`.** Nenhum 403 de
rate limit (core 4.795/5.000 no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `ivall/xcl` | **11** (`53e85fb1`→`9335bc0d`) | **16**, 14 novas | **5** | **SIM** (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **27** (17 de linha principal) | **35**, 31 novas | 0 | **SIM** (crit. 2) | sim |
| `brcly/TuxBox` | 0 | **7**, 5 novas | 0 | **SIM** (crit. 2) | sim |
| `fxceless/victory-fork` | 0 | 0 acima do cursor, **13 criadas** | 0 | **SIM** (crit. 1 por mecanismo) | sim |
| `uiliannn/VItoriaBr` | 0 | 3, 8 criadas | 0 | SIM (crit. 2) | fila (5º) |
| `R0Y00/Xbox2Windows` | 0 | 10, 2 novas | 0 | SIM fraco (crit. 2) | fila (6º) |
| `DexNom/VIctory` | 0 | 1, 1 nova | 0 | SIM fraco (crit. 2) | fila (7º) |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (já lidos) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NÃO | — |
| `Marvisak/VIctory` | 0 | 0 | 0 | NÃO | — |
| `holdmysocks/SixNG` | 0 | 0 | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | NÃO VERIFICADO | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | NÃO VERIFICADO | bloqueado |

Commits na janela: **42** — 11 do `xcl`, 27 do `NVIDIA`, 4 READMEs do `kelvaroq` já lidos. Merges na
janela: **17** — `xcl` 5, `NVIDIA` 10, `kelvaroq` 2. PRs abertas acima dos cursores: **72**; criadas
na janela: **76**.

**Critério 1 não acionou por hash.** Os 42 hashes foram conferidos contra as 306 linhas de
`catalogo/defeitos.csv`: zero interseção. Acionou **por mecanismo** em `victory-fork #1522`, que põe
`VICTORY_WATER_TILE_SLOTS`, `VICTORY_WAVE_LOOP_SKIPS`, `VICTORY_MEMORY_NEAR` e `VICTORY_LDS_START` na
chave do cache de shader — a classe de **D-02** daquele repositório ("chave do cache não incluía os
switches de wave"). Não é o hash do catálogo (`e9765a7`), e isso está dito no documento. **Critério 3
continua não avaliável** (tabela de pistas inexistente, nona execução). **Critério 4** não foi
necessário.

## Deep dive (passo 3)

Quatro documentos, no formato do procedimento, com hash em cada afirmação:

- `xcl.md` — **11 commits e 5 merges**. Os cinco merges caíram entre `01:35:50Z` e `01:38:17Z` e
  trouxeram ramos de 24/11 a 28/11: `3c325a90` cria `gpu/rdna2_scan.rs` e caminha containers de
  console sem decodificar instrução (com recuo para decodificação completa em far jump),
  `71c978c9` devolve caixa vazia para BVH sem raiz e descarta raio NaN, `e41e1054` faz
  `GetContainerInfo` de container sem dados devolver `S_OK` em vez de `E_GS_CONTAINER_NOT_FOUND`,
  `c4d01319` roteia `MAXIMUM_ALLOWED` pelo overlay, e `ee1efda6`/`43902aa2` põem o handle de sampler
  estático antes do terminador da entrada e inicializam o slot compacto no bloco do primeiro valor,
  para ver a máscara EXEC do `DispatchX`. 16 PRs abertas catalogadas.
- `VIctory-NVIDIA.md` — **27 commits, 17 de linha principal, 10 merges**. A dívida de linha principal
  **zera**. Dez merges no caminho de escrita vigiada: `#2834` deixa de perguntar ao kernel por faixa
  recusada por 64 frames, `#2814` troca o laço QPC por `wait_open_done`, `#2604` faz o `ask_once` numa
  passada, `#2530` tira locks e atômicos do refresh do shadow, `#2795` acrescenta `writes_since`,
  `#2971` extrai `part_runs`, `#2854` troca `iter().any` por `partition_point`, `#2509` paraleliza
  rajadas pequenas, `#2116` põe caminho SSE2 abaixo de 1 KiB no `safecopy`, `#2607` compacta o sufixo
  não publicado do `RemapQueue`. Fora dos merges, `f72cec77` reserva 8 GiB de espaço do título,
  `0ba02ea2` força 2560x1440 em monitor abaixo de 1440 linhas (assert `int3` em `+0x247AF2D`) e
  `32b38669` exige 1.000 pipelines na lista do `preload`. 35 PRs abertas catalogadas.
- `TuxBox.md` — **0 commits, 0 merges, 7 PRs**. `#563` fecha a lacuna do bitmap de escrita de heap
  para stores por descritor de tabela (autor mediu 0 de 65.536 palavras na memória do título antes e
  26 de 26 Lanes depois); `#562` nomeia o padding que vazava 6 bytes de pilha no registro de 32 bytes
  do progresso de pacote.
- `victory-fork.md` — **0 commits, 0 merges, 13 PRs**. A mais relevante é `#1522` (critério 1 por
  mecanismo); `#1531` rebaseia o fork no `829188e` do NVIDIA e descarta quatro correções locais
  porque o upstream as tem; `#1525` documenta um vazamento de 64 MiB por tentativa falha de alocação.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 02:00. `state/watch.json`: `last_commit` do `xcl`
`53e85fb1`→`9335bc0d` e do `NVIDIA` `cec481f4`→`41adb551`; `commit_cursor` e `head_at_run` do `NVIDIA`
**removidos** (o teto de 40 não cortou nada); `last_pr_number` do `NVIDIA` 3565→**3627**, do `xcl`
3471→**3487**, do `TuxBox` 555→**563**; do `victory-fork` **parado em 1532** porque nenhuma das 13
PRs tem número acima disso; `last_run` para `02:07Z` nos quatro documentados e parado nos outros
onze; `runs` 44→45; `backlog` refeito (saem `xcl` e `TuxBox`; entram `VItoriaBr`, `Xbox2Windows` e
`DexNom`, com os dois bloqueados no fim). `last_error` atualizado.

## Falhas e limites (resumo)

1. **`Belobug` e `avatarmanz` em 404 pela vigésima sétima hora** — sem leitura, sem delta.
2. **Tabela de pistas do critério 3 inexistente** — nona execução.
3. **`victory-fork`: o cursor de PRs abertas não avança** — 13 PRs criadas, nenhuma acima de `#1532`;
   voltam como novas no próximo ciclo embora documentadas.
4. **`xcl`: dívida de 449 commits antigos** continua inalcançável pelo `compare`.
5. **`NVIDIA`: os 1.224 commits de ramos laterais** de horas anteriores não aparecem neste `compare`;
   os 27 de hoje são só o que faltava desde `cec481f4`.
6. **`last_run` gravado no início da coleta (`02:07Z`)**, não no instante da escrita, para que um
   merge que entre no meio não seja perdido.
7. **Nada foi executado**: nenhum `cargo test`, nenhuma GPU, nenhum jogo. Todos os números de medição
   citados são dos autores das PRs.

Detalhe completo em `docs/updates/2026-11-30/02/_falhas.md`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`226538b`** — `docs(updates): 2026-11-30 02:00`, 9 arquivos
  (os seis documentos de `02/` — `xcl.md`, `VIctory-NVIDIA.md`, `TuxBox.md`, `victory-fork.md`,
  `_triagem.md`, `_falhas.md` —, `docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`),
  **544 inserções e 108 remoções**.
- `git push origin public:main`: **sucesso** — `c535028..226538b  public -> main`;
  `git ls-remote origin refs/heads/main` devolveu `226538b209fa80be1de08f52f9d60253188dc389`,
  igual ao `git rev-parse HEAD` da `public` no momento do push.
- Este parágrafo é o commit de fechamento na `public`, empurrado na mesma branch e recebido pela
  `main` no merge único da execução (`git switch main && git merge --no-ff public`, depois
  `git push private main`).
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
  O `state/watch.json` foi empurrado junto com os documentos: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta — passou, então os cursores valem.
