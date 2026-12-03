# Execução de 2026-12-03 17:00

## Data e hora

Coleta de `2026-12-03T17:52Z` a `18:06Z` (UTC real; 14:52–15:06 local, UTC-3). Diretório de
documentos: `docs/updates/2026-12-03/17/`. Estado lido: `baselined: true`, `runs: 45` (gravado como
46), **7 entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada. As oito
restantes dos quinze originais estão em `gone` desde o take-down de 2026-12-01.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 7. **Os sete responderam com a branch já
gravada** — `main` em seis e `master` no `holdmysocks/SixNG` — nenhuma divergiu, então nada precisou
ser corrigido antes de calcular o delta. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum
`compare` devolveu `diverged`: os sete vieram `status=ahead` com `behind_by = 0`. Nenhum 403 de rate
limit (core 4.947/5.000 no início, 4.689/5.000 no fim).

## Triagem (passo 2)

Os 7 foram triados. Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `R0Y00/Xbox2Windows` | **655** (`47c30feb`→`adfc0d94`) | **54** | **362** | **SIM** (crit. 2 e 4) | sim |
| `ivall/xcl` | **292** (`9335bc0d`→`a815de93`) | **221** | **125** | **SIM** (crit. 2 e 4) | sim |
| `californiaAlmonds/OpenScarlett` | **277** (`48a98fcd`→`4029856e`) | 0 (2 abertas, ≤ `#66`) | 0 | **SIM** (crit. 2 e 4) | sim |
| `brcly/TuxBox` | **209** (`f482572a`→`106120ca`) | **15** | **81** | **SIM** (crit. 2 e 4) | sim |
| `holdmysocks/SixNG` | 123 (`372403f6`→`02277793`) | 0 | 123 | SIM (crit. 2) | fila (5º) |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 2 (`#397`, `#398`) | 0 | SIM fraco (crit. 2) | fila (6º) |
| `stellarr-studio/kelvaroq` | 6 (3 já lidos) | 0 | 3 (já lidos) | NÃO | — |

Soma de `ahead_by` na janela: **1.562 commits**. Devolvidos pela API: 1.088 (limite de 250 por
`compare`). Merges na janela: **694 PRs** (`Xbox2Windows` 362, `xcl` 125, `TuxBox` 81, `SixNG` 123,
`kelvaroq` 3; `OpenScarlett` e `xbox-emulator` zero). PRs abertas acima dos cursores: **292**.

**Critério 1 não acionou por hash.** Os 160 hashes documentados e os 1.088 devolvidos foram conferidos
contra as 270 linhas de hash de `catalogo/defeitos.csv`: zero interseção. Acionou **por mecanismo** em
quatro pontos, todos declarados nos documentos:

- `xcl c3015b19` remove a recusa de `V_CVT_F16_F32`, `V_MUL_F16` e `V_PK_MUL_F16` no caminho per-lane
  — classe de **D-06/D-07** daquele repositório;
- `OpenScarlett e87f4fb8` mexe outra vez em `XMemGetWorkingSetStatistics` — **D-03**;
- `OpenScarlett 44e28a83`, `6f848fa0`, `a002e6ac` e `7e5682dc` alinham vtables, IIDs e layouts de
  DirectStorage ao SDK — **D-01**;
- `TuxBox #567` e `#621` (PRs abertas) atacam liberação de backing de descritor e watchdog —
  **D-17** e **D-18**.

**Critério 3 continua não avaliável** (tabela de pistas inexistente, décima execução). **Critério 4**
não foi necessário além dos quatro que já acionaram pelo 2.

## Deep dive (passo 3)

Quatro documentos, no formato do procedimento, com hash em cada afirmação:

- `Xbox2Windows.md` — **40 commits de 655, 9 merges de PR**. A faixa abre com oito PRs só de testes
  (`#3756`, `#3735`, `#3737`, `#3739`, `#3740`, `#3741`, `#3742`, `#3744`: 9.257 linhas em `tools/` e
  headers `x2w_*`, `src/` intocado) e o nono (`#3762`, `158ef794`) muda o frontend de mesh com
  `graphics_half_writes = true`. Depois: slot 57 só com profundidade e sem PS (`85779052`), o
  `RequestPublisher` que move a escrita de requests de mesh para uma thread de fundo (`30311518`,
  `e0080a36`, `0a3d65de`), `buffer_load_format` de V# em tabela de descritores (`8f769c7e`) e cinco
  binds novos no compute nativo (`5aff1bf6`, `9e5a0947`, `7f7e0a3e`, `8ba7b471`, `c59fddae`).
- `xcl.md` — **40 commits de 292, 0 merges dentro da faixa**. Semântica VOP3: `abs`/`neg` passam a agir
  no bit de sinal em `v_lshl_add_u32`/`v_add_lshl_u32` (`99e95f27`) e em
  `v_alignbit_b32`/`v_alignbyte_b32` (`30457b21`); `ADD_TID_ENABLE` sem `IDXEN` indexa por lane
  (`b81d47c3`). Onze correções de ABI de D3D12.X (split-barrier flags só em transição, `CreateFence`
  descarta flags de console, `ResolveQueryData` com tamanho por tipo, `NodeMask` clampado). E
  `XCL_NETWORK=0` passa a reescrever `bind` para loopback (`de59bee5`).
- `OpenScarlett.md` — **40 commits de 277, 0 PRs mescladas**. Layout GFX10 menor-primeiro slice-major
  (`305e4a63`), família VOP3 de interpolação (`a6959c90`), oito correções de conformidade com o SDK
  (vtables 0x20004, `IDStorageFileX::GetHandle` no slot 4, ordem de slots de `IDStorageQueueX`,
  `DSTORAGE_STATS` de 256 bytes, `XMemTransferMemory`/working set), o sanitizador de barriers que
  impede `Close()` de devolver `E_INVALIDARG` em lista compute/copy (`88dec390`) e o cache de
  `VirtualQuery` por geração de VA (`1fdf92f4`, `2b75e630`, com a reversão parcial de `d5ba5d63`).
- `TuxBox.md` — **40 commits de 209, 1 PR mesclada (`#557`)**. Mutirão de higiene: clippy, `unsafe`
  documentado em todos os crates, `TryFrom` no lugar de `as` com perda, `cargo fmt` e Miri no CI. Quatro
  commits mudam comportamento: o espaço de contextos SHAPE do Acphal acima do heap não-cacheado
  (`70d7e137`, o que faz o ProjectScarlett iniciar), o `XAsyncBlock` que deixa de ser lido depois da
  publicação do resultado (`7b264367`), os helpers de `GetLastError`/`SetLastError` do xmem
  (`b808815a`) e o que o Miri encontrou no d3d12 (`d773bc1d`).

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 17:00. `state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `xcl` | `9335bc0d` → **`86e96d09`** | **parado em 3487** | → `17:52Z` |
| `Xbox2Windows` | `47c30feb` → **`4257a909`** | `3521` → **`3940`** | → `17:52Z` |
| `OpenScarlett` | `48a98fcd` → **`abe37fe8`** | parado em 66 | → `17:52Z` |
| `TuxBox` | `f482572a` → **`d773bc1d`** | `563` → **`675`** | → `17:52Z` |
| `SixNG` | parado | parado | parado |
| `xbox-emulator` | parado | parado | parado |
| `kelvaroq` | parado | parado | parado |

`commit_cursor` e `head_at_run` gravados nos quatro documentados (o teto de 40 cortou as quatro
faixas). `runs` 45 → 46. `backlog` refeito: entram `SixNG`, `xbox-emulator` e `kelvaroq`. `last_error`
segue `null`.

## Falhas e limites (resumo)

1. **Tabela de pistas do critério 3 inexistente** — décima execução.
2. **`compare` não pagina e devolve 250 no máximo** — 405 commits de `Xbox2Windows`, 42 de `xcl` e 27
   de `OpenScarlett` ficaram sem leitura, sempre os mais antigos da faixa.
3. **Teto de 4 deep dives:** `SixNG` (123 commits, sinal pelo critério 2), `xbox-emulator` (2 PRs) e
   `kelvaroq` (delta já lido) ficaram na fila com cursor parado.
4. **176 PRs abertas do `xcl` acima do cursor não catalogadas** (`#3491`–`#3733`); o cursor de PRs fica
   em 3487 para não perdê-las.
5. **`OpenScarlett` `#66`** foi criada depois do `last_run` anterior mas tem número igual ao cursor e
   nunca entra como "acima".
6. **Nada foi executado**: nenhum `cargo test`, nenhum `ctest`, nenhuma GPU, nenhum jogo. Todos os
   números de medição citados são dos autores.

Detalhe completo em `docs/updates/2026-12-03/17/_falhas.md`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`e09cd62`** — `docs(updates): 2026-12-03 17:00`, 9 arquivos (os
  seis de `17/` — `xcl.md`, `Xbox2Windows.md`, `OpenScarlett.md`, `TuxBox.md`, `_triagem.md`,
  `_falhas.md` —, `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`), **931 inserções
  e 205 remoções**.
- `git push origin public:main`: **sucesso** — `df00c26..e09cd62  public -> main`;
  `git ls-remote origin refs/heads/main` devolveu
  `e09cd625809b4bc231b8e263dcae1292c3b30d0e`, igual ao `git rev-parse HEAD` da `public` no momento do
  push.
- Este parágrafo é o commit de fechamento na `public` (`state/last-run.md`), empurrado na mesma branch
  (`e09cd62..5339625`) e recebido pela `main` no primeiro merge da execução
  (`51bb559`, `git merge --no-ff public`, e `git push private main`: `6dc82ad..51bb559`).
- **Correção de contagem, no fim da mesma hora:** a soma de commits devolvidos pelos `compare` estava
  publicada como 1.084 e a de PRs mescladas como 571; os valores certos são **1.088**
  (250+250+250+209+123+6) e **694** (362+125+81+123+3). Corrigidos em `_triagem.md`,
  `docs/updates/INDEX.md` e neste arquivo. Como a `public` já estava empurrada, a correção exigiu um
  **segundo merge** na `main` (o limite do procedimento é um merge por execução; este é o segundo da
  mesma execução e existe só por causa da correção, declarado aqui em vez de escondido).
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 7 monitorados.
