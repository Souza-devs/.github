# Checklist — novo repositório na Souza-devs

Use ao criar qualquer projeto novo na organização.

## Criação

- [ ] Nome curto, descritivo e em kebab-case (ex.: `job-scout-agent`).
- [ ] Descrição de uma linha preenchida e tópicos (*topics*) relevantes.
- [ ] Visibilidade decidida conscientemente: público por padrão para projetos
      de portfólio/open source; privado apenas com motivo claro.
- [ ] Inicializado com README e `.gitignore` da stack; licença adicionada
      (`LICENSE`) nos repositórios públicos.

## Estrutura mínima

- [ ] `README.md` com: o que é, como instalar, como rodar, como testar e
      como contribuir (link para o `CONTRIBUTING.md` da organização).
- [ ] `.editorconfig` e `.gitignore` adequados à stack, sem segredos versionados.
- [ ] `.env.example` (sem valores reais) quando o projeto usa variáveis de ambiente.
- [ ] `CODEOWNERS` apontando para `@EdmSouza` (e demais mantenedores, se houver).
- [ ] Templates de issue/PR: herdados da organização; crie versões próprias
      só se o projeto precisar de campos específicos.

## CI/CD

- [ ] Workflow de CI chamando o reutilizável da organização
      (`reusable-python-ci.yml` ou `reusable-node-ci.yml`) — ver `CI_CD.md`,
      ou starter workflow pela aba Actions.
- [ ] Lint e testes rodando localmente com os mesmos comandos do CI.
- [ ] Secrets cadastrados em Settings → Secrets and variables (nunca no código).
- [ ] Se houver deploy: environment criado e publicação só após merge/tag.

## Configurações de painel

- [ ] Checklist completo de [`REPOSITORY_SETTINGS.md`](REPOSITORY_SETTINGS.md)
      aplicado: ruleset da `main`, squash como único merge, deleção automática
      de branches, permissões de Actions e recursos de segurança.

## Primeiro PR

- [ ] Branch `docs/...` ou `feat/...` criada a partir da `main`.
- [ ] PR aberto com o template, CI verde e revisão aprovada.
- [ ] Squash merge realizado e branch apagada automaticamente.
