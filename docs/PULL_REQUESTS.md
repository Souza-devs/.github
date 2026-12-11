# Pull requests — Souza-devs

O pull request é a unidade de entrega da organização: pequeno, descrito e
revisado. Este documento detalha o padrão resumido no
[`CONTRIBUTING.md`](../CONTRIBUTING.md).

## Título

Formato Conventional Commits, pois o título vira a mensagem do squash merge:

```text
feat(api): adiciona endpoint de listagem de vagas
fix(parser): trata arquivo vazio sem lançar exceção
docs: documenta variáveis de ambiente
```

Tipos: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`, `perf`,
`build`, `style`, `revert`. Mudança incompatível leva `!` (`feat(api)!: ...`)
e explicação no corpo do PR.

## Tamanho e escopo

- Um assunto por PR; mudanças independentes vão em PRs separados.
- Prefira até ~400 linhas alteradas. PRs maiores devem ser divididos ou
  trazer justificativa e um guia de revisão (ordem de leitura dos arquivos).
- Refatoração ampla não se mistura com mudança de comportamento.

## Descrição

Use o template padrão da organização
([`.github/pull_request_template.md`](../.github/pull_request_template.md)):

- **Resumo** do que muda e por quê.
- **Tipo de mudança** marcado.
- **Issue relacionada** (`Closes #123`, quando aplicável).
- **Como testar** — comandos e passos para validar manualmente.
- **Checklist** marcado com honestidade (testes, documentação, sem segredos).

PR incompleto abre como **draft** e só sai do rascunho quando estiver pronto
para revisão, com CI verde.

## Revisão

- Pelo menos **uma aprovação** é obrigatória para merge na `main`.
- O arquivo `CODEOWNERS` de cada repositório define revisores automáticos;
  na organização, o padrão é o fundador ([@EdmSouza](https://github.com/EdmSouza)).
- Aprovações antigas são descartadas quando novos commits são enviados
  (*dismiss stale reviews*).
- Todas as conversas precisam estar resolvidas antes do merge.
- Quem revisa comenta no código, com sugestões concretas quando possível;
  quem recebe responde ou ajusta — silêncio não é concordância.

## Merge

- **Squash merge** é o único método habilitado: o histórico da `main` fica
  linear, um commit por PR, com o título do PR como mensagem.
- A branch de origem é **apagada automaticamente** após o merge.
- Merge só com CI verde e checks obrigatórios aprovados; exceções são
  registradas no próprio PR pelo mantenedor.
