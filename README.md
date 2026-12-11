# Souza-devs/.github

Repositório de padrões da organização **Souza-devs** (projetos de software e IA,
fundada por [@EdmSouza](https://github.com/EdmSouza)). É um repositório especial
do GitHub: o conteúdo dele define o perfil público da organização e os arquivos
padrão herdados pelos demais repositórios.

## O que tem aqui

| Caminho | Função |
| --- | --- |
| `profile/README.md` | README exibido na página pública da organização. |
| `CONTRIBUTING.md` | Fluxo de contribuição padrão (issue → branch → PR → merge). |
| `CODE_OF_CONDUCT.md` | Código de conduta da organização. |
| `SECURITY.md` | Como relatar vulnerabilidades de forma privada. |
| `SUPPORT.md` | Onde pedir ajuda. |
| `docs/` | Documentação de processo: branches, PRs, CI/CD, configurações e checklist de novo repositório. |
| `.github/pull_request_template.md` | Template padrão de pull request. |
| `.github/ISSUE_TEMPLATE/` | Formulários padrão de bug e feature. |
| `.github/CODEOWNERS` | Revisão padrão dos arquivos deste repositório. |
| `.github/workflows/ci.yml` | CI deste repositório: valida arquivos obrigatórios e sintaxe YAML. |
| `.github/workflows/reusable-*.yml` | Workflows reutilizáveis de CI (Python e Node) para os projetos da org. |
| `workflow-templates/` | Starter workflows que aparecem na aba Actions dos repositórios da org. |

## Como usar nos projetos

1. Novo repositório: siga o checklist em [`docs/NEW_REPOSITORY.md`](docs/NEW_REPOSITORY.md).
2. CI: chame um workflow reutilizável conforme [`docs/CI_CD.md`](docs/CI_CD.md)
   ou escolha um starter workflow na aba **Actions** do repositório.
3. Proteção da `main`: aplique o checklist de painel em
   [`docs/REPOSITORY_SETTINGS.md`](docs/REPOSITORY_SETTINGS.md).

## Manutenção

Alterações neste repositório afetam a organização inteira, então seguem o mesmo
fluxo de qualquer projeto: branch curta, pull request com o template padrão,
revisão do fundador e squash merge. Veja [`CONTRIBUTING.md`](CONTRIBUTING.md).
