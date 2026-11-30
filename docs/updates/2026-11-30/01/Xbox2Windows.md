# R0Y00/Xbox2Windows — atualização de 2026-11-30 01:00

## Resumo

Único repositório com delta de código na hora: `#3376` foi mesclada às `00:41:42Z` e virou o commit
`47c30feb`, um squash de 7 commits com 8 arquivos (+129/−37). O que ele faz é tirar a política de
seleção de planos do caminho inline do apresentador e **sempre reservar a capacidade máxima de planos**
no compositor da janela, com recuo para um plano se o pipeline de blending não for criado. O padrão
continua sendo plano 0 sozinho: a revisão da PR derrubou a virada de padrão. Nenhuma PR mesclada além
dessa, e 8 PRs abertas acima do cursor `#3521`, nenhuma criada depois de `00:00Z`.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `47c30feb` | Roland Edi | `runtime: draw every plane under the composite switch (#3376)` | Um pai só (`2ff74a6a`), ou seja, é o squash dos 7 commits da PR. `present_planes.h` ganha `PlaneSelection` e a função pura `select_presented_planes(planes, wanted, composite)`: `X2W_PRESENT_PLANE=<n>` mantém só o plano n e vence o switch, `n` além da contagem cai no plano 0, `composite` liga `all`, senão plano 0. `window_plane_capacity.h` é novo (13 linhas) e fixa `window_present_max_planes = 4`. Em `d3d12_present.inl`, `window_planes` passa a ler essa constante e `create_window_presenter` passa a **tentar de novo com capacidade 1** quando `compositor.create` falha com capacidade > 1 (antes uma falha no pipeline de blend desabilitava a janela de saída inteira). Em `d3d12_xs_device.cpp`, `queue_present` deixa de passar `present_composite_enabled() ? window_planes : 1` e passa `window_planes` sempre — a capacidade é fixada no primeiro present, então um primeiro present de um plano capava todos os seguintes em um plano. `presented_planes` usa `select_presented_planes` no lugar do ternário inline. `tests/startup_present_planes_check.cpp` (+38) ganha as linhas de seleção e de capacidade, e o modo `--control` (política antiga: plano 0 sozinho, capacidade 1) tem de imprimir `FAIL`. `docs/startup-runtime.md` (+26/−17) e os dois CMake acompanham. |

## Pull requests abertos (8 acima do cursor `#3521`; 0 criadas desde 00:00Z)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3522` | startup: use cached native compute frontend results before translating live | **Draft** (`21:11Z`). No primeiro `Dispatch` de slot 67, `translate_compute_natively` procura um frontend em cache (`<cache>\native`) via `lookup_compute_frontend` com a chave de `slot67_digest` antes de traduzir; `hit/missing/identity_mismatch/invalid`, só `hit` evita a tradução. 8 arquivos, +195/−40. Refs #2935. | Não |
| `#3523` | pixel uav: size the view record against its own width, not the desktop struct | `resolve_pixel_uavs()` comparava a largura do record com `sizeof(D3D12_UNORDERED_ACCESS_VIEW_DESC)`; o record é `ViewRecord::uav_desc_bytes` (40 B), mas o header do Agility SDK 1.620.2 faz a struct ter 48 B — todo pixel UAV descrito era julgado truncado e **todo draw de pixel UAV recusado**. Passa a medir pela largura do próprio record. 1 arquivo, +7/−2. Medido em `2ff74a6a` + cherry-pick. | Não no catálogo; é correção de recusa em massa |
| `#3524` | native: fold `s_brev_b32` and `s_bfe_u32` with constant operands | `gfx1013_compute_native.cpp` passa a dobrar `s_brev_b32` (fonte constante) e `s_bfe_u32` (duas fontes constantes), com a mesma regra do lowering DXIL; antes davam símbolo desconhecido e um sampler literal com `0x80000000` no word 3 era recusado como `nonconstant sampler`. 3 arquivos, +63/−3. Refs #3224, #3023; substitui #3517. | Não |
| `#3526` | native: accept CLAMP_BORDER on level-zero comparison samplers | Sampler de comparação literal em compute nativo só era aceito com CLAMP_LAST_TEXEL nos dois eixos; passa a aceitar CLAMP_BORDER (6) em U, V ou ambos, com duas recusas próprias (border REGISTER sem cor estática; gather4_c_lz e LOD implícito sem modelo de borda). 3 arquivos, +122/−34. | Não |
| `#3527` | native: admit fixed pixel entries with zero or more than seven interpolants | `prepare_direct_graphics` recusava contagem de interpolantes 0 ou > 7 e pares de endereço fora de `0x0002`/`0x0002` e `0x8002`/`0x0302`; o teto passa a `min(D3D12_VS_OUTPUT_REGISTER_COUNT, contagem revisada)` e o zero só é admitido em par exato revisado. 9 arquivos, +302/−31. Refs #870. | Não |
| `#3528` | startup: create translated graphics PSOs outside `draw_lock` | **Draft**, empilhada em `#3516` (movê-la é o que sobra: a criação do PSO no primeiro uso ainda acontecia com `draw_lock`). Reserva por chave (dispositivo, geração de tradução, assinatura RTV/DSV), espera em condvar com rechecagem, cópia dos inputs antes de soltar o lock. 9 arquivos, +1737/−361. Refs #3451. | Não |
| `#3529` | shader: lower `v_ldexp_f64` in the direct compute path | Instrução recusada com `direct DXIL lowering for v_ldexp_f64`; o lowering novo usa **só operações inteiras de 32 bits** (sem double, sem i64), com clamp do expoente em [−4096, 4096], normalização de subnormal em seis deslocamentos e arredondamento ao par. 4 arquivos, +397/−1. | Não |
| `#3530` | shader: lower `v_min_f64` and `v_max_f64` in the direct compute path | Mesmo padrão: `v_min_f64`/`v_max_f64` recusados passam a ser baixados com chave de dois words em ordem numérica (negativos com todos os bits invertidos), número vence NaN, −0 abaixo de +0; recusa clamp, omod, op_sel, constantes e literais. 4 arquivos, +334/−0. | Não |

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3376` | runtime: draw every plane under the composite switch | `47c30feb` (`00:41:42Z`) | Exatamente o diff descrito acima. O corpo da PR diz que a primeira versão **virava o padrão** para compor todos os planos e que a revisão de `2026-11-30` adotou a alternativa opt-in: ficam a extração da seleção, o teste de capacidade, o recuo, os presets e a documentação; **só o padrão foi revertido**. A própria PR registra que, no `main` de hoje, o título fica numa superfície de carregamento preta (`draws 0`), então uma comparação padrão × `X2W_PRESENT_PLANE=0` compararia duas telas pretas — é por isso que a virada de padrão ficou para depois. Testes citados: `ctest --preset pr -R '^startup_present_(planes(_control)?|composite_warp|composite_overlay_removed_control_warp)$'`, 4/4 em WARP. |

## Cruzamento com o catálogo

- **Corrige defeito do catálogo?** Não. As 30 entradas de `Xbox2Windows` em `catalogo/defeitos.csv` não têm
  entrada para composição de planos, capacidade do compositor ou present multi-plano. A mais próxima em
  área, **D-01** (superfície apresentada liberada durante a cópia da assinatura, `8c2d82f6`→`2a898640`),
  trata de outro caminho (`present_signature_sampler.h`), e o diff de `47c30feb` não toca esse arquivo.
- **Abre defeito novo?** Não verificado além do diff: a mudança mantém o padrão (plano 0 sozinho) e só
  acrescenta capacidade e recuo. O risco que o próprio texto admite é de **capacidade**, não de imagem:
  reservar 4 planos no compositor da janela em todo primeiro present que antes reservava 1. Não há
  medição de memória de GPU para essa diferença no repositório — **NÃO VERIFICADO**.

## Confiança

- **Verificado**: o commit `47c30feb` foi lido pelo `GET /repos/R0Y00/Xbox2Windows/commits/<sha>` com os
  patches de todos os 8 arquivos; o pai é `2ff74a6a` (o cursor), o que confirma squash e não merge de
  dois pais; a mesclagem `#3376` tem `merged_at 2026-11-30T00:41:42Z` e `merge_commit_sha` igual a
  `47c30feb`; as 8 PRs abertas tiveram corpo e lista de arquivos lidos pela API.
- **Verificado por leitura, não por execução**: as asserções da PR sobre `ctest --preset pr` (4/4 em WARP)
  e sobre o `--control` imprimir `FAIL` vêm do corpo da PR; o binário não foi compilado nem executado
  aqui. Nenhuma execução do jogo foi feita por esta rotina.
- **NÃO VERIFICADO**: custo de memória dos 4 slots de plano no compositor; comportamento do present real
  com `X2W_PRESENT_COMPOSITE=1` numa build que chegue a um frame com imagem; e se o recuo para um plano
  cobre todas as falhas de `compositor.create` (o diff só trata o caso `plane_capacity > 1`).
- **Contagem**: 1 commit na janela, 1 mesclagem na janela, 8 PRs abertas acima do cursor. A contagem de
  PRs mescladas bate com a de commits da janela (1 = 1).
