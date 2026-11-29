# Execução de 2026-11-29 15:00

## Data e hora

Coleta de `2026-11-29T15:19Z` a `15:22Z` (UTC real; 12:19–12:22 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/15/`. Estado lido: `baselined: true`, `runs: 33` (gravado como 34), **15 entradas**
em `repos` no início e no fim, nenhuma removida nem acrescentada.

Esta é a primeira execução depois da janela de `03:00` — **doze horas sem rodar**, e o atraso aparece em todos
os cursores: o `xcl` acumulou 70 commits na janela, o `NVIDIA` 539.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já gravada**,
inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido antes do delta.
**Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem HTTP 404
em `repos/` pela **décima sexta hora** — cursores parados, triagem NAO VERIFICADO. Nenhum `last_commit` nulo:
não houve baseline. Nenhum `compare` devolveu `diverged`.

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `trustno1-coder/VIctory-NVIDIA` | **1.435** (539 sem documento) | ≥50 (`#2532`–`#2636`) | **275** | SIM (crit. 2 e 4) | sim |
| `R0Y00/Xbox2Windows` | **280** (224 sem documento) | 11 (`#3401`–`#3464`) | **81** | SIM (crit. 2 e 4) | sim |
| `brcly/TuxBox` | **217** (121 sem documento) | 6 (`#441`–`#483`) | **38** | SIM (crit. 2 e 4) | sim |
| `ivall/xcl` | **126** (70 sem documento) | ≥50 (`#3332`–`#3422`) | **62** | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **57** | 0 | **57** | SIM (crit. 2) | não (teto) |
| `Marvisak/VIctory` | 0 (`identical`) | 41 (`#3788`–`#3845`) | 0 | SIM fraco (crit. 3) | não |
| `DexNom/VIctory` | 0 (`identical`) | 23 (`#202`–`#227`) | 0 | SIM fraco (crit. 3) | não |
| `fxceless/victory-fork` | 0 (`identical`) | 3 (`#1522`–`#1525`) | 0 | SIM fraco | não |
| `uiliannn/VItoriaBr` | 0 (`identical`) | 2 (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | não |
| `stellarr-studio/kelvaroq` | 4 (os mesmos de 03:00) | 0 | 2 (`#39`, `#40`) | NAO (só README) | não |
| `californiaAlmonds/OpenScarlett` | 0 (`identical`) | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 (`identical`) | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

**Critério 1 não acionou.** Os 262 hashes de `introduzido`/`corrigido` de `catalogo/defeitos.csv` foram
conferidos contra **1.061 hashes de commit** candidatos (`NVIDIA` 539, `Xbox2Windows` 224, `TuxBox` 121,
`xcl` 70, `SixNG` 57, `kelvaroq` 4) e contra os **456 `merge_commit_sha`** da janela (`NVIDIA` 275,
`Xbox2Windows` 81, `xcl` 62, `TuxBox` 38): **zero interseção**, inclusive por prefixo de 7 caracteres. O
catálogo não tem linha para `VIctory-NVIDIA`, então o critério é inaplicável ali por construção.

**Critério 2** acionou em cinco (`NVIDIA` 101 merges com termo e um `Revert` explícito na faixa; `TuxBox` 30
commits e 13 merges `fix/*`; `xcl` 28 commits e 26 merges; `Xbox2Windows` 6 merges `fix/*`; `SixNG` 5 merges
com sintoma no título). **Critério 3** continua não aplicável — a "tabela de pistas" segue inexistente em
`docs/automacao/ANALISE_HORARIA.md` — e pelas áreas do catálogo dá sinal fraco em `Marvisak`, `DexNom`,
`VItoriaBr` e `victory-fork`. **Critério 4** acionou em três: `NVIDIA` 1.435, `Xbox2Windows` 280, `TuxBox` 217.

## Documentos escritos (passo 3)

4 documentos em `docs/updates/2026-11-29/15/`: `VIctory-NVIDIA.md`, `Xbox2Windows.md`, `TuxBox.md`, `xcl.md`,
mais `_triagem.md` e este `_falhas.md`.

**160 commits descritos um a um** (40 por repositório, o teto), **456 linhas de PR mesclado** (`NVIDIA` 275,
`Xbox2Windows` 81, `xcl` 62, `TuxBox` 38) e **117 PRs abertos lidos por API** (`xcl` 50, `NVIDIA` 50,
`Xbox2Windows` 11, `TuxBox` 6). Janela de commits dos seis repositórios com delta: **2.119** à frente dos
cursores, dos quais **1.011 sem documento** com data posterior ao `last_run`.

Achados principais:

- **`VIctory-NVIDIA`: a hora é integração em massa, e dois consertos têm sintoma.** Os 40 commits são merges de
  ramo `pr/N` em `wave-1`…`wave-6`, todos em 143 segundos, e os 275 PRs entraram em **sete segundos**
  (`08:16:53Z`–`08:17:00Z`). `092ec054` (`pr/1444`) mostra por que a geração de quadros ficou desligada no jogo
  inteiro: no mundo aberto o título chama o player Bink **cerca de uma vez por present** (194 sinais em cinco
  segundos, dois filmes abertos, RTX 5080), cada chamada renova o *lease* e o portão de filme nunca abria — o
  switch `VICTORY_MOVIE_GATE=1`, desligado por padrão, restaura o comportamento antigo. `fb0a48b6` (`pr/1441`)
  mede o outro: cada lista guardava para sempre os buffers de *scratch* dos lotes de *clamp* — **12.719
  buffers, 3,2 GB pelo sistema, em oito minutos numa placa de 16 GB** — e agora um pool comum de 512 buffers
  serve todas. No resto: `0ba6bf2f` (`pr/704`) troca a varredura linear de `Vec<bool>` por um alocador de slots
  de descritor em bitmap de dois níveis (1.028 linhas), `a700ae12` (`pr/1418`) cria fila e lista de cópia
  dedicadas com `Handoff`, `3bca1000` (`pr/1762`) acende o espelho somando luz ambiente × cor do texel quando
  os raios do título não existem, e `a83daead`/`c7ad22ab` atacam compilação (retry de kernels *write-only* e
  varredura de fila paga por promoções).
- **`Xbox2Windows`: compute direto e uma correção de lane.** VCC/EXEC passam a valer como fonte e destino nos
  opcodes escalares de 64 bits — bitscan (`414874b6`), shift (`b1fca1f0`), comparações (`d21e2f93`), bitset
  (`9efc1be6`), `brev`/`bfe` (`b6431bf5`), `quadmask` (`d578e06d`) e `wrexec` (`d4d353d2`) —, cada um com
  teste de hardware próprio. As recusas de token de view de entrada e de saída ganham **uma sentença por
  motivo**, com tabela sem device e `--mutate` por guarda (`7098258e`). O conserto com sintoma é `a9101ed7`:
  em onda 64 convidada que roda em metades, `v_readfirstlane_b32` com `EXEC` vazio devolvia **lane 32** (a
  primeira ativa da metade alta) em vez de lane 0. E `7aa09ec0` conserta uma leitura de **16 dos 32 bytes** de
  um descritor de conteúdo, que fazia todo CBV ser recusado como "zero records".
- **`TuxBox`: o tradutor fecha lacunas e o repositório mede.** `docs/INSTRUCTIONS.md` cai de **209 para 44 e
  depois para 29 encodings sem tradução** entre `98234446` e `cdc86243`, com DS/LDS 32/64, MIMG e MUBUF D16,
  MTBUF, FP64 por software (`cfc01d11`, 684 linhas novas) e o Tier 1 de controle de fluxo. O próprio
  repositório registra as medições: 3.503.296 comparações de CLAMP/OMOD sem divergência (`33b45265`), 16
  instruções aproximadas × 1.024 MODE com 109.051.904 lanes de varredura (`e4066f6c`), 119 gates verdes em
  duas máquinas (`6073aae4`). Na publicação de textura: `91548e62` fecha a janela em que uma thread lia um
  slot de descritor sendo escrito, `984a53a6` grava nas páginas XMem com store em vez de `WriteProcessMemory`,
  `962a1cee` compartilha um buffer de readback por fila e `91e6f381` faz a atualização no lugar reservar só o
  que a estrutura já ocupa (antes liberava o vizinho empacotado e a cena perdia instâncias).
- **`xcl`: 62 merges em três lotes e o fechamento de recusas do DXIL direto.** Máscaras por lane (`676f28cb`,
  `ce7aba5d`, `88c7c438`, `24130608`, `2dc63f19`), reload de SGPR por máscara `u128` (`0296bed6`), SDWA no
  `reload::changes` (`65d33cdc`), arredondamento dirigido (`805f9100`), `v_pk_*_i16` com seleção mascarada
  porque os drivers NVIDIA **descartam o `& 0xFFFF`** (`a936ab42`). Quatro consertos de runtime:
  `94134c73` preserva os argumentos de raiz ao reenviar a mesma root signature, `7e242379` faz o PSO base
  guardar cópia própria dos shaders (a derivação falhava com "the shaders of base pipeline ... are gone"
  depois que o título liberava o bytecode), `5f3e7250` tira `PAGE_NOCACHE`/`PAGE_WRITECOMBINE` da memória do
  título no PC e `37daab76` impede o watchdog de espera de GPU de perder o *wake*.

## Falhas e desvios

- **Dois repositórios inacessíveis (404, décima sexta hora).** Não avançaram cursor, não foram documentados,
  não saíram de `repos`.
- **Doze horas sem execução** entre `03:00` e `15:00`; o atraso dos cursores é consequência disso, não de
  falha desta hora.
- **`xcl` com 449 commits antigos sem documento** (2026-11-23 a 2026-11-28): a dívida registrada às `03:00`
  segue intacta, porque o cursor não é ancestral dela e esta hora filtrou por data.
- **Filas que crescem:** `NVIDIA` com 499 da janela sem documento (e 1.435 à frente), `Xbox2Windows` com 184
  mais 30 posições que o `compare` não devolve, `TuxBox` com 81 e `xcl` com 30.
- **`SixNG` ficou fora do teto** com 57 commits e 57 merges — a menor das cinco filas com sinal de conserto.
- **A "tabela de pistas" continua inexistente**; o critério 3 foi aplicado pelas áreas do catálogo.
- **Coleta de PR mesclado pela API REST**, não por `gh pr list --state merged --search`, ao contrário do texto
  da tarefa: é o que o estado manda desde 16:00 de 28/11 e o que a medição de 2026-11-26 justificou (26 merges
  perdidos numa hora com o filtro por busca).
- **Nenhum subagente disponível** neste ambiente; os quatro repositórios foram processados em sequência.
- **Rate limit:** nenhum 403 (5.000 → 4.612 de 5.000 no fim da execução); nenhum retry em laço.
- **Escrita:** somente em `G:\gta6-port-knowledge`. Os 15 monitorados foram só leitura de API.

## Estado gravado

`runs: 34`, `updated: 2026-11-29T15:33:10Z`, `last_error` com os dois 404 (décima sexta hora), **15 entradas**
em `repos`. Cursores que avançaram:

| Repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `trustno1-coder/VIctory-NVIDIA` | `0b8b6a19` → **`c7ad22ab`** (`commit_cursor` = `c7ad22ab`, `head_at_run` = `829188e9`) | 1923 → **2636** | 2026-11-29T02:13:36Z → **08:17:00Z** |
| `R0Y00/Xbox2Windows` | `8ecd30fe` → **`938fa72a`** (`commit_cursor` = `938fa72a`, `head_at_run` = `5de0b114`) | 3397 → **3464** | 2026-11-28T19:54:16Z → **2026-11-29T14:39:24Z** |
| `brcly/TuxBox` | `e1e21c1a` → **`f2524d16`** (`commit_cursor` = `f2524d16`, `head_at_run` = `ec1254ff`) | 436 → **483** | 2026-11-29T01:45:02Z → **15:13:36Z** |
| `ivall/xcl` | `fa204595` → **`0ecec4dc`** (`commit_cursor` = `0ecec4dc`, `head_at_run` = `24d21a41`) | 3270 → **3422** | 2026-11-29T00:16:18Z → **15:04:19Z** |
| `holdmysocks/SixNG` | `41816ab5` (parado; 57 na fila) | 566 (parado) | 2026-11-29T02:43:28Z (parado) |
| `Marvisak/VIctory` | `63bcca43` (parado) | 3787 (parado) | 2026-11-27T13:20:45Z |
| `DexNom/VIctory` | `4ad86927` (parado) | 201 (parado) | 2026-11-26T04:15:00Z |
| `uiliannn/VItoriaBr` | `15779f81` (parado) | 134 (parado) | 2026-11-27T13:05:00Z |
| `fxceless/victory-fork` | `368967f8` (parado) | 1519 (parado) | 2026-11-28T01:48:22Z |
| `stellarr-studio/kelvaroq` | `92606ea7` (parado; 4 commits de README na fila) | `null` | 2026-11-27T16:52:39Z |
| `californiaAlmonds/OpenScarlett` | `48a98fcd` (parado) | 66 | 2026-11-27T13:05:00Z |
| `omonkeyz/xbox-emulator` | `a618736d` (parado) | 395 | 2026-11-26T04:15:00Z |
| `walkthestars/GTA6-Asset-Info` | `bad5bc21` (parado) | 0 | 2026-11-27T13:05:00Z |

`backlog` com 12 entradas (as quatro documentadas mantêm fila e foram para o topo, na ordem da fila medida) e
`pendencia` nos quatro repositórios com fila.

## Push

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`05fc46e`** — `docs(updates): 2026-11-29 15:00` (9 arquivos: os 6 da pasta
  da hora — `VIctory-NVIDIA.md`, `Xbox2Windows.md`, `TuxBox.md`, `xcl.md`, `_triagem.md`, `_falhas.md` — mais
  `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`), 1.301 inserções e 174 remoções.
- `git push origin public:main`: **sucesso** — `dc13eb2..05fc46e  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `05fc46e61130e33bd1c2833dc4762faba82fde05`.
- `git switch main` + `git merge --no-ff public`: **sem conflito** nesta execução. Merge **`e140d87`** —
  `merge updates 2026-11-29 15:00`. Conferido depois: `state/watch.json` com **15** entradas em `repos` e
  `runs: 34`, e a linha `| 2026-11-29 | 15:00 |` presente no `INDEX.md` (linha 21).
- `git push private main`: **sucesso** — `75ffd60..e140d87  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `e140d87af9984b8f0d89c236fd6a77dfdb0a3abb`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O push aconteceu com o estado já avançado, como o procedimento exige: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na
  execução, a `main` o recebe por cherry-pick, como nos ciclos anteriores.

## Conferência final

- `docs/updates/2026-11-29/15/` tem os 6 arquivos previstos, e nenhum documento de outra hora foi tocado.
- Nenhum hash inventado: os 160 das tabelas de commit e os 456 `merge_commit_sha` vieram de `gh api`, e os
  quatro **NAO VERIFICADO** (`ffdcd331` e `66fbf262` sem diff na API; `3b5679f7` e `594b2626`, merges de branch
  com conteúdo idêntico a um commit já descrito) estão marcados como tal dentro dos documentos.
- Contagens conferidas por script depois da escrita: 40 commits por documento (4 × 40 = 160), 275 + 81 + 62 +
  38 = 456 linhas de PR mesclado, 15 entradas em `repos`, `runs` de 33 para 34.
