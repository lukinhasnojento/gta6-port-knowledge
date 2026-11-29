# Marvisak/VIctory — atualização de 2026-11-28 20:00

## Resumo

A `main` não se moveu: `compare/63bcca43...63bcca43` devolve `identical`. A hora é só de PRs — quatro
novos acima do cursor `3783`, todos abertos entre 19:17Z e 19:55Z. Dois têm sintoma medido pelo autor:
`#3787` conserta um `access violation` real (`0xc0000005`) causado por um preenchimento de tabela de
512 entradas que continua escrevendo depois da última, e `#3785` conserta o medidor de frames que
subia mesmo quando o `Present` do DXGI falhava. `#3784` faz plano primário empacotado
(`R11G11B10_FLOAT`, `R9G9B9E5_SHAREDEXP`) chegar à tela pelo compositor, e `#3786` acrescenta um
`victory gpu-info` que reporta placa e capacidades D3D12 antes de abrir o título.

## Commits novos (0)

Nenhum. `last_commit` continua `63bcca43c6a00a758510398fa43096ce7e4f7df0`.

## Pull requests abertos (4)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3784` | GPU: present packed-float primary planes through the compositor | +200/−3 em `crates/victory-gpu/src/host.rs`, 3 commits. Um plano primário único `R11G11B10_FLOAT` ou `R9G9B9E5_SHAREDEXP` hoje não produz frame porque nenhum dos dois formatos pode ser copiado para um swap chain DXGI; o PR desenha o plano no formato linear RGBA16F que já existe. `RGBA8` continua no `CopyResource` direto. Corpo: traz a descoberta de `upipibi` (`issue #1633`) com os commits de teste e conserto originais, e o teste estendido confere **todos** os 5.120 pixels RGBA em cinco frames gerados, incluindo a volta para RGBA8 e para FP16; autor diz ter rodado em WARP e em RTX 3070 (3 execuções cada). | Não. Não há linha de catálogo para plano empacotado. |
| `#3785` | GPU: report failed DXGI presents before updating frame stats | +135/−32 em `host.rs`, 4 commits. O apresentador descarta o `HRESULT` do `IDXGISwapChain::Present` e atualiza o medidor de frame mesmo quando a chamada falha; o PR confere o `HRESULT` antes de contar o frame, loga a primeira ocorrência de cada falha idêntica (uma vez por execução) e limpa o erro quando um `Present` volta a dar certo, para a recorrência voltar a ser logada. Teste de sequência cobre primeira falha, repetida, diferente, recuperação e recorrência. | Não catalogado; é medidor mentindo, não o desenho. |
| `#3786` | CLI: report the Windows GPU and its D3D12 capabilities | +215/−1 em 5 arquivos: `victory gpu-info [--warp]` coleta o relatório do adaptador **antes** de abrir o título — tipo de adaptador, feature level, Shader Model até 6.6, *resource binding tier*, faixa de lanes de wave e suporte a mesh shader; pedido de SM desconhecido é retentado em versões anteriores, outros `HRESULT`s são reportados. Autor rodou o comando: adaptador padrão deu feature level 11.0 / SM 6.5; WARP deu 12.1 / 6.2 e foi identificado como software. | Não. |
| `#3787` | Loader: stop a 512-entry tile fill from writing past its table | +70 em 3 arquivos (`tile_fill.rs` novo, 63 linhas). Uma imagem de título (`b99f876b74d4a77f`) preenche uma tabela fixa de 512 entradas e lê, logo depois, um ponteiro que mora nos mesmos bytes; com o preenchimento passando da entrada 511 o ponteiro vira dois `float` e a leitura seguinte estoura. Corpo traz o despejo: `unhandled exception 0xc0000005` em `victory-image-b99f876b74d4a77f.dll+0x121355`, instrução `movzx eax, word ptr [r8+0x12]`, com `r8` carregado de `+0x8d44df0` e os bits sendo `float(150/255)` e `float(151/255)` — ou seja, os floats do preenchimento. Máquina: Ryzen 7 9800X3D, 32 GB, Windows 11 build 10.0.26300, RTX 5080, driver 621.40. | Área de **VIctory D-11** ("aritmética de layout de textura/XMA estourava com valores do título"), sem ser a linha: aqui é preenchimento de tabela de tiles, não layout de textura. |

## Pull requests mesclados (0)

Nenhum. `last_run` fica em `2026-11-27T13:20:45Z`.

## Cruzamento com o catálogo

- **Corrige D-xx?** Nenhum hash de PR ou de merge nesta hora casa com os 270 tokens de
  `catalogo/defeitos.csv`. Os quatro PRs são novos, sem commit em `main`.
- **Por área, como hipótese:** `#3787` é a classe de **D-11** (aritmética que estoura com valores do
  título) e é o primeiro caso do acervo em que o número vem de um despejo de exceção com endereço e
  instrução, não de raciocínio sobre o código; `#3784` toca a apresentação de plano, área sem linha.
- **Abre defeito novo?** Não no diff. Observação de processo: `#3784` reivindica autoria mista
  (`upipibi` + o autor do PR) e pede para preservar o autor no cherry-pick — se for aplicado como
  squash sem `Co-authored-by`, a atribuição se perde; não é defeito de código.

## Confiança

- **Verificado por API:** `compare` `identical`; `gh pr list --state open` devolveu 50 PRs com mínimo
  `#3733` e máximo `#3787`, dos quais 4 acima do cursor `3783`; nenhum PR mesclado com
  `merged_at` posterior a `2026-11-27T13:20:45Z` (a janela de fechados foi lida até 50 itens e parou
  antes de `last_run`).
- **Verificado no diff:** os arquivos e as contagens de cada PR (`files` da API) e o corpo completo dos
  quatro. **NÃO VERIFICADO:** o conteúdo dos diffs linha a linha — para PR sem commit em `main` isso
  exigiria buscar o diff do PR, que não fiz nesta execução; logo, as afirmações de mecanismo acima são
  do corpo do PR, exceto onde o próprio corpo cita arquivo e linha.
- **NÃO VERIFICADO:** os resultados de teste citados (5.120 pixels, WARP, RTX 3070, feature level 11.0
  do adaptador padrão) — são do autor; nenhum PR foi executado aqui.
- **Piso de abertos:** a listagem traz 50 e o menor número (`#3733`) é menor que o cursor, então a
  cobertura abaixo de `#3733` não está provada; o cursor avança para `#3787`.
