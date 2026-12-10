# Última execução — 2026-12-10 03:00

**Hora da coleta:** `2026-12-10T03:07:24Z` a `2026-12-10T03:14:12Z` (UTC real pelo header `Date` do
GitHub, que marcava `Thu, 10 Dec 2026 03:07:24 GMT` no primeiro pedido HTTP e `03:14:12 GMT` na
conferência final). Intervalo de **27 h 58 min** desde a execução anterior (`updated` era
`2026-12-08T23:09:16Z`): **não houve nenhuma execução em 2026-12-09** — o diretório mais recente era
`docs/updates/2026-12-08/23/` e `runs` estava em 87. É buraco de **agendamento**, não de coleta: o
cursor antigo recuperou a janela inteira pelo `compare` (`ahead_by` 15, nenhum `diverged`).

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP com `gh api -i` (nove 451 e quatro 404, os mesmos status da execução de
2026-12-08 23:00; nenhum voltou). O procedimento fala em "os 14", mas `state/watch.json` tem **2 entradas
em `repos`** e 13 em `gone` desde a segunda leva DMCA de 2026-12-03 — 15 nomes conhecidos, 2 acessíveis.

**Repositórios documentados:** 1 (`holdmysocks/SixNG`). **1 de 4 slots** de deep dive usados — o critério
2 acionou; os critérios 1, 3 e 4 não.

**Commits na janela:** **15**, todos no `SixNG` (`+8.886/-672`). **Merges na janela:** **15**, um por
commit (squash). **PRs abertas novas:** 0. **Issues novas:** 0.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo **nenhuma baseline**.

**O que entrou (SixNG):** 15 commits, do bump `0.44.2` ao `0.46.0`. `#885` dá ao `FurRig` uma grade
espacial por peça de roupa (`GarmentSurface::mesh_range`) e amarra a fita inteira a um único par
joints/weights pela raiz (`strand_root` = média de `vs[0]`/`vs[1]`); `#886` limita os painéis laterais
(`side_panel_max_width` = `clamp(45 %, 240, 560)`), congela a largura e trunca o preview do `model.json`
em 256 KiB; `#884` troca a regra de `ttpf::fix_mip_counts` que exigia **um único** fit por "todos os fits
com o mesmo offset de mip 0 → maior count" (mip tail compartilhado), faz `lyr0diffusetex`/`lyr0normaltex`
vencerem `lyr1diffusetex` e leva `lyr0uvset`/`lyr1uvset` para `params[3]` e `M.glass[3].xy`;
`#888`/`#892`/`#898` fazem a linha de veículo (`FORMAT` 20→23, `Standout` `3aa9295b`, `--config` por
nome, adesivos `86cdf3df`, wraps `44cc9d8c` com `single_pack_owner`, filtro `is_real_tex` de placeholder
4×4 e paletas de 3 paradas); `#894` troca o flip por triângulo por orientação **por componente conexa**
(arestas de posição quantizadas a 10 µm com `deg == 2`, BFS, voto de área × normal válida) e solda
vértices com `weld_exact_duplicates`; `#896` aplica deblocking 4×4 BC só nas costuras `4k-1 | 4k` e troca
o resize bilinear por bicúbica Mitchell-Netravali no `--bake-res`; `#890`/`#895`/`#891` cobrem rig avulso
(`RigMode` + `--variant`), topologia de pelo 3D (`HairMeshStyle`) e pelo colorido em peça avulsa; `#899`
cria `shops.rs` (2.410 linhas) com catálogo de loja em dois níveis (PSO `f795e8ba` + tatuagem `40e79f52`;
nível B opcional por TOC em `story000.rpf`), `pedlook::merge_catalog_variants` e o CLI `sixng shops`.

**Sinal e critérios:** critério 1 **não acionou** (grep dos 15 SHAs em `catalogo/defeitos.csv` = 0;
`D-22`, `D-24` e `D-03` são vizinhas de assunto, não tocadas); critério 2 **acionou** (`fix` em `#885`,
`#886` e `#884`, `recover` em `#884`); critério 3 **segue não avaliável** (a tabela de pistas é citada em
`docs/automacao/ANALISE_HORARIA.md` linha 232 e não existe como tabela em nenhum arquivo do acervo —
quinquagésima execução; além disso não há PR aberta no `SixNG`); critério 4 não acionou (maior atraso
**15**).

**xbox-emulator:** `compare/a618736d...main` = `identical`; `pushed_at` `2025-11-25T13:47:56Z` e
`updated_at` `2026-12-09T23:49:44Z` (metadado novo, sem escrita; atribuição **NAO VERIFICADO**). 27 PRs
abertas, só `#397`/`#398` acima do cursor `#395`; 0 merges desde `2026-11-26T04:15:00Z` (página de 100
fechadas por `updated` desc termina em `2025-11-25T13:08:42Z` e nenhuma tem `merged_at`); 30 issues + 27
PRs = 57. Cursor parado.

**Falhas:** nenhuma de coleta. Nenhum 403, nenhum retry, nenhum `_falhas.md`. Uma única chamada teve
`wsarecv` resetado pelo host (`pulls?state=open` do `xbox-emulator`) e foi repetida com sucesso uma vez.

**Rate limit:** 4.877/5.000 às `03:14Z` (`used` 123).

**Push:** executado com sucesso. `git push origin public:main` → `05bdfe6..7730e9b public -> main`;
`git switch main` + `git merge --no-ff public -m "merge updates 2026-12-10 03:00"` → merge `528feea`
(um único merge nesta execução); `git push private main` → `4c01c83..528feea main -> main`. Nenhum
force-push, nenhum `reset --hard`, `main` nunca foi mesclada na `public`.

**Concorrência detectada (registro):** às `2026-12-10T03:16:54Z`, seis segundos depois do commit desta
execução, **outro processo reescreveu `state/watch.json`** no diretório de trabalho com uma versão
própria (mesmos cursores — `0bfaefb7` / `2026-12-10T03:04:08Z` / 872 e `a618736d` —, `updated` e
`checked_at` `2026-12-10T03:11:05Z`, texto de `pendencia` e da `note` diferente, citando uma verificação
por `codeload` de 4.472.803 bytes e rate limit 4.892/5.000). Ou seja: havia **duas execuções da mesma
hora em paralelo**. Esta execução publicou primeiro; a versão do outro processo foi preservada em
`%TEMP%\watch-concorrente-0316.json` e **não foi adotada nem publicada aqui**, porque o conteúdo dela não
foi verificado por mim. Nenhum fato desta execução depende dela. Vale conferir o agendamento: a rotina
deve ter uma instância por hora.

**Estado:** `runs` 87 → **88**; `updated` **`2026-12-10T03:14:12Z`**; `last_error` `null`. Cursores do
`SixNG`: `last_commit` `0af362f1` → **`0bfaefb7924dff4c2676ccef46741d4d8988bb54`**, `last_run`
`2026-12-08T18:16:22Z` → **`2026-12-10T03:04:08Z`** (`mergedAt` de `#899`), `last_pr_number` parado em
**872**. `xbox-emulator` parado em `a618736d` / `2026-11-26T04:15:00Z` / 395. Os 13 `gone` tiveram
`checked_at` atualizado para `2026-12-10T03:14:12Z`.

**NAO VERIFICADO:** nada foi compilado nem executado — `cargo test --workspace`,
`cargo test -p sixng-core --lib`, `check_metal_rust_pin.py`, o E2E com `packs.rpf` real e os checks de CI
das 15 PRs ficaram de fora. As afirmações de PR que o diff não confirma (`Fixes #878`; a relação de
`#899` com a issue `#875`) permanecem como alegação do autor. Nenhuma medição de conteúdo foi feita: se o
deblocking reduz artefato em textura real, se a solda de vértices reduz contagem de vértice em modelo
retail e se `WrapSpec` casa com os wraps reais de `vehicles.meta` exigem rodar contra os packs.

## Lado da outra execução (a que começou às `03:04:45Z`)

A execução descrita acima e a que escreveu os documentos publicados são **duas instâncias da mesma
hora**, e a colisão precisa ficar registrada com os dois lados:

- **Coleta:** `03:04:45Z` a `03:11:05Z` (UTC real pelo header `Date`). Leu o mesmo estado publicado
  (`runs: 87`, `updated` `2026-12-08T23:09:16Z`, 2 entradas em `repos`, 13 em `gone`) e chegou aos
  **mesmos cursores**: `compare/0af362f1...0bfaefb7` = `ahead` 15/0, 15 merges = 15 commits, 0 PRs
  abertas, `open_issues_count` 1 (`#875`), `xbox-emulator` `identical` em `a618736d`, `gone` com nove
  451 e quatro 404. Não houve divergência de apuração entre as duas.
- **Escrita:** `docs/updates/2026-12-10/03/_triagem.md` às `03:13:09Z` e `.../SixNG.md` às `03:15:33Z`,
  mais uma linha em `docs/updates/INDEX.md`. Às `03:16:48Z` a outra execução fez
  `git add docs/updates state` e o commit `7730e9b` **capturou os dois documentos desta**, não uma
  segunda cópia; às `03:18:30Z` veio `7d4147c` ("corrige grafia"), que mexeu **apenas na linha de
  `INDEX.md` da própria outra execução** (`qüinquagésima` → `quinquagésima`), não no texto publicado
  desta. Ou seja: o que está publicado em `docs/updates/2026-12-10/03/` é o texto desta execução, sem
  revisão da outra.
- **Duplicação corrigida:** aquele commit levou **duas** linhas `2026-12-10 03:00` para o `INDEX.md`
  (uma de cada execução). Esta execução removeu a linha excedente e manteve a que descreve o documento
  publicado, deixando **uma** linha. Commit `docs(updates): 2026-12-10 03:00 (remove linha duplicada)`.
- **Estado:** a versão de `state/watch.json` gravada por esta execução (com `updated` `03:11:05Z`, a
  `pendencia` própria e a `note` emendada) foi **descartada** com `git checkout -- state/watch.json`:
  como os cursores eram idênticos, prevalece a versão publicada pela outra execução
  (`updated` `2026-12-10T03:14:12Z`). `runs` fica em **88**, não 89 — duas instâncias para a mesma hora
  não devem contar duas vezes no contador.
- **Lição para o agendamento:** o slot de 2026-12-10 03:00 disparou duas vezes com ~2 min de diferença
  (uma começando `03:04:45Z`, outra `03:07:24Z`). Enquanto as duas leem o mesmo estado e o mesmo delta o
  resultado converge, mas a escrita de `state/` e do `INDEX.md` não é atômica: numa hora em que uma
  avance o cursor e a outra não, a última a publicar sobrescreve o cursor da primeira. Vale travar a
  rotina (uma instância por hora) ou gravar um `state/run.lock` antes da coleta.

## Resultado da publicação (ciclo de conciliação)

- `git switch public` (já estava nela) → `git add docs/updates state` → commit **`c12a05d`**
  `docs(updates): 2026-12-10 03:00 (remove linha duplicada do INDEX)` (2 arquivos, +32/−1: uma linha
  removida do `INDEX.md` e a seção acima em `state/last-run.md`).
- `git push origin public:main` → **`7d4147c..c12a05d  public -> main`**, sem force.
- `git switch main` → `git merge --no-ff public -m "merge updates 2026-12-10 03:00"` → merge
  **`4aa36b4`** (o `main` estava em `528feea`, o merge da outra execução).
- `git push private main` → **`528feea..4aa36b4  main -> main`**, sem force.
- **Desvio registrado:** esta execução precisou de **dois ciclos de publicação** para a mesma hora — o da
  outra instância (`7730e9b` + merge `528feea` + `4514351` + `7d4147c`) e este (`c12a05d` + merge
  `4aa36b4`) —, contra a regra de "um merge por execução". A causa é a colisão de agendamento descrita
  acima: a primeira publicação saiu com o `INDEX.md` duplicado, e corrigi-lo sem reescrever história
  publicada exigia um commit novo. Nenhum `reset --hard`, nenhum force-push, `main` nunca mesclada na
  `public`.
- **Estado final:** `state/watch.json` com `updated` `2026-12-10T03:14:12Z`, `runs` 88, `last_error`
  `null`, `SixNG` em `0bfaefb7` / `2026-12-10T03:04:08Z` / 872 e `xbox-emulator` em `a618736d` /
  `2026-11-26T04:15:00Z` / 395; `INDEX.md` com **uma** linha para 2026-12-10 03:00.


