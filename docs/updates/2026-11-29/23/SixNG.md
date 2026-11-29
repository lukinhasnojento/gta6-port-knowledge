# holdmysocks/SixNG — atualização de 2026-11-29 23:00

## Resumo

Um commit e uma PR mesclada na janela. `#649` (`372403f6`, `merged_at` `22:23:29Z`) substitui o padrão
`OnceLock<Result<T, String>>` — que fixava o primeiro resultado, inclusive erro, pela vida do processo —
por um `WorkCache` com geração, e para de gravar no `settings.json` o caminho portátil automático
(`<pasta do exe>/work`), para que uma instalação nova não herde o work dir da instalação antiga. Nenhuma
PR aberta.

## Commits novos (1)

`compare/a93398f2...372403f6` → `ahead_by: 1`, `behind_by: 0`, `status: ahead`.

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `372403f6` | holdmysocks | fix(gui,core): refresh work dir caches and stop pinning stale portable paths (Refs #648) (#649) | +297/−90 em 9 arquivos. Em `sixng-core/src/names.rs`, `WORK` deixa de ser `OnceLock<PathBuf>` e vira `RwLock<Option<PathBuf>>` com um `WORK_GEN: AtomicU64`; nasce `WorkCache<T>` (`get_or_try_init`), que invalida o valor quando a geração do work dir muda — ao contrário do `RetryOnce` removido de `bodyshape.rs`, que guardava `Ok` para sempre. `headskin.rs`, `partskin.rs`, `pedlook.rs`, `skinspec.rs` e `shaderfx.rs` trocam o `OnceLock<Result<…>>` estático pelo `WorkCache`. Na GUI (`main.rs` +162/−12, `pages.rs` +21/−2), `same_path()` normaliza componentes (case-insensitive no Windows) e `settings()` só persiste `work`/`out` quando diferem do padrão `fallback_work_dir()`/`<work>/out` |

## Pull requests abertas (0)

Nenhuma PR aberta no repositório no momento da coleta.

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#649` | fix(gui,core): live work-dir switching and stale portable work path fallback (Refs #648) | `372403f6` (`merged_at` `22:23:29Z`, `merge_commit_sha` igual ao commit) | Entrou como squash de um commit só. A promessa do título ("troca de work dir em tempo real" e "fallback de caminho portátil obsoleto") corresponde ao diff: a geração em `WORK_GEN` invalida os caches derivados do work dir, e a GUI deixa de escrever o padrão no `settings.json`. O commit referencia `#648` sem fechá-la (`Refs`), coerente com um conserto parcial |

## Cruzamento com o catálogo

- **Corrige `D-xx`? Não por hash.** O hash `372403f6` foi conferido contra os 262 tokens de
  `catalogo/defeitos.csv`: zero interseção.
- **Por área, hipótese e não catálogo:** o catálogo do `SixNG` registra `D-04` ("modelo antigo exibido sob
  o nome novo — corrida de carregamento assíncrono") e `D-19` (`extract --force` não reescrevia texturas
  compartilhadas). O defeito desta hora é outro: cache derivado do work dir que sobrevive à troca de work
  dir e caminho padrão gravado em `settings.json`. É a mesma **classe** de `D-04` (estado derivado que não
  acompanha a fonte), sem ser o mesmo caminho de código nem o mesmo hash.
- **Abre defeito novo? Nenhum identificado.** `WorkCache` continua guardando `T` com `Box::leak` (como o
  `RetryOnce` antigo): trocar de work dir não libera a tabela anterior, apenas para de reutilizá-la. Em
  sessão que troca de pasta muitas vezes isso é retenção de memória, e o diff não tem `Drop` nem limite —
  registrado como observação, sem linha no catálogo.

## Confiança

**Verificado por API:** `compare` `ahead_by` 1 e `behind_by` 0; o hash, autor, data, `stats`, lista de
arquivos e patch de `372403f6` (todos os 9 arquivos); `merged_at` `22:23:29Z` e `merge_commit_sha` de
`#649`; zero PRs abertas.

**Não verificado:** nada foi compilado nem executado; a afirmação sobre retenção por `Box::leak` vem da
leitura do `WorkCache` no diff, não de medição. Não abri a issue `#648` (só a referência no assunto).
