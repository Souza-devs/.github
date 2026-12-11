# Estratégia de branches — Souza-devs

Modelo simples, baseado em trunk: uma branch principal sempre utilizável e
branches curtas para cada mudança.

## Regras gerais

- **`main` é a branch principal e é protegida.** Nenhum commit direto;
  toda mudança entra por pull request revisado e com CI verde.
- **Branches são curtas.** Nasceram para uma mudança lógica e morrem no merge
  (apagadas automaticamente). Evite branches com mais de alguns dias de vida;
  se a mudança é grande, divida em entregas menores.
- **Atualize a partir da `main`.** Antes de abrir o PR (e quando houver
  conflito), traga as mudanças recentes da `main` para a sua branch
  (`git merge origin/main` ou rebase, conforme preferência do projeto).
- **Sem force-push em branch compartilhada** e nunca na `main` (bloqueado
  pelas regras de proteção).

## Nomes de branch

Formato: `tipo/escopo-descricao-curta` — minúsculas, kebab-case, sem acentos.

| Tipo | Quando usar | Exemplo |
| --- | --- | --- |
| `feat/` | Nova funcionalidade | `feat/agent-memoria-de-vagas` |
| `fix/` | Correção de bug | `fix/upload-limite-de-tamanho` |
| `docs/` | Só documentação | `docs/guia-de-instalacao` |
| `refactor/` | Refatoração sem mudar comportamento | `refactor/modulo-de-configuracao` |
| `test/` | Adição/ajuste de testes | `test/integracao-da-api` |
| `chore/` | Manutenção e dependências | `chore/bump-requests-2-32` |
| `ci/` | Pipelines de CI/CD | `ci/workflow-de-release` |
| `hotfix/` | Correção urgente do que está em produção | `hotfix/corrige-login-quebrado` |
| `release/` | Preparação de uma versão (quando aplicável) | `release/v1-2-0` |

## Hotfix

1. Crie `hotfix/descricao` a partir da `main` (ou da tag em produção).
2. Correção mínima, com teste que reproduz o problema quando viável.
3. PR com revisão prioritária; CI completo continua obrigatório.
4. Após o merge, gere uma nova tag de versão (patch) se o projeto usa releases.

## Release

Projetos que publicam versões usam tags semânticas (`vMAJOR.MINOR.PATCH`) a
partir da `main`. Branch `release/x-y-z` só é criada quando é preciso
estabilizar uma versão enquanto a `main` segue recebendo features; correções
da release voltam para a `main` por PR. Deploy é disparado por merge na
`main` ou por tag, nunca manualmente a partir de uma branch de feature
(ver [`CI_CD.md`](CI_CD.md)).

## Proteção da `main`

A configuração exata do painel (ruleset/branch protection) está em
[`REPOSITORY_SETTINGS.md`](REPOSITORY_SETTINGS.md): PR obrigatório, aprovação,
checks obrigatórios, bloqueio de force-push e de deleção, e resolução de
conversas antes do merge.
