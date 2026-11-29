# R0Y00/Xbox2Windows — atualização de 2026-11-29 20:00

## Resumo

O `compare` a partir do cursor `d396c1e1` devolve **73 commits** (`ahead`, 0 atrás). Desses, 40 estão
documentados em `2026-11-29/19/` e 27 em documentos anteriores (15:00, 18:00 e 17:00); **6 não
estavam em documento nenhum** e são os descritos abaixo — todos do ramo `cursor/direct-global-memory-8fd2`,
que mesclou como **`#3333`** em `5b86df1d` às `19:12:16Z`. Com isso a fila de commits zera: o cursor
avança para o head `5b86df1d`. Uma PR mesclou na faixa (`#3333`, fora do cursor de merges — ver
Confiança) e 3 abriram (`#3510`–`#3512`).

## Commits novos (6)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `04252273` | Cursor Agent | compute: lower root-UAV global DWORD stores in the direct path | +459/−56 em 11 arquivos. `gfx1013_compute_native.h` ganha `ComputeViewKind::root_buffer_uav` (espécie nova, aceita em `compute_uav()`), e `view_kind_name()` passa a ter os nomes `heap_typed_srv` e `root_buffer_uav` antes do `static_assert` — que continua ancorado em `indexed_raw_srv` e só será corrigido em `6128c25a`. Em `gfx1013_compute_native.cpp`, a decodificação FLAT deixa de aceitar só `op` 12..15 (loads DWORD) e passa a aceitar também `op` `0x1c`..`0x1f` (stores dword/x2/x3/x4), com recusas separadas por nome: segmento diferente de 2 vira *"direct flat or scratch memory is not a global root access"* e o bit `0x2000` vira *"does not lower an LDS result"*. Em `gfx1013_direct_compute.inl`, `global_load()` é refeito como `global_root(i, s, store, count, handle, aligned, in_range)`: a mesma base `SADDR + zext(VADDR) + sext(OFFSET[11:0])` serve para ler e escrever, com a guarda de *wrap* de 32 bits no primeiro e no último DWORD; store por raiz que não seja UAV, imediato desalinhado, faixa de dados além de `v255` e `saddr` 127 seguem recusados. `native_buffer_store_view.h` aceita `root_buffer_uav` como view raw (`R32_TYPELESS` + `BUFFER_UAV_FLAG_RAW` + alinhamento de 8 bytes). Testes novos: `tests/native_global_store_check.py` (280 linhas, dois grupos de 32 lanes, registro de 48 bytes por lane), `tests/cmake/native_global_store.cmake` (teste de *encodings* sem device e de hardware com `SKIP_RETURN_CODE 77`) e `native_store_replay.cpp` tratando a view de raiz UAV. Doc novo: `docs/experiments/native-direct-global-store.md` (+36). |
| `7c9565f8` | Cursor Agent | compute: expect the root-SRV global store refusal | +2/−2 em `tests/native_global_load_check.py`: a mensagem esperada do caso `008070dc01140400` (store através de um *root SRV*) passa de *"global store base is not a root buffer address"* para *"global store base is not a root UAV"*, e o texto do resumo do teste deixa de dizer "table pointer" e passa a dizer "the root SRV". Só o fixture muda; nenhum código de tradução. |
| `cde473e4` | Cursor Agent | compute: check the wide wrap guard and root UAV register assignment | +65/−12 em 3 arquivos. `load_buffer()` ganha o parâmetro `readonly` (padrão `true`) e a carga de UAV é emitida como `"nounwind"` em vez de `"nounwind readonly"`: o comentário diz que o mesmo módulo escreve naquele recurso, e uma declaração `readonly` não veria os próprios stores (`s_waitcnt` não baixa para nada). O fixture ganha o caso de recusa do store `x4` de `0xEEEEEEEE` em `vaddr 0xffffffe8` com imediato 16 — primeiro DWORD em `0xfffffff8` (dentro da faixa de 32 bits), último em `0x100000004` —, que a guarda `VADDR <= 2^32-1-(offset+12)` (`4294967267`) tem de barrar inteiro; e a leitura de volta dos *tags* depois do `s_waitcnt` (byte `6400+4*N`). A doc registra que o manifesto do runtime e o caminho de dispatch nativo **não têm caso para `root_buffer_uav`** e recusam com `UAV kind root_buffer_uav` em vez de despachar. |
| `8a22edcf` | Cursor Agent | compute: keep the x4 wrap compare visible to the desktop compiler | +44/−17 em 2 arquivos. Correção de teste, não de tradução: com endereço constante o DXC apaga a comparação de limite, então o `vaddr` do caso `x4` passa a ser dependente de dados — `0xffffffe4 + (group << 2) + (lane & 3)` — para cada lane ter o primeiro DWORD dentro e o último fora da faixa de 32 bits. O verificador passa a procurar a constante `4294967267` (impressa como i32 `-29`, ou `-28` se `ule` virar `ult`) no *dump* do DXIL. |
| `4727e830` | Cursor Agent | compute: match the x4 wrap compare, not the address add | +21/−10 em 2 arquivos. O `add` de endereço imprime a mesma constante `-28` que a forma `ult` do `cmp`, então o regex de `wide_wrap_bound()` (que casava `4294967267|-29|4294967268|-28`) podia passar sem a comparação existir. O padrão passa a casar **só** o `cmp`; a doc corrige o número do mutante: estreitar `last_offset` para `offset` leva o limite `ule` a `-17` (`2^32-1-16`), e `-16` é só a forma `ult` desse mutante. |
| `6128c25a` | Cursor Agent | compute: extend the view-kind name bound with the appended root UAV | +1/−1 em `src/direct_compute_cache.cpp`: o `static_assert` de `view_kind_name()` deixa de estar ancorado em `ComputeViewKind::indexed_raw_srv` e passa a `root_buffer_uav`, fechando a lacuna que `04252273` abriu ao anexar duas espécies ao enum. |

## Pull requests abertas (3)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#3510` | compute: size an output token's view against the record, not the desktop header | `compute_token_output()` comparava a largura do registro do guest com `sizeof(D3D12_UNORDERED_ACCESS_VIEW_DESC)`; com o header do Agility SDK 1.620.2 essa estrutura tem 48 bytes e o registro tem 40 (`ViewRecord::uav_desc_bytes`), então **toda** saída era julgada não materializada e o dispatch recusado (+8/−2). | Não provado; é a classe de defeito "tamanho medido contra o header errado", que não tem linha no catálogo. |
| `#3511` | tests: skip the xmem export check when an overlay loaded DXGI first | `export_checks()` exigia que carregar `xmem.dll` não puxasse `d3d12.dll`/`dxgi.dll`; overlay que injeta em todo processo (RTSS, Windhawk) fazia o teste falhar. Passa a devolver *skip* 77 quando um deles já estava carregado, com um controle que carrega `dxgi.dll` de propósito (+26/−9). | Não. |
| `#3512` | tests: resolve the temporary directory before matching run_preset paths | O teste comparava o `--print` com um caminho montado a partir de `TEMP` herdado; `run_preset.py` imprime caminho resolvido, então host com `TEMP` em forma curta 8.3 falhava sem o run estar errado (+4/−0). | Não. |

## Pull requests mescladas (1)

| # | Título | Merge | O que entrou de fato |
|---|---|---|---|
| `#3333` | cursor/direct-global-memory-8fd2 — memória global por UAV de raiz no compute direto | `5b86df1d`, `merged_at 2026-11-29T19:12:16Z`, pais `d3e306a7` e `6128c25a` | O merge traz exatamente os 6 commits acima: lowering de `global_store_dword`/`x2`/`x3`/`x4` na forma `saddr` por um `root_buffer_uav`, a espécie nova no enum e no manifesto de nomes, a correção do `static_assert`, o `readonly` que sai da carga de UAV e três ajustes do fixture de *wrap*. Nada além disso: o diff dos pais é só a junção. |

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. Os 30 defeitos de `Xbox2Windows` têm 29 hashes de `corrigido` (`21e8f5c0` cobre
  D-02 e D-03); nenhum é prefixo dos 6 hashes desta hora, nem dos 73 da faixa, nem dos 12 shas de
  merge, nas duas direções. As áreas também não coincidem: o catálogo trata de `a16` (D-27), D16
  UNORM/SNORM (D-28), manifesto de MRT, PSO recipe e triagem; esta hora é memória global em compute.
- **Abre defeito novo?** Não demonstrado. Duas observações com hash: (a) `04252273` anexa duas
  espécies ao enum e deixa o `static_assert` de `view_kind_name()` apontando para a penúltima —
  `6128c25a` conserta 4 h 16 min depois, no mesmo ramo, e o merge só entra com o conserto; é o mesmo
  padrão de D-29 (mutação temporária que não chega à `main`), em outro arquivo e sem sintoma.
  (b) `8a22edcf` e `4727e830` são a mesma classe de D-21 — verificação *device-free* que não detecta o
  que diz detectar (o regex casava o `add` e passava sem o `cmp`) —, mas em `native_global_store_check.py`
  e sem relação com o caso catalogado.
- **Mesma área, sem prova:** `cde473e4` declara que o caminho de dispatch nativo não trata
  `root_buffer_uav`; nenhum defeito do catálogo cobre "espécie nova sem caso no dispatch".

## Confiança

**Verificado pelo diff:** os 6 commits foram lidos pela API REST
(`repos/R0Y00/Xbox2Windows/commits/<sha>`), com lista de arquivos, `+`/`−` e trechos de *hunk*; os
números de arquivos e linhas são os da API. O merge `5b86df1d` foi conferido por `parents` (`d3e306a7`,
`6128c25a`) e por `merged_at` (`19:12:16Z`), e `04252273` foi conferido por `compare` contra o cursor:
`status = diverged`, `ahead_by = 1`, `behind_by = 64` — o ramo nasceu 64 commits atrás e entrou por
merge, que é a razão de os 6 aparecerem agora e não antes. A conferência de "sem documento" foi por
busca de prefixo de 8 caracteres em `docs/updates/**`, um a um.

**Não verificado / divergências:** (1) os 67 commits restantes da faixa foram conferidos **por hash**
contra os documentos existentes, não relidos; (2) os *patches* de `04252273` foram vistos truncados na
impressão (o commit tem 459 adições em 11 arquivos, incluindo um teste de 280 linhas que não foi lido
linha a linha); (3) nenhum teste foi executado aqui — as recusas citadas são as que os fixtures
esperam e as que o código passou a emitir, não resultados de execução; (4) as 3 PRs abertas foram
lidas por título, corpo e contagem de arquivos da API, **sem ler patch**; (5) o `compare` devolve 73
posições agora contra 129 às 19:00 com outro cursor (`c4e5785a` àquela hora, `d396c1e1` agora), então
os dois números não são comparáveis.
