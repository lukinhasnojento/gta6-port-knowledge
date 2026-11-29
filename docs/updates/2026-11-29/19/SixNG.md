# holdmysocks/SixNG — atualização de 2026-11-29 19:00

## Resumo

Quatro commits novos na `master`: os três de jogo (`9c507f55`, `5ab57cbd`, `23cb0ef2`, entre 18:29:41Z
e 18:56:59Z) e o merge de versão `6cbc102b` ("Version 0.19.0", #640), que entrou às 19:09:59Z — depois
do `compare` desta execução, mas antes do fechamento, e por isso está lido e documentado aqui. Todos
os três commits de jogo são SIX-211 (mapa 3D). Nenhuma PR ficou aberta: a única que existia (`#640`)
mesclou durante a hora.

## Commits novos (4)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `9c507f55` | Brandon Villar | Map 3D visuals: lift dark shaded skyscrapers, low-E glass reflections, urban horizon bounce & cell emissive parity (SIX-211) (#637) | 2 arquivos, +36/−21. `atmo.wgsl`: o termo de *bounce* do ar sobe de `0.65` para `0.78` e o *wall bounce* de `0.12` para `0.22`, com o comentário reescrito ("keeps +y open-sky shadows crisp while preventing dark shadowed vertical skyscrapers from crushing into black"). `shader.wgsl`: o chão sob o horizonte passa a ser mistura entre a amostra do céu no horizonte (`textureSampleLevel(t_sky, …)`) e o chão iluminado, com `smoothstep(0.0, -0.35, d.y)` no lugar do salto em `d.y = 0`; o ganho do chão vai de `0.7` para `0.95`. |
| `5ab57cbd` | Brandon Villar | map3d: fix 16,952 unsuffixed DD floating models and enable native 6-tier GTA LODs (SIX-211) (#638) | 4 arquivos, +274/−89. `map2d.rs`: o `bake_id` do cache de célula passa a misturar a constante de versão `0xdd02_0001`, para caches antigos de dicionários sem `#member` reconstruírem; `mapbake.rs` deixa de exigir `model_id` vazio para registrar o arquétipo. `map3d.rs` traz tabelas novas `NATIVE_LO = [0, 130, 450, 1000, 2000, 6000]` e `NATIVE_HI = [175, 450, 1100, 2200, 6500, 22000]` (medianas de 119 mil placements) e desliga `hd_fallback`. `map_cells.rs` soma `drawn_per_band[6]`, protege `k` com `max(1e-3)` e calcula `rmax_unit` a partir de `radii[5]`. |
| `23cb0ef2` | Brandon Villar | Map 3D: Phase 1 hardware ray-traced sun/moon shadows via wgpu 30 ray queries (#639) | 4 arquivos, +754/−29. Novo `crates/sixng-gui/src/gpu_rt.rs` (545 linhas): BLAS construído direto sobre os buffers de vértice/índice do pool (`BufferUsages::BLAS_INPUT` quando `EXPERIMENTAL_RAY_QUERY` existe), TLAS por instância. `render3d.rs` (+173/−27) guarda `rt_id`, `rt_n_verts` e `rt_transforms` por modelo; `main.rs` só liga a rota quando o adaptador anuncia a feature e `SIXNG_RT_SHADOWS` não é `0`/`false`/`off`, caindo nas 4 cascatas CSM no resto. |
| `6cbc102b` | Brandon Villar | Version 0.19.0 (#640) | 2 arquivos, +4/−4: `Cargo.toml` e três entradas de `Cargo.lock` passam de `0.18.1` para `0.19.0`. Nada além da versão. |

## Pull requests abertas (0)

Nenhuma. A `#640` estava aberta no início da coleta e mesclou às `19:09:59Z` (ver abaixo).

## Pull requests mescladas (4)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#637` | Map 3D visuals: lift dark shaded skyscrapers, low-E glass reflections, urban horizon bounce & cell emissive parity (SIX-211) | `9c507f55` (18:29:42Z) | Só os dois shaders de atmosfera/céu; os números de ganho e a transição de horizonte são o diff inteiro. |
| `#638` | map3d: fix 16,952 unsuffixed DD floating models and enable native 6-tier GTA LODs (SIX-211) | `5ab57cbd` (18:55:23Z) | `map2d.rs`, `map3d.rs`, `map_cells.rs`, `mapbake.rs`: sal de versão no `bake_id`, tabelas `NATIVE_LO`/`NATIVE_HI`, `drawn_per_band` e a remoção do `hd_fallback`. |
| `#639` | Map 3D: Phase 1 hardware ray-traced sun/moon shadows via wgpu 30 ray queries (SIX-211) | `23cb0ef2` (18:57:00Z) | `gpu_rt.rs` novo mais `gpu_draw.rs`, `main.rs` e `render3d.rs`; rota opcional, com CSM como padrão em adaptador sem ray query. |
| `#640` | Version 0.19.0 | `6cbc102b` (19:09:59Z) | Bump de versão em `Cargo.toml`/`Cargo.lock`. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash. Dos 24 defeitos do `SixNG`, só dois têm hash em `corrigido`
  (`b7fbe3a` em D-01, `839e852` em D-03); nenhum dos quatro hashes desta hora é prefixo deles.
- **Mesma área, sem prova:** `5ab57cbd` corrige "16.952 unsuffixed DD floating models", área de
  **D-01** ("recurso RAGE dividido em duas entradas de índice (modelos vazios)"). A mensagem fala de
  modelos flutuantes sem sufixo, não de índice dividido, e o commit não cita D-01 nem `b7fbe3a`;
  não foi contado como correção do defeito catalogado.
- **Abre defeito novo?** Nada declarado. `23cb0ef2` acrescenta uma rota de ray tracing opcional; o
  diff não indica queda para hardware sem a feature além do CSM já existente.

## Confiança

**Verificado pelo diff:** os três commits de jogo e o merge de versão foram lidos pela API REST
(`repos/holdmysocks/SixNG/commits/<sha>`), com arquivos, `+`/`−` e trecho de *hunk*. O estado `MERGED`
e o `merge_commit_sha` de `#640` (`6cbc102b`) foram conferidos por `gh pr view 640`; `#637`–`#639` por
`merged_at` e `merge_commit_sha` na listagem de PRs fechadas.

**Não verificado:** (1) os patches foram truncados em 8 linhas `+`/`−` por arquivo — `23cb0ef2` tem
754 linhas de adição e foi descrito pela cabeça do diff (doc do módulo novo, usos de `BLAS_INPUT`,
a condição de habilitação), não linha a linha; (2) nenhum teste, build ou execução foi feito aqui, e o
`wgpu 30`/`EXPERIMENTAL_RAY_QUERY` é o que o código supõe, não o que se mediu; (3) a correção de
"16.952 modelos" é o que a mensagem e o diff declaram (sal de versão no `bake_id`), não uma contagem
reproduzida.
