# trustno1-coder/VIctory-NVIDIA — atualização de 2026-11-29 17:00

## Resumo

Cursor `c7ad22ab`, head `55d06914`, `compare` com `ahead 1.248` mas devolvendo apenas **250** commits (os
mais recentes). Desses, só **um** é posterior ao `last_run` de 08:17Z: `55d06914`, que mexe no workflow
anti-spam do repositório. A fila herdada de 1.248 commits não diminui — pelo contrário, o vão entre o cursor
e o começo dos 250 **não é devolvido pela API**, então não há como avançar o cursor por este caminho. A
novidade da hora está nas PRs abertas: **50** acima do cursor `#2636`, quase todas de conserto.

## Commits novos (1)

| Hash | Autor | Assunto | O que o diff faz |
|---|---|---|---|
| `55d06914` | trustno1-coder | Spam: remove posts that link downloads (file hosts, programs, other repositories' releases, attached fix archives) | `.github/workflows/spam.yml` (+32/−2). Acrescenta uma regra de peso próprio: um link de download — host de arquivo (`mediafire`, `mega.nz`, `gofile`, `pixeldrain`, `anonfiles`), programa, release de outro repositório ou zip de "conserto" anexado — remove o post sozinho, sem precisar somar 3 pontos. O comentário do topo passa a dizer isso. Motivo declarado: os zips falsos de "crash fix" em `#2017`, `#2028`, `#2040`, `#2474` e `#2477` (Dropbox, CDN do Discord, uma release do GitHub) pontuavam abaixo do limiar antigo. Imagens, vídeos, logs e zips de log continuam permitidos. Dono, membros e colaboradores nunca são tocados. |

## Pull requests abertos (50)

Todas acima do cursor `#2636`; a página de 50 é o teto da consulta, então o total real é **≥ 50**. Colunas
de arquivos vêm de `gh pr view --json files` (contagem e primeiros caminhos); **nenhum patch foi lido** — a
coluna "proposta" é a intenção declarada no título, não verificação de diff.

| # | Ramo | Arquivos | Proposta (declarada) | Cobre D-xx? |
|---|---|---|---|---|
| `#2773` | `fix/preload-window-colour-codes` | 1 | Janela de pré-carregamento: tirar os códigos de cor do log antes de ler a linha (`preload-window.ps1`). | Não |
| `#2772` | `fix-gpu-warnings` | 20 | Clippy: os outros 29 achados de `victory-gpu`/`victory-hle` na `main`. | Não |
| `#2770` | `perf/depth-reads-and-held-flag` | 3 | Draws só de teste de profundidade não tocam o gêmeo de depth; slots de textura retidos por bit de flag. | Não |
| `#2766` | `main` | 1 | Crash de início em ultrawide: dimensionar o pool de UI para os alvos 16:9 que o título cria. | Não |
| `#2765` | `main` | 3 | Chinês simplificado no menu F1. | Não |
| `#2764` | `fix-glass-reflections` | 2 | Reflexos: limpar a saída do programa miss excluído em vez de deixar os bytes de quadros anteriores (#2440). | Não |
| `#2761` | `perf/native-dstorage-staging` | 3 | `perf(dstorage)`: staging nativo de leitura de arquivo. | Não |
| `#2760` | `fix/rig-workstation-cards` | 2 | Launcher de rig: placas RTX de workstation recebem as configurações da geração real. | Não |
| `#2755` | `f1-zh-cn` | 3 | Menu F1 opcional em chinês simplificado (variante da `#2765`). | Não |
| `#2751` | `replay-integer-uav-clears` | 7 | Gravar e reproduzir clears inteiros de UAV. | Não |
| `#2747` | `fix/coarse-texture-pool` | 7 | Reusar blocos de textura terminados para views coarse em streaming sob pressão. | Não |
| `#2746` | `fix/fg-blur-reset` | 5 | FSR 3 frame generation: o blur de tela cheia de um menu reinicia sua história (rachaduras na roda de armas). | Não |
| `#2745` | `perf/writes-skip-refused-askings` | 1 | Write watch: memória de view guardada pedida sem guarda não chama o kernel. | Não |
| `#2744` | `fix/diagnostics-build` | 2 | Builds de diagnóstico voltam a compilar. | Não |
| `#2743` | `fix/memguard-deferral-not-a-failure` | 3 | Guarda de memória: compilação adiada não é pipeline recusada, e o explicador diz isso. | Não |
| `#2739` | `fix/title-files-by-real-name` | 3 | Arquivos do título abertos pelo nome que a pasta dá (compartilhamentos SMB). | Não |
| `#2734` | `fix/auto-captured-mouse-pad-20261129` | 2 | GameInput: rotear mouse capturado para o pad virtual em modo AUTO. | Não |
| `#2732` | `fix-windows-diagnostics-build` | 2 | Conserto do build de diagnóstico no Windows. | Não |
| `#2731` | `pr/warm-marks-by-content` | 4 | Warm: pipelines marcadas por conteúdo, então um ajuste de tradutor refaz só as que mudaram. | Não |
| `#2730` | `codex/retain-bound-attachment-owner` | 2 | Reter os donos originais de color e depth por lista de gravação. | Não |
| `#2728` | `cdworks/verified-fence-completion` | 1 | Verificar conclusão de GPU antes de publicar ou aposentar trabalho. | Não |
| `#2725` | `windows-placeholder-page-noaccess` | 1 | Reservar placeholders do Windows com `PAGE_NOACCESS`. | Não |
| `#2724` | `codex/verified-texture-eviction` | 1 | Checar o backing inteiro antes da evicção de textura ociosa e preservar os totais. | Não |
| `#2723` | `fix/xmem-va-bifurcation` | 2 | `hle(xmem)`: bifurcar o espaço VA abaixo de 128 GiB, reservar slab de guarda de 32 GiB no topo e teto no map (#2356, #2339). | Não |
| `#2722` | `fix/launcher-parity` | 3 | Launcher: reconciliar os padrões de `play-foxhound.ps1` com `play.rs` + guarda de paridade (#2323, #1922). | Não |
| `#2721` | `perf/idle-list-pressure-trim` | 2 | `gpu(list)`: poda de pressão da lista ociosa com low-water e histerese (#756). | Não |
| `#2720` | `perf/evictable-slots-bitmap` | 3 | `gpu(descriptor)`: índice esparso atômico de candidatos para `HostHeap::slots_showing` (#1644). | Não |
| `#2718` | `fix/launcher-texture-room-default` | 2 | Launcher: espaço de textura sem FG passa a 86% do orçamento DXGI (#1578). | Não |
| `#2717` | `fix/memguard-commit-tiers` | 4 | `gpu`: admissão de commit em 3 níveis, folga para crescimento de pagefile e reclamação não bloqueante (#2319, #2308). | Não |
| `#2713` | `fix/direct-startup-workaround` | 2 | Launcher de execução direta para diagnosticar regressões de início. | Não |
| `#2703` | `perf/dxil-opt-guarded-demand-and-bitcast-select` | 1 | `shader`: dobrar selects de demanda guardada, bitcast-through-select e And/Or aninhados conhecidos. | Não |
| `#2702` | `perf/dedup-sampled-marks-in-shader` | 2 | `shader`: deduplicar marcas de textura amostrada em caminhos de IR dominados. | Não |
| `#2697` | `perf/texture-copy-admission` | 3 | Limitar uploads de COPY de textura sob contenção de GPU. | Não |
| `#2694` | `fix/victory-home-settings` | 2 | Scripts: o início de um clique e `bench.ps1` leem as configurações F1 em `VICTORY_HOME`. | Não |
| `#2689` | `pr/fullscreen-aspect` | 2 | Fullscreen: manter proporção no Alt+Enter, barras sobre o monitor. | Não |
| `#2687` | `skip-amd-sdk-when-fsr-disabled` | 1 | Pular o setup do SDK AMD quando frame generation FSR está desligado. | Não |
| `#2686` | `docs-windows-memory-reality` | 33 | Docs: `windows-memory` diz o que a reserva faz desde a PR #76. | Não |
| `#2685` | `docs-8gb-knobs` | 33 | Docs: os botões da placa de 8 GB, onde fica a seção de problemas. | Não |
| `#2684` | `fix-pressure-thresholds` | 33 | Residência: as linhas de pressão de commit escalam com o limite. | Não |
| `#2683` | `fix-windows-bar-scale2` | 31 | Windows: a barra mapeada em CPU encolhe numa placa de 8 GiB. | Não |
| `#2682` | `ci-default-clippy-green` | 32 | CI: as duas passadas de clippy e os testes verdes de novo. | Não |
| `#2678` | `codex/shader-rpi-rounding` | 2 | Evitar arredondamento duplo na conversão float→inteiro do shader. | Não |
| `#2676` | `codex/shader-correctness` | 5 | Preservar offsets de Z em amostras de textura 3D. | Não |
| `#2671` | `perf/low-ram-rebar-balance` | 13 | Conter thrashing de commit do host e ampliar folga de BAR ReBAR em sistemas com ≤16 GiB de RAM. | Não |
| `#2666` | `diag/past-cap-views` | 3 | Descritor: views além do heap limitado são contadas e mostradas (parte de #2625). | Não |
| `#2665` | `nvidia/perf-submit-overlap` | 1 | GPU: reduzir trabalho da thread de submissão rastreando refreshes pendentes. | Não |
| `#2664` | `fix/amd-cutscene-faces` | 3 | Rostos de cutscene na AMD: leituras depois de barreira de grupo veem as escritas de outras ondas. | Não |
| `#2657` | `lowvram/evict-guard` | 5 | Guarda de evicção para VRAM baixa. | Não |
| `#2656` | `refresh-coalesce-sift` | 3 | `host/shadow`: juntar watches de lacuna pendente, sift sem lock, prelúdios paralelos e conserto do `ASK_FIRST`. | Não |
| `#2655` | `watch-stream-fastpath` | 4 | Watch: avisos de stream do DirectStorage sem lock e caminhos rápidos de guarda de soft-view. | Não |

## Pull requests mesclados (0)

Nenhum. O `last_run` de 08:17Z já cobria os merges da manhã, e a página de 50 pulls fechadas mais recentes
não tem `merged_at` posterior a ele.

## Cruzamento com o catálogo

- **Corrige D-xx?** Não. O hash novo (`55d06914`) e os 250 hashes devolvidos pelo `compare` foram conferidos
  contra os 262 tokens de `catalogo/defeitos.csv`, por prefixo de 7 nos dois sentidos: zero interseção.
  Nenhum dos 50 títulos de PR aberta cita `D-xx`.
- **Abre defeito novo?** O commit da hora muda o workflow de moderação, não o emulador. As PRs abertas tocam
  áreas de defeito conhecido (XMem, memguard, descritor, fences, reflexos), mas **nenhuma foi verificada por
  diff** — não há como afirmar que corrigem ou abrem.

## Confiança

**Verificado.** `default_branch` (`main`), head `55d06914`, `ahead 1.248` com 250 no JSON, e o único commit
posterior a 08:17Z foi lido por `repos/…/commits/55d06914` com hunks. A janela de PRs mescladas foi medida
pela API REST de pulls fechados: 0.

**Não verificado e limites duros.**
1. **A fila de 1.248 commits não é alcançável por este caminho.** O `compare` devolve os 250 mais recentes;
   os ~998 commits entre o cursor `c7ad22ab` e o começo dessa janela não vêm na resposta. Documentar 40
   commits da ponta e mover o cursor para lá pularia 958 commits sem documento, então o cursor **fica
   parado** e o atraso real continua 1.248. Isso é regressão de cobertura, não progresso: a hora anterior já
   registrava 499 herdados e 167 sem documento dentro dos 250.
2. Nenhuma das 50 PRs abertas teve patch lido: a tabela descreve título, ramo, contagem e primeiros arquivos.
3. Nada foi compilado nem executado; os efeitos declarados nas PRs são intenção, não verificação.
4. A página de PRs abertas é de 50 — o total real é ≥ 50, e a contagem acima do cursor `#2636` também é ≥ 50.
