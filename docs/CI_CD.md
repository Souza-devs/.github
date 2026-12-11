# CI/CD — Souza-devs

## Princípios

- **CI em todo pull request** (e em push na `main`): lint, testes e build
  rodam automaticamente; PR com check obrigatório vermelho não faz merge.
- **CD só após merge ou tag.** Nada é publicado a partir de branch de feature.
  Deploy contínuo parte da `main`; releases partem de tags `vX.Y.Z`.
- **Segredos fora do código.** Tokens e senhas vivem em *secrets* do GitHub
  Actions (repositório, organização ou environment), nunca em arquivos
  versionados nem em logs.
- **Environments para produção.** Deploys usam GitHub Environments
  (ex.: `production`) com secrets próprios e, quando fizer sentido, aprovação
  manual antes da publicação.
- **Permissões mínimas.** Workflows declaram `permissions:` restritas
  (padrão `contents: read`) e só ampliam onde necessário.

## Workflows reutilizáveis da organização

Este repositório (`.github`) publica workflows reutilizáveis de CI. Um projeto
novo ganha CI com um arquivo pequeno que apenas chama o workflow padrão —
assim, melhorias no padrão valem para todos os projetos.

### Python

Arquivo `.github/workflows/ci.yml` no projeto:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    uses: Souza-devs/.github/.github/workflows/reusable-python-ci.yml@main
    with:
      python-version: "3.12"
      working-directory: "."
```

O workflow reutilizável instala dependências (`requirements.txt` ou
`pyproject.toml`, quando existirem), roda o Ruff se ele estiver configurado
no projeto e executa o pytest se houver testes. Projeto ainda sem testes não
quebra o CI: a etapa é pulada com aviso claro no log — mas funcionalidade
nova deve vir acompanhada de teste (ver `CONTRIBUTING.md`).

### Node

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  ci:
    uses: Souza-devs/.github/.github/workflows/reusable-node-ci.yml@main
    with:
      node-version: "22"
      working-directory: "."
```

O workflow reutilizável usa `npm ci` quando há `package-lock.json` e executa
`lint`, `test` e `build` apenas se os scripts existirem no `package.json`.

### Starter workflows

Na aba **Actions → New workflow** de qualquer repositório da organização, os
templates **Python CI (Souza-devs)** e **Node CI (Souza-devs)** aparecem
prontos para uso (definidos em `workflow-templates/` deste repositório).

## CD (entrega)

- **Merge na `main`** pode disparar deploy de ambiente de testes/homologação.
- **Tag `vX.Y.Z`** dispara release: build, testes completos e publicação
  (artefato, imagem ou deploy em `production`, conforme o projeto).
- Jobs de deploy rodam em *environment* próprio, com secrets específicos e
  URL do ambiente registrada no GitHub.
- Rollback é feito revertendo o commit/tag e publicando novamente — nunca
  editando produção manualmente.

## Secrets e variáveis

| Tipo | Onde fica | Exemplo de uso |
| --- | --- | --- |
| Secret de repositório | Settings → Secrets and variables → Actions | Token de um serviço usado só naquele projeto. |
| Secret de organização | Org Settings → Secrets and variables → Actions | Credencial compartilhada entre projetos. |
| Secret de environment | Settings → Environments | Chave de produção, isolada dos demais ambientes. |
| Variável (não sensível) | Mesmo local, aba Variables | URL pública, nome de bucket, região. |

Nunca imprima secrets em log, nunca os passe por `echo` e trate qualquer
vazamento como comprometimento: revogue e rotacione imediatamente.
