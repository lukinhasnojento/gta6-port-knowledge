# Execução de 2026-12-03 15:00

## Data e hora

Coleta de `2026-12-03T15:10Z` a `2026-12-03T15:30Z` (UTC real). Diretório de documentos:
`docs/updates/2026-12-03/15/`. Estado lido: `baselined: true`, `runs: 46` (gravado como 47), **7
entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada. As oito restantes dos
quinze originais estão em `gone` desde o take-down de 2026-12-01.

**Relógio.** O sistema estava **3 h adiantado** na execução anterior: o commit `e09cd62` tem data
`18:07:28Z -0300` e os arquivos foram gravados às `15:07Z` reais; a hora voltou a bater com `-03:00` no
meio desta execução. Os `last_run` gravados como `17:52Z` (futuro) foram recuados para
`2026-12-03T15:06:00Z`, o instante real do fim da coleta anterior, antes de calcular o delta. Detalhe
em `docs/updates/2026-12-03/15/_falhas.md`, item 1.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 7. **Os sete responderam com a branch já
gravada** — `main` em seis e `master` no `holdmysocks/SixNG` —, então nada precisou ser corrigido antes
de calcular o delta. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu
`diverged`: os sete vieram `status=ahead` (ou `identical`) com `behind_by = 0`. Nenhum 403 de rate
limit.

## Triagem (passo 2)

Os 7 foram triados. Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `ivall/xcl` | **342** (`86e96d09`→`a815de93`) | **224** (300 abertas no total) | 0 | **SIM** (crit. 2 e 4) | sim |
| `R0Y00/Xbox2Windows` | **339** (`4257a909`→`4b2c8343`) | 0 | 0 | **SIM** (crit. 2 e 4) | sim |
| `californiaAlmonds/OpenScarlett` | **210** (`abe37fe8`→`4029856e`) | 0 | 0 | **SIM** (crit. 4) | sim |
| `brcly/TuxBox` | 169 (`d773bc1d`→`106120ca`) | 0 | 0 | NÃO | fila |
| `holdmysocks/SixNG` | 123 (`372403f6`→`02277793`) | 0 | 123 (janela de 11-29) | SIM (janela já lida) | fila |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 2 (`#397`, `#398`) | 0 | SIM fraco | fila |
| `stellarr-studio/kelvaroq` | 6 (2 já lidos) | 0 | 3 (janela de 11-27) | NÃO | — |

Soma de `ahead_by`: **1.189 commits**. Devolvidos pela API: 859 (teto de 250 por `compare`). Merges de
PR na janela real (`15:06Z`→`15:30Z`): **0 em todos os sete**.

**Critério 1 não acionou por hash.** Os 120 hashes documentados e os 859 devolvidos foram conferidos
contra os 270 tokens de `catalogo/defeitos.csv`, inclusive por prefixo de 7: zero interseção. Acionou
**por mecanismo** em:

- `xcl 9ad265a6` — o caminho per-lane volta a usar os conversores/produtos f16 de `#1426` (classe de
  **D-06/D-07**); `8ccca2a4` — `abs`/`neg` do VOP3 no bit de sinal (**D-04**);
- `OpenScarlett d400676b` — page tokens relidos no `Submit` (**D-01**); `2fc56f51` — `MEM_RESET` do
  título ignorado (**D-03**); `20eb708b`/`e181e02c` — readback mesclado na ordem da GPU (**D-14**).

**Critério 3 continua não avaliável** (tabela de pistas inexistente, décima primeira execução).
**Critério 2** acionou nos três documentados; **critério 4** em `xcl` (342) e `Xbox2Windows` (339).

## Deep dive (passo 3)

Três documentos, no formato do procedimento, com hash em cada afirmação:

- `Xbox2Windows.md` — **40 commits** (3 novos no head + 37 da dívida de 339). Os novos: `b78e10df`
  materializa as palavras do V# de mesh57 a partir do descritor real (`words[1] = (width & 3) << 30`,
  `words[2] = (width >> 2) | (height << 14)`, revisão `mesh-57-4`→`-5`), `2e0a7690` leva o censo de
  refuses de draw direto para o relatório de triagem e adiciona `--compare` (só copia motivo da lista
  fechada de 18 códigos), `4b2c8343` baixa `ds_write_*_d16_hi`/`ds_read_{u8,i8}_d16*` no compute
  nativo e corrige a preservação do vizinho de `~(mask << bit)` para `~(0xffff << bit)`. O lote de
  dívida é o mutirão de mesh (SAVEEXEC, CMPX, tabela de descritor, `v_readfirstlane` uniforme) e oito
  PRs de teste de `startup_stubs`.
- `xcl.md` — **40 commits de 342**, de `30122062` a `9dacd607`. `a899ec90` faz o otimizador DXIL rodar
  até ponto fixo com store→load forwarding; `c110ed8d`/`281f32ea` soltam as compilações grandes
  conforme o commit livre; `9dacd607` faz os samplers estáticos do PS começarem em 0 (a tradução e o
  nome do arquivo dependiam do VS linkado); `8ccca2a4` põe `abs`/`neg` no bit de sinal; `9ad265a6`
  remove o desvio f16 do caminho per-lane; mais as correções de XAudio2/XGameRuntime/loader
  (`1c5acde4`, `7f77c442`, `22a5895c`, `686c7dbe`).
- `OpenScarlett.md` — **40 commits de 210**, de `ce0d9aae` a `d80be221`. A virada para UMA: arenas L0
  `WRITE_BACK` mapeadas permanentemente (`8843a355`), write-watch com journal fatiado, guards e VEH
  (`09343119`, 2.237 linhas), anel de histórico de VA de 128 K entradas (`31c136bc`), readback em três
  vias que preserva a escrita de CPU na mesma palavra (`20eb708b`/`e181e02c`), `MEM_RESET` ignorado
  (`2fc56f51`), o clamp GPU-side de `ExecuteIndirect` (`3652c360`) e o relicenciamento para
  GPL-3.0-or-later (`3d3bd918`).

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 15:00. `state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `xcl` | `86e96d09` → **`9dacd607`** | parado em `3487` | `17:52Z` → **`15:06Z`** (correção) |
| `Xbox2Windows` | `4257a909` → **`8cf94729`** | `3940` | `17:52Z` → **`15:06Z`** (correção) |
| `OpenScarlett` | `abe37fe8` → **`d80be221`** | `66` | `17:52Z` → **`15:06Z`** (correção) |
| `TuxBox` | parado | `675` | `17:52Z` → **`15:06Z`** (correção, sem avanço) |
| `SixNG` | parado | `647` | parado |
| `xbox-emulator` | parado | `395` | parado |
| `kelvaroq` | parado | `null` | parado |

`commit_cursor` e `head_at_run` gravados nos três documentados (o teto de 40 cortou as três faixas).
No `Xbox2Windows` o cursor avançou só até o **37º** commit do lote (`8cf94729`), porque os 3 commits
novos do head também entram na conta das 40 documentações desta execução. `runs` 46 → **47**.
`backlog` refeito: entram `TuxBox`, `SixNG`, `xbox-emulator` e `kelvaroq`. `last_error` segue `null`.

## Falhas e limites (resumo)

1. **Relógio 3 h adiantado na execução anterior** — `last_run` recuados de `17:52Z` para `15:06Z`.
2. **`ahead_by` não reconcilia entre cursores** — `xcl` 292→342, `Xbox2Windows` 658→339,
   `OpenScarlett` 277→210, todos reproduzidos hoje pela API. Os cursores estão confirmados por hash; a
   divergência fica aberta.
3. **`compare` não pagina e devolve 250 no máximo** — 92 commits de `xcl` e 89 de `Xbox2Windows` sem
   leitura nesta execução.
4. **Tabela de pistas do critério 3 inexistente** — décima primeira execução.
5. **`xcl`: 224 PRs abertas acima do cursor** (`#3488`–`#3794`); só as 12 mais novas foram lidas e o
   cursor de PRs fica em `3487`.
6. **Teto de 3 deep dives usado de 4** — `TuxBox` (169, sem sinal e abaixo de 200), `SixNG` (123, janela
   antiga), `xbox-emulator` (2 PRs) e `kelvaroq` (só README) ficaram na fila.
7. **Nada foi executado**: nenhum `cargo test`, nenhum `ctest`, nenhuma GPU, nenhum jogo.

Detalhe completo em `docs/updates/2026-12-03/15/_falhas.md`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`7645aab`** — `docs(updates): 2026-12-03 15:00`, 7 arquivos (os
  cinco de `15/` — `xcl.md`, `Xbox2Windows.md`, `OpenScarlett.md`, `_triagem.md`, `_falhas.md` —,
  `docs/updates/INDEX.md` e `state/watch.json`).
- **Incidente corrigido**: o commit foi feito primeiro por engano na `main` local (`e0fa860`), porque a
  execução anterior deixou o repositório na `main`. Foi desfeito com `git reset --hard 690d098` —
  apenas esse commit não publicado, nunca `origin/main` — e refeito por `cherry-pick` na `public` como
  `7645aab`. Nada além desse commit foi descartado; o conteúdo é idêntico.
- `git push origin public:main`: **sucesso** — `c82454c..7645aab  public -> main`; `origin/main` =
  `7645aab`.
- Este parágrafo é o commit de fechamento na `public` (`state/last-run.md`), empurrado na mesma branch
  e recebido pela `main` no merge único da execução (`git switch main && git merge --no-ff public`,
  depois `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos 7
  monitorados.
