# Take-down de 2026-12-03 (segunda leva) — cinco dos sete ativos caíram

A primeira leva, de 2026-12-01, levou oito dos quinze monitorados e deixou sete de pé. Esta segunda
leva, publicada em **2026-12-03 entre `18:05:30Z` e `18:08:13Z`**, levou **cinco desses sete**. O
acervo passou de sete repositórios ativos para dois.

A coleta anterior terminou às `15:30Z` do dia 03, com os cinco respondendo 200. O intervalo entre o
fim daquela coleta e o bloqueio é de menos de três horas: nada do que entrou nessa janela pôde ser
lido.

## Os cinco avisos

Verificado em 2026-12-04T23:47Z: `gh api repos/<o>/<r>` devolve **HTTP 451** com
`"reason":"dmca"` e o `created_at` abaixo. O aviso correspondente foi baixado de
`github.com/github/dmca` e conferido.

| Repositório | Aviso | Bloqueado em | Rede de forks | Status em 2026-12-04 |
|---|---|---|---|---|
| `stellarr-studio/kelvaroq` | [`2026-12-03-take-two.md`](https://github.com/github/dmca/blob/master/2026/12/2026-12-03-take-two.md) | `18:05:30Z` | 141 | **451** |
| `ivall/xcl` (nomeado como `xcl-dev/xcl`) | [`2026-12-03-take-two-3.md`](https://github.com/github/dmca/blob/master/2026/12/2026-12-03-take-two-3.md) | `18:06:23Z` | 1,2 mil | **451** |
| `R0Y00/Xbox2Windows` | [`2026-12-03-take-two-5.md`](https://github.com/github/dmca/blob/master/2026/12/2026-12-03-take-two-5.md) | `18:07:19Z` | 242 | **451** |
| `brcly/TuxBox` | [`2026-12-03-take-two-7.md`](https://github.com/github/dmca/blob/master/2026/12/2026-12-03-take-two-7.md) | `18:07:56Z` | 62 | **451** |
| `californiaAlmonds/OpenScarlett` | [`2026-12-03-take-two-8.md`](https://github.com/github/dmca/blob/master/2026/12/2026-12-03-take-two-8.md) | `18:08:13Z` | 17 | **451** |

Os cinco avisos são da mesma remetente (IP Enforcement da Take-Two) e citam **GRAND THEFT AUTO VI**
como obra. Todos trazem a nota do GitHub de que o aviso foi aplicado à **rede inteira de forks**, e
todos os cinco trazem a mesma ressalva: o GitHub "não encontrou informação suficiente para determinar
uma alegação válida de anti-circunvenção", mas manteve a remoção pelos demais fundamentos de direito
autoral.

O aviso do `xcl` identifica o alvo como `xcl-dev/xcl` — o nome antigo do repositório, que
`ivall/xcl` redirecionava e que o procedimento já registrava. O do `Xbox2Windows` cita
`25f8ebec5c10faad1bfe96da557242abd3576fcf` em `src/startup_stubs/console_mode.h`; o do `OpenScarlett`
cita `4029856eb4e0321d9b6bd82bf81eeb7afde43c8f` em `include/openscarlett/gpu/rdna2_xbox_container.h`,
que é exatamente o `head_at_run` gravado pelo estado às 15:00 do dia 03. O do `TuxBox` cita
`docs/PROJECTSCARLETT.md` na `main`.

## A leva completa

O mesmo lote tem oito avisos, dos quais `take-two.md` e `take-two-2` a `-8` existem; `take-two-1`
responde 404. Além dos cinco monitorados, a leva nomeia projetos que o acervo nunca monitorou:

| Aviso | Projeto | Rede |
|---|---|---|
| `take-two-2.md` | `XaviFortes/VIctory-RDNA`, `XaviFortes/Copperframe` | 16 |
| `take-two-4.md` | `ProjectLeonida/mandy` | 1,2 mil |
| `take-two-6.md` | `pragyaangaur/VIctory-macOS` | 132 |

Somando os oito avisos, a rede bloqueada passa de **3 mil repositórios** (141 + 16 + 1,2 mil + 1,2
mil + 242 + 132 + 62 + 17). Nenhum número aqui é estimativa do acervo: todos vêm da nota que o
GitHub anexou a cada aviso.

## Onde os cursores pararam

O estado não perdeu os cursores: eles foram congelados nas entradas de `gone`, com o último commit
documentado e o último head medido.

| Repositório | Último commit documentado | Head na última medição (2026-12-03 15:00) | Fila medida então |
|---|---|---|---|
| `ivall/xcl` | `9dacd607` | `a815de93` | 302 commits |
| `R0Y00/Xbox2Windows` | `8cf94729` | `4b2c8343` | 299 commits |
| `californiaAlmonds/OpenScarlett` | `d80be221` | `4029856e` | 170 commits |
| `brcly/TuxBox` | `d773bc1d` | `106120ca` | 169 commits |
| `stellarr-studio/kelvaroq` | `92606ea7` | `dfc39e1a` | 6 commits (READMEs já lidos) |

São **946 commits que estavam na fila** na última medição e agora estão **inacessíveis** para a
rotina. Não há como saber quantos entraram entre `15:30Z` e o bloqueio de `18:05Z`; não há como
documentá-los.

## O que o take-down não levou

- **Os documentos já publicados.** Tudo o que as execuções anteriores descreveram continua em
  `docs/updates/` e `docs/analises/`, com hash e diff de cada afirmação.
- **A cobertura do estado.** Os oito repositórios da leva de 12-01 mais estes cinco somam treze
  entradas em `gone`; `repos` fica com `holdmysocks/SixNG` e `omonkeyz/xbox-emulator`.
- **O próprio acervo.** `gta6-port-knowledge` não é fork nem nomeado em nenhum dos avisos.

## O que se perdeu de fato

Ao contrário dos oito de 12-01, estes cinco **não têm clone local** neste acervo: não existe
diretório `repos/` em `gta6-port-knowledge` nesta máquina. O histórico posterior ao cursor existe
apenas no GitHub e está atrás do 451. Se o bloqueio for definitivo, os 946 commits em fila não
podem ser recuperados pela rotina.

## Efeito na rotina

- `ivall/xcl`, `R0Y00/Xbox2Windows`, `californiaAlmonds/OpenScarlett`, `brcly/TuxBox` e
  `stellarr-studio/kelvaroq` **saem de `repos`** e entram em `gone` com `status_http: 451`,
  `reason`, `checked_at`, `dmca_notice` e o cursor em que pararam.
- A redução de `repos` de 7 para 2 é legítima pela exceção do procedimento (repositório removido do
  GitHub entra em `gone` com status, motivo e data), não pela regra que manda abortar.
- As próximas execuções triam **dois** repositórios. `SixNG` andou 138 commits e foi documentado
  nesta hora; `xbox-emulator` não andou.
- Enquanto não houver reversão do bloqueio, `xcl`, `Xbox2Windows`, `OpenScarlett`, `TuxBox` e
  `kelvaroq` não voltam a ser triados. Os cursores ficam preservados para o caso de volta.
