# Última execução — 2026-12-07 22:00

**Hora da coleta:** `2026-12-07T22:07:38Z` a `2026-12-07T22:17:14Z` (UTC real pelo header `Date` do
GitHub, que marcava `Mon, 07 Dec 2026 22:07:38 GMT` no primeiro pedido e `22:17:14 GMT` no último; o
relógio local está em UTC-3 e marcava `19:07` quando o header marcava `22:07Z`). Intervalo de
**3 h 35 min** desde a coleta da hora 18:00 (`updated` anterior `2026-12-07T18:32:33Z`): o slot das
19:00, 20:00 e 21:00 não rodou. Nenhuma janela foi perdida — o cursor de commits (`ba3b9baa`) e o de
merges (`2026-12-07T14:20:17Z`) cobrem todo o intervalo.

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404). Nenhum voltou.

**Repositórios documentados:** 1 — `holdmysocks/SixNG`, pelo critério 2 (1 de 4 slots usados).

**Commits na janela:** 5 (`5c25d01c`, `f0d590d0`, `aac98f52`, `803e63cf`, `76d90bf7`). **Merges na
janela:** 5 (`#864`–`#867`; `#853` não existe nesta janela), cada `merge_commit_sha` igual ao SHA do
commit e na mesma ordem do `compare`. **PR aberta documentada:** 1 (`#868`). **Issues:** `#762` fechada
`19:26:40Z` (2 s depois do merge da `#865`), `#858` fechada `22:11:39Z` (1 s depois do merge da `#867`);
`#863` segue aberta; nenhuma issue nova.

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo nenhuma baseline.
`compare` do `SixNG` = `ahead` 5 (não `diverged`); do `xbox-emulator` = `identical`.

**Mudança de head durante a coleta:** a triagem das `22:07-22:09Z` viu `head = 803e63cf` e `ahead_by = 4`
com `#867` e `#868` abertas; a `#867` foi **mesclada às `22:11:38Z`** e o head passou a `76d90bf7`
(`2026-12-07T22:11:37Z`). A coleta foi refeita e o documento cobre os cinco commits. O cursor avança até
`76d90bf7`.

**Falhas:** nenhuma falha de coleta, nenhum 403, nenhum retry, nenhum `_falhas.md`. Rate limit
4.949/5.000 no meio da coleta.

**Verificação do deep dive:** `cargo test -p sixng-core --lib` na árvore do head `803e63cf` (tarball
`codeload` de 4.356.991 bytes em `%TEMP%\sixng-2200-tree`, somente leitura, com o `target/` da
verificação das 18:00 reaproveitado por `CARGO_TARGET_DIR`) deu **731 passed / 0 failed / 7 ignored**
(738 no total), `cargo` exit 0, 2,46 s — 725 → 731, exatamente os 6 `#[test]` novos de `outfit.rs` (2),
`fabric.rs` (1), `peddeco.rs` (1) e `skinoverlay.rs` (2). `python -B -m unittest discover -s
scripts/tests` na árvore do head `76d90bf` (4.364.184 bytes) deu **54 testes, OK** (52 em `803e63cf`
mais os 2 de `#867`). Os 5 diffs da janela foram baixados inteiros por `Accept:
application/vnd.github.v3.diff` (28.594 + 71.185 + 47.007 + 1.019 + 76.430 bytes) e lidos; as
estatísticas vêm de `repos/holdmysocks/SixNG/commits/<sha>`.

**Divergência de contagem (registrada, não arredondada):** a soma das estatísticas por commit dá
**+2400/−178** e o `compare/ba3b9baa...master` dá **+3071/−174** (14 arquivos). A diferença de
**+671/−4** está concentrada em `scripts/blender_helper_constraints.py` (+1258 no `compare` contra +715
no commit `f0d590d0`) e nos dois testes (+325/+140 contra +225/+120) e no `blender_simplify_armature.py`
(+240/−55 contra +232/−59); a árvore do head tem **715** linhas no script, que é o que o commit diz ter
adicionado. O motivo do cálculo do `compare` não foi identificado.

**O que ficou de fora:** `cargo test --workspace` (a alegação de 910 testes em `#868` é do corpo da PR),
`cargo test -p sixng-cli`/`-p sixng-gui`, os testes de Blender com `bpy` de verdade (os testes Python são
puros), a execução de `blender_helper_constraints.py` em Blender 5.3 headless e as medições de
estiramento de malha que a `#867` alega, o E2E com `packs.rpf` real e a renderização em GPU/Blender das
correções de UV/cutout.

**Estado:** `runs` 74 → **75**; `updated` `2026-12-07T22:17:14Z`; `last_error` `null`. `SixNG`:
`last_commit` `ba3b9baa` → **`76d90bf7`**, `last_run` `2026-12-07T14:20:17Z` →
**`2026-12-07T22:11:38Z`**, `last_pr_number` 864 → **868**. `xbox-emulator`: cursores parados.

## Resultado do push

**Commit de documentos `91721ef` (`docs(updates): 2026-12-07 22:00`): sucesso.** A `public` foi enviada
como `b748b7d..91721ef public -> main` para `origin` (repositório público) e `git ls-remote origin main`
devolveu `91721ef055605a076449e729cba1dda3c2f16cce`.

Este commit de fechamento (`docs(state): fechamento da execução 2026-12-07 22:00`) carrega este
parágrafo e é enviado em seguida, na mesma rodada, antes do merge único do ciclo: a `public` recebe o
fechamento, a `main` recebe um único `git merge --no-ff public` e as duas branches são enviadas em
sequência; o `git ls-remote` de cada uma foi conferido no fim.
