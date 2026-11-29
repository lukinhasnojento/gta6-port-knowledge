# holdmysocks/SixNG — atualização de 2026-11-29 18:00

## Resumo

Dois commits entre o cursor `c931221e` e o head `4e8ac780`: o conserto `SIX-211` do Map 3D (`aa518e3f`, o
`#635`) e o carimbo de versão `0.18.1` (`4e8ac780`, o `#636`). Os dois são merges da janela (pós-`last_run`
de `17:12Z`), ambas com o mesmo hash do commit e do merge — o repositório entrega por squash/rebase. Não
há PR aberta.

## Commits novos (2)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `aa518e3f` | Brandon Villar | map3d: fix ultrawide GPU spill loop, terrain roof flashes, and SLOD1 dead zone (SIX-211) (#635) | Três frentes, 258 linhas adicionadas e 81 removidas em três arquivos. **Derramamento de VRAM** (`map3d.rs`, +206/−23): `Map3D` ganha `gpu_spill_streak`, contador de checagens consecutivas que mostram derramamento real para RAM de sistema, ao lado de `gpu_shared0`/`gpu_cap`/`gpu_real` — antes uma leitura isolada bastava para acionar o ciclo de despejo, que num ultrawide (mais alvo de render, mais pressão) entrava em laço. **Faixa do SLOD1** (`map_cells.rs`, +16/−2): quando `hd_fallback` está ligado, o início da faixa primária de nível 2 passa a ser `rn[1].min(rn[0] * 1.75) * 0.92` em vez de `rn[1] * 0.92`, com comentário mandando manter em sincronia com `map3d.rs` — é a zona morta em que nem o HD de fallback nem o SLOD1 desenhavam. **Telhados piscando** (`world3d.rs`, +36/−56): as duas pirâmides de altura (telhado e chão) viram **uma** pirâmide de chão filtrada por abertura morfológica de ~100 m, e todo nó do passe de cobertura (`stencil == 0`) passa a ser desenhado ligeiramente **abaixo** da superfície, para os modelos streamados e as ruas SLOD vencerem o teste de profundidade e o terreno só preencher vazio real e horizonte distante. |
| `4e8ac780` | Brandon Villar | Version 0.18.1 (#636) | Só versão: `[workspace.package] version = "0.18.1"` no `Cargo.toml` e as três entradas de `sixng-cli`, `sixng-core` e `sixng-gui` no `Cargo.lock`, de `0.18.0` para `0.18.1`. |

## Pull requests abertos (0)

Nenhuma. A última aberta (`#635`) foi mesclada às `17:19:35Z`.

## Pull requests mesclados (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#635` | map3d: fix ultrawide GPU spill loop, terrain roof flashes, and SLOD1 dead zone (SIX-211) | `aa518e3f` (`17:19:35Z`) | O commit de conteúdo é o próprio merge: as três correções descritas acima, em `map3d.rs`, `map_cells.rs` e `world3d.rs`. O título promete três sintomas e o diff entrega os três — nenhum arquivo de teste acompanha. |
| `#636` | Version 0.18.1 | `4e8ac780` (`17:39:16Z`) | Carimbo de versão em dois arquivos, 4 linhas alteradas. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum hash da janela aparece nas 24 entradas de `SixNG` em `catalogo/defeitos.csv`
  (381 tokens, conferência por prefixo nos dois sentidos).
- **Abre defeito novo?** Nada no diff. O conserto de `world3d.rs` **substitui** o modelo de duas
  pirâmides (telhado e chão) por um único campo de chão com abertura de 100 m: é mudança de heurística de
  terreno, não de contrato, e o commit não traz fixture que compare altura antes/depois.

## Confiança

Verificado por API: `default_branch` (`master`), head, `compare c931221e...master` (`ahead 2`, 2 commits,
5 arquivos), lista de PRs abertas (vazia) e a página de fechadas com `merged_at`/`merge_commit_sha`. Os
dois commits foram lidos por `repos/holdmysocks/SixNG/commits/<sha>` com patch por arquivo (truncado em
900 caracteres por arquivo, o suficiente para o que aqui se afirma). Não verificado: build, execução do
GUI ou qualquer medição de quadro/VRAM; os sintomas (laço de derramamento, zona morta do SLOD1, telhados
piscando) são o que o autor declara no título e nos comentários do diff, não algo reproduzido aqui.
