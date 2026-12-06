# Execução de 2026-12-06 22:00

## Data e hora

Coleta de `2026-12-06T22:12:30Z` a `2026-12-06T22:14:35Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `19:12` quando o header marcava `22:12Z`). Diretório de documentos:
`docs/updates/2026-12-06/22/`. Estado lido: `baselined: true`, `runs: 69`, **2 entradas** em `repos` e
13 em `gone`.

**Intervalo desde a execução anterior: 92 min** (`updated` `2026-12-06T20:40:00Z` → coleta
`22:12:30Z`). O slot das **21:00 não rodou** — não há diretório `docs/updates/2026-12-06/21/` nem linha
das 21:00 no `INDEX.md`. Nenhuma janela foi perdida: o cursor `32441a00` do `SixNG` cobriu os três
commits do intervalo pelo `compare`.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `Marvisak`, `ivall/xcl`, `R0Y00/Xbox2Windows`,
  `californiaAlmonds/OpenScarlett`, `DexNom`, `fxceless`, `brcly/TuxBox`, `stellarr-studio/kelvaroq`,
  `trustno1-coder`) e **404** (quatro: `Belobug`, `uiliannn`, `avatarmanz`, `walkthestars`), exatamente o
  que o estado grava. O `ivall/xcl` responde **301** no endpoint antigo e **451** depois do redirect para
  `xcl-dev/xcl`; as entradas só tiveram o `checked_at` atualizado para `2026-12-06T22:14:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um `ahead` e um
`identical`. `repos` continua com **2** entradas do início ao fim da execução: a regra de aborto por
redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; **4.961** de 5.000 no fim. Nenhum 403. Nenhuma falha de
rede.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/22/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **3** (`ahead`, `ahead_by` 3 / `behind_by` 0; head `c2f586be` de `2026-12-06T21:43:07Z`, `pushed_at` `21:43:26Z`) | **0** (a lista `state=open` está vazia; o cursor `#846` foi mesclado nesta janela) | **3** desde `2026-12-06T20:10:23Z` (`#846` `20:34:41Z` em `1152eeae`; `#847` `21:37:35Z` em `6ded2e7d`; `#848` `21:43:07Z` em `c2f586be`; a página de 100 fechadas termina em `2026-12-01T04:08:50Z`, abaixo do `last_run`) | SIM (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` ainda `2026-12-06T16:25:43Z`) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | não |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **3 commits**. Merges na janela: **3**. PRs abertas: **0**. Issues abertas
no `SixNG`: **0** (a `#806` fechou pela `#847` e a `#843` pela `#846`); no `xbox-emulator` nenhuma nova (a
mais recente segue `#400`, de `2026-12-05T09:56:56Z`; a listagem de 30 devolveu 30 itens, total real
>= 30).

**Contagem reconciliada.** 3 commits no `compare` = 3 merges na página de fechadas, um por squash
(`merge_commit_sha` igual ao SHA do commit em todos, e o head `c2f586be` é o merge da `#848`). Sem
divergência a registrar.

**Critério 1** não acionou: nenhum dos três SHAs aparece em `catalogo/defeitos.csv` (grep = 0), e nenhuma
das 24 linhas `D-xx` do `SixNG` trata de formato de textura, prévia de variação de guarda-roupa ou cache
de variação. **Critério 2** acionou: `#846` acrescenta `self.tex_png = self.model.export_tex_png;` nos
dois ramos de `main.rs` — antes só o `tex_dds` voltava do painel da Library, então alternar o PNG ali
deixava o `App.tex_png` velho — e remove o tooltip sobre "untick PNG in the Browser bar", que sobreviveu
ao rename da aba para Archives. **Critério 3** segue **não avaliável** — a "tabela de pistas" citada em
`docs/automacao/ANALISE_HORARIA.md:232` não existe como tabela em nenhum arquivo do acervo (trigésima
quarta execução; a busca por "pistas" em `docs/**/*.md` devolve só o procedimento e as linhas do
`INDEX.md` que registram a ausência). **Critério 4** não acionou: maior atraso **3**.

## Deep dive (passo 3)

**1 de 4 slots usado: `holdmysocks/SixNG`.** Documento em `docs/updates/2026-12-06/22/SixNG.md`, 3 de 3
commits (o teto de 40 não cortou), 0 PRs abertas e 3 merges.

Verificação executada, além da leitura dos patches: os três diffs foram baixados da API de commits com
`Accept: application/vnd.github.diff` e lidos por inteiro; `additions`/`deletions` e listas de arquivos
conferidos por `repos/{o}/{r}/pulls/{n}` e `/files`, batendo com os patches.

NAO VERIFICADO: `cargo test --workspace` (a `#846` alega passar; a `#847` alega `sixng-core` 708,
`sixng-gui` 167 e `sixng-cli` 9 verdes), `python scripts/check_metal_rust_pin.py`, a verificação visual
em GPU que a `#847` alega e o E2E com `packs.rpf`/`anim.rpf` reais.

Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 22:00 (1 repositório com mudança, 3 commits na janela).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `32441a00` → **`c2f586be`** | `846` (parado; 0 abertas) | `2026-12-06T20:10:23Z` → **`2026-12-06T21:43:07Z`** |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 69 → **70**. `backlog` = `["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13
entradas, só com `checked_at` de `2026-12-06T22:14:00Z`. O campo `note` recebeu o parágrafo da execução
22:00 e os dois campos `pendencia` foram reescritos. O JSON foi revalidado com `ConvertFrom-Json` depois
das edições: válido, `repos` com 2 chaves, `gone` com 13, sem BOM.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela trigésima quarta vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): o pedido fala em "triagem dos 14", mas o
   estado só tem dois acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Slot das 21:00 não rodou** (intervalo de 92 min). Nenhuma janela perdida.
4. **Verificação incompleta do deep dive** — testes de `cargo`, checagem de pin do Metal, GPU e E2E retail
   são NAO VERIFICADO nesta hora.
5. **Duas observações de diff com consequência prática** (registradas em `SixNG.md`): `variant_cache_key`
   não inclui `preset`/`preset_colours`/`colour`/`colour_tag`, então variações que só difiram nesses
   campos dividem o diretório `variant_<hash>` e tendem a reusar o GLB umas das outras; e o cache de
   `drawable_variants` é um `static` que nunca é invalidado, sobrevivendo à troca de jogo/workspace.
6. **A linha de 22:00 do `INDEX.md` foi gravada com dupla codificação** e corrigida na mesma execução:
   o texto veio de um arquivo UTF-8 lido com `Get-Content -Raw` no PowerShell 5.1, que decodifica em
   ANSI, e foi reescrito como UTF-8, produzindo `CritǸrio`/`nǜo`. A linha foi regravada a partir da
   leitura correta (`[System.IO.File]::ReadAllText`) e o arquivo revalidado com decodificador UTF-8
   estrito: 0 `U+FFFD`, 0 `Ã`, `não` presente. Correção em `db2f0d3` (`public`) e `efca225` (`main`). O
   `state/watch.json` foi conferido pelo mesmo critério e está em ASCII puro, sem perda.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`adc06b1`** — `docs(updates): 2026-12-06 22:00`, **5 arquivos**
  (2 novos em `docs/updates/2026-12-06/22/`, `docs/updates/INDEX.md`, `state/watch.json` e este
  `state/last-run.md`), **223 inserções e 90 remoções**.
- `git push origin public:main`: **`0fb5e70..adc06b1  public -> main`** — aceito (`exit=0`; o `git`
  escreve o resumo em stderr, o que o PowerShell reporta como `NativeCommandError`).
- Merge `--no-ff` de `public` na `main`: **`13298de`** — `merge updates 2026-12-06 22:00`. Houve
  **conflito em `state/last-run.md`**, como nas horas anteriores: a `main` carregava a seção de
  publicação da hora 20:00, que a `public` não tem, e os dois lados reescreveram o fim do arquivo.
  Resolvido com `git checkout --theirs state/last-run.md` (a versão desta execução) e conferido depois:
  **0 marcadores** (`<<<<<<<`, `=======`, `>>>>>>>`).
- `git diff public main --stat` depois do merge: só `docs/plano/PROMPT_WINDOWS_PHASE.md` (o prompt
  privado), como esperado.
- `git push private main`: **`4109e66..13298de  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.
- Correção de codificação do `INDEX.md` (item 6 acima): commit **`db2f0d3`** na `public`, push
  `bb04bcc..db2f0d3  public -> main`, **cherry-pick** `efca225` na `main` e push
  `9e59f6b..efca225  main -> main` — ambos aceitos, `exit=0`. Sem merge novo (o limite é um por
  execução, já usado em `13298de`).

### Fechamento

- Este fechamento (que muda só este arquivo) vai para a `public` em um commit e é levado à `main` por
  **cherry-pick**, porque o limite da execução é **um merge por execução** e ele já foi usado em
  `13298de`.
