# Falhas e limites — 2026-12-03 17:00

## 1. Tabela de pistas do critério 3 inexistente (décima execução)

O passo 3 do procedimento manda priorizar "PR aberto que toca arquivo de área listada na tabela de
pistas". Essa tabela não existe em `docs/automacao/ANALISE_HORARIA.md` — a única menção à palavra é a
própria linha do critério (linha 232) — nem em qualquer outro arquivo do acervo. O critério 3,
portanto, **não foi avaliado** nesta execução, como nas nove anteriores. Os quatro deep dives saíram
pelos critérios 2 e 4.

## 2. `compare` limita a 250 commits e a janela é maior em três repositórios

| repo | `ahead_by` | commits devolvidos | não lidos |
|---|---|---|---|
| `R0Y00/Xbox2Windows` | 655 | 250 | **405** |
| `ivall/xcl` | 292 | 250 | **42** |
| `californiaAlmonds/OpenScarlett` | 277 | 250 | **27** |
| `brcly/TuxBox` | 209 | 209 | 0 |

O endpoint `compare` não pagina (a tentativa com `?per_page=100&page=N` devolveu HTTP 404). Os
commits não lidos são os **mais antigos** de cada faixa e não foram contados nem descritos. O teto de
40 commits por deep dive já cortaria a maior parte deles de qualquer forma; a diferença fica
registrada para que ninguém leia "40 de 655" como se os 615 restantes tivessem sido vistos.

## 3. Backlog do teto de 4 deep dives

Ficaram fora, com cursor parado de propósito:

- **`holdmysocks/SixNG`** — 123 commits, 0 PRs abertas, 123 PRs mescladas na janela. Sinal pelo
  critério 2 (`#675` "fix PSO LRSC root", `#676` "fix dual-source glass alpha", `#694` "fix
  fresh-install PSO hash lookups", `#706` "fix inverted interior parallax", `#763`, `#776`, `#788`,
  `#795`). O atraso é menor que o dos quatro escolhidos; é o 5º da fila.
- **`omonkeyz/xbox-emulator`** — 0 commits, 2 PRs acima do cursor (`#397`, `#398`, ambas de
  2026-12-03T00:55Z). Sinal fraco pelo critério 2 (mapeiam IIDs do GDK 2504).
- **`stellarr-studio/kelvaroq`** — 6 commits, 3 merges, todos de README e já lidos em 2026-11-29/03.
  Sem sinal.

## 4. PRs abertas do `xcl` não catalogadas

221 PRs acima do cursor `#3487`. Só as 45 mais recentes (`#3734`–`#3791`) foram catalogadas; as 176
anteriores (`#3491`–`#3733`) seguem acima do cursor e o `last_pr_number` **fica parado em 3487** para
não perdê-las. Não há corpo de PR lido nesta execução — a coluna "proposta" vem do título.

## 5. `OpenScarlett`: PR `#66` nunca entra como "acima do cursor"

A PR `#66` foi criada em 2026-11-27T16:52Z, depois do `last_run` gravado (13:05Z), mas seu número é
igual ao cursor `last_pr_number = 66`. Pela regra do estado (aberto = `number > last_pr_number`), ela
nunca será catalogada. Só seria resolvida mudando o cursor de PRs abertos para `>=`; não foi feito
nesta execução porque a regra não está no procedimento.

## 6. `kelvaroq` repete o mesmo delta desde 29/11

Os 4 commits de README (`d5b8eac8`, `71aac6f7`, `8a4a9d77`, `6fdf85a5`) e os 2 merges (`#39`, `#40`)
voltam a aparecer em toda triagem porque o `last_run` do repositório está em 2026-11-27 e o cursor
nunca avança (o repositório não tem sinal). O commit `3455729e` e o merge `#41` são de 2026-12-01 e
também só de README.

## 7. Oito repositórios não foram consultados

`Belobug/VIctory-Belobug-AMD`, `avatarmanz/VIctory-7900XTX`, `DexNom/VIctory`,
`fxceless/victory-fork`, `Marvisak/VIctory`, `trustno1-coder/VIctory-NVIDIA`,
`uiliannn/VItoriaBr` e `walkthestars/GTA6-Asset-Info` estão em `gone` com `status_http` 404/451 desde
o take-down de 2026-12-01. Não foram consultados nesta execução; a lista de `repos` (7) não foi
reduzida nem ampliada.

## 8. Nada foi executado

Nenhum `cargo test`, nenhum `ctest`, nenhuma GPU, nenhum título — nem nos repositórios monitorados
(somente leitura) nem no acervo. Todos os números de medição citados nos quatro documentos são os
que os autores puseram nos diffs, testes ou corpos de PR.

## Rate limit

4.947/5.000 no início (2026-12-03T17:52Z), 4.689/5.000 no fim. Nenhum HTTP 403, nenhuma parada por
limite, nenhum retry em laço.
