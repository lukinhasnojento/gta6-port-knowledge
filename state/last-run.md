# Execução de 2026-11-30 01:00

## Data e hora

Coleta de `2026-11-30T01:07Z` a `01:18Z` (UTC real; 29/11 22:07–22:18 local, UTC-3). Diretório de
documentos: `docs/updates/2026-11-30/01/`. Estado lido: `baselined: true`, `runs: 43` (gravado como 44),
**15 entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada** — `main` em doze e `master` no `holdmysocks/SixNG` — nenhuma divergiu, então nada precisou ser
corrigido antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima sexta hora**. Nenhum
`last_commit` nulo: **não houve baseline**. **Nenhum `compare` devolveu `diverged`.** Nenhum 403 de rate
limit (core 4.862/5.000 no início).

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `R0Y00/Xbox2Windows` | **1** (`2ff74a6a`→`47c30feb`) | 8, 0 novas | **1** (`#3376`) | **SIM** (crit. 2) | sim |
| `DexNom/VIctory` | 0 | 9 (`#230`–`#238`), **1 nova** | 0 | **SIM** (crit. 1: `#183`↔D-12) | sim |
| `Marvisak/VIctory` | 0 | 7 (`#3858`, `#3860`–`#3865`), 0 novas | 0 | **SIM** (crit. 1: `#3858`↔D-02) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.281** no `compare`, **57** na linha principal | **20**, **15 novas** | 0 | **SIM** (crit. 4) | sim |
| `ivall/xcl` | 0 | **13**, **3 novas** | 0 | SIM (crit. 2) | fila (5º) |
| `brcly/TuxBox` | 0 | 7, **1 nova** | 0 | SIM (crit. 2) | fila (6º) |
| `uiliannn/VItoriaBr` | 0 | 3, 0 novas | 0 | SIM fraco (só título) | fila |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (já lidos) | NÃO | — |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NÃO | — |
| `fxceless/victory-fork` | 0 | 0 | 0 | NÃO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NÃO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NÃO | — |
| `holdmysocks/SixNG` | 0 | 0 | 0 | NÃO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | NÃO VERIFICADO | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | NÃO VERIFICADO | bloqueado |

Commits na janela: **1** de código (`Xbox2Windows` `47c30feb`) mais os 4 READMEs do `kelvaroq` já lidos.
Merges na janela: **1** (`Xbox2Windows` `#3376`, `00:41:42Z`). PRs abertas acima dos cursores: **20**
(`NVIDIA` 20 — 15 criadas na hora —, `xcl` 3, `DexNom` 1, `TuxBox` 1).

**Critério 1 acionou duas vezes, e por PR:** `DexNom #183` restaura `274f698`, hash que o catálogo
registra como correção de **D-12**; `Marvisak #3858` nomeia no corpo o teto de 1.000.000 de descritores do
view heap da NVIDIA, que é o mecanismo de **D-02**. **Critério 2** no `Xbox2Windows` (único commit da
hora) e no `xcl`/`TuxBox` (PRs de conserto). **Critério 3 continua não avaliável**: a "tabela de pistas"
não existe em `docs/automacao/ANALISE_HORARIA.md` (oitava execução). **Critério 4** no `NVIDIA` (1.281 no
`compare`).

## Deep dive (passo 3)

Quatro documentos, no formato do procedimento, com hash em cada afirmação:

- `Xbox2Windows.md` — **1 commit e 1 merge**. `47c30feb` é o squash de `#3376`: `present_planes.h` ganha
  `PlaneSelection`/`select_presented_planes`, `window_plane_capacity.h` fixa
  `window_present_max_planes = 4`, `queue_present` deixa de passar `composite ? window_planes : 1` e
  `create_window_presenter` recua para 1 plano se o compositor falhar com capacidade > 1. O padrão
  continua plano 0 sozinho — a revisão da PR derrubou a virada de padrão porque o título está em
  superfície preta (`draws 0`). 8 PRs abertas acima do cursor, nenhuma nova.
- `VIctory-DexNom.md` — **0 commits, 0 merges, 9 PRs**. A da hora (`#238`) restaura parte de `77053a0`:
  o pixel descartado tem de continuar como helper do quad (`discard_at`, `kill_exit`, `whole_quads`,
  +470 linhas de teste). `#232` (DPP/`ds_swizzle_b32` fora do EXEC), `#233` (máscara de linha DPP16 em
  wave de host de 32), `#234`–`#237` (pilha Linux/Proton) e `#230` (view tipada fora do alinhamento da
  cópia host) completam a tabela.
- `VIctory.md` (`Marvisak`) — **0 commits, 0 merges, 7 PRs**. `#3858` só agrupa o aviso de overflow do
  heap de views limitado a 1.000.000; `#3860`/`#3863`/`#3864` são uma pilha em `descriptor/host.rs` que
  constrói o heap "portable" (orçamento dinâmico configurável, três slots finais de null reservados,
  `HEAP_VIEWS = 1_000_000` sob a feature `portable-heap`, e `Wave32Only` em `lower_for_target`).
- `VIctory-NVIDIA.md` — **40 commits de dívida antiga** da linha principal (`69c7746d` a `cec481f4`),
  **0 merges**, **20 PRs** abertas (15 na hora). O cursor avança de `ae92a8cc` para `cec481f4`; restam
  **17** commits de linha principal.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 01:00. `state/watch.json`: `last_commit` do `Xbox2Windows`
`2ff74a6a`→`47c30feb`; `last_commit` do `NVIDIA` `ae92a8cc`→`cec481f4` com `commit_cursor` igual e
`head_at_run` em `41adb551` (o teto de 40 cortou a faixa); `last_pr_number` do `NVIDIA` 3500→**3565**, do
`DexNom` 229→**238**, do `Marvisak` 3856→**3865**; `last_run` para `01:18Z` nos quatro documentados e
parado nos outros onze; `runs` 43→44; `backlog` refeito (saem NVIDIA, Marvisak, DexNom e Xbox2Windows;
entram `xcl`, `TuxBox` e `VItoriaBr`, com os dois bloqueados no fim). `last_error` atualizado.

## Medição corrigida do `VIctory-NVIDIA`

A execução anterior gravou "538 commits na linha principal" e "218 sem documento". Medido com clone local
de `41adb551`:

```
git rev-list --first-parent ae92a8cc..41adb551   -> 57
git rev-list --count ae92a8cc..41adb551          -> 1281
```

O `compare` da API concorda com o total (1.281, `status: ahead`). Não há caminho que devolva 538. O erro
ficou registrado em `_falhas.md` e no estado; a fila real é de 17 commits, não 218.

## Falhas e limites (resumo)

1. **`Belobug` e `avatarmanz` em 404 pela vigésima sexta hora** — sem leitura, sem delta.
2. **Tabela de pistas do critério 3 inexistente** — oitava execução.
3. **`NVIDIA`: 1.224 commits de ramos laterais** entraram por 6 merges de wave e não foram documentados um
   a um; o que se afirma sobre eles é o que o merge trouxe.
4. **`xcl`: dívida de 449 commits antigos** continua inalcançável pelo `compare`.
5. **`DexNom`: divergência de hash** entre o catálogo (`17de445`) e o corpo do `#183` (`570a941`).
6. **Coleta de mesclados pela API REST**, não pelo `gh pr list --search` do texto do procedimento.
7. **Primeira coleta de PRs por script PowerShell estourou a saída**; foi refeita pela API.

Detalhe completo em `docs/updates/2026-11-30/01/_falhas.md`.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`4d597c6`** — `docs(updates): 2026-11-30 01:00`, 9 arquivos
  (os seis documentos de `01/`, `docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`),
  **548 inserções e 89 remoções**.
- `git push origin public:main`: **sucesso** — `c2f5ec3..4d597c6  public -> main`; `git ls-remote origin
  refs/heads/main` devolveu `4d597c6cf9a7f0a53ff7b8efe4fcd1f5f525d345`, igual ao `git rev-parse HEAD` da
  `public` no momento do push.
- Este parágrafo é o commit de fechamento na `public`, empurrado na mesma branch e recebido pela `main` no
  merge único da execução (`git switch main && git merge --no-ff public`, depois `git push private main`).
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados. O
  `state/watch.json` foi empurrado junto com os documentos: se o push falhasse, os cursores desta hora
  teriam de ser revertidos para reprocessar o mesmo delta — passou, então os cursores valem.
