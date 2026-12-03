# Take-down de 2026-12-01 — a base do acervo saiu do ar

O PortWatch não ganhou projetos novos. Ele perdeu nove. Em 2026-12-01, entre 18:43 e 19:00 UTC,
a Take-Two publicou **onze avisos DMCA** e o GitHub aplicou cada um à rede de forks inteira dos
repositórios nomeados.

## Números do evento, segundo o PortWatch

| Aviso | Rede de forks |
|---|---|
| `VIctory-NVIDIA` | 3.400 repositórios |
| `Marvisak/VIctory` | 2.700 |
| `fxceless/victory-fork` | 1.000 |
| Cerca de 7.900 no total, nove em cada dez da família VIctory | |

GitHub acrescentou, em nove dos avisos, a nota de que encontrou pouco para sustentar a alegação de
anti-circunvenção — mas manteve a remoção pelos demais fundamentos de copyright.

## Status dos 15 que monitorávamos

Verificado por HTTP direto em 2026-12-03:

| Repositório | Status | Causa |
|---|---|---|
| `Marvisak/VIctory` | **451** Unavailable For Legal Reasons | DMCA, nomeado |
| `DexNom/VIctory` | **451** | DMCA, caiu com a rede do VIctory |
| `trustno1-coder/VIctory-NVIDIA` | **451** | DMCA, nomeado |
| `fxceless/victory-fork` | **451** | DMCA, nomeado |
| `avatarmanz/VIctory-7900XTX` | **404** | removido em 27/11 por violação de ToS |
| `Belobug/VIctory-Belobug-AMD` | **404** | removido em 27/11 por violação de ToS |
| `uiliannn/VItoriaBr` | **404** | removido sem aviso público |
| `walkthestars/GTA6-Asset-Info` | **404** | removido sem aviso público |

Sobrevivem, verificados:

| Repositório | Por que sobreviveu |
|---|---|
| `ivall/xcl` | não é fork de repositório nomeado |
| `stellarr-studio/kelvaroq` | idem |
| `R0Y00/Xbox2Windows` | pesquisa própria, não é fork |
| `californiaAlmonds/OpenScarlett` | camada própria, MIT |
| `omonkeyz/xbox-emulator` | runtime próprio |
| `brcly/TuxBox` | camada própria |
| `holdmysocks/SixNG` | ferramenta de extração, sem código do jogo |

## O que ainda temos

Os clones locais sobrevivem ao take-down. Eles são a única cópia do histórico agora:

| Repositório | Clone local | Commits |
|---|---|---|
| `Marvisak/VIctory` | `repos/VIctory` | 241 |
| `Belobug/VIctory-Belobug-AMD` | `repos/portwatch/VIctory-Belobug-AMD` | 751 |
| `DexNom/VIctory` | `repos/portwatch/DexNom-VIctory` | 547 |
| `avatarmanz/VIctory-7900XTX` | `repos/portwatch/VIctory-7900XTX` | 621 |
| `uiliannn/VItoriaBr` | `repos/portwatch/VItoriaBr` | 373 |
| `fxceless/victory-fork` | `repos/portwatch/victory-fork` | 253 |
| `walkthestars/GTA6-Asset-Info` | `repos/GTA6-Asset-Info` | 5 |

`trustno1-coder/VIctory-NVIDIA` não foi clonado: existe apenas nas 63 análises de issue citadas em
`docs/updates` e no relatório de 2026-11-28.

## O que isto faz ao acervo

**As análises continuam válidas como documento.** O que ele descreve é história pública: commits,
diffs, mensagens. Nada aqui hospeda código dos projetos tombados, e nada hospeda arquivo de jogo.

**O plano revisado perdeu a premissa.** `docs/plano/PLANO_REVISADO.md` recomenda o VIctory como
fundação e o cherry-pick do DexNom como linha de suprimento. Os dois estão sob DMCA desde 01/12.
Construir sobre esse código hoje significa herdar o problema, sob a teoria que a Take-Two passou a
sustentar nos avisos novos: de que recombinar as builds vazadas já é obra derivada não autorizada.

**A alternativa legalmente mais limpa mudou.** Dos sobreviventes, as bases defensáveis são
`ivall/xcl` (GPL-2.0, camada própria), `brcly/TuxBox` e `omonkeyz/xbox-emulator` (camadas próprias)
e `californiaAlmonds/OpenScarlett` (MIT). Nenhuma delas depende de fork tombado.

**`Kelvaroq` sobreviveu, mas não é limpo.** Ele não é fork no GitHub, o que o livrou do efeito de
rede; é, porém, construído sobre o VIctory por série de patches, e os avisos novos tratam exatamente
disso como obra derivada.

## O que fazer com a rotina

A rotina horária monitora 15 repositórios, oito dos quais responderão erro para sempre. Enquanto ela
não for ajustada, cada execução gasta chamadas de API em repositórios mortos e pode registrar
"falha de coleta" onde há apenas ausência esperada.

Correção aplicada em `state/watch.json`: os oito saíram de `repos` e entraram em `gone`, com o motivo
e a data. A regra "nunca reduza `repos`" ganhou a exceção explícita: redução só é válida quando o
repositório está declarado em `gone`.

## Contranotificação

Existe caminho: qualquer desenvolvedor pode protocolar contranotificação, e o GitHub restaura o
código a menos que a Take-Two entre com ação judicial em 10 a 14 dias. Nenhum dos projetos tombados
anunciou contranotificação até 03/12.

Não procure cópias dos builds bloqueados: re-uploads também podem cair, e downloads não oficiais
carregam malware com frequência.
