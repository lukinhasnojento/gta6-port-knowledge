# holdmysocks/SixNG — atualização de 2026-12-06 01:00

## Resumo

Dois merges em sete minutos fecham o lote `v0.37.1`: `#828` (`71c0a0b5`) corrige o UV de raiz dos fios
de pelo de roupa (alinhamento UDIM e costura entre ilhas) e troca a fita plana do fallback sem TOC por
parâmetros de pelo áspero com rampa; `#829` (`b541c74f`) sobe a versão para `0.37.1`. Nenhuma PR aberta,
zero hash de catálogo.

## Commits novos (2)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `71c0a0b5` | `holdmysocks` | `Fix non-TOC garment fur fallback ribbons and UV-island seam bleeding (#828)` | +207/−12 em 2 arquivos. `sixng-core/src/hairexport.rs` (+148/−3): `coat_uvs` deixa de misturar às cegas as três UVs de raiz das guias e passa a medir as arestas entre os cantos com peso `> 1e-4` sob `SEAM_THRESHOLD = 0.15`. Se a maior aresta crua cabe em `0.15`, mistura baricentricamente como antes; se não cabe, alinha cada canto ao canto de maior peso por módulo inteiro (`uv - (uv - anchor).round()`) e, se a maior aresta alinhada cabe em `0.15`, mistura as coordenadas alinhadas — é o caso de triângulo que atravessa tiles UDIM; se nem alinhado cabe, devolve o canto de maior peso em vez do baricentro, que caía no vazio entre ilhas. Teste novo `coat_uvs_handles_interior_udim_and_island_seams` com quatro guias (interior, UDIM `0.02`/`1.03`, costura entre ilhas `v=0.78` × `v=0.35`, e aresta com terceiro canto de peso zero). `sixng-gui/src/model_view.rs` (+59/−9): nova `garment_fur_fallback_params(g_width, f)` devolve `[0.78, 1.0, 0.90, largura, 2.0, 0.0]`, com largura `g_width` presa em `[0.00025, 0.0006]` (padrão `0.00036` quando o groom não traz largura) e taper que fica em `1.0` até `f = 0.8` e desce a `0.15` em `f = 1.0`; em `update_hair`, o seletor `params_fn` passa a ser `Some(&pf)` quando existe param set, `Some(&garment_pf)` quando é peça de guarda-roupa com superfície de garment e `None` nos demais casos, e as três chamadas de `coat_glb_ramped` que tratam de roupa passam a receber esse `params_fn` — inclusive o ramo antigo `(_, None)`, que vira `_ if groom_garment.contains_key(...) && garment_surf.is_some()` e deixa de chamar `coat_glb_with` (fita larga, sem rampa, sem `lit`/`thick`) para chamar `coat_glb_ramped` com `Some(&garment_pf)`, com `pv[3] *= share_widen` como no caminho normal. Teste novo `garment_fur_fallback_params_are_camera_facing_rough_fur` cobre largura padrão, taper no fim, largura explícita preservada e os dois clamps. |
| `b541c74f` | `holdmysocks` | `Bump version to 0.37.1 (#829)` | +4/−4 em 2 arquivos: `[workspace.package] version` em `Cargo.toml` e as três entradas `sixng-cli`/`sixng-core`/`sixng-gui` em `Cargo.lock`, todas de `0.37.0` para `0.37.1`. Nenhuma linha de código. |

## Pull requests abertos (0)

Nenhuma PR aberta acima do cursor `#819`; a listagem do repositório devolve 0.

## Pull requests mesclados (2)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#828` | `Fix non-TOC garment fur fallback ribbons and UV-island seam bleeding` | `71c0a0b5`, `merged_at` `2026-12-06T00:43:38Z` (squash de 1 commit, base `master`, head `fix/nontoc-garment-fur-and-seam-uv`) | O commit inteiro descrito acima. O corpo declara `Fixes #811` e se apresenta como "PR 3/3 do lote `v0.37.1`", plano `SIX-247`; diz que o fallback antigo deixava fitas largas e planas sem rampa em instalação sem TOC e que a mistura cega de UV puxava fios para o vão entre ilhas. As duas afirmações são compatíveis com o diff. O corpo cita `cargo test --workspace` com `703`/`9`/`160` testes e verificação visual em GPU — **NAO VERIFICADO** (ver Confiança). |
| `#829` | `Bump version to 0.37.1` | `b541c74f`, `merged_at` `2026-12-06T00:49:30Z` (squash de 1 commit, base `master`) | O bump de versão. O corpo resume o release: `SIX-250` `#826` (skin de 8 ossos na GUI), `SIX-251`/`SIX-247`/`SIX-250` `#827` (stitch U-wrap, blend `v69` do skin overlay, albedo sRGB em MUV) e `SIX-247` `#828`. Os três PRs citados são exatamente os das horas 23:00, 00:00 e desta. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash: nem `71c0a0b5` nem `b541c74f` aparecem nas 24 linhas do `SixNG` em
  `catalogo/defeitos.csv`. Por área, nenhum dos 24 defeitos trata de UV de raiz de pelo/groom, de
  alinhamento UDIM de fio ou de parâmetro de material de pelo de roupa. **D-02** (TOC do RPF9 nunca
  lido: nomes e offsets vêm de carving) é o vizinho mais próximo — o fallback novo existe para
  instalação **sem TOC** —, mas o commit não passa a ler TOC: apenas melhora o resultado no caminho em
  que o TOC já faltava. D-02 segue aberto.
- **Abre defeito novo?** Nenhum fechado por inspeção. Observações de diff, sem juízo de gravidade:
  (a) o bloco `///` que documentava `strand_lod` ("regra de contagem de fios... Espessura × a curva em
  16 amostras") ficou imediatamente acima de `garment_fur_fallback_params`, então agora documenta a
  função errada e `strand_lod` ficou sem doc; (b) o ramo de fallback virou catch-all com guarda, então
  também alcança `(None, Some(d))` — sem tons mas com tabelas — que antes caía em `coat_glb`; a cor
  continua vindo de `garment_rgb(s)`, e não há teste para esse caso; (c) os valores `0.78`/`1.0`/`0.90`
  do fallback são constantes sem referência à tabela que os originou, diferentes do caminho normal, que
  sempre lê o ramp do param set; (d) `coat_uvs` escolhe o canto dominante por peso e ignora a
  possibilidade de empate (dois pesos iguais e UVs em ilhas distintas resolvem para o índice menor).

## Confiança

Verificado pela API e pelo diff: `compare/04e806c0...master` = `ahead` (`ahead_by` 2, `behind_by` 0);
os dois SHAs, autor (`holdmysocks`), datas de autor/committer (`00:43:37Z` e `00:49:30Z`), estatísticas
(+207/−12 e +4/−4) e a lista de arquivos com suas contagens; os campos de `#828`/`#829` (estado
`closed`, `merged_at`, `merge_commit_sha` igual ao SHA do head, base `master`, `commits: 1`, corpo); a
ausência de PRs abertas; o conteúdo integral dos hunks de `hairexport.rs` e `model_view.rs`, incluindo
os dois testes novos. Não verificado: não rodei `cargo test`, `cargo build` nem o `check_metal_rust_pin.py`
— os números do corpo da `#828` (`703`/`9`/`160` testes, verificação visual "sem streaking") e a
afirmação de que a peça de pelo fica visualmente correta são **NAO VERIFICADO**; a tabela de pistas do
procedimento continua inexistente (critério 3 não avaliável). Reconciliação de contagem: 2 commits = 2
PRs mescladas (as duas squash de 1 commit) e os dois `merge_commit_sha` são os dois hashes do head.
