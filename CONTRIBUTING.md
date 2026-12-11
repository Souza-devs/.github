# Guia de contribuição — Souza-devs

Obrigado pelo interesse em contribuir. Este guia vale para todos os repositórios
da organização, salvo indicação contrária no README do projeto.

## Fluxo completo

1. **Issue primeiro.** Toda mudança relevante começa em uma issue (bug, feature
   ou tarefa) usando os templates da organização. Mudanças triviais de
   documentação podem ir direto ao pull request.
2. **Branch curta.** Crie a branch a partir da `main` atualizada, seguindo a
   convenção de nomes abaixo. Uma branch = uma mudança lógica.
3. **Commits.** Use [Conventional Commits](https://www.conventionalcommits.org/pt-br/)
   (detalhes abaixo), em commits pequenos e revisáveis.
4. **Pull request.** Abra o PR para a `main` preenchendo o template padrão,
   relacionando a issue (`Closes #123`) e marcando o checklist.
5. **CI verde.** Todos os checks obrigatórios precisam passar. Não peça revisão
   com CI vermelho sem explicar o motivo no PR.
6. **Revisão.** Pelo menos uma aprovação (normalmente do fundador,
   [@EdmSouza](https://github.com/EdmSouza), via CODEOWNERS). Responda a todos
   os comentários ou resolva as conversas antes do merge.
7. **Squash merge.** O merge é feito com *squash*, usando o título do PR como
   mensagem final. A branch é apagada automaticamente após o merge.

## Nomes de branch

Formato: `tipo/escopo-descricao-curta` — tudo em minúsculas, kebab-case, sem
acentos, no máximo ~50 caracteres. O escopo é opcional quando a mudança é geral.

| Tipo | Uso | Exemplo |
| --- | --- | --- |
| `feat/` | Nova funcionalidade | `feat/auth-login-com-google` |
| `fix/` | Correção de bug | `fix/api-timeout-na-listagem` |
| `docs/` | Documentação | `docs/readme-instrucoes-de-setup` |
| `refactor/` | Refatoração sem mudança de comportamento | `refactor/extrai-servico-de-email` |
| `test/` | Testes | `test/cobertura-do-parser` |
| `chore/` | Manutenção, dependências, configuração | `chore/atualiza-dependencias` |
| `ci/` | Pipelines e automação de CI/CD | `ci/cache-de-dependencias` |
| `hotfix/` | Correção urgente em produção | `hotfix/corrige-crash-no-boot` |

Não trabalhe direto na `main` e não reutilize uma branch já mergeada.

## Commits (Conventional Commits)

Formato: `tipo(escopo): descrição no imperativo, em minúsculas, sem ponto final`.

```text
feat(api): adiciona endpoint de listagem de vagas
fix(parser): trata arquivo vazio sem lançar exceção
docs: atualiza instruções de instalação
test(agent): cobre extração de empresa
ci: adiciona cache ao workflow de testes
```

- Tipos aceitos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`,
  `perf`, `build`, `style`, `revert`.
- Mudança incompatível: use `!` após o tipo/escopo (`feat(api)!: ...`) e
  explique no corpo do commit e no PR.
- O título do pull request segue o mesmo formato, pois vira a mensagem do
  squash merge.

## Regras de pull request

- **Um assunto por PR.** Se a descrição precisa de "e também", provavelmente
  são dois PRs.
- **Tamanho revisável.** Prefira PRs pequenos; acima de ~400 linhas alteradas,
  justifique ou divida.
- **Template preenchido.** Resumo, tipo de mudança, issue relacionada, como
  testar e checklist marcados com honestidade.
- **Testes.** Funcionalidade nova ou correção de bug vem com teste, ou com
  justificativa explícita de por que não há teste.
- **Sem segredos.** Nunca commite tokens, senhas ou arquivos `.env`. Use
  secrets do GitHub Actions e variáveis de ambiente.
- **Rascunho quando incompleto.** Abra como *draft* enquanto o trabalho não
  estiver pronto para revisão.

Detalhes em [`docs/PULL_REQUESTS.md`](docs/PULL_REQUESTS.md) e
[`docs/BRANCHING.md`](docs/BRANCHING.md).

## Ambiente e qualidade

- Siga o README de cada projeto para instalar e rodar localmente.
- Rode linter e testes localmente antes de abrir o PR; o CI repete as mesmas
  verificações.
- Mantenha o estilo do código existente; formatação automática do projeto
  (quando houver) é a referência.

## Conduta e segurança

Ao participar, você concorda com o [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).
Vulnerabilidades devem ser relatadas de forma privada, conforme
[`SECURITY.md`](SECURITY.md) — nunca em issue pública.
