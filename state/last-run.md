# Execução de 2026-12-04 23:00

## Data e hora

Coleta de `2026-12-04T23:47Z` a `2026-12-04T23:56Z` (UTC real, conferido no header `Date` do GitHub;
o relógio local está em UTC-3 e `Get-Date` com `Z` literal mente). Diretório de documentos:
`docs/updates/2026-12-04/23/`. Estado lido: `baselined: true`, `runs: 47`, **7 entradas** em `repos`.

**Intervalo de 32 horas.** A execução anterior fechou às `15:30Z` de 2026-12-03; o estado não mudou
até esta coleta (`updated` ainda `2026-12-03T15:30:00Z`). A rotina horária não rodou no intervalo —
não houve coleta perdida por falha, houve ausência de execução. O bloqueio DMCA descrito abaixo caiu
dentro desse intervalo, cerca de três horas depois do fim da última coleta.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 7:

- **dois responderam**: `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main`, ambos
  iguais ao gravado — nada a corrigir antes de calcular o delta;
- **cinco responderam HTTP 451** com `"reason":"dmca"`: `ivall/xcl`, `R0Y00/Xbox2Windows`,
  `californiaAlmonds/OpenScarlett`, `brcly/TuxBox` e `stellarr-studio/kelvaroq`. Nesses, branch,
  head, commits e PRs ficam **NAO VERIFICADO**, não zero.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` (só há dois
comparáveis). Nenhum 403 de rate limit (`rate_limit` com 5.000 restantes no início).

**Redução de 7 para 2 entradas em `repos` — declarada, não acidental.** A regra manda abortar a
escrita se a contagem cair, com a exceção de repositório removido do GitHub, que sai de `repos` e
entra em `gone` com `status_http`, `reason` e data. Os cinco têm os três campos, o aviso DMCA e o
cursor em que pararam; a redução é legítima pela exceção. Detalhe em
`docs/updates/2026-12-04/23/takedown-dmca.md`.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-04/23/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **138** (`372403f6`→`8f8114d4`) | 0 (maior visto `#819`) | **138** desde `2026-11-29T23:18Z` | **SIM** (crit. 2) | sim |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 2 (`#397`, `#398`) | 0 | SIM fraco | fila |
| `ivall/xcl` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `brcly/TuxBox` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO (451) | NAO VERIFICADO | NAO VERIFICADO | — | fora (gone) |

Soma de `ahead_by` mensurável: **138 commits**, todos devolvidos pelo `compare` (sem corte de 250).
Merges na janela real: **138 em `SixNG`**, 0 em `xbox-emulator`.

**Critério 1 não acionou por hash.** Os 138 hashes de commit e os 40 `merge_commit_sha` contra os 366
tokens de `catalogo/defeitos.csv`, inclusive por prefixo de 7 nos dois sentidos: zero interseção.
**Critério 2 acionou pelo diff** em quatro correções do `SixNG` (`f19fd70f`, `1e1de31e`, `44cb02e0`,
`0d2cfad9`). **Critério 3 continua não avaliável** (tabela de pistas inexistente, décima segunda
execução). **Critério 4 não acionou**: maior atraso 138, abaixo de 200.

## Deep dive (passo 3)

Um documento, no formato do procedimento, com hash em cada afirmação:

- `SixNG.md` — **40 commits de 138**, de `2976b382` a `dca17106` (2026-11-30T03:54Z a 16:37Z). O
  lote é a noite de 30/11 do repositório: frame generation 2× em WGSL puro (`f27f3e48`, +974 linhas,
  motion vectors de câmera em `Rg16Float` a partir do depth reversed-Z), o rádio do schema 86
  (`31dc0129`), os heightmaps PAMH dual-plane de `144×164` e 1.476 tiles de 512 m (`d487868a`), o MLO
  com portais e reflexion probes (`78c6bcf4`), os 41 shaders de veículo (`efc2a447`), a física XPBD
  de cabelo (`bd1b43ad`, +1.849), as placas e o vidro Beer-Lambert (`bcb40fcd`), cover points
  (`cf698f5e`), pavimento (`0e9667f9`), schedules de NPC (`eeafa354`), occluders (`c9e0661d`),
  cenários (`145b4bc3`), PSO1 big-endian (`a7410ce1`) e quatro correções de mecanismo.

**As quatro correções, pelo diff:** `f19fd70f` lê o root do `LRSC` no `+0x10` do header copiado em
vez de assumir o bloco 1; `1e1de31e` grava `alpha = 1 - t_max` no vidro de duas fontes, mistura a
camada de desembaçador `1ab4ab97` sob o bit 512 e limpa o `COLOR_0` da placa; `44cb02e0` tira o
`0x4d` da lista de tipos de 8 bytes e o trata como hash de 4; `0d2cfad9` lê entradas de 6 bytes
`(src, weight, dst)` no passe aditivo do opcode `0x86` do RIG0 e escreve `dst` mesmo com peso zero.

**Cruzamento com o catálogo:** nenhum hash; **D-02** (TOC do RPF9 nunca lido) acionou por mecanismo
em `51c49c33`, que passa a ler o `COL_FILE_ID` do TOC para nomear os `.bk2` — só para vídeos, não
para o decodificador em geral.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 23:00. `state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `372403f6` → **`dca17106`** | `647` → **`819`** | `2026-11-29T23:18Z` → **`2026-11-30T16:37:55Z`** |
| `xbox-emulator` | parado | `395` | parado |

`last_run` do `SixNG` avançou **até o `mergedAt` de `#690`**, o último merge documentado, e não até a
hora da execução: as 98 PRs seguintes (`#691`–`#819`) ainda não foram documentadas e precisam
aparecer na janela do próximo ciclo. `runs` 47 → **48**. `backlog` = `["omonkeyz/xbox-emulator"]`.
`last_error` segue `null`.

`gone` passou de 8 para **13** entradas, com os cinco novos guardando `status_http: 451`,
`dmca_notice`, `blocked_at`, `last_commit`, `commit_cursor`, `head_at_run`, `last_run` e a fila que
ficou pendente.

## Falhas e limites (resumo)

1. **Segunda leva DMCA**: cinco dos sete ativos bloqueados em 2026-12-03 entre `18:05:30Z` e
   `18:08:13Z`, com mais de 3 mil repositórios na rede bloqueada somando os oito avisos.
2. **946 commits da fila inacessíveis** (xcl 302, Xbox2Windows 299, OpenScarlett 170, TuxBox 169,
   kelvaroq 6), sem clone local dos cinco.
3. **32 h sem execução da rotina** entre `15:30Z` de 12-03 e `23:47Z` de 12-04.
4. **98 dos 138 commits do `SixNG` ficaram pendentes** pelo teto de 40.
5. **Tabela de pistas inexistente** — critério 3 não avaliável pela décima segunda vez.
6. **`xbox-emulator` na fila**: `identical`, 2 PRs abertas sem enquadramento no critério 3.
7. **Nada foi executado**: nenhum `cargo build`, `cargo test`, GUI ou asset do jogo.

Detalhe em `docs/updates/2026-12-04/23/_falhas.md`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`0dacefb`** — `docs(updates): 2026-12-04 23:00`, 6 arquivos (os
  quatro de `23/` — `SixNG.md`, `takedown-dmca.md`, `_triagem.md`, `_falhas.md` —, `INDEX.md` e
  `state/watch.json`), 466 inserções e 66 remoções.
- `git push origin public:main`: **sucesso** — `899df62..0dacefb  public -> main`; `origin/main` =
  `0dacefb`.
- Este parágrafo é o commit de fechamento na `public` (`state/last-run.md`), empurrado na mesma branch
  e recebido pela `main` no **merge único** da execução (`git switch main && git merge --no-ff public`,
  depois `git push private main`).
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
