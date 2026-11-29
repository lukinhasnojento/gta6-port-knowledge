# Execução de 2026-11-28 20:00

## Data e hora

Coleta de 2026-11-28T20:07Z a 20:14Z (UTC real; 16:07–16:14 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-28/20/`. Estado lido: `baselined: true`, `runs: 31` (gravado como 32), **15
entradas** em `repos` no início e no fim, nenhuma removida, nenhuma acrescentada.

**A execução foi interrompida.** A coleta terminou às 20:14Z, a escrita dos documentos começou em
seguida e um reinício do servidor matou a sessão; a retomada foi em 2026-11-29T02:01Z, quando os
arquivos que faltavam (`VIctory.md`, `_falhas.md`, `INDEX.md`, estado) foram gravados e a publicação
feita. O diretório continua `20/` porque é a hora da janela coletada. As horas 21:00 a 01:00 não
rodaram, e o estado nasce com seis horas de atraso em relação ao relógio.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. Treze responderam com a branch já
gravada, inclusive `master` (`holdmysocks/SixNG`). **Dois continuam sem resposta**:
`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela
**décima quarta hora** — cursores parados, triagem NAO VERIFICADO. Nenhuma branch divergiu do estado,
então nada precisou ser corrigido antes do delta. Nenhum `last_commit` nulo: não houve baseline.

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atras | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `ivall/xcl` | **508** (250 no `compare`) | 5 (máx. #3208) | 14 | SIM (crit. 2 e 4) | sim |
| `trustno1-coder/VIctory-NVIDIA` | 188 | 16 (máx. #1444) | 70 | SIM (crit. 2) | sim |
| `R0Y00/Xbox2Windows` | 23 | 2 (máx. #3397) | 7 | SIM (crit. 2) | sim |
| `Marvisak/VIctory` | 0 (`identical`) | 4 (máx. #3787) | 0 | SIM (crit. 3) | sim |
| `brcly/TuxBox` | 0 | 2 (#408, #409) | 0 | SIM fraco (crit. 3) | não |
| `DexNom/VIctory` | 0 | 1 (#202) | 0 | SIM fraco (crit. 3) | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `uiliannn/VItoriaBr` | 0 | 0 | 0 | NAO | não |
| `fxceless/victory-fork` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `holdmysocks/SixNG` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `stellarr-studio/kelvaroq` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

**Critério 1 não acionou.** Os 270 tokens de `catalogo/defeitos.csv` foram conferidos contra **475
hashes**: os 461 commits das três faixas com commit (`xcl` 250 devolvidos, `Xbox2Windows` 23, `NVIDIA`
188) mais os 14 hashes de merge do `xcl` que não cabem nos 250. **Zero interseções**, inclusive por
prefixo de 7 caracteres. Os 70 hashes de merge do `NVIDIA` **não** foram varridos contra o catálogo —
foram lidos por título e por área.

**Critério 2** acionou em `xcl` (seis reversões e três merges de ramo `fix-*` na faixa), `NVIDIA` (sete
commits `fix(...)`/`Fix ...`, oito merges de conserto) e `Xbox2Windows` (sete merges, dois declarando
conserto/regressão no título). **Critério 3** acionou em `Marvisak`, `TuxBox` e `DexNom`; a "tabela de
pistas" continua inexistente. **Critério 4** só em `xcl` (508 > 200).

## Documentos escritos (passo 3)

4 documentos em `docs/updates/2026-11-28/20/`: `xcl.md`, `VIctory-NVIDIA.md`, `Xbox2Windows.md`,
`VIctory.md` (`Marvisak`), mais `_triagem.md` e `_falhas.md`.

**103 commits descritos um a um** (`xcl` 40 de 508, `NVIDIA` 40 de 188, `Xbox2Windows` 23 de 23)
**mais 91 merges em tabela de PR** (`NVIDIA` 70, `xcl` 14, `Xbox2Windows` 7), **27 PRs abertos lidos**
(`NVIDIA` 16, `xcl` 5, `Marvisak` 4, `Xbox2Windows` 2). Janela de commits dos quatro: **719** (`xcl`
508, `NVIDIA` 188, `Xbox2Windows` 23, `Marvisak` 0).

Achados principais:

- **`VIctory-NVIDIA`: 70 PRs parados mesclados em dois segundos.** 69 entre `19:39:38Z` e `19:39:39Z`,
  mais o `#669`. É a maior leva do acervo para o repositório. Conteúdo dos 40 commits documentados:
  `d4d71935` porta a troca Wave32 de *face relocation* (com `Op::VolatileLoad` para a carga em grupo
  que o laço de espera precisa repetir, `SLOT_MEET` e contadores de defrag); `dad477db` prova por forma
  o waterfall sobre offset de tabela de primeira lane (149 → 41 barreiras de grupo); `1586707f` e
  `e0db1870` traduzem os draws de listas finas na chamada do título e passam a ler os grupos de
  barreira; `6beaf03a` põe `shadow::exact()` em pool com quarentena; `48ff43c4` (#280) confere os bytes
  movidos antes de manter a view antiga; `e80187fd` faz os voos que escrevem páginas pousarem antes do
  remapeamento.
- **A regressão da hora:** o `#669` (`7627be14`) altera `bink.rs` (`ca983549`, +37/−12) e o `#1444`,
  aberto dez minutos depois, afirma que desde ele **toda chamada Bink renova a locação de filme**, o
  portão de filme segura todo present e a geração de quadros (DLSS FG e FSR 3) fica desligada no jogo
  inteiro. O diff confirma a mudança no arquivo; o efeito em runtime **não** foi reproduzido.
- **`xcl`: `s_getpc_b64` lendo os dados constantes.** `41f1a85a` (`MacieGx`) introduz
  `CODE_ADDRESS_HI = 0xC0DE`, `Fssm::rodata()`, `Lw::rodata_loads()` e sobe `TRANSLATOR_VERSION` de 10
  para 11; um tone-map LUT bake de título retail lia zeros nos coeficientes de spline e pintava um
  texel de uma só cor. `fe650b66`/`82daf31d` dobram dispatch acima de 65.535 grupos em Y
  (`IO_GROUP_LIMIT` 114, `FOLD_X` 65.535) porque os `72.512 × 1 × 1` de um título travavam a GPU;
  `2e72554c` faz a lista reenviada esperar o submit anterior (debug layer id 553; um título reenviou
  128 vezes antes de remover o device com falha de memória de shader); `79fe6906` dá cota de passos de
  laço por dispatch (laço infinito media ~31 s, passava do tempo do Windows); `0f2fa3ee` impede cortar
  em cadeia o wave64 dividido que encontra a outra metade por contadores de grupo.
- **`Xbox2Windows`: fila zerada.** 23 commits e 7 merges. `74b4ded9` (#3315) copia o índice de heap
  por lane no **marco** (`_pin_resheap_index`) e recusa expressão que ainda nomeie um SGPR escrito
  depois — fecha `#3304`; `af399162` (#3339) admite 12 perfis SDWA no compute (9 inteiros, 3 float) e o
  gráfico continua recusando os doze; `7096dc9d`/`7d8ada1e` baixam `v_cvt_f64_i32`/`u32` e
  `v_cvt_i32_f64`/`u32_f64` com inteiros de 32 bits, sem `DoublePrecisionFloatShaderOps` nem
  `Int64ShaderOps`; `89b1a3a2` (#3387) troca uma mensagem de recusa do slot-19 por seis razões; o
  inventário de exports do GDK mede 8.035 nomes em 89 módulos.
- **`Marvisak`: nenhum commit e quatro PRs.** `#3787` conserta um `access violation` real: uma imagem
  preenche uma tabela fixa de 512 entradas, continua além da 511 e o ponteiro seguinte vira dois
  `float` (`movzx eax, word ptr [r8+0x12]` em `+0x121355`). `#3785` conserta o medidor de frames, que
  subia mesmo com o `Present` do DXGI falhando. `#3784` apresenta plano empacotado pelo compositor.
  `#3786` acrescenta `victory gpu-info`.

## Falhas e desvios

- **Dois repositórios inacessíveis (404, décima quarta hora).** Não avançaram cursor, não foram
  documentados, não saíram de `repos`.
- **Duas filas que crescem:** `xcl` com 508 commits à frente (468 ficam) e `NVIDIA` com 188 (148 ficam).
  O `compare` do `xcl` satura em 250 commits, então a janela lida é menor que a distância real.
- **58 dos 70 merges do `NVIDIA`** tiveram número, título, `merge_commit_sha` e hora conferidos, mas
  não o conteúdo lido.
- **`005a4427` do `xcl`** ("sampled textures go without their top mips while video memory fills up")
  aparece revertido mais adiante na mesma faixa por `81c0cff2`; não comparei os dois diffs, então não
  afirmo qual estado o head tem.
- **A "tabela de pistas" continua inexistente** em `docs/automacao/ANALISE_HORARIA.md` (só a menção da
  linha 233).
- **`789ee573` do `Xbox2Windows` é commit vazio** (0 arquivos), só para reexecutar o CI.
- **Interrupção da execução** por reinício do servidor entre a coleta e a publicação, com seis horas de
  atraso e as horas 21:00–01:00 não executadas.
- **Nenhum subagente disponível** neste ambiente; os quatro repositórios foram processados em
  sequência.
- **Rate limit:** nenhum 403; nenhum retry em laço.
- **Escrita:** somente em `G:\gta6-port-knowledge`. Os 15 monitorados foram só leitura de API.

## Estado gravado

`runs: 32`, `updated: 2026-11-29T02:10:00Z` (hora real da gravação; a janela é de 20:00),
`last_error` com os dois 404 (décima quarta hora), **15 entradas** em `repos`. Cursores que avançaram:

| Repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `ivall/xcl` | `10d27297` → **`f0409021`** (`commit_cursor` = `f0409021`, `head_at_run` = `765b2c5b`; 468 na fila) | 3200 → **3208** | **2026-11-28T19:48:23Z** |
| `trustno1-coder/VIctory-NVIDIA` | `32ecacfa` → **`ca983549`** (`commit_cursor` = `ca983549`, `head_at_run` = `923e38cc`; 148 na fila) | 1409 → **1444** | **2026-11-28T19:39:39Z** |
| `R0Y00/Xbox2Windows` | `eeb52277` → **`8ecd30fe`** (fila zerada) | 3395 → **3397** | **2026-11-28T19:54:16Z** |
| `Marvisak/VIctory` | `63bcca43` (parado, `identical`) | 3783 → **3787** | 2026-11-27T13:20:45Z (sem merge) |
| `californiaAlmonds/OpenScarlett` | `48a98fcd` (parado) | 66 | 2026-11-27T13:05:00Z |
| `DexNom/VIctory` | `4ad86927` (parado) | 201 | 2026-11-26T04:15:00Z |
| `uiliannn/VItoriaBr` | `15779f81` (parado) | 134 | 2026-11-27T13:05:00Z |
| `fxceless/victory-fork` | `368967f8` (parado) | 1519 | 2026-11-28T01:48:22Z |
| `omonkeyz/xbox-emulator` | `a618736d` (parado) | 395 | 2026-11-26T04:15:00Z |
| `brcly/TuxBox` | `b8355fa2` (parado) | 407 (cursor parado; #408 e #409 na fila) | 2026-11-28T17:12:17Z |
| `holdmysocks/SixNG` | `cff3f31b` (parado) | 541 | 2026-11-28T17:41:36Z |
| `walkthestars/GTA6-Asset-Info` | `bad5bc21` (parado) | 0 | 2026-11-27T13:05:00Z |
| `stellarr-studio/kelvaroq` | `92606ea7` (parado) | `null` | 2026-11-27T16:52:39Z |

`backlog` com 7 entradas: `xcl` (468 commits e piso de abertos abaixo de #3136), `NVIDIA` (148),
`TuxBox` (#408, #409), `DexNom` (#202), `Marvisak` (piso de abertos abaixo de #3733) e os dois
bloqueados por 404.

## Push

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`8937837`** — `docs(updates): 2026-11-28 20:00` (9 arquivos: os 6 da
  pasta da hora — `xcl.md`, `VIctory-NVIDIA.md`, `Xbox2Windows.md`, `VIctory.md`, `_triagem.md`,
  `_falhas.md` — mais `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`).
- `git push origin public:main`: **sucesso** — `87c4fd8..8937837  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `8937837e497d231078a8c5cde587aa6fd1a9c530`.
- `git switch main` + `git merge --no-ff public`: **um conflito**, em `state/last-run.md` (a `main`
  carregava a versão de fechamento de 19:00 por cherry-pick). Resolvido tomando o arquivo da `public`,
  que é a fonte da rotina. Merge **`3166831`** — `merge updates 2026-11-28 20:00`. Conferido depois:
  `state/watch.json` com **15** entradas em `repos` e `runs: 32`, e a linha `| 2026-11-28 | 20:00 |`
  presente no `INDEX.md`.
- `git push private main`: **sucesso** — `b77bf7f..3166831  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `31668316b4f87dfdcd47a03b963da86985e06a12`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na
  execução, a `main` o recebe por cherry-pick, como nos ciclos anteriores.
