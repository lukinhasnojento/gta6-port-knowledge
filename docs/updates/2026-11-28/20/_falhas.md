# Falhas e desvios — 2026-11-28 20:00

## Repositórios inacessíveis (2)

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX` devolvem **HTTP 404** em
`repos/<owner>/<repo>` e em `users/<owner>` pela **décima quarta hora** consecutiva. Cursores parados
(`4eb6cfdf` / `014d52de`), nada documentado, nenhum dos dois saiu de `repos`. A triagem deles é
NAO VERIFICADO nas três colunas de medição.

## Teto de commits: duas filas que crescem

- `ivall/xcl`: **508 commits** à frente do cursor `10d27297`. O `compare` devolve no máximo 250 commits,
  então a janela lida é menor que a distância real. Documentei os **40 primeiros** (mais antigos) e o
  cursor avança só até `f0409021`: **468 commits** ficam para os próximos ciclos. Nesse ritmo são ~12
  horas só para zerar o `xcl`.
- `trustno1-coder/VIctory-NVIDIA`: **188 commits** à frente de `32ecacfa`; 40 documentados, **148
  pendentes**. O cursor fica em `ca983549`.

Os dois casos são o desenho funcionando como escrito (teto de 40 por repositório por deep dive), mas o
efeito prático é que a documentação por hora não alcança o volume. Não inventei cobertura: o que não
foi lido está marcado como NÃO VERIFICADO nos documentos.

## PRs mesclados sem leitura de conteúdo

- `NVIDIA`: **70 merges** na janela. Li o conteúdo de 24 deles (os que mapeiam para os 40 commits
  documentados); dos outros 46 conferi número, título, `merge_commit_sha` e hora, e **não** li o diff.
- `xcl`: 14 merges, dos quais 13 tiveram estatística e lista de arquivos lidas; o `#3203`
  (+51.948/−8.343 em 102 arquivos) foi descrito pela mensagem e pela lista de arquivos, não arquivo a
  arquivo.
- `Xbox2Windows`: 7 merges, todos com o diff do commit de conteúdo lido.
- `Marvisak/VIctory`: 4 PRs abertos sem commit em `main`; li corpo e lista de arquivos, **não** o diff
  do PR.

## "Tabela de pistas" continua inexistente

`docs/automacao/ANALISE_HORARIA.md` cita a tabela de pistas na linha 233 e não a define em lugar
nenhum. Pelo décimo quarto ciclo, as áreas do critério 3 vieram das seções D de
`catalogo/defeitos.csv` e do corpo dos PRs. Isso é desvio de procedimento, não escolha.

## Semântica de cursor de PRs abertos

`last_pr_number` é o maior número aberto lido, não prova de cobertura: a listagem de abertos traz 50 e,
quando o menor número da janela ainda é maior que o cursor anterior, o total real é ≥ 50. Nesta hora
aconteceu em `xcl` (50 lidos, mínimo `#3136`, cursor `3200` → cursor novo `3208`) e em `Marvisak`
(50 lidos, mínimo `#3733`). Não há como provar que nada abaixo do mínimo ficou de fora.

## Desvios de conteúdo registrados, não resolvidos

- **`005a4427` (xcl)**: o commit "sampled textures go without their top mips while video memory fills
  up" está na faixa documentada, e mais adiante na **mesma faixa não documentada** existe
  `81c0cff2` = `Revert "Merge upstream pull request #2385: D3D12.X: sampled textures go without their
  top mips…"`. Não comparei os dois diffs, então não afirmo qual estado o head tem.
- **`#1444` (NVIDIA)**: o PR afirma que o merge `#669` (`7627be14`, nesta janela) desligou a geração de
  quadros no jogo inteiro. Confirmei que o `#669` altera `bink.rs` (`ca983549`, +37/−12); **não**
  reproduzi o efeito em runtime.
- **`789ee573` (Xbox2Windows)**: commit vazio (`0 arquivos`), só para reexecutar o CI.
- **`#3397` (Xbox2Windows)**: empilhado em `#3386`, então o diff do PR carrega commits de outro PR até
  o merge.

## Interrupção da execução

A coleta foi de `2026-11-28T20:07Z` a `20:14Z`. A escrita dos documentos começou em seguida e foi
**interrompida por um reinício do servidor**; a sessão retomou às `2026-11-29T02:01Z` e terminou os
arquivos que faltavam (`VIctory.md`, este `_falhas.md`, `INDEX.md`, estado) e a publicação. O horário da
pasta continua `20/` porque é a hora da janela coletada, não a da gravação. Consequência: as horas
`21:00` a `01:00` não foram executadas, e o estado que esta execução grava já nasce com seis horas de
atraso em relação ao relógio.

## Rate limit

Nenhum 403. Consumo dentro do orçamento de 5.000/horas; nenhuma chamada repetida em laço após erro.

## Escrita

Somente em `G:\gta6-port-knowledge`. Os 15 monitorados foram apenas leitura de API (`gh api`,
`gh pr list`). Nenhum `git reset --hard`, nenhum merge de `main` na `public`.
