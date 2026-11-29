# Execução de 2026-11-29 22:00

## Data e hora

Coleta de `2026-11-29T22:07Z` a `22:16Z` (UTC real; 19:07–19:16 local, UTC-3). Diretório de documentos:
`docs/updates/2026-11-29/22/`. Estado lido: `baselined: true`, `runs: 40` (gravado como 41), **15
entradas** em `repos` no início e no fim, nenhuma removida nem acrescentada.

O relógio da máquina está em UTC-3: `[DateTime]::UtcNow` deu `22:07:07Z` quando a coleta começou, e a
hora do rótulo sai daí, não de `Get-Date -Format` com `Z` literal.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 15. **Treze responderam com a branch já
gravada**, inclusive `master` (`holdmysocks/SixNG`); nenhuma divergiu, então nada precisou ser corrigido
antes de calcular o delta. **Dois continuam sem resposta**: `Belobug/VIctory-Belobug-AMD` e
`avatarmanz/VIctory-7900XTX` devolvem HTTP 404 em `repos/` pela **vigésima terceira hora** — cursores
parados, triagem NAO VERIFICADO. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum 403 de rate
limit (core 4.807/5.000 no início, 4.832 no fim).

**Um `compare` devolveu `diverged`**, o primeiro em várias execuções: `brcly/TuxBox`. Aplicada a regra 3
— o head novo (`97f21fad`) virou cursor, os 24 commits da cadeia nova foram documentados e o documento
diz que o histórico foi reescrito.

## Triagem (passo 2)

Os 15 foram triados (13 com medição completa). Arquivo: `_triagem.md`. Resumo:

| Repositório | Commits atrás | Abertos acima do cursor | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `brcly/TuxBox` | **24** (`diverged`; **37 atrás**) | **5** (`#546`–`#551`) | **16** | SIM (crit. 2 + reescrita) | sim |
| `R0Y00/Xbox2Windows` | **15** | **5** (`#3515`–`#3521`) | **1** (`#3300`) | SIM (crit. 2) | sim |
| `holdmysocks/SixNG` | **1** | 0 | 0 (`#647` fora da janela) | SIM (crit. 2) | sim |
| `trustno1-coder/VIctory-NVIDIA` | **1.263** (250 no JSON; 3 novos) | **21** (`#3265`–`#3336`) | 0 | SIM (crit. 4) | sim |
| `Marvisak/VIctory` | 0 | 3 | 0 | SIM fraco (só título de PR) | fila |
| `DexNom/VIctory` | 0 | 3 | 0 | SIM fraco (só título de PR) | fila |
| `uiliannn/VItoriaBr` | 0 | 3 | 0 | SIM fraco (só título de PR) | fila |
| `ivall/xcl` | 2 (README) | 0 | 0 | NAO | — |
| `californiaAlmonds/OpenScarlett` | 0 | 0 | 0 | NAO | — |
| `fxceless/victory-fork` | 0 | 0 | 0 | NAO | — |
| `omonkeyz/xbox-emulator` | 0 | 0 | 0 | NAO | — |
| `walkthestars/GTA6-Asset-Info` | 0 | 0 | 0 | NAO | — |
| `stellarr-studio/kelvaroq` | 4 (já lidos) | 0 | 2 (já lidos) | NAO | — |
| `Belobug/VIctory-Belobug-AMD` | — | — | — | NAO VERIFICADO | bloqueado |
| `avatarmanz/VIctory-7900XTX` | — | — | — | NAO VERIFICADO | bloqueado |

Commits na janela: **45** medidos (`TuxBox` 24, `Xbox2Windows` 15, `VIctory-NVIDIA` 3, `xcl` 2, `SixNG`
1). Documentados um a um: **43**. Merges na janela: **17** (`TuxBox` 16, `Xbox2Windows` 1). PRs abertas
catalogadas: **37** (`NVIDIA` 21, `TuxBox` 5, `Xbox2Windows` 5, `Marvisak` 3, `DexNom` 3).

**Critério 1 não acionou:** os 45 hashes de commit e os 17 `merge_commit_sha` foram conferidos contra os
262 tokens de `introduzido`/`corrigido` de `catalogo/defeitos.csv`, zero interseção, inclusive por
prefixo. Critério 2 acionou em três pelo diff (`TuxBox`, `Xbox2Windows`, `SixNG`); critério 4 no `NVIDIA`
(1.263). Critério 3 continua não avaliável: a tabela de pistas não existe no procedimento.

## Deep dive (passo 3)

Quatro documentos, no formato do procedimento, com hash em cada afirmação:

- `TuxBox.md` — 24 commits descritos um a um, 16 merges, 5 PRs abertas. **A hora é da reescrita de
  histórico**: `compare/39463ea5...97f21fad` = `diverged` (24 à frente, 37 atrás); os 37 commits
  documentados de 13:00 a 21:00 saíram do head (`edf498f0` `13:24Z` até `39463ea5` `21:07Z`), e os 24
  novos (22 squashes de PR + 2 commits diretos de `brcly`) estão em cima de `4198b48c`. Conteúdo
  preservado, hashes mortos: `#476` (`72e266bf`) XG no ABI 26100 com oráculo contra a `xg_xs.dll`,
  `#510` (`849225c9`) superfície XCrd devolvendo `E_NOTIMPL`/`FALSE`, `#524` (`a57e21f0`) PSO de stream
  deduplicado com single-flight, `#528` (`b84f2eda`) `GameInputDeviceInfo` de 320 bytes com offsets em
  `static_assert`, `#537` (`d36f45c5`) recibo de evidência a 0 bytes de diferença, `#516` (`e5cf97c9`)
  commit da seção de memória compartilhada dentro do `OnceLock`, `#538` (`f85be382`) `verify` recusando
  binário mais velho que a fonte.
- `Xbox2Windows.md` — 15 commits, 1 merge (`#3300`, `2ff74a6a`, `22:06:33Z`), 5 PRs abertas. A fila de
  21:00 entrou inteira (`#3427`, `ff9dcef0`, `20:13:06Z`) e `v_sin_f16`/`v_cos_f16` entram em
  `binary16_unary()` com `trig_turns()` compartilhado, `packed_half_rne()`, `−0,0` preservado no seno e
  `Inf`/`NaN` → `0x7e00`. Quatro dos 15 commits são merges de `upstream` cujos segundos pais são
  **ancestrais do cursor** (`behind` 77/52/34/7): conteúdo que o acervo já tinha, não trabalho novo.
- `SixNG.md` — 1 commit (`a93398f2`, `#647`) que lê o canal A do `speculartex` como recorte em oito
  hashes de `ped_standard_muv_cutout*`/`alpha*`, com `hardalphablend` e reset da transformação da cabeça
  na recarga de groom. 0 merges na janela porque o `merged_at` (`21:12:40Z`) antecede o `last_run`
  (`21:25Z`).
- `VIctory-NVIDIA.md` — 3 commits (workflow anti-spam `fbe3dc20`, `7995b81b`, `716a0c99`), 21 PRs abertas,
  0 merges. Cursor de commits parado em `c7ad22ab`: 1.263 à frente, 250 posições no JSON, 166 sem
  documento.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 22:00. `state/watch.json`: cursores avançados em `TuxBox`
(`97f21fad`, 24 documentados), `Xbox2Windows` (`2ff74a6a`, 15 documentados) e `SixNG` (`a93398f2`, 1
documentado); `last_pr_number` avançou nesses três e no `NVIDIA` (`#3336`); `last_run` avançou nos quatro
que foram ao deep dive (`22:16Z`); `NVIDIA` ganhou `commit_cursor`/`head_at_run` com o cursor parado;
`runs` 40 → 41; `updated` `22:17:00Z`; `backlog` reconstruído com 7 entradas. Os outros oito repositórios
mantêm cursor parado, como manda o procedimento.

## Falhas e limites (resumo)

1. **`Belobug` e `avatarmanz` em 404 pela vigésima terceira hora** — sem leitura, sem delta, sem baseline.
2. **A `main` do `TuxBox` foi reescrita** e 37 hashes documentados morreram. Não há como restaurá-los: a
   API não oferece mapeamento commit a commit entre as duas cadeias e refazer os documentos antigos com
   os SHAs novos seria inventar correspondência. Registrado em `_falhas.md` e no documento do repositório.
3. **A fila do `NVIDIA` não fecha** (166 sem documento, ~998 fora do alcance do `compare`).
4. **A dívida do `xcl`** (449 commits de 23/11 a 28/11) continua inalcançável pelo `compare`.
5. **A tabela de pistas do critério 3 não existe** — quinta execução seguida.
6. **Teto de 100 na lista de PRs abertas**: em cinco repositórios o total real é ≥ 100.

Detalhe completo em `docs/updates/2026-11-29/22/_falhas.md`.

## Publicação (passo 5)

Um merge por execução, na ordem do procedimento:

- Commit de conteúdo na `public`: **`70e8126`** — `docs(updates): 2026-11-29 22:00`, 9 arquivos
  (`TuxBox.md`, `Xbox2Windows.md`, `SixNG.md`, `VIctory-NVIDIA.md`, `_triagem.md`, `_falhas.md`,
  `docs/updates/INDEX.md`, `state/watch.json`, `state/last-run.md`), **577 inserções e 116 remoções**.
- `git push origin public:main`: **sucesso** — `ed75a8c..70e8126  public -> main`, conferido por
  `git ls-remote origin refs/heads/main` = `70e81262cbd8d4825a828ecf703573e3e0b23958`, igual ao
  `git rev-parse HEAD` da `public`.
- `git switch main && git merge --no-ff public -m "merge updates 2026-11-29 22:00"` e
  `git push private main`: registrados abaixo como fechamento desta execução.
- Nenhum `git reset --hard`, nenhum merge de `main` na `public`, nenhuma escrita nos 15 monitorados.
- O `state/watch.json` foi empurrado **junto** com os documentos: se o push falhasse, os cursores desta
  hora teriam de ser revertidos para reprocessar o mesmo delta. O push passou, então os cursores valem.
- Este parágrafo é o commit de fechamento na `public`, que a `main` recebe no mesmo merge.
