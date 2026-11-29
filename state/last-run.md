# Execução de 2026-11-29 16:00

## Data e hora

Coleta de `2026-11-29T16:07Z` a `16:15Z` (UTC real; 13:07–13:15 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/16/`. Estado lido: `baselined: true`, `runs: 34` (gravado como 35), **15 entradas** em
`repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já gravada**,
inclusive `master` (`holdmysocks/SixNG`) e `a-publier` (`Belobug`, que não responde — ver abaixo); nenhuma
divergiu, então nada precisou ser corrigido antes do delta. **Dois continuam sem resposta**:
`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **décima sétima
hora** — cursores parados, triagem NAO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum
`compare` devolveu `diverged`. Nenhum 403 de rate limit (`remaining: 4611` de `5000` no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `ivall/xcl` | **64** (34 sem documento) | 6 (`#3426`–`#3434`) | **2** | SIM (crit. 2) | sim |
| `R0Y00/Xbox2Windows` | **302** (250 no JSON; 126 sem documento) | 3 (`#3465`–`#3467`) | **1** | SIM (crit. 2 e 4) | sim |
| `brcly/TuxBox` | **50** (35 sem documento) | 5 (`#485`–`#492`) | **3** | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **62** (61 sem documento) | 1 (`#632`) | **62** | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.247** (250 no JSON; 167 sem documento) | 25 (`#2638`–`#2690`) | 0 | SIM (crit. 2 residual e 4) | não (teto) |
| `Marvisak/VIctory` | 0 | 43 (`#3788`–`#3848`) | 0 | SIM fraco (crit. 3) | não |
| `DexNom/VIctory` | 0 | 24 (`#202`–`#228`) | 0 | SIM fraco (crit. 2/3) | não |
| `fxceless/victory-fork` | 0 | 3 (`#1522`–`#1525`) | 0 | SIM fraco (crit. 2) | não |
| `uiliannn/VItoriaBr` | 0 | 2 (`#135`, `#136`) | 0 | SIM fraco (crit. 2) | não |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (já lidos) | NAO | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

## Documentação (passo 3)

**149 commits descritos um a um** (teto de 40 por repositório) e **66 linhas de PR mesclada** em tabela.

| Repositório | Documento | Commits | PRs mescladas | PRs abertas | Fica na fila |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | `SixNG.md` | 40 de 61 | 62 | 1 | 21 commits + 22 PRs |
| `R0Y00/Xbox2Windows` | `Xbox2Windows.md` | 40 de 126 | 1 | 3 | 262 commits (+52 ilegíveis) |
| `brcly/TuxBox` | `TuxBox.md` | 35 de 35 | 3 | 5 | 0 commits |
| `ivall/xcl` | `xcl.md` | 34 de 34 | 2 | 6 | 0 commits (dívida antiga de 449 segue fora do cursor) |

**Cruzamento com o catálogo: nenhum hash.** Os 262 hashes das colunas `introduzido`/`corrigido` de
`catalogo/defeitos.csv` foram conferidos contra **680 hashes de commit** das faixas medidas (`NVIDIA` 250,
`Xbox2Windows` 250, `xcl` 64, `SixNG` 62, `TuxBox` 50, `kelvaroq` 4) e contra os **68 `merge_commit_sha`** da
janela: zero interseção, inclusive por prefixo de 7 caracteres. `VIctory-NVIDIA` não tem linha no catálogo.

**Por que estes quatro e não o `NVIDIA`.** O critério 2 (conserto/reversão/regressão) acionou em cinco
repositórios e o teto é 4. O desempate aplicado foi trabalho novo na janela: `SixNG` 61 commits, `TuxBox` 5,
`xcl` 4, `Xbox2Windows` 2. O `NVIDIA` não tem nenhum — os três commits com termo de conserto (`3de2396d`
02:59:44Z, `cb696070` e o `Revert` `a1fe8350`, ambos 08:13:53Z) são anteriores ao `last_run` de 08:17Z e já
justificaram o deep dive das 15:00; o sinal dele nesta hora é só o critério 4, o último da ordem.

## Achados (o que o diff mostra)

- **`xcl`, a dívida antiga sendo paga.** A faixa começa em **2026-11-24T01:52Z**, não em 15:04Z: o cursor
  `0ecec4dc` não é ancestral limpo do que já foi documentado, então a coleta pulou por hash, nunca por data. 19
  dos 34 commits são de 24–25/11. O conteúdo é precisão numérica: D16 UNORM/SNORM arredondando **uma vez**
  (`2a4d3c8baf`), com o próprio `d25e85f1b1` corrigindo `fc5a8efabe` oito horas depois porque
  `floor(|x| + 0.5)` gravava 1 para 0,49999997; `v_ldexp_f16` deixando de virar NaN em `0*inf` nas duas rotas
  (`840e19aa59`, `32bcaef6fc`); `ds_permute_b32`, `v_mullit_f32` e `v_cvt_off_f32_i4` traduzidos com 2.656
  linhas medidas em gfx1036 (`22133f3abd`, `d7df3f9fae`); `ds_sub_u32` escondendo a negação do compilador
  Blackwell atrás de `WaveActiveBitOr(0u)` (`5835139244`). No D3D12.X, footprint desalinhado passando por
  scratch (`cd1f42261a`, +308 linhas) e um `Close` de split falhando sem derrubar a lista inteira
  (`9f92e8c8fb`, +312).
- **`Xbox2Windows`, compute nativo.** Heap selecionado pela GPU lido cru **e** tipado no mesmo programa
  (`1222366d67`), UAV de textura de 4 canais e half4 em 1D/2D/2D-array/3D com recusa do que sobra
  (`bef9299967`), e o **retire hold antes do primeiro uso** (`2130dcec2b`): com descritor inline a textura não é
  mais segurada pelo descritor, então draw/mesh/compute tomam o hold logo após ler o recurso, e se o drain já
  liberou o draw liga nulo logando `N reads found their texture already freed`. É a classe de **D-01** por outro
  caminho — não reaplica `2a898640`.
- **`TuxBox`, tabela recusada deixa de matar a lista.** `3ac0fcce4f` e `f4bf6c916d` marcam a slot recusada em
  `refused_tables` e pulam só o trabalho que a lê, limpando as recusas quando a root signature ou os heaps mudam;
  `42d74c6f30` preserva de propósito a falha em `E_OUTOFMEMORY` de pin overflow, que os cenários
  `descriptor-reclaim` do Lanes esperam. A hora também traz dois merges de `origin/main` para dentro da branch de
  trabalho (46.572 e 27.082 linhas) e 9.389 linhas de evidência RADV em RX 6700 XT (`9561e84617`).
- **`SixNG` entra no deep dive pela primeira vez em três ciclos.** 62 squash em doze horas, de `script-code`
  (530 opcodes da VM, tabelas de switch) a Map 3D (VRAM DXGI, `.ttpf` BCn nativa, Poisson de 9 taps) e
  FaceGraph (Op 0x2e MLP, solvers de fórmula, morph weights no glTF). `sticker_list` sai de `v2` para `v3` no
  `#597` — área de **D-20**, que o catálogo diz ter sido defeito de branch e nunca ter chegado à `master`;
  **não** é a correção da linha.
- **Sem hash de catálogo em nenhum dos quatro.** As sobreposições de área (D-01 em `Xbox2Windows`, D-03/D-05 em
  `TuxBox`, D-20/D-24 em `SixNG`, D-08/D-19 em `xcl`) estão registradas nos documentos como área comum e
  explicitamente **não** como correção.

## Registro (passo 4)

- `docs/updates/INDEX.md`: linha `| 2026-11-29 | 16:00 | 4 |` inserida no topo da tabela.
- `state/watch.json`: `runs` de 34 para 35; `updated` para `2026-11-29T16:24:00Z`; cursores avançados em
  `holdmysocks/SixNG` (`c8488c16`), `R0Y00/Xbox2Windows` (`08cf44c8`), `brcly/TuxBox` (`d7cb8400`) e `ivall/xcl`
  (`bc2cbb72`); `last_pr_number` para 632, 3467, 492 e 3434; `last_run` para `2026-11-29T16:12:00Z` **só nesses
  quatro** (nos demais ele fica parado junto com o cursor de commits, como o procedimento manda);
  `commit_cursor`/`head_at_run` gravados em `SixNG` e `Xbox2Windows`, que ficaram com fila; `repos` continua com
  **15** entradas.
- `state/last-run.md`: este arquivo.

## Publicação (passo 5)

Executado e conferido (um merge por execução):

- Commit de conteúdo na `public`: **`572e083`** — `docs(updates): 2026-11-29 16:00` (9 arquivos: os 6 da pasta
  da hora — `SixNG.md`, `Xbox2Windows.md`, `TuxBox.md`, `xcl.md`, `_triagem.md`, `_falhas.md` — mais
  `docs/updates/INDEX.md`, `state/watch.json` e `state/last-run.md`), 793 inserções e 195 remoções.
- `git push origin public:main`: **sucesso** — `943d103..572e083  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `572e083018028cb3c991aac3f52d3b905ac26732`.
- `git switch main` + `git merge --no-ff public`: **um conflito**, em `state/last-run.md`. O `main` carregava o
  parágrafo de fechamento da execução das 15:00 (commit `8439af3`) no mesmo ponto onde este arquivo passa a ter a
  seção "O que não foi possível seguir" da hora atual. Resolvido mantendo **este** texto e descartando o do ciclo
  anterior, que já está publicado em `572e083`. Merge **`c08d8f4`** — `merge updates 2026-11-29 16:00`.
- `git push private main`: **sucesso** — `8439af3..c08d8f4  main -> main`; conferido por
  `git ls-remote private refs/heads/main` = `c08d8f4aa0beb0805563cd31eb923925c185ef5d`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O push aconteceu com o estado já avançado, como o procedimento exige: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento). Para não criar um segundo merge na execução, a
  `main` o recebe por cherry-pick, como nos ciclos anteriores.

## O que não foi possível seguir

Nada do procedimento ficou bloqueado nesta hora, com duas ressalvas declaradas:

1. **A "tabela de pistas" citada no passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md` — só a menção da
   linha 233. As áreas do critério 3 foram tomadas das seções D de `catalogo/defeitos.csv`, como nas horas
   anteriores. Isso está registrado também no `_triagem.md`.
2. **22 PRs do `SixNG` (`#607`–`#631`) foram mescladas depois do 40º commit documentado** e só tiveram os
   metadados lidos (arquivos, linhas, caminhos), nenhum patch. Estão na tabela de PR do `SixNG.md` com `—` na
   coluna de merge e marcadas como NÃO VERIFICADAS. Não é falha de coleta: é o teto de 40 commits por repositório.
