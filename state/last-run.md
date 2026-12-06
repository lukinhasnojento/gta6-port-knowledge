# Execução de 2026-12-06 16:00

## Data e hora

Coleta de `2026-12-06T16:46:59Z` a `2026-12-06T16:52:35Z` (UTC real pelo header `Date` do GitHub; o
relógio local está em UTC-3 e marcava `13:47` quando o header marcava `16:47Z`). Diretório de documentos:
`docs/updates/2026-12-06/16/`. Estado lido: `baselined: true`, `runs: 64`, **2 entradas** em `repos` e
13 em `gone`.

**Intervalo desde a execução anterior: 11 h 33 min** (`updated` `2026-12-06T05:14:00Z` → coleta
`16:46:59Z`). É o maior intervalo desde o de 32 h entre 03/12 `15:30Z` e 04/12 `23:47Z`, e não houve
falha na execução de 05:00 — ela terminou limpa, com push aceito. O buraco é de agendamento, não de
coleta: o cursor antigo (`b541c74f`) permitiu localizar todos os 7 commits pelo `compare`, sem perda de
janela.

## Sanidade do estado (passo 1)

`gh api repos/<o>/<r> --jq .default_branch` foi pedido nos 2 ativos:

- `holdmysocks/SixNG` = `master` e `omonkeyz/xbox-emulator` = `main` — ambos iguais ao gravado, nada a
  corrigir antes de calcular o delta;
- nos 13 de `gone` a chamada devolveu **451** (nove: `DexNom`, `fxceless`, `Marvisak`, `trustno1-coder`,
  `kelvaroq`, `xcl`, `Xbox2Windows`, `TuxBox`, `OpenScarlett`) e **404** (quatro: `avatarmanz`,
  `Belobug`, `uiliannn`, `GTA6-Asset-Info`), exatamente o que o estado grava. Nenhum voltou; as entradas
  só tiveram o `checked_at` atualizado para `2026-12-06T16:47:00Z`.

Nenhum `last_commit` nulo: **não houve baseline**. Nenhum `compare` devolveu `diverged` — um veio
`ahead` (7) e o outro `identical`. `repos` continua com **2** entradas do início ao fim da execução: a
regra de aborto por redução não foi acionada.

**Rate limit.** Só a via autenticada do `gh`; 5.000 de 5.000 no início, **4.954** no fim. Nenhum 403.
Houve **uma falha de rede** (não de rate limit) ao baixar o diff de `8eaf3b2b`
(`wsarecv: tentativa de conexão falhou`); a chamada foi repetida **uma vez** e voltou com 53.730 bytes.
Nenhum retry em laço.

## Triagem (passo 2)

Arquivo: `docs/updates/2026-12-06/16/_triagem.md`.

| Repositório | Commits atrás | Abertos | Mesclados na janela | Sinal | Deep dive |
|---|---|---|---|---|---|
| `holdmysocks/SixNG` | **7** (`ahead`, `ahead_by` 7, `behind_by` 0; cursor `b541c74f` → head `fecdf487` de `2026-12-06T15:02:14Z`, `pushed_at` `16:38:17Z`, `updated_at` `15:08:40Z`) | 1 acima do cursor `#819`: `#840` (`2026-12-06T16:38:43Z`, head `6b90cf88`) | **7** desde `2026-12-06T00:49:30Z`: `#831` `08:42:58Z`→`de7d8809`, `#832` `08:48:32Z`→`12fe9d9e`, `#834` `13:11:03Z`→`8eaf3b2b`, `#835` `13:51:22Z`→`47efd6fd`, `#836` `13:57:09Z`→`fc396114`, `#838` `14:51:34Z`→`e96a085c`, `#839` `15:02:15Z`→`fecdf487`; a página de 100 fechadas por `updated` descendente termina em `2026-12-01T03:03:31Z`, abaixo do `last_run` | **SIM** (critério 2) | **sim** |
| `omonkeyz/xbox-emulator` | **0** (`identical`, head `a618736d`, `pushed_at` `2025-11-25T13:47:56Z`, `updated_at` `2026-12-06T16:25:43Z` sem evento de código na amostra) | 2 acima do cursor `#395` (`#398`/`#397`, de `2026-12-03T00:55Z`, `updated_at` igual ao `created_at`; 27 no total) | **0** desde `2026-11-26T04:15:00Z` (a página de 100 fechadas por `updated` descendente termina em `2025-11-25T13:08:42Z` e nenhuma das 100 tem `merged_at`) | NÃO | não |
| 13 repositórios em `gone` | NAO VERIFICADO (451/404) | NAO VERIFICADO | NAO VERIFICADO | — | fora |

Soma de `ahead_by` mensurável: **7 commits**. Merges na janela: **7**. PRs abertas novas acima dos
cursores: **1**. Issue nova na janela: **1** (`#833`, `2026-12-06T12:31:37Z`).

**O `SixNG` teve `updated_at` (`15:08:40Z`) menor que `pushed_at` (`16:38:17Z`).** O último commit é das
`15:02:14Z` e o último merge das `15:02:15Z`; o push das `16:38:17Z` é anterior ao `created_at` da `#840`
(`16:38:43Z`), compatível com o envio do branch `people/six-251-253-lod0-eyes-tuck-boots-chain` para
abrir a PR. É atribuição por horário, **NAO VERIFICADO** por evento; verificado é que o head não mudou
desde `15:02:14Z`.

**Ruído de metadado no `xbox-emulator`.** O `updated_at` passou de `2026-12-06T01:06:02Z` (valor das
horas 03:00–05:00) para `2026-12-06T16:25:43Z`, sem commit: `compare` `identical` e `pushed_at` intacto
desde `2025-11-25`. Se é `WatchEvent` ou edição de metadado **NAO VERIFICADO**; não houve escrita de
código.

**Issues.** No `SixNG`, a `#833` (`2026-12-06T12:31:37Z`, aberta, 1 comentário) está na janela: camisa
“tucked in” pequena/ignorando o peso do personagem em `packs.rpf#outfit:ped_0x2c2b6db2 outfit 1`, vidro
de óculos sem tint e pedido de nome para `cs_hitman`. A `#825` (`2026-12-05T22:29:32Z`) é anterior ao
cursor. A `#840` declara `Fixes #825` e `Refs #833`. No `xbox-emulator` nada novo: a mais recente segue
`#400` (`2026-12-05T09:56:56Z`), com **31 issues abertas** ao lado das **27 PRs abertas**.

**Critério 1** não acionou: nenhum dos 7 SHAs aparece nas 24 linhas do `SixNG` em
`catalogo/defeitos.csv`. **Critério 2** acionou (`#835`, `#838`, `#834`). **Critério 3** segue **não
avaliável** — a “tabela de pistas” citada em `docs/automacao/ANALISE_HORARIA.md:232` não existe como
tabela em nenhum arquivo do acervo (vigésima nona execução); a `#840` foi lida pelo diff de qualquer
forma. **Critério 4** não acionou: maior atraso **7**.

## Deep dive (passo 3)

**1 dos 4 slots usado: `holdmysocks/SixNG`.**

- Critério 1: não acionou (0 hash de catálogo).
- Critério 2: acionou — `#835` conserta conservação de largura de fio sob orçamento e LOD, `#838`
  conserta ponte de UV0 em malha decimada e amostragem de skin overlay, `#834` conserta AO apagado por
  mapa BC5 de 2 canais.
- Critério 3: não avaliável (tabela de pistas inexistente).
- Critério 4: não acionou (atraso 7).

Documento: `docs/updates/2026-12-06/16/SixNG.md`. **7 commits documentados de 7** — o teto de 40 não foi
alcançado, então não há `commit_cursor`/`head_at_run` novos. A `#840` também foi lida pelo diff
(`+797/−113`, 10 arquivos), pois é PR aberta acima do cursor.

Nenhum `_falhas.md` foi escrito: não houve falha de coleta por repositório. A falha de rede no diff de
`8eaf3b2b` foi recuperada na primeira repetição e não afetou resultado.

## Registro (passo 4)

`docs/updates/INDEX.md` ganhou a linha de 16:00 (1 repositório com mudança).

`state/watch.json`:

| repositório | `last_commit` | `last_pr_number` | `last_run` |
|---|---|---|---|
| `SixNG` | `b541c74f` → **`fecdf4873736f54f7470f5554ac67ba5809989f0`** | `819` → **`840`** | `2026-12-06T00:49:30Z` → **`2026-12-06T15:02:15Z`** (`merged_at` de `#839`) |
| `xbox-emulator` | `a618736d` (parado) | `395` (parado) | `2026-11-26T04:15:00Z` (parado) |

`runs` 64 → **65**. `backlog` = `["omonkeyz/xbox-emulator"]`. `last_error` segue `null`. `gone` mantém 13
entradas, só com `checked_at` de `2026-12-06T16:47:00Z`.

## Falhas e limites (resumo)

1. **Tabela de pistas inexistente** — critério 3 não avaliável pela vigésima nona vez.
2. **13 repositórios inacessíveis** (nove 451, quatro 404): o pedido fala em “triagem dos 14”, mas o
   estado só tem dois acessíveis desde a segunda leva DMCA de 2026-12-03.
3. **Intervalo de 11 h 33 min sem execução** entre 05:00 e 16:00, sem causa determinada nesta máquina. O
   delta não foi perdido (o cursor é por commit), mas a cadência horária não foi cumprida.
4. **Janela de merges do `xbox-emulator`**: a página de 100 fechadas por `updated` descendente não tem
   nenhum `merged_at` preenchido e termina em `2025-11-25T13:08:42Z`, abaixo do `last_run`; a cobertura é
   inferência pela ordenação, não listagem de merges.
5. **Corpos das PRs `#831`–`#839` não lidos**: a documentação se apoia em assunto + diff.
6. **Nada foi executado**: nenhum build, teste, GUI ou asset do jogo — não há clone local dos
   repositórios monitorados nesta máquina.

## Publicação (passo 5)

- Commit de conteúdo na `public`: **`d9973d6`** — `docs(updates): 2026-12-06 16:00`, **5 arquivos**
  (`docs/updates/2026-12-06/16/SixNG.md`, `docs/updates/2026-12-06/16/_triagem.md`,
  `docs/updates/INDEX.md`, `state/watch.json` e este `state/last-run.md`), **268 inserções e 107
  remoções**.
- `git push origin public:main`: **`83e286c..d9973d6  public -> main`** — aceito (`exit=0`; o `git` escreve
  o resumo em stderr, o que o PowerShell reporta como `NativeCommandError`).
- Merge `--no-ff` de `public` na `main`: **`bf9e406`** — `merge updates 2026-12-06 16:00`. Houve
  **conflito em `state/last-run.md`**, porque a `main` carregava o fechamento da execução de 05:00
  aplicado por cherry-pick (`ede9953`) e a `public` não. Resolvido tomando a versão da `public`
  (`git checkout --theirs`): o arquivo é o retrato de uma execução e o de 16:00 substitui o de 05:00.
  Os outros quatro arquivos entraram sem conflito.
- `git push private main`: **`ede9953..bf9e406  main -> main`** — aceito, `exit=0`.
- Nenhum `git reset --hard origin/main`, nenhum merge de `main` na `public`, nenhuma escrita nos
  repositórios monitorados.

### Fechamento

- Este fechamento (que muda só este arquivo) é levado à `main` por **cherry-pick**, porque o limite da
  execução é **um merge por hora** e ele já foi usado em `bf9e406`. É o mesmo procedimento da execução de
  05:00, e a `main` fica com o mesmo conteúdo da `public` sem um segundo merge.
- Consequência: o histórico desta hora tem **um** merge (`bf9e406`) e um commit de fechamento aplicado
  por cherry-pick na `main`.
