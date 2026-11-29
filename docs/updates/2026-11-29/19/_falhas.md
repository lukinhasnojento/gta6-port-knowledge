# Falhas e limites — 2026-11-29 19:00

## 1. Dois repositórios seguem inacessíveis (vigésima hora)

`gh api repos/Belobug/VIctory-Belobug-AMD` e `gh api repos/avatarmanz/VIctory-7900XTX` devolvem
**HTTP 404** em `repos/` pela vigésima hora consecutiva (18:08Z de 29/11 foi a última contagem
registrada; esta coleta confirmou às 19:08Z). Nada foi medido: `commits atrás`, PRs abertas, PRs
mescladas e sinal estão **NAO VERIFICADO** em `_triagem.md`, e os cursores seguem parados em
`4eb6cfdf` (`a-publier`) e `014d52de` (`main`). Não há número inventado para eles em nenhum arquivo.

## 2. A "tabela de pistas" do passo 2 não existe

`docs/automacao/ANALISE_HORARIA.md` cita a tabela de pistas na linha 233, mas o documento não a
define. O **critério 3** de prioridade ("PR aberto em área da tabela de pistas") não pôde ser
avaliado nesta execução nem nas anteriores. Os candidatos que só tinham PR (sem commit) foram
julgados pelo critério 2 e ficaram na fila.

## 3. A fila herdada do `VIctory-NVIDIA` não fecha

O `compare` a partir do cursor `c7ad22ab` devolve `ahead_by: 1257`, mas só os **250** commits mais
recentes vêm no JSON. Os ~998 do começo da faixa não são devolvidos por esse caminho; avançar o cursor
para a ponta pularia commits sem documento. O cursor ficou **parado** em `c7ad22ab`, e esta hora
documentou apenas os **9** posteriores ao head da execução anterior (`55d06914`).

## 4. `Xbox2Windows`: o número de atraso de 18:00 não se reproduz

Com o mesmo cursor `c4e5785a`, o `compare` devolveu **291** às 18:07Z e **129** agora. As medições
parciais fecham com 129: `c4e5785a...77d63db8` = 122 e `77d63db8...main` = 14. O motivo da diferença
não foi estabelecido (NAO VERIFICADO). Nenhum `compare` devolveu `diverged`, e os hashes documentados
às 18:00 (`d578e06e`, `46689ac3`) continuam ancestrais de `main` (`ahead` com `behind_by: 0`), então
não houve perda de histórico comprovada — mas o número 291 estava errado e a fila real desta hora é de
**61** commits sem documento, não 98.

Além disso, dos 61, só **40** couberam no teto (os mais antigos da fila, `97fcd1eb` a `d396c1e1`).
Ficaram sem documento os 21 mais novos: `80ab69e8`, `6f10a2be`, `d3d0a657`, `d2acde2b`, `a3854d64`,
`ef2b55db`, `75ceff67`, `d518ea38`, `0663f6ed`, `91beb2eb`, `4cd38c90`, `8cfd018c`, `1fdd1f7f`,
`36914379`, `dcb65bb9`, `e0383059`, `03c6ffe0`, `b27cff1b`, `a2fae7ad`, `6f748bfd`, `d3e306a7` — e o
head mudou para `5b86df1d` (19:12:16Z) depois do `compare`.

## 5. Cinco repositórios com sinal ficaram fora do teto de 4

`Marvisak/VIctory` (3 PRs, duas `fix/`), `ivall/xcl` (13 PRs), `DexNom/VIctory` (25 PRs, vinte
`fix/`), `fxceless/victory-fork` (5 PRs) e `uiliannn/VItoriaBr` (2 PRs) têm sinal pelo critério 2, mas
não couberam nos quatro deep dives. Cursor **parado** em todos, como o procedimento manda; o atraso
está registrado em `_triagem.md` e o próximo ciclo decide.

## 6. `kelvaroq`: merges antigos reaparecem na janela

O `last_run` de `stellarr-studio/kelvaroq` está em `2026-11-27T16:52:39Z`, então os merges `#39` e
`#40` (28/11 20:44Z e 29/11 01:52Z) voltam a cair na janela e os 4 commits de README reaparecem como
se fossem novos. São exatamente os já lidos às 03:00; nada foi documentado e o cursor ficou parado.

## 7. O head do `SixNG` mudou durante a coleta

O `compare` pegou `23cb0ef2` (18:56:59Z); a PR `#640` mesclou às `19:09:59Z`, criando `6cbc102b`. O
commit foi lido e documentado nesta execução (é um *bump* de versão), e o cursor avança para ele. Os
outros repositórios tiveram o head reconferido no fechamento; nenhum mudou, exceto o `Xbox2Windows`
(item 4).

## 8. Limites de leitura aplicados

- Patches truncados em **8 linhas `+`/`−` por arquivo** no resumo de cada commit. Arquivos grandes
  (`shadow.rs`, `queue.rs`, `guest_read.rs`, `direct_compute.inl`) foram descritos pela cabeça do diff
  e pela estatística, não linha a linha.
- **Nenhum patch de PR foi lido**: as 93 PRs abertas catalogadas nos quatro documentos (11 + 11 + 0 +
  71) foram descritas por título, corpo e contagem de arquivos/linhas da API.
- **Nada foi compilado, testado ou executado** em nenhum dos repositórios monitorados — são somente
  leitura. As recusas e resultados citados são os que os diffs e os corpos declaram.
- Rate limit: `remaining: 4718` de `5000` no início; nenhuma resposta **403** durante a execução.
