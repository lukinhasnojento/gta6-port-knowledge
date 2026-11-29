# brcly/TuxBox — atualização de 2026-11-29 20:00

## Resumo

A fila de commits continua zerada: `compare` de `2d6dc338` devolve `identical`. O delta da hora é de
**10 PRs abertos** (`#521`–`#530`, todos criados entre `19:27:15Z` e `20:10:54Z`) e nenhum merge. A
hora é de **ABI do título**: três PRs de classes do `xgameruntime` (`#526` analytics, `#529` store e
acessibilidade, `#530` identidade de pacote e *content mounts*), um de `acphal` (`#527`, regras de
heap APU do 26100) e um de `gameinput` (`#528`) que conserta um estouro real de 8 bytes — o provedor
compilado contra o header de desktop publicava `infoSize == 328` num registro de 320 do console. O
resto é `xshader` (dois PRs grandes de codegen, `#522` e `#523`), cache de PSO de *stream* (`#524`),
o escritor de cena de BVH em formato de console (`#525`) e um check de GPU para `ds_wrxchg_rtn_b32`
(`#521`). **Nenhum patch foi lido**: as propostas são o que o corpo declara.

## Commits novos (0)

Nenhum. `compare/2d6dc338...main` = `identical`, `ahead_by = 0`, `behind_by = 0`. O cursor de commits
continua no head.

## Pull requests abertas (10)

| # | Título | Proposta | Cobre defeito conhecido? |
|---|---|---|---|
| `#521` | tools: check ds_wrxchg_rtn_b32 on the GPU | Acrescenta `ds_wrxchg_rtn_b32` à tabela de memória de grupo do `tools/check_basic_alu_gpu.py`, ao lado de `ds_add_rtn_u32`/`ds_min_rtn_i32`/`ds_max_rtn_i32`; o corpo mede 6 programas traduzidos que a usam numa varredura de 25.393 requisições de uma *save* de história, e diz que não regenerou o inventário para não trocar as fichas existentes e o registro de 44.938 shaders pelos desta máquina (+1/−0, 1 arq.). | Não. |
| `#522` | xshader: stage-aware loop guards, CLI capabilities/stride JSON, and exec-masked MUBUF loads | Três frentes: guardas de laço por estágio (`loop_guard` com tetos separados `TUXBOX_LOOP_CAP_GRAPHICS`/`_COMPUTE`, aplicadas a laços de *skip-flag*, laços estruturados, laços de dispatch e `Proceed()` de ray query); `--capabilities`, `--stride-report` e `--stride-hints` em JSON sem crate nova; e mascaramento por `EXEC` nas cargas vetoriais `CbDyn` e `tbuf_uint` (+821/−19, 20 arq.). | Não provado. |
| `#523` | xshader: HLSL codegen opts, 3-bank page_waves, and uniform mesh SCC elision | Otimizações de codegen (formatador de literal float diádico, `select`/`and`/`or` sem ramo, elisão de escrita morta em `exec_hi`/`vcc_hi`, `tb_f32_relation` de 32 bits, `compare_int64` sem ramo, especialização de stride de buffer), `page_waves` em 3 bancos de LDS com barreira única e queda para banco único quando o uso de LDS do guest é desconhecido, e elisão de ballot SCC uniforme em mesh (+1.181/−207, 35 arq.). | Não provado. |
| `#524` | d3d12: deduplicate stream PSOs with shared keys and single-flight coalescing | Cache de PSO de *stream* com chave canônica (`SharedStreamKey`, `zero_stream_padding`, `STREAM_KEY_BYTES`), LRU limitado (`TUXBOX_STREAM_PSO_CACHE_LIMIT`, padrão 65.536, `0` desliga), *single-flight* para duas threads compilando a mesma descrição e purga no `release_device` (+679/−25, 5 arq.). | Não provado. |
| `#525` | bvh-layout: write console-format scenes and instance records | **Draft.** Crate que escreve a cena de topo no formato de console a partir do array de instâncias do título (header, tabela de pais, nós de caixa, registros de instância de 128 bytes); a estrutura de fundo é descrita por offset, ponteiro de raiz, palavra de compressão e limites. O corpo declara: **nada usa ainda, o comportamento não muda**, e o layout vem de 64 entry points gravados que contêm `image_bvh_intersect_ray` (+959/−2, 9 arq.). | Não; toca a área de #382 (cena vazia em `t0, space901`), que não é defeito do catálogo. |
| `#526` | xgameruntime: serve the analytics class a title asks for | `XSystemGetAnalyticsInfo` pedia a classe `b884675d-b738-4a9c-815d-9a9a1e0c6c9b`, que o provedor tratava como desconhecida e devolvia `E_NOINTERFACE` com registro zerado; passa a responder, com `QueryInterface`, slot 3 devolvendo o registro de 144 bytes e `Release` balanceado (+240/−14, 7 arq.). | Não provado. |
| `#527` | acphal: follow the 26100 APU heap, flag and alignment rules | Três semânticas de APU observáveis pelo título: heaps padrão alocados antes de `ApuCreateHeap` (64 MB cacheado e um pequeno não cacheado), `ApuCreateHeap` devolvendo `APU_E_HEAP_ALREADY_ALLOCATED` (`0x8ACA0001`) e recusando tamanho cacheado zero com `E_INVALIDARG`, e `ApuHeapGetState` só reportando "não alocado" quando os padrões não puderam ser alocados (+594/−86, 6 arq.). | Não provado. |
| `#528` | gameinput: publish the console GameInputDeviceInfo layout | O provedor era compilado contra o header de *desktop*, cuja struct de info de dispositivo anexa um campo que o layout de console não tem: publicava `infoSize == 328` e um título que copiava `infoSize` bytes estourava seu registro de 320 em 8 bytes. Passa a compilar provedor e controle contra o header de console, com `XGDK_ROOT` resolvido para `xbox/include` e falha alta e nomeada se ausente; `infoSize` fixado em `sizeof(GameInputDeviceInfo) == 320`, com 17 checagens de `offsetof` e todos os slots de ponteiro (160…312) (+367/−16, 14 arq.). | Não por hash; é a classe "ABI de desktop vazando para o contrato de console" e o catálogo não tem linha para ela. |
| `#529` | xgameruntime: serve the store, accessibility and feature classes locally | Serve `XStore` (contexto, consulta de licença ativa/não-trial/sem expiração e o identificador de pacote casando com o `<StoreId>` da configuração), `XGameRuntimeFeature` respondendo do que está implementado em vez de `false`, e a classe de acessibilidade; produtos, compras, direitos e add-ons continuam no probe, com o slot e o chamador logados — o corpo diz explicitamente que não inventa direito (+559/−27, 5 arq.). | Não. |
| `#530` | xgameruntime: packaged identity, content mounts and folder saves | Três comportamentos de armazenamento: identidade empacotada coerente (`TUXBOX_PACKAGED=1` com `env.setdefault`, para `XPackageIsPackagedProcess` e `XPackageGetCurrentProcessPackageIdentifier` não divergirem), tabela única de handles para mounts e slots de caminho com `package_drive_mounted()` exigindo o marcador escrito depois de tomar o drive, e saves em pasta (+807/−13, 11 arq.). | Área vizinha de **D-10** ("jogo não abre arquivos do pacote sem o drive `G:`", `corrigido` `c561d03`), mas a PR não cita o defeito e o diff não foi lido — **sem prova**. |

## Pull requests mescladas (0)

Nenhuma. A listagem de pulls fechadas por `updated_at` decrescente, paginada até cair abaixo de
`last_run` (`2026-11-29T19:30:00Z`), não devolveu nenhum `merged_at` na janela. As 11 PRs mescladas em
lote às `18:28:36Z`–`18:28:37Z` foram documentadas na execução das 19:00 e continuam antes do cursor.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não por hash — não há commit nesta hora, então não há hash novo para confrontar
  com os 29 `corrigido` dos 29 defeitos do repositório. Por área: `#530` mexe no mount do pacote, que
  é o assunto de **D-10**, e `#521` mexe no inventário de instruções, que é o instrumento usado por
  D-19/D-27/D-28; nenhuma das duas cita o defeito e nenhum patch foi lido. Sem prova, não se afirma
  correção.
- **Abre defeito novo?** O único com sintoma medido no corpo é `#528` — e o defeito é **anterior** à
  PR: o provedor publicado com `infoSize == 328` contra um registro de 320 do console fazia o título
  escrever 8 bytes além do próprio buffer. A PR corrige compilando contra o header de console e fixa
  o tamanho com 17 `offsetof`. Não há, no catálogo, linha para esse caso; se a rotina passar a manter
  catálogo por repositório, é candidato.

## Confiança

**Verificado:** `compare/2d6dc338...main` = `identical` (0/0), logo o repositório não tem commit novo;
as 10 PRs foram lidas por `gh pr list` com `number`, `title`, `body`, `additions`, `deletions`,
`changedFiles`, `createdAt` e `headRefName`, e os tamanhos e números da tabela são os da API. As
listas de arquivos citadas em `#522`, `#524` e `#525` são as que os próprios corpos enumeram.

**Não verificado:** (1) **nenhum patch de PR foi lido** — todas as propostas são declaração do autor,
não leitura de diff, e por isso esta hora não afirma o que cada PR faz de fato; (2) nada foi compilado
ou executado; (3) `#525` é draft e o próprio corpo diz que nada usa o crate, então não há efeito
observável a medir; (4) o número de PRs abertas mudou durante a coleta: às `20:07Z` a listagem trazia
`#521`–`#527` e às `20:12Z` já trazia `#521`–`#530` (`#528` às `20:09:53Z`, `#529` às `20:10:36Z`,
`#530` às `20:10:54Z`); a tabela usa a segunda leitura e o cursor avança para `#530`.
