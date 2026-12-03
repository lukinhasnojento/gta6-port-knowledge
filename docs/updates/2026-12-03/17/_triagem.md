# Triagem de 2026-12-03 17:00

Coleta de `2026-12-03T17:52Z` a `18:0xZ` (UTC real; 14:52 local, UTC-3). Estado lido: `runs: 45`,
`baselined: true`, **7 entradas** em `repos` — nenhuma removida nem acrescentada nesta execução. As
oito restantes dos quinze originais estão declaradas em `gone` desde o take-down de 2026-12-01
(`docs/updates/2026-12-01/takedown-dmca.md`) e não foram consultadas.

## Sanidade (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 7. **Os sete responderam com a branch já
gravada** — `main` em seis e `master` no `holdmysocks/SixNG` — nenhuma divergiu, então nada precisou
ser corrigido antes do delta. Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare`
devolveu `diverged`; todos os sete vieram `ahead` com `behind_by = 0`. Nenhum 403 de rate limit
(core 4.947/5.000 no início).

## Tabela

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `R0Y00/Xbox2Windows` | **655** (`47c30feb`→`adfc0d94`) | **54** acima de `#3521` | **362** | **SIM** (crit. 2: correções no caminho de shader/runtime) | 1 — deep dive |
| `ivall/xcl` | **292** (`9335bc0d`→`a815de93`) | **221** acima de `#3487` | **125** | **SIM** (crit. 2: correções de D3D12.X, VFS, kernelx) | 2 — deep dive |
| `californiaAlmonds/OpenScarlett` | **277** (`48a98fcd`→`4029856e`) | 0 (2 abertas, ambas ≤ `#66`) | 0 | **SIM** (crit. 2: onze `fix(...)` no ABI do SDK) | 3 — deep dive |
| `brcly/TuxBox` | **209** (`f482572a`→`106120ca`) | **15** acima de `#563` | **81** | **SIM** (crit. 2: `#610` "pipeline direct index fix", `#571`, `Fix Miri`) | 4 — deep dive |
| `holdmysocks/SixNG` | **123** (`372403f6`→`02277793`) | 0 | **123** | **SIM** (crit. 2: `fix(...)` em `#675`, `#676`, `#694`, `#706`, `#763`, `#776`, `#788`, `#795`) | fila (5º) |
| `omonkeyz/xbox-emulator` | 0 (`identical`) | **2** (`#397`, `#398`) | 0 | **SIM fraco** (crit. 2 pelo título: IID do GDK 2504) | fila (6º) |
| `stellarr-studio/kelvaroq` | 6 (3 commits + 3 merges já lidos em 2026-11-29/03) | 0 | 3 (já lidos) | **NÃO** (só README) | — |

Comentários por linha:

- **`R0Y00/Xbox2Windows`** — 655 à frente é o maior atraso já medido neste repositório. O `compare`
  devolveu 250 commits (limite da API) entre `66513d80` (2026-12-01T17:05Z) e `adfc0d94`
  (2026-12-03T14:20Z); os outros 405 estão fora da janela devolvida e são contados em `ahead_by`
  apenas. Sinal por **nove merges de PR** no intervalo documentado (oito só de testes unitários de
  `tools/`, um de shader) e por correções no frontend de mesh (`85779052`, `8f769c7e`, `b445b8cd`).
- **`ivall/xcl`** — 292 à frente; os 250 devolvidos datam de 2026-11-25T02:17Z a 2026-12-03T03:01Z.
  Nenhum hash coincide com os 15 já documentados em `docs/updates/2026-11-30/02/xcl.md`: a cadeia
  nova inclui commits antigos que só ficaram alcançáveis depois dos merges de 01:35–01:38Z.
  **221 PRs abertas acima do cursor** — a maior fila de PRs do acervo.
- **`californiaAlmonds/OpenScarlett`** — 277 à frente, 40 deles merge commits. **Zero PRs mescladas
  na janela**: o repositório integra por merge local e push, não pela API de PR. A PR `#66` foi
  criada em 2026-11-27T16:52Z, depois do `last_run` (13:05Z), mas tem número igual ao cursor e por
  isso não conta como "acima".
- **`brcly/TuxBox`** — 209 commits sem um único merge commit: o repositório faz squash, e o número
  do PR aparece no fim da mensagem (`(#557)`, `(#610)`…). As 81 PRs mescladas na janela são esses
  squash commits.
- **`holdmysocks/SixNG`** — 123 commits, 122 deles `chore: bump version` ou features; entrou na fila
  por sinal de correção, mas o teto de 4 já estava ocupado por repositórios com atraso maior.
- **`omonkeyz/xbox-emulator`** — head idêntico ao cursor. As duas PRs novas (`#397`, `#398`, ambas de
  2026-12-03T00:55Z) mapeiam IIDs do GDK 2504; critério 3 não é avaliável (ver `_falhas.md`).
- **`stellarr-studio/kelvaroq`** — os mesmos 6 commits de README de 29/11 e os mesmos 3 merges
  (`#39`, `#40`, `#41`) já lidos. Cursor parado de propósito, como o estado registra.

## Critérios

1. **Defeito do catálogo por hash: não acionou.** Os hashes dos 40 commits documentados de cada um
   dos quatro repositórios (160 no total) e os 250+250+250+209+123+6 hashes das janelas foram
   conferidos contra as 270 hashes de `catalogo/defeitos.csv`: **zero interseção**.
2. **Correção/regressão/reversão: acionou** em `Xbox2Windows`, `xcl`, `OpenScarlett`, `TuxBox` e
   `SixNG` (títulos com `fix`, `Fix`, `regress`, "correcting", "strip", "drop", "refuse" e afins).
3. **PR aberto em área da tabela de pistas: não avaliável.** A tabela de pistas citada no
   procedimento não existe em `docs/automacao/ANALISE_HORARIA.md` nem em nenhum outro arquivo do
   acervo. Décima execução seguida com o mesmo bloqueio.
4. **Atraso > 200 commits: acionou** em `Xbox2Windows` (655), `xcl` (292), `OpenScarlett` (277) e
   `TuxBox` (209) — exatamente os quatro escolhidos.

## Janela

| medida | valor |
|---|---|
| commits à frente dos cursores (soma de `ahead_by`) | **1.562** |
| commits devolvidos pela API (limite de 250 por `compare`) | 1.084 |
| commits documentados nesta execução | **160** (40 × 4) |
| PRs abertas acima dos cursores | 292 |
| PRs mescladas na janela | 571 |
| repositórios triados | 7 |
| repositórios documentados | 4 |
