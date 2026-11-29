# Execução de 2026-11-29 03:00

## Data e hora

Coleta de `2026-11-29T03:05Z` a `03:16Z` (UTC real; 00:05–00:16 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/03/`. Estado lido: `baselined: true`, `runs: 32` (gravado como 33), **15 entradas**
em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já gravada**,
inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido antes do delta.
**Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem
HTTP 404 em `repos/` pela **décima quinta hora** — cursores parados, triagem NAO VERIFICADO. Nenhum
`last_commit` nulo: não houve baseline. Nenhum `compare` devolveu `diverged`.

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `ivall/xcl` | **836** (só 25 sem documento) | ≥50 (`#3210`–`#3270`) | 10 | SIM (crit. 2 e 4) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **404** (145 sem documento na janela) | ≥50 (`#1831`–`#1923`) | **36** | SIM (crit. 2 e 4) | sim |
| `brcly/TuxBox` | **93** | 2 (`#413`, `#436`) | **26** | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **9** | 0 | **9** | SIM (crit. 2: reversão) | sim |
| `R0Y00/Xbox2Windows` | 7 | 30 (`#3398`–`#3431`) | 4 | SIM fraco (crit. 2) | não (teto) |
| `DexNom/VIctory` | 0 | 9 (`#202`–`#212`) | 0 | SIM fraco (crit. 3) | não |
| `Marvisak/VIctory` | 0 | 18 (`#3788`–`#3815`) | 0 | SIM fraco (crit. 3) | não |
| `uiliannn/VItoriaBr` | 0 | 2 (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | não |
| `fxceless/victory-fork` | 0 | 2 (`#1522`, `#1523`) | 0 | SIM fraco (crit. 2) | não |
| `stellarr-studio/kelvaroq` | 4 | 0 | 2 | NAO (só README) | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

**Critério 1 não acionou.** Os 262 hashes de `introduzido`/`corrigido` de `catalogo/defeitos.csv` foram
conferidos contra **613 hashes de commit** lidos (as janelas de `xcl` 250, `NVIDIA` 250, `TuxBox` 93,
`SixNG` 9, `Xbox2Windows` 7, `kelvaroq` 4) mais os 36 `merge_commit_sha` do `NVIDIA` e os 10 do `xcl` fora da
janela de 250: **zero interseção**, inclusive por prefixo de 7 caracteres. O catálogo não tem entrada para
`VIctory-NVIDIA`, então o critério é inaplicável ali por construção.

**Critério 2** acionou em `TuxBox` (19 commits com termo de conserto e 26 merges de `fix/*`), `xcl` (5 merges
de conserto), `NVIDIA` (`1f6fa783` impede que carga volátil saia do laço, `1788f111`/`c9c53541` são consertos
declarados) e `SixNG` (`41816ab5` reverte `#565`). **Critério 3** não é aplicável — a "tabela de pistas"
continua inexistente — e pelas áreas do catálogo ele dá sinal fraco em `Marvisak`, `DexNom`, `VItoriaBr` e
`victory-fork`. **Critério 4** só em `xcl` (836) e `NVIDIA` (404).

## Documentos escritos (passo 3)

4 documentos em `docs/updates/2026-11-29/03/`: `xcl.md`, `VIctory-NVIDIA.md`, `TuxBox.md`, `SixNG.md`, mais
`_triagem.md` e este `_falhas.md`.

**114 commits descritos um a um** (`NVIDIA` 40 de 145 sem documento na janela, `TuxBox` 40 de 93, `xcl` 25 de
25 da hora, `SixNG` 9 de 9), **83 linhas de PR mesclado** (`NVIDIA` 36, `TuxBox` 26, `xcl` 10, `SixNG` 9)
e **102 PRs abertos lidos com corpo** (`xcl` 50, `NVIDIA` 50, `TuxBox` 2). Janela de commits dos cinco
repositórios com delta: **949** (`xcl` 836, `TuxBox` 93, `SixNG` 9, `Xbox2Windows` 7, `kelvaroq` 4).

Achados principais:

- **`xcl`: a hora é automação de triagem, com dois consertos de runtime.** `scripts/triage_pr.py` (723
  linhas) mais `auto-triage.yml` e `testing-feed.yml` publicam um `queue.json` de PRs testáveis e aplicam
  rótulos por API sem fazer checkout do código do PR; `#2436` (`cd1c1d8d`, `7d96cad2`) cria um pool de 512
  texturas reservadas amostradas já liberadas, indexado por `(desc, state)`, e recicla o `ID3D12Resource`
  em vez de chamar `CreateReservedResource` + `GetResourceTiling` a cada colocação — textura que recebeu
  `SetPrivateData`/`SetName` fica fora do pool; `#3244` (`6d0c83bc`, `b10cc4c6`) mascara
  `FORCE_MEMORY_BASED_ABI`/`RAYTRACING` (`0x0100_0000`) e `FORCE_COMPUTE_2_SPILL_AREA` (`0x0200_0000`) do
  blob antes do `CreateRootSignature` do PC e localiza o payload `RTS0`; `#3243` (`ab375836`, `56dccf7b`)
  faz `XCL_DIRECT_DXIL` não definido significar `all`, com fallback por estágio.
- **`xcl`: uma dívida antiga descoberta.** O `compare` devolve 836 posições, mas 811 já estavam
  documentadas; a listagem paginada do ramo (900 commits) mostra **449 commits de `2026-11-23T18:55Z` a
  `2026-11-28T19:48Z`** que não estão em `docs/updates` nem em `docs/analises`. Chegaram por merges laterais
  e o cursor não é ancestral deles. Não foram documentados nesta hora; ficaram no estado.
- **`VIctory-NVIDIA`: 36 PRs em dois lotes.** 31 entre `00:24:47Z` e `00:24:48Z` e 5 entre `02:13:35Z` e
  `02:13:36Z`. O conteúdo: `a410fd0f` faz o tradutor marcar no UAV de raiz `SLOT_SAMPLED` (251) cada slot de
  textura lido do heap (2^22 slots), e `f3b7e624` só então permite que a evicção solte textura por índice que
  nenhum shader marcou; `c9c53541` baixa o limiar de retenção de alvos de 1.536 MB para `(most/4).min(1 GiB)`
  e conserta `slots_showing()` (era `tabled_lately()`, prendia textura de tabela por 240 frames);
  `906f6565`/`bfb37497` fazem a janela de 4 MiB de uma view sem comprimento cobrir o alcance (lia 2 MiB além)
  e toda pergunta da célula nomear a janela longa única; `0938dd9b` implementa `OMSetSampleMaskX` (slot 142)
  com shader de pixel gêmeo e `USER_PIXEL_MASK = 0x108`, porque os dois níveis de LOD desenhados com máscaras
  2×2 complementares pintavam todos os pixels; `6ba7fa82` traz `alias_rt.rs` (490 linhas) para aliasing de
  página física; `3826f89f` troca o anel de 256 SRVs por um heap por twin, porque o anel dava a volta dentro
  de uma textura em array de 257 camadas.
- **`TuxBox`: 93 commits e 26 merges, a maior hora do repositório no acervo.** A frente `xshader` fecha
  recusas: `f4fb2dfa` baixa caminhadas BVH64 inline para ray query nativa (pilha de nós em shared memory,
  desvio de nó de instância), `46a792d7` traduz as caminhadas da ProjectScarlett (**51 de 64** programas nas
  raízes gravadas, 4 nas de stride), `b6138753` monta interpolantes de pixel pela tabela de parâmetros de
  hardware (o compilador de console empacota elementos meia-precisão, não registradores), `fbea6519` fecha
  carga estruturada/tipada/imagem fora do EXEC. Em infraestrutura, `bd7ee9dc` faz `ApuFree` devolver bloco a
  uma free list first-fit com coalescência e `ApuHeapGetState` preencher os 20 bytes, e `323f4c3b` acerta o
  layout GDKX 2026.10 (registro de 32 bytes em `XPackageGetInstallationProgress`, `XGameAccessibility`, três
  HRESULTs). `4bf4a285` conserta o OFFSET do `ENC_SMEM`: 21 bits **com sinal**, e o decodificador lia −4 como
  ~2 MiB.
- **`SixNG`: nove commits, nove merges, e um recurso que não existe no `main`.** `#557` move o bake de tecido
  (444 linhas) da GUI para o core e acrescenta preset de vestuário e cor plana sRGB ao `ExportOptions`;
  `#558`/`#561`/`#563` colocam tatuagens pela malha de projeção nomeada pelo registro (cabeça no set 0, tronco
  e pernas no set 1; `OUTSIDE` desce de −10,0 para −4,5 por causa das solas em u −4,9); `#565` entrou com o
  leitor de scripts compilados (recurso `0x59`, 490 linhas, com README afirmando 746 scripts e 32,7 M
  instruções) e `#566` **reverteu tudo quinze minutos depois**.

## Falhas e desvios

- **Dois repositórios inacessíveis (404, décima quinta hora).** Não avançaram cursor, não foram
  documentados, não saíram de `repos`.
- **`xcl` com 449 commits antigos sem documento** (2026-11-23 a 2026-11-28), descobertos nesta execução;
  não cabem no teto e não são a janela da hora.
- **Filas que crescem:** `NVIDIA` com 404 à frente (259 sem documento depois desta hora) e `TuxBox` com 53
  (metade deles commits de merge).
- **`Xbox2Windows` ficou fora do teto de 4** com 7 commits, 4 merges e 30 PRs abertos; cursor parado.
- **A "tabela de pistas" continua inexistente** em `docs/automacao/ANALISE_HORARIA.md` (só a menção da linha
  233); o critério 3 foi aplicado pelas áreas do catálogo.
- **26 commits de merge do `TuxBox` não lidos** (posições 41–93 da faixa) e **quatro PRs do `NVIDIA` sem
  conteúdo lido** (`#430`, `#432`, `#434`, `#435`); as linhas dessas tabelas dizem o que o PR declara, não o
  que o diff faz.
- **Nenhum subagente disponível** neste ambiente; os quatro repositórios foram processados em sequência.
- **Rate limit:** nenhum 403 (4.999 → 4.180 de 5.000); nenhum retry em laço.
- **Escrita:** somente em `G:\gta6-port-knowledge`. Os 15 monitorados foram só leitura de API.

## Estado gravado

`runs: 33`, `updated: 2026-11-29T03:16:54Z`, `last_error` com os dois 404 (décima quinta hora), **15
entradas** em `repos`. Cursores que avançaram:

| Repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `ivall/xcl` | `f0409021` → **`fa204595`** (`commit_cursor` = `fa204595`, `head_at_run` = `fa204595`) | 3208 → **3270** | 2026-11-28T19:48:23Z → **2026-11-29T00:16:18Z** |
| `trustno1-coder/VIctory-NVIDIA` | `ca983549` → **`0b8b6a19`** (`commit_cursor` = `0b8b6a19`, `head_at_run` = `568c5e5d`) | 1444 → **1923** | 2026-11-28T19:39:39Z → **2026-11-29T02:13:36Z** |
| `brcly/TuxBox` | `b8355fa2` → **`e1e21c1a`** (`commit_cursor` = `e1e21c1a`, `head_at_run` = `28717263`) | 407 → **436** | 2026-11-28T17:12:17Z → **2026-11-29T01:45:02Z** |
| `holdmysocks/SixNG` | `cff3f31b` → **`41816ab5`** (fila zerada) | 541 → **566** | 2026-11-28T17:41:36Z → **2026-11-29T02:43:28Z** |
| `R0Y00/Xbox2Windows` | `8ecd30fe` (parado) | 3397 (parado) | 2026-11-28T19:54:16Z (parado) |
| `DexNom/VIctory` | `4ad86927` (parado) | 201 (parado) | 2026-11-26T04:15:00Z |
| `Marvisak/VIctory` | `63bcca43` (parado) | 3787 (parado) | 2026-11-27T13:20:45Z |
| `uiliannn/VItoriaBr` | `15779f81` (parado) | 134 (parado) | 2026-11-27T13:05:00Z |
| `fxceless/victory-fork` | `368967f8` (parado) | 1519 (parado) | 2026-11-28T01:48:22Z |
| `stellarr-studio/kelvaroq` | `92606ea7` (parado; 4 commits de README na fila) | `null` | 2026-11-27T16:52:39Z |
| `californiaAlmonds/OpenScarlett` | `48a98fcd` (parado) | 66 | 2026-11-27T13:05:00Z |
| `omonkeyz/xbox-emulator` | `a618736d` (parado) | 395 | 2026-11-26T04:15:00Z |
| `walkthestars/GTA6-Asset-Info` | `bad5bc21` (parado) | 0 | 2026-11-27T13:05:00Z |

`backlog` com 11 entradas, incluindo pela primeira vez `stellarr-studio/kelvaroq` (4 commits de README medidos
e não documentados), e `pendencia` nos três repositórios com fila: `xcl` (449 antigos), `NVIDIA` (259) e
`TuxBox` (53).

## Push

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`31f2beb`** — `docs(updates): 2026-11-29 03:00` (9 arquivos: os 6 da
  pasta da hora — `xcl.md`, `VIctory-NVIDIA.md`, `TuxBox.md`, `SixNG.md`, `_triagem.md`, `_falhas.md` — mais
  `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`).
- `git push origin public:main`: **sucesso** — `3b6381c..31f2beb  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `31f2beb41eba2e87569f358a6c6b4157e13ccc83`.
- `git switch main` + `git merge --no-ff public`: **um conflito**, em `state/last-run.md` (a `main` carregava
  a versão de fechamento de 20:00 por cherry-pick). Resolvido tomando o arquivo da `public`, que é a fonte da
  rotina. Merge **`8a91bac`** — `merge updates 2026-11-29 03:00`. Conferido depois: `state/watch.json` com
  **15** entradas em `repos` e `runs: 33`, e a linha `| 2026-11-29 | 03:00 |` presente no `INDEX.md`.
- `git push private main`: **sucesso** — `d4c5ae2..8a91bac  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `8a91bacd32ab3c3c55f80d12e1f4ace47515a8f5`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na
  execução, a `main` o recebe por cherry-pick, como nos ciclos anteriores.

## Segunda execução da mesma hora (conferência)

A automação foi disparada duas vezes para a janela de 03:00. A primeira terminou em `03:2xZ` e publicou o
que está acima (`31f2beb` na `public`, merge `8a91bac`, fechamento `6c7362c`/`c34cad0`). A segunda começou
em `03:07Z`, encontrou a hora já publicada e **não refez a coleta como se fosse nova**: recolheu os 15
repositórios por conta própria (branch default, head, `compare`, PRs abertos e mesclados) e conferiu os
documentos publicados contra os dados da API.

Conferido, sem divergência:

- **114 hashes** das quatro tabelas de commit (`xcl` 25, `NVIDIA` 40, `TuxBox` 40, `SixNG` 9) existem nos
  seus repositórios, com o assunto e a data que os documentos citam.
- **81 linhas de PR mesclado** (`xcl` 10, `NVIDIA` 36, `TuxBox` 26, `SixNG` 9): `state=closed`, `merged_at`
  preenchido e `merge_commit_sha` igual ao hash escrito na linha. As 102 linhas de PR aberto (`xcl` 50,
  `NVIDIA` 50, `TuxBox` 2) continuam `state=open`.
- **Todas as contagens `+A/−B`** das tabelas batem com `stats.additions`/`stats.deletions` da API.
- Contagens de repositório: `xcl` `ahead 836` com 250 devolvidos, `NVIDIA` `ahead 404`, `TuxBox` `ahead 93`,
  `SixNG` `ahead 9`; 10, 36, 26 e 9 merges; 50, 50, 2 e 0 PRs abertos acima do cursor. `kelvaroq` `ahead 4`
  com 2 merges de README. `Xbox2Windows` `ahead 7` com 4 merges e 30 abertos. Os dois 404 (`Belobug`,
  `avatarmanz`) continuam 404. Nenhum `compare` devolveu `diverged`.

**Um erro encontrado e corrigido:** a linha de `8b252ef5` em `SixNG.md` dizia `+591/−394 em 13 arquivos`; a
API devolve **12** arquivos naquele commit (`gh api repos/holdmysocks/SixNG/commits/8b252ef5 --jq '.files |
length'` = 12). O número foi corrigido no documento e a correção vai na `public` como commit próprio, com o
mesmo fluxo de publicação (um merge). Nenhum cursor foi movido por esta segunda execução, `runs` não subiu e
o estado de `03:16:54Z` continua valendo: a janela já estava coberta e publicada.

O que **não** foi verificado nesta segunda passagem: os textos de descrição além das contagens (o "o que o
diff faz" foi conferido por amostragem nos quatro documentos, não linha a linha), o efeito em runtime de
qualquer commit, e o conteúdo dos 26 commits de merge do `TuxBox` e dos 4 PRs do `NVIDIA` que a primeira
execução já declarou não lidos.
