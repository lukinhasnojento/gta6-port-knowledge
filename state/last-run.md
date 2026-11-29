# Execução de 2026-11-29 20:00

## Data e hora

Coleta de `2026-11-29T20:07Z` a `20:14Z` (UTC real; 17:07–17:14 local, UTC−3). Diretório de documentos:
`docs/updates/2026-11-29/20/`. Estado lido: `baselined: true`, `runs: 38` (gravado como 39), **15
entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada**, inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser
corrigido antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima primeira hora** — cursores
parados, triagem NAO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare`
devolveu `diverged`. Nenhum 403 de rate limit.

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`.

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `R0Y00/Xbox2Windows` | **73** (`ahead`; 6 sem documento) | 3 (`#3510`–`#3512`) | 0 (o `#3333` caiu antes do cursor) | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.259** (250 no JSON; **2 novos**) | 54 (`#2982`–`#3129`) | 0 | SIM (crit. 2 e 4) | sim |
| `brcly/TuxBox` | 0 (`identical`) | **10** (`#521`–`#530`) | 0 | SIM fraco (crit. 2 por PR) | sim |
| `ivall/xcl` | 0 | 5 (`#3454`–`#3458`) | 0 | SIM fraco (por PR) | não |
| `holdmysocks/SixNG` | 0 | 4 (`#642`–`#645`) | 0 | SIM fraco (por PR) | não |
| `uiliannn/VItoriaBr` | 0 | 3 (`#137`–`#139`) | 0 | SIM fraco (por PR) | não |
| `Marvisak/VIctory` | 0 | 1 (`#3858`) | 0 | SIM fraco (por PR) | não |
| `DexNom/VIctory` | 0 | 0 | 0 | NAO | não |
| `fxceless/victory-fork` | 0 | 0 | 0 | NAO | não |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (`#39`, `#40`, já lidos) | NAO | não |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | não |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | não |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | não |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO | NAO VERIFICADO | NAO VERIFICADO | 404 | bloqueado |

Critério 1 (defeito do catálogo) **não acionou**: os **73 hashes** da janela do `Xbox2Windows` e os
**12 shas de merge** da mesma faixa foram conferidos contra os **29 hashes de `corrigido`** dos 30
defeitos do repositório no `catalogo/defeitos.csv`, zero interseção nas duas direções. O
`VIctory-NVIDIA` não tem seção no catálogo e o `TuxBox` não teve commit.

## Deep dives (passo 3)

Três, decididos pelo diff onde havia diff:

- `docs/updates/2026-11-29/20/Xbox2Windows.md` — **6 de 6** commits sem documento (`04252273`,
  `7c9565f8`, `cde473e4`, `8a22edcf`, `4727e830`, `6128c25a`), o merge `#3333` (`5b86df1d`) e as 3 PRs
  abertas. Fila zerada; cursor no head.
- `docs/updates/2026-11-29/20/VIctory-NVIDIA.md` — **2 de 2** commits novos (`05d1c564`, `cec481f4`)
  e **54 PRs abertas** catalogadas por título, corpo e tamanho da API.
- `docs/updates/2026-11-29/20/TuxBox.md` — zero commits e **10 PRs abertas** (`#521`–`#530`)
  catalogadas por título, corpo e tamanho da API; o documento diz em cada seção que **nenhum patch foi
  lido**.

Total: **8 commits descritos um a um** e **67 PRs abertas** catalogadas. O quarto lugar do teto ficou
vago: os candidatos restantes tinham sinal apenas por mensagem de PR, e o procedimento manda decidir
pelo diff.

## Registro (passo 4)

- `docs/updates/2026-11-29/20/_falhas.md`: os dois 404, a tabela de pistas inexistente, a fila
  inalcançável do `NVIDIA` (163 sem documento dentro dos 250 devolvidos e ~998 fora do JSON), o cursor
  de merges do `Xbox2Windows` 18 minutos à frente da coleta anterior, a contagem de PRs do `TuxBox` que
  mudou durante a coleta e os doze repositórios fora do deep dive.
- `docs/updates/INDEX.md`: linha `| 2026-11-29 | 20:00 | 3 |` inserida no topo da tabela.
- `state/watch.json`: `runs` de 38 para 39; `updated` para `2026-11-29T20:15:00Z`; `R0Y00/Xbox2Windows`
  com `last_commit` em `5b86df1d` e `commit_cursor`/`head_at_run` **removidos** (fila zerada),
  `last_pr_number` 3512 e `last_run` nesta hora; `VIctory-NVIDIA` com `head_at_run` `cec481f4`, cursor
  de commits **parado** em `c7ad22ab`, `last_pr_number` 3129; `TuxBox` com `last_pr_number` 530;
  `last_run` só nesses três; `backlog` reescrito (saem `Xbox2Windows` e `TuxBox`, entram `Marvisak` e
  `SixNG`); `repos` continua com **15** entradas.
- `state/last-run.md`: este arquivo.

## O que não foi possível seguir

1. **A "tabela de pistas" do passo 2 não existe** em `docs/automacao/ANALISE_HORARIA.md` — só a menção
   da linha 233. O critério 3 foi tratado como não avaliável, pela terceira execução seguida.
2. **A fila do `VIctory-NVIDIA` não fecha.** O `compare` de `c7ad22ab` devolve `ahead_by = 1.259`, mas
   o JSON traz 250 posições; **163 delas não têm documento** (o lote de combinação de *waves* de
   `02:48Z` a `05:29Z`) e ~998 nem vêm na resposta. O cursor ficou parado; só os 2 commits posteriores a
   `f889bb07` foram documentados.
3. **O cursor de merges do `Xbox2Windows` estava à frente do relógio.** O estado gravado às 19:00 tem
   `last_run: 2026-11-29T19:30:00Z`, mas a coleta daquela hora terminou às `19:22Z`; o merge `#3333`
   entrou às `19:12:16Z`, antes do cursor, e por isso não aparece na janela de mesclados desta hora
   (que devolveu zero). Foi documentado pelos commits, que estão na faixa do `compare`.
4. **Doze repositórios não entraram no deep dive** (onze por não terem commit novo nem sinal por diff,
   dois deles em 404). O quarto lugar do teto não foi preenchido: `xcl`, `SixNG`, `VItoriaBr` e
   `Marvisak` só tinham sinal por mensagem de PR, e o procedimento manda decidir pelo diff.

## Publicação (passo 5)

Executado com um merge por execução:

- Commit de conteúdo na `public`: **`81971e8`** — `docs(updates): 2026-11-29 20:00`, 8 arquivos
  (`TuxBox.md`, `VIctory-NVIDIA.md`, `Xbox2Windows.md`, `_triagem.md`, `_falhas.md`,
  `docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`), 477 inserções e 115 remoções.
- `git push origin public:main`: **sucesso** — `1344563..81971e8  public -> main`; conferido por
  `git ls-remote origin refs/heads/main` = `81971e8282a810f2740f093f8a52a5b5d7d025de`.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O push aconteceu com o estado já avançado, como o procedimento exige: se falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta.
- Este parágrafo é o segundo commit na `public` (o de fechamento); a `main` o recebe no mesmo merge.
