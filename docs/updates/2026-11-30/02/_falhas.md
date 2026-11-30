# Falhas e limites — 2026-11-30 02:00

## Inacessíveis

`Belobug/VIctory-Belobug-AMD` e `avatarmanz/VIctory-7900XTX`: `gh api repos/<o>/<r>` devolve HTTP 404
pela **vigésima sétima hora consecutiva**. Nenhuma leitura, nenhum delta, nenhum cursor tocado. Não
é rate limit: o mesmo token lê os outros treze na mesma execução.

## Não avaliável

A "tabela de pistas" que o critério 3 do procedimento manda consultar continua **inexistente** em
`docs/automacao/ANALISE_HORARIA.md` — nona execução. Toda PR aberta que não caia nos critérios 1, 2
ou 4 fica sem classificação possível, e nesta hora isso significa que a ordem entre `VItoriaBr`,
`Xbox2Windows` e `DexNom` foi decidida por critério 2 explícito e não por área tocada.

## Medições que não fecharam

1. **`ivall/xcl`, dívida de 449 commits.** O estado registra 449 commits de 23/11 a 28/11 que o
   `compare` não alcança. Os 6 commits de ramo desta janela têm data de 24/11 a 28/11, mas chegaram
   por merge agora; não sei dizer se pertencem àquela dívida. Ela continua sem documento e sem
   caminho de medição — o `compare` a partir de `53e85fb1` devolve 11 e nada além.
2. **`fxceless/victory-fork`, cursor de PRs abertas não avança.** Treze PRs criadas depois do
   `last_run` e **nenhuma** com número acima de `#1532`. O cursor de abertos é numérico, então não
   tem para onde ir: as treze estão documentadas em `docs/updates/2026-11-30/02/victory-fork.md` e
   ainda assim vão reaparecer como "novas" no próximo ciclo. É limite do desenho do cursor, não erro
   de coleta, e fica registrado para não ser lido como delta falso nas próximas horas.
3. **`trustno1-coder/VIctory-NVIDIA`, 1.224 commits de ramos laterais.** A hora anterior os
   contabilizou como dívida; eles **não aparecem** no `compare` desta hora porque os merges de wave
   que os trouxeram estão antes do cursor `cec481f4`. O que foi documentado são os 27 do `compare`
   (17 de linha principal, 10 merges). O que se afirma sobre os ramos laterais, em horas anteriores,
   é o que o diff de cada merge trouxe.

## Coleta

- **Merges pela API REST de pulls fechados**, não pelo `gh pr list --state merged --search
  "merged:>=..."` que o texto do procedimento mostra. O `--search` por data de merge perde merges
  nesses repositórios; a paginação por `updated_at` até cair abaixo do `last_run` foi a que fechou
  com a contagem de commits.
- **`compare` com `status=diverged`:** nenhum nesta execução. Não houve histórico reescrito.
- **`last_run` gravado em `02:07:00Z`** nos quatro documentados, que é o início da coleta, e não o
  instante da escrita do estado. A escolha é deliberada: se algum merge entrar entre a coleta e a
  escrita, a próxima hora o vê; o custo é reler uma lista curta de PRs, e nenhum merge fica perdido.

## Corpos de PR não lidos

- `ivall/xcl #3472`: só título.
- `fxceless/victory-fork #1532`: só título.
- `brcly/TuxBox #560`: corpo é o formulário padrão de contribuição; não diz qual teste falhava nem
  por quê.
- `trustno1-coder/VIctory-NVIDIA`: os 35 corpos foram lidos truncados em ~300 caracteres; as
  propostas na tabela são o que está nesse trecho.

## Nada foi executado

Nenhum `cargo test`, nenhum check, nenhuma GPU, nenhum jogo. Todos os números de medição que
aparecem nos documentos (`871 ms`, `3.542 uploads`, `2,6 ms` de kernel, `1.049 → 85 µs`, `26/26`
Lanes) são dos autores das PRs e estão identificados como tal. O que esta rotina afirma por conta
própria é o que o diff faz, não o que ele mede.
