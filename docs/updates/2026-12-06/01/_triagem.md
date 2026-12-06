# Triagem de 2026-12-06 01:00

Coleta de `2026-12-06T01:07:09Z` a `2026-12-06T01:09:00Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3). Estado lido: `baselined: true`, `runs: 59`, **2 entradas** em `repos` e
13 em `gone`.

| repo | commits atrás | PRs abertos | PRs mesclados | sinal | prioridade |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **2** — `compare/04e806c0...master` = `ahead` (`ahead_by` 2, `behind_by` 0): `71c0a0b5` (`2026-12-06T00:43:37Z`) e `b541c74f` (`2026-12-06T00:49:30Z`); `pushed_at` do repo foi a `2026-12-06T00:49:38Z` | 0 acima do cursor `#819` (0 no total) | **2** depois de `2026-12-05T23:56:26Z` — `#828` (`merged_at` `00:43:38Z`, `merge_commit_sha` `71c0a0b5`) e `#829` (`00:49:30Z`, `b541c74f`), as duas squash de 1 commit; o merge seguinte na página de fechadas é `#827`, exatamente no `last_run` | **SIM** (critério 2) | deep dive 1 |
| `omonkeyz/xbox-emulator` | **0** — `compare/a618736d...main` = `identical` (`ahead_by` 0, `behind_by` 0); head parado em `a618736d` (`pushed_at` `2025-11-25T13:47:56Z`) | 2 acima do cursor `#395`: `#398` (`2026-12-03T00:55:27Z`) e `#397` (`00:55:24Z`), `updated_at` igual ao `created_at` (27 no total) | **0** desde `2026-11-26T04:15:00Z` — a primeira página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`, e nenhuma das 100 tem `merged_at` preenchido | NÃO | fila |
| `Marvisak/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `ivall/xcl` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `R0Y00/Xbox2Windows` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `californiaAlmonds/OpenScarlett` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `Belobug/VIctory-Belobug-AMD` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `DexNom/VIctory` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `uiliannn/VItoriaBr` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `avatarmanz/VIctory-7900XTX` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `fxceless/victory-fork` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `brcly/TuxBox` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `walkthestars/GTA6-Asset-Info` | NAO VERIFICADO — `gone`, HTTP 404 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `stellarr-studio/kelvaroq` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |
| `trustno1-coder/VIctory-NVIDIA` | NAO VERIFICADO — `gone`, HTTP 451 | NAO VERIFICADO | NAO VERIFICADO | — | fora |

## Sinais

- **Soma de `ahead_by` mensurável: 2 commits.** Merges na janela: **2**. PRs abertas novas acima dos
  cursores: **0**. A contagem de PRs mescladas bate com a de commits (2 = 2, as duas squash) e os dois
  `merge_commit_sha` são os dois hashes do head.
- **Critério 1** (hash de defeito do catálogo): não acionou. `71c0a0b5` e `b541c74f` não aparecem nas
  24 linhas do `SixNG` em `catalogo/defeitos.csv`; `71c0a0b5` mexe em `hairexport.rs` (`coat_uvs`) e em
  `model_view.rs` (fallback de pelo de roupa), e nenhum dos 24 defeitos trata de UV island de fio de
  pelo, de UDIM de groom ou de parâmetro de material de pelo de roupa. **D-02** (TOC do RPF9 nunca lido)
  é vizinho de assunto — o fallback existe exatamente para instalação **sem TOC** —, mas o commit não
  lê TOC nenhum: ele só deixa de degradar quando o TOC já faltava. `b541c74f` é bump de versão.
- **Critério 2** (correção/regressão/reversão): **acionou**. O assunto declara `Fix`; pelo diff,
  `71c0a0b5` corrige duas degradações de render: (a) `coat_uvs` passa a medir as arestas UV entre as
  guias ativas e, quando a distância crua passa de `0.15` mas a distância depois do alinhamento inteiro
  módulo 1,0 cabe em `0.15`, mistura as coordenadas alinhadas — antes a mistura era cega e um triângulo
  de guias em tiles UDIM diferentes puxava o fio para o vazio entre ilhas; quando nem o alinhamento
  resolve, o fio passa a usar a guia de maior peso em vez do baricentro; (b) peça de guarda-roupa com
  pelo cai no `coat_glb_with` (fita larga e plana, sem rampa) quando falta `hair_tables.json` ou o
  param set — o ramo foi substituído por `coat_glb_ramped` com `garment_fur_fallback_params`, que emite
  largura ~0,36 mm com taper, `lit = 2.0` e `thick = 0.0`.
- **Critério 3** (PR aberto em área da tabela de pistas): **não avaliável** — a tabela de pistas é
  citada em `docs/automacao/ANALISE_HORARIA.md:232` e não existe em nenhum arquivo do acervo (vigésima
  quarta execução). O `SixNG` não tem PR aberta e as duas do `xbox-emulator` já foram triadas pelo diff
  em horas anteriores.
- **Critério 4** (atraso > 200 commits): não acionou — maior atraso **2**.

**Deep dive nesta execução:** `holdmysocks/SixNG` (1 de 4 slots). `omonkeyz/xbox-emulator` fica com o
cursor parado; o próximo ciclo decide.
