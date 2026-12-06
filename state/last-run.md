# Última execução — 2026-12-06 23:00

**Hora da coleta:** `2026-12-06T23:06:58Z` a `2026-12-06T23:11:14Z` (UTC real pelo header `Date` do
GitHub; o relógio local está em UTC-3 e marcava `20:06` quando o header marcava `23:06Z`). Intervalo de
**52 min** desde a coleta da hora 22:00 (`updated` anterior `2026-12-06T22:14:35Z`).

**Repositórios triados:** 2 ativos (`holdmysocks/SixNG`, `omonkeyz/xbox-emulator`) + 13 em `gone`
reconferidos por HTTP (nove 451 e quatro 404; o `ivall/xcl` responde 301 no endpoint antigo e 451 depois
do redirect). Nenhum voltou.

**Repositórios documentados:** 1 — `holdmysocks/SixNG`, pelo critério 2 (1 de 4 slots usados).

**Commits na janela:** 0. **Merges na janela:** 0. **PRs abertas documentadas:** 1 (`#849`).

**Estado de sanidade:** `default_branch` reconferido nos dois (`SixNG` = `master`, `xbox-emulator` =
`main`, iguais ao gravado); nenhuma correção de branch foi necessária. `repos` tem 2 entradas, igual à
leitura inicial — sem redução, escrita legítima. Nenhum `last_commit` nulo, logo nenhuma baseline.
`compare` dos dois = `identical`, nenhum `diverged`.

**Falhas:** nenhuma falha de coleta, nenhum 403, nenhum retry. Nenhum `_falhas.md` foi criado.

**Registro corrigido:** a triagem da hora 20:00 afirmou "0 issues abertas no SixNG" e a da hora 22:00
"a `#806` e a `#843` foram fechadas". A `#843` fechou às `20:34:42Z`, mas a `#806` **reabriu** às
`22:20:58Z` e a `#833` às `22:20:57Z`, depois da coleta das 22:00 — as duas afirmações estavam corretas
no instante em que foram escritas, mas as issues voltaram a estar abertas nesta janela. Hoje há 3 issues
abertas no `SixNG`: `#806`, `#811` e `#833`.

**Resultado do push:** **sucesso**. `public` (`dbef4e7`, `docs(updates): 2026-12-06 23:00`) foi enviada
como `5981486..dbef4e7 public -> main` para `origin` (repositório público); o `git ls-remote origin main`
devolveu `dbef4e70d4018f078049f90bc317bbff2508a52f`. O `git merge --no-ff public` na `main` **conflitou**
em `docs/updates/INDEX.md` e `state/last-run.md`, porque a `main` carrega commits duplicados dos da
`public` (as correções de codificação de 22:00: `bb04bcc`/`db2f0d3`/`5981486` na `public` e
`9e59f6b`/`efca225`/`697351f` na `main`, mesmo conteúdo com SHAs diferentes). Conflito resolvido tomando o
lado da `public` (`git checkout --theirs`), que é o conteúdo novo desta hora; o merge é `4ad6810`
(`merge updates 2026-12-06 23:00`) e foi enviado como `697351f..4ad6810 main -> main` para `private`.
Depois do merge, `git diff public main --stat` mostra **só** `docs/plano/PROMPT_WINDOWS_PHASE.md`
(48.206 bytes) — o invariante `main = public + prompt` está intacto, e nenhuma linha da `main` foi
mesclada na `public`.

Este parágrafo é gravado no commit de fechamento (`docs(state): ...`), que é a **segunda** rodada de
publicação da hora e existe só porque o resultado do push não pode ser conhecido antes do push: o mesmo
caminho `public` → `push origin public:main` → `merge --no-ff public` na `main` → `push private main` foi
repetido para ele. É a prática que as horas anteriores já registram no histórico (`docs(state):
fechamento da execucao ...`); fora disso, uma única publicação de documentos por execução.

**Estado:** `runs` 70 → **71**; `updated` `2026-12-06T23:11:14Z`; `last_error` `null`.
`SixNG`: `last_commit` `c2f586be` (parado), `last_run` `2026-12-06T21:43:07Z` (parado),
`last_pr_number` 846 → **849**. `xbox-emulator`: cursores parados.

**Rate limit:** 4.919/5.000 no fim da coleta.
