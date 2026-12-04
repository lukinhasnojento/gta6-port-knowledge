# Falhas e limites — 2026-12-04 23:00

## 1. Cinco repositórios bloqueados por DMCA (HTTP 451)

`ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`, `brcly/TuxBox` e
`stellarr-studio/kelvaroq` responderam 451 em todas as chamadas de API. A segunda leva de avisos da
Take-Two foi publicada em 2026-12-03 entre `18:05:30Z` e `18:08:13Z`, menos de três horas depois do
fim da coleta anterior.

- **O que não pôde ser feito**: sanidade de `default_branch`, `compare` do cursor, listagem de PRs
  abertas e de PRs mescladas nos cinco. Tudo isso está como **NAO VERIFICADO** na triagem, não como
  zero.
- **O que foi feito**: os cinco saíram de `repos` e entraram em `gone` com `status_http: 451`,
  `reason`, `checked_at`, `dmca_notice` e o cursor preservado. É a exceção prevista no procedimento
  para repositório removido do GitHub; sem ela, a redução de 7 para 2 entradas teria de abortar a
  escrita.
- **Perda**: 946 commits que estavam na fila na última medição ficaram inacessíveis. Não há clone
  local dos cinco neste acervo (não existe `repos/` em `gta6-port-knowledge`).
- Detalhe em [`takedown-dmca.md`](takedown-dmca.md).

## 2. Intervalo de 32 horas entre execuções

A execução anterior fechou às `15:30Z` de 2026-12-03; esta começou às `23:47Z` de 2026-12-04. O
estado não mudou nesse intervalo (`updated` continuava `2026-12-03T15:30:00Z`, `runs: 47`), então a
rotina horária **não rodou** em 32 horas — não é atraso de coleta, é ausência de execução. A janela
de PRs mescladas do `SixNG` é a única que cobre o intervalo inteiro, porque o `last_run` dele estava
em `2026-11-29T23:18Z` e a coleta é por `merged_at`.

Consequência prática: o bloqueio DMCA caiu dentro do intervalo sem execução, e foi descoberto nesta
hora. Nada poderia ter sido salvo pela rotina, mas o acervo ficou 32 h sem triagem.

## 3. Teto de 40 commits no `SixNG`

Dos **138** commits à frente do cursor `372403f6`, **40** foram documentados (`2976b382`–`dca17106`).
Ficam **98** commits e 98 PRs mescladas (`#691`–`#819`, de `2026-11-30T19:44Z` a
`2026-12-04T22:48Z`) para os próximos ciclos. O cursor avança até o 40º commit, não até o head.

## 4. Tabela de pistas inexistente (décima segunda execução)

O critério 3 do deep dive ("PR aberto que toca arquivo de área listada na tabela de pistas") continua
não avaliável: `docs/automacao/` só contém `ANALISE_HORARIA.md`, e o procedimento referencia uma
tabela que não existe. Nesta hora isso não mudou a seleção — só havia dois repositórios acessíveis e
um deles tinha sinal pelo critério 2.

## 5. `omonkeyz/xbox-emulator` fica na fila

Zero commits (`compare` devolve `identical`), duas PRs abertas (`#397`, `#398`, ambas de
`2026-12-03T00:55Z`) que mapeiam IIDs do GDK 2504. Sem o critério 3, o sinal é fraco e o repositório
não entrou no deep dive. O cursor de commits e o `last_run` não avançam.

## 6. Nada foi executado

Nenhum `cargo build`, nenhum `cargo test`, nenhuma execução do GUI, nenhum asset do jogo aberto. As
descrições do `SixNG.md` vêm do diff e das declarações de formato no código; os offsets e contagens
de registro não foram reextraídos de forma independente.

## 7. Limite de leitura da API

`compare` devolve no máximo 250 commits por chamada. Nesta execução a única faixa comparável tinha
138, então não houve corte. Nos cinco bloqueados não houve leitura nenhuma.

## 8. Natureza do `created_at`

O `created_at` do bloco DMCA é o instante em que o GitHub registrou o bloqueio, não necessariamente o
instante em que recebeu o aviso. A ordem dos cinco (`kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`,
`OpenScarlett`) e o intervalo de 2 min 43 s entre o primeiro e o último são o que a API informa.
