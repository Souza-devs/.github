# Configurações de repositório — checklist de painel

Parte do padrão da Souza-devs vive em arquivos (templates, workflows, docs).
Outra parte só pode ser aplicada no painel do GitHub. Este é o checklist
manual exato para cada repositório da organização. Aplique ao criar o repo e
revise quando o padrão mudar.

## 1. Ruleset / proteção da branch `main`

Em **Settings → Rules → Rulesets → New ruleset → New branch ruleset**
(ou, em repositórios sem rulesets, **Settings → Branches → Add branch
protection rule**):

- Nome do ruleset: `protect-main`; status **Active**.
- Target: branch padrão (`main`) — *Include default branch*.
- **Require a pull request before merging**:
  - Required approvals: **1**.
  - **Dismiss stale pull request approvals when new commits are pushed**: ligado.
  - **Require review from Code Owners**: ligado (quando houver `CODEOWNERS`).
  - **Require conversation resolution before merging**: ligado.
- **Require status checks to pass**: ligado, com os checks do CI do projeto
  (ex.: o job `ci` do workflow reutilizável) marcados como obrigatórios e
  **Require branches to be up to date before merging** ligado.
- **Block force pushes**: ligado.
- **Restrict deletions** (impedir deleção da `main`): ligado.
- Não conceder bypass permanente a ninguém; exceções pontuais são feitas pelo
  fundador e registradas no PR.

## 2. Merge e branches

Em **Settings → General → Pull Requests**:

- **Allow squash merging**: ligado — e **desligue** *merge commits* e
  *rebase merging* (squash é o único método da organização).
- Default commit message do squash: título do pull request.
- **Automatically delete head branches**: ligado.
- **Allow auto-merge**: opcional; ligue apenas se o projeto usa fila de merge.
- **Always suggest updating pull request branches**: ligado.

## 3. Actions

Em **Settings → Actions → General**:

- Actions permissions: permitir actions da organização e de criadores
  verificados (ou lista explícita, conforme o projeto).
- **Workflow permissions**: *Read repository contents permission* como padrão;
  cada workflow amplia via `permissions:` apenas onde necessário.
- **Allow GitHub Actions to create and approve pull requests**: desligado,
  salvo necessidade explícita do projeto.

## 4. Segurança

Em **Settings → Security** (Code security and analysis):

- **Secret scanning**: ligado; **Push protection**: ligado.
- **Dependabot alerts**: ligado; **Dependabot security updates**: ligado.
- **Private vulnerability reporting**: ligado (necessário para o fluxo da
  `SECURITY.md`).
- Code scanning (CodeQL): ligue nos repositórios públicos com código
  executável, quando o plano permitir.

## 5. Geral

Em **Settings → General**:

- Descrição curta e tópicos (*topics*) preenchidos — é a vitrine do projeto.
- Features: **Issues** ligado; Wiki e Projects apenas se forem usados.
- **Template repository**: ligue apenas em repositórios-modelo.
- Licença definida no repositório (arquivo `LICENSE` na raiz).

## Conferência final

- [ ] PR de teste aberto a partir de uma branch `docs/` qualquer.
- [ ] Merge direto na `main` bloqueado e force-push recusado.
- [ ] CI roda no PR e o check obrigatório aparece no ruleset.
- [ ] Squash é o único método de merge e a branch some após o merge.
