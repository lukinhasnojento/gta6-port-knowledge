# Execução de 2026-11-30 00:00

## Data e hora

Coleta de `2026-11-30T00:07Z` a `00:16Z` (UTC real; 29/11 21:07–21:16 local, UTC-3). Diretório de
documentos: `docs/updates/2026-11-30/00/`. Estado lido: `baselined: true`, `runs: 42` (gravado como 43),
**15 entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada**, inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido
antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima quinta hora** — cursores
parados, triagem NÃO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. **Nenhum `compare`
devolveu `diverged`.** Nenhum 403 de rate limit (core 4.546/5.000 no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `trustno1-coder/VIctory-NVIDIA` | **1.286** (538 na linha principal; 258 sem documento) | **24** (`#3426`–`#3500`) | 0 | SIM (crit. 4) | sim |
| `ivall/xcl` | 0 | **10** (`#3472`–`#3481`) | 0 | SIM fraco (só título) | fila |
| `brcly/TuxBox` | 0 | **6** (`#557`–`#562`) | 0 | SIM fraco (só título) | fila |
| `R0Y00/Xbox2Windows` | 0 | **8** acima, **3 novas** (`#3528`–`#3530`) | 0 | SIM fraco | fila |
| `Marvisak/VIctory` | 0 | 7 acima, 0 novas | 0 | SIM fraco | fila |
| `DexNom/VIctory` | 0 | 8 acima, 0 novas | 0 | SIM fraco | fila |
| `uiliannn/VItoriaBr` | 0 | 3 acima, 0 novas | 0 | SIM fraco | fila |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (já lidos) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NÃO | — |
| `fxceless/victory-fork` | 0 | 0 | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NÃO | — |
| `holdmysocks/SixNG` | 0 | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | NÃO VERIFICADO | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | NÃO VERIFICADO | bloqueado |

Commits na janela: **4** (`kelvaroq`, os mesmos READMEs já lidos). Merges na janela: **0** nos treze
acessíveis. PRs abertas novas acima dos cursores: **43** (`NVIDIA` 24, `xcl` 10, `TuxBox` 6,
`Xbox2Windows` 3).

**Critério 1 não acionou:** os 40 hashes documentados foram conferidos contra os 262 tokens de
`introduzido`/`corrigido` de `catalogo/defeitos.csv`, zero interseção; o catálogo não tem entrada para
`trustno1-coder/VIctory-NVIDIA`. **Critério 2** só por título de PR (nenhum commit novo). **Critério 3
continua não avaliável**: a "tabela de pistas" não existe em `docs/automacao/ANALISE_HORARIA.md` (sétima
execução). **Critério 4** acionou no `NVIDIA` (1.286 no `compare`, 538 na linha principal).

## Deep dive (passo 3)

Um documento, no formato do procedimento, com hash em cada afirmação:

- `VIctory-NVIDIA.md` — **40 commits de dívida antiga** (`34cc4fc8`–`ae92a8cc`, autores de 29/11
  `02:22:02Z`–`02:28:50Z`), 24 PRs abertas novas, **0 merges na janela**. O lote é a madrugada de waves:
  `34cc4fc8` põe os lugares dos static samplers no nome do pipeline, `ab161346` troca
  `ds_sub_u32`/`ds_sub_rtn_u32` por compare-exchange em LDS (DXIL não tem subtração atômica),
  `3c3aed3a` cria `fetchmem.rs`, `60a1ab7f` acrescenta `cardmeter.rs` (413 linhas) e `procmem.rs` (346,
  `VirtualQuery`) em build comum, `e3d6f60f` impede aposentar recurso de slot dinâmico com gravação host
  ainda possível, `d99c17f1` escala caches L0 em host de menos de 24 GiB, `22129d33` solta o mutex do
  present de dois planos antes do fallback. **Cursor avança** de `c7ad22ab` para `ae92a8cc`: a fila cai de
  258 para **218** commits sem documento.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 00:00. `state/watch.json`: `last_commit` do `NVIDIA` foi de
`c7ad22ab` para `ae92a8cc`, `last_pr_number` de 3417 para **3500**, `last_run` para `00:16Z`, e o
`commit_cursor` antigo foi removido (o cursor agora é o próprio `last_commit`); `head_at_run` continua
`41adb551`. `runs` 42 → 43; `updated` `00:16:00Z`; `backlog` mantido com o `NVIDIA` à frente. Os outros
quatorze repositórios mantêm cursor parado, como manda o procedimento — inclusive `xcl`, `TuxBox` e
`Xbox2Windows`, que têm PRs novas mas zero atraso de commits.

## Falhas e limites (resumo)

1. **`Belobug` e `avatarmanz` em 404 pela vigésima quinta hora** — sem leitura, sem delta.
2. **`VIctory-NVIDIA` não fecha a fila**: 218 sem documento; o `compare` devolve 250 de 1.286.
3. **A dívida do `xcl`** (449 commits de 23/11 a 28/11) continua inalcançável pelo `compare`.
4. **A tabela de pistas do critério 3 não existe** — sétima execução seguida.
5. **Coleta de mesclados pela API REST**, não pelo `gh pr list --search` que o texto do procedimento
   ainda manda; desvio já registrado no estado desde 29/11.
6. **`ivall/xcl` devolve 422 em `search/issues`** (índice usa `xcl-dev/xcl`); totais de abertas vieram de
   `xcl-dev/xcl`.
7. **`NVIDIA`: 6 PRs abertas com conteúdo já integrado** (`#385`, `#815`, `#1114`, `#1633`, `#1776`,
   `#1780`); 32 fecharam em `08:16:53Z`–`08:16:55Z`, fora da janela.

Detalhe completo em `docs/updates/2026-11-30/00/_falhas.md`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`11c1452`** — `docs(updates): 2026-11-30 00:00`, 6 arquivos
  (`_triagem.md`, `VIctory-NVIDIA.md`, `_falhas.md`, `docs/updates/INDEX.md`, `state/watch.json`,
  `state/last-run.md`), **327 inserções e 89 remoções**.
- `git push origin public:main`: **sucesso** — `70950dd..11c1452  public -> main`; `git ls-remote origin
  refs/heads/main` devolveu `11c1452f79862972d4e6cb5e92708c674b9e5c4b`, igual ao `git rev-parse HEAD` da
  `public` no momento do push.
- Este parágrafo é o commit de fechamento na `public`, empurrado na mesma branch e recebido pela `main` no
  merge único da execução (`git switch main && git merge --no-ff public`, depois `git push private main`).
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados. O
  `state/watch.json` foi empurrado junto com os documentos: se o push falhasse, os cursores desta hora
  teriam de ser revertidos para reprocessar o mesmo delta — passou, então os cursores valem.
