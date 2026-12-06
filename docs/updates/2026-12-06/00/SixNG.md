# holdmysocks/SixNG — atualização de 2026-12-06 00:00

## Resumo

`#827` (`04e806c0`) entrou por squash 53 minutos depois do merge da hora anterior e é uma correção em
três frentes de render de personagem: o stitch atlas de tecido deixa de fazer clamp em `U`, o blend
pós-LUT do Modo 4/5 do skin overlay passa a ser aplicado com `v69`, e o albedo sRGB de peça preset
passa a ser ligado direto. Nenhuma PR aberta, zero hash de catálogo.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `04e806c0` | `holdmysocks` | `peds: fix stitch U-wrap, Mode 5 skin-overlay v69 blend, and sRGB MUV albedos (#827)` | +325/−123 em 5 arquivos. `fabric.rs` (+45/−15): `StitchAtlas::sample` deixa de clampar `U` a `[0,1]` — `x` passa a ser `u*w-0.5` sem clamp e o índice horizontal usa `rem_euclid(wi)` como o vertical já fazia; o teste que exigia clamp em `U2 < 0` foi removido e substituído por três casos com atlas 8×4 e coluna direita opaca: `u ∈ [1.18,1.30]` cai nas colunas vazias `x=1..2` e pinta 0, `u ∈ [1.45,1.55]` e `u ∈ [-0.55,-0.45]` caem nas colunas de stitch `x=3..4`, pintam 64 e saem byte-idênticos (`diff_ps == diff_ns`). `export.rs` (+102/−66): a chave do cache de bake de tecido muda de `v6:` para `v7:`; o bloco de empacotamento `metallicRoughnessTexture` deixa de ser `else if o.png` e passa a ser um `if o.png` independente, então também roda quando `head_skin_shaders` devolveu `Some`; em `head_skin_shaders`, a condição de entrada troca `any_muv && !o.part_presets.contains_key(&low_name)` por `any_muv && !shaders.iter().any(is_skin_shader)`, e a seleção de albedo passa a distinguir preset de não preset — `srgb_skin` só olha `list.first()` quando `has_preset`, senão procura o primeiro albedo não-placeholder em sRGB com lado > 8; `target_shader` para o caso sRGB é `is_muv_shader && !has_albedo(s)` (e `has_albedo` é, no mesmo arquivo, "algum slot de `ALBEDO_PARAMS` aponta para textura existente no `ttpf`"), enquanto o caso linear continua em `needs_muv_inject`; os slots `spec`/`spec2` só são preenchidos se estiverem em placeholder, e o rótulo `source` do registro vira `outfit item (muv painted albedo)` para preset. `skinoverlay.rs` (+142/−31): Modo 4 e Modo 5 viram duas passadas — a de Modo 4 acumula `base_m4[c] += delta[c]*weight` e `v69 *= 1-weight`; a de Modo 5 parte de `cur = base_m4`, faz `cur[c] += weight*((base_m4[c]+delta[c]) - cur[c])` e também multiplica `v69`; no fim, `final = lut(cur) + clamp(v69)*(lut(base_m4) - lut(cur))` e a razão aplicada ao albedo é `final/base_rgb` (com clamp 0..4); `BAKE_VERSION = 3` entra em `fingerprint()` ao lado do `VERSION = 2` inalterado, invalidando os `*_skinov_*.png` assados. `sixng-cli/src/main.rs` (+19/−6) e `sixng-gui/src/model_view.rs` (+17/−5): `part_skins` de peça preset passa a usar só `skins[..1]` e a mantê-la apenas se a textura for sRGB e > 8×8 (as duas hashes placeholder continuam filtradas); a chave de imagem da GUI muda de `#fabric2_` para `#fabric3_`. |

## Pull requests abertos (0)

Nenhuma PR aberta acima do cursor `#819`; a listagem do repositório devolve 0.

## Pull requests mesclados (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#827` | `peds: fix stitch U-wrap, Mode 5 skin-overlay v69 blend, and sRGB MUV albedos` | `04e806c0`, `merged_at` `2026-12-05T23:56:26Z` (squash de 1 commit, base `master`, head `shaders/v0371-muv-stitches-skinoverlay`) | O commit inteiro descrito acima. O corpo da PR declara `Fixes #825`, `Refs #811` (item 1), plano `SIX-251`/`SIX-247`/`SIX-250`, e se apresenta como "PR 2/3" do lote `v0.37.1`; diz que o clamp em `U` pintava polígonos laranja opacos em shorts de denim e descartava as tiras de costura de `u < 0`, que a ausência do `v69` produzia manchas brancas nas camadas de 0,12 de opacidade, e que albedos sRGB prontos (cabeças de mascote, lingerie estampada) caíam em cinza. As três afirmações são compatíveis com o diff; a paridade visual e os números de teste do corpo são NAO VERIFICADO (ver Confiança). |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash: `04e806c0` não aparece nas 24 linhas do `SixNG` em
  `catalogo/defeitos.csv`. Por área, nenhum dos 24 defeitos trata de stitch/UDIM de tecido, de blend
  pós-LUT de chromophore ou de albedo sRGB de guarda-roupa; `D-03` (normal map em frame tangente
  errado e flip duplo de verde) e `D-24` (cor de configuração tratada como linear) são vizinhos de
  assunto mas o diff não toca orientação de normal map nem a conversão linear/display de pintura.
- **Abre defeito novo?** Nenhum fechado por inspeção. Observações de diff, sem juízo de gravidade:
  (a) a asserção pré-existente do teste de sarda foi afrouxada de `< 145` para `< 150` no canal G, com
  mensagem de diagnóstico; (b) `base_rgb` continua sendo amostrado sem clamp (`2.0*base_chromo[0]`)
  enquanto os novos `unshifted_rgb`/`shifted_rgb` clampam — o divisor da razão e o numerador não usam
  a mesma faixa; (c) para peça preset, se `skins[0]` não for sRGB > 8×8 nenhum par de skin é passado
  (antes também não era, então não há regressão, mas o caminho não tem fallback); (d) o blend com
  `v69` só altera o resultado quando existe camada de Modo 5 — com só Modo 4, `final` é o próprio
  `lut(base_m4)`, então o fator é inerte nesse caso.

## Confiança

Verificado pela API e pelo diff: `compare/5b3f259c...master` = `ahead` (`ahead_by` 1, `behind_by` 0);
o SHA, autor, datas de autor/committer (`2026-12-05T23:56:26Z`), estatísticas (+325/−123), a lista de
5 arquivos com suas contagens; os campos de `#827` (estado `closed`, `merged_at`, `merge_commit_sha`,
base/head, `commits: 1`, corpo); a ausência de PRs abertas; o conteúdo dos hunks citados, incluindo o
corpo de `has_albedo` lido no arquivo do próprio commit. Não verificado: não rodei `cargo test` nem
compilação — os números do corpo da PR (`695`/`9`/`159` testes, `check_metal_rust_pin`) e a paridade
visual em RTX 4080 são **NAO VERIFICADO**; a tabela de pistas do procedimento continua inexistente
(critério 3 não avaliável). Reconcilição de contagem: 1 commit = 1 PR mesclada (squash), e o merge
commit é o head.
