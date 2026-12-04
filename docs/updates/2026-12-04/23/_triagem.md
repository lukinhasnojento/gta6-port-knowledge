# Triagem — 2026-12-04 23:00 (UTC)

Coleta de `2026-12-04T23:47Z` a `2026-12-04T23:56Z`, hora conferida no header `Date` do GitHub.
Estado lido com **7 entradas** em `repos` e 8 em `gone`, `runs: 47`.

**Cinco dos sete ativos responderam HTTP 451.** A Take-Two publicou uma segunda leva de avisos DMCA em
2026-12-03, entre `18:05:30Z` e `18:08:13Z`, cerca de três horas depois do fim da coleta anterior
(`15:30Z`), e o GitHub bloqueou a rede de forks inteira de cada repositório nomeado. `ivall/xcl`,
`R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`, `brcly/TuxBox` e `stellarr-studio/kelvaroq`
não podem mais ser lidos por API: branch, head, commits e PRs ficam **NAO VERIFICADO**. Detalhe e
avisos em [`takedown-dmca.md`](takedown-dmca.md).

Dos dois que restam, `holdmysocks/SixNG` andou 138 commits em cinco dias e `omonkeyz/xbox-emulator`
não andou nenhum.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **138** (`372403f6`→`8f8114d4`, `ahead`, `behind_by=0`) | 0 (cursor `#647`; maior número visto `#819`) | **138** desde `2026-11-29T23:18Z` (uma por commit, squash) | **SIM** — crit. 2 pelo diff (`f19fd70f`, `1e1de31e`, `44cb02e0`, `0d2cfad9`) e 138 commits | **1** (deep dive) |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | **2** (`#397`, `#398`, ambas de `2026-12-03T00:55Z`) | 0 | SIM fraco — as duas mapeiam IIDs do GDK 2504; crit. 3 não avaliável | 2 (fila) |
| `ivall/xcl` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `brcly/TuxBox` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO (451) | NAO VERIFICADO (451) | NAO VERIFICADO (451) | — | fora (gone) |

Soma de `ahead_by` mensurável: **138 commits**, e a API devolveu os 138 (o `compare` não cortou em 250
nesta única faixa). Merges dentro da janela de `last_run`: **138 em `SixNG`, 0 em `xbox-emulator`**.

## Sanidade do estado (passo 1)

- `gh api repos/<o>/<r> --jq .default_branch` respondeu em **dois**: `master` em `SixNG` e `main` em
  `xbox-emulator`, ambos iguais ao gravado. Nada a corrigir.
- Nos cinco bloqueados a mesma chamada devolveu **HTTP 451** com `"reason":"dmca"`; a branch default
  gravada não pôde ser reconferida.
- Nenhum `last_commit` nulo: **não houve baseline** nesta execução.
- Nenhum `compare` devolveu `diverged` (só há dois comparáveis).
- Nenhum 403 de rate limit (`rate_limit`: 5.000 restantes, 0 usados).
- **Redução de 7 para 2 entradas em `repos`**: legítima e declarada. A regra manda abortar a escrita se
  a contagem cair, exceto quando o repositório sai do GitHub e entra em `gone` com `status_http`,
  `reason` e data. Os cinco têm os três campos e o aviso DMCA correspondente; as entradas foram
  preservadas em `gone` com o cursor em que pararam.

## Sinais que decidiram o deep dive

**Critério 1 (hash do catálogo): não acionou.** Os 138 hashes de commit de `SixNG` foram conferidos
contra os 366 tokens de `introduzido`/`corrigido` de `catalogo/defeitos.csv` (prefixo nos dois
sentidos): zero interseção.

**Critério 2 (correção/regressão/reversão), pelo diff — `SixNG`:**

- `f19fd70f` — o `LRSC` do PSO passa a ler o índice de bloco raiz no offset `+0x10` do header copiado
  em vez de assumir o bloco 1; antes o root era adivinhado e o parser podia começar no bloco errado.
- `1e1de31e` — o alfa do vidro de duas fontes vira `1 - max(glass_t)`, a camada de desembaçador
  (`1ab4ab97`) passa a ser misturada em `t_wear` sob o bit 512, e a placa de licença perde o tint
  `COLOR_0` (bit 8) que a deixava cinza-escura.
- `44cb02e0` — o tipo `0x4d` do `meta7a` deixa de ser lido como `u64` (8 bytes) e passa a hash de
  4 bytes; era o que desalinhava todo campo seguinte nos PSOs que o usam.
- `0d2cfad9` — o passe aditivo do opcode `0x86` do RIG0 passa a honrar o registrador de destino:
  entradas de 6 bytes `(src, weight, dst)`, e `dst` recebe `src` mesmo com peso zero.

**Critério 3 continua não avaliável** (tabela de pistas inexistente; `docs/automacao/` só tem
`ANALISE_HORARIA.md` — décima segunda execução). **Critério 4** não acionou: o maior atraso é 138,
abaixo de 200.

`omonkeyz/xbox-emulator` fica na fila: sem commits, e as duas PRs abertas não podem ser enquadradas no
critério 3. O cursor dele não avança.
