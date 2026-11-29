# Falhas de 2026-11-29 16:00

Duas falhas, ambas de acesso e ambas repetidas: os mesmos dois repositórios da décima sétima hora consecutiva. Não
houve 403 de rate limit: `gh api rate_limit` foi consultado no início da execução e devolveu
`remaining: 4611` de `5000` (reset às 17:37Z), e a coleta dos 15 consumiu menos de 400 chamadas.

## 1. `Belobug/VIctory-Belobug-AMD` — HTTP 404

- Chamada que falhou: `gh api repos/Belobug/VIctory-Belobug-AMD --jq .default_branch`
- Retorno: `gh: Not Found (HTTP 404)`
- Consequência: `default_branch` não reconferido, delta não medido, PRs não lidos. O estado grava
  `unreachable` com a marca desta hora e **não** avança `last_commit`, `last_pr_number` nem `last_run`.
- Situação no estado: branch gravada `a-publier`, cursor `4eb6cfdf`, `last_run` `2026-11-27T16:52:39Z`.
- Não é tratado como repositório removido: a entrada **permanece** em `repos`, como o procedimento exige. Nada foi
  apagado.

## 2. `avatarmanz/VIctory-7900XTX` — HTTP 404

- Chamada que falhou: `gh api repos/avatarmanz/VIctory-7900XTX --jq .default_branch`
- Retorno: `gh: Not Found (HTTP 404)`
- Consequência: idêntica ao caso acima. Cursor `014d52de` e `last_run` `2026-11-26T08:17:50Z` ficam parados.
- Décima sétima hora consecutiva de 404 para este repositório.

## O que não falhou

- Os outros 13 repositórios responderam `repos/`, `commits/<branch>`, `compare`, `pulls?state=closed` e `pr list`.
- Nenhuma falha de escrita em `docs/updates/2026-11-29/16/`.
- Nenhuma falha de diff: todas as 160 chamadas `repos/<o>/<r>/commits/<sha>` dos quatro deep dives devolveram patch.
  As únicas leituras sem patch são as 22 PRs `#607`–`#631` do `SixNG`, que ficaram **fora do teto de 40** por
  decisão de escopo, não por erro — estão registradas como NÃO VERIFICADAS em `SixNG.md`.
