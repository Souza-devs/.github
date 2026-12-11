# Política de segurança — Souza-devs

## Relatando uma vulnerabilidade

**Não abra issue pública** com detalhes de uma vulnerabilidade.

Use o relato privado do GitHub:

1. Abra o repositório afetado.
2. Vá à aba **Security**.
3. Clique em **Report a vulnerability** (relato privado de vulnerabilidade).
4. Descreva o problema, o impacto e, se possível, passos para reproduzir.

Se o botão não estiver disponível no repositório, entre em contato de forma
privada com o fundador, [@EdmSouza](https://github.com/EdmSouza), pelos canais
do perfil dele, sem publicar detalhes técnicos em espaço público.

## O que esperar

- Confirmação de recebimento e avaliação inicial pelo mantenedor.
- Correção desenvolvida de forma privada quando o relato procede.
- Divulgação coordenada após a correção estar disponível; crédito ao relator,
  se desejado.

## Boas práticas nos projetos da organização

- Segredos apenas em secrets do GitHub Actions / variáveis de ambiente —
  nunca no código ou em arquivos versionados.
- Dependabot e secret scanning habilitados nos repositórios (ver
  `docs/REPOSITORY_SETTINGS.md`).
- Dependências atualizadas regularmente e revisadas em pull request.
