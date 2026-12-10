---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

É provável que poucas organizações não enfrentem dívidas técnicas: problemas de segurança não resolvidos, código legado que precisa de atualização ou solicitações de recursos esquecidas no backlog por falta de tempo. O agente de nuvem do GitHub Copilot pode atualizar código e adicionar funcionalidades de forma autônoma. Ao concluir, ele cria um PR de rascunho para revisão humana. Assim, você pode delegar tarefas demoradas e se concentrar em outras prioridades.

Neste exercício, você explorará a personalização do ambiente de desenvolvimento, a execução segura de operações, a importância de delimitar issues e a atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys quer resolver dívidas técnicas. Primeiro, pretende adicionar comentários TSDoc a todas as funções exportadas do aplicativo. A equipe de design também quer uma seção de jogos relacionados nas páginas de detalhes, para exibir outros títulos da mesma categoria e testar a experiência. Embora essa melhoria esteja bloqueada, há issues mais prioritárias. Essas são tarefas adequadas para atribuir ao agente de nuvem, que pode trabalhar de forma assíncrona enquanto você cuida de outras atividades.

## Apresentação do agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot][copilot-agents] executa tarefas em segundo plano de maneira semelhante a uma pessoa desenvolvedora. Você pode, por exemplo, [atribuir uma issue do GitHub ao Copilot][assign-issue]. O Copilot cria um PR de rascunho para acompanhar o progresso, prepara o ambiente e inicia o trabalho. Você pode acompanhar a sessão durante a execução ou depois da conclusão. Quando a solução estiver pronta para revisão, o agente mencionará você no PR.

## A importância de instruções bem delimitadas

Não há mágica no GitHub Copilot: ainda é necessário pensar. Mesmo tarefas aparentemente simples podem ter complexidades. [Delimite cuidadosamente o trabalho do agente de nuvem][cloud-agent-best-practices] e trate-o como uma pessoa parceira de programação: trabalhe por etapas, aprenda, experimente e adapte o processo. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Antes de atribuir trabalho, examine os arquivos de instruções incluídos no repositório:

- `.github/copilot-instructions.md`: confira **Code standards**, especialmente as convenções de TypeScript e os comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observe o frontmatter `applyTo`, que limita essas instruções aos arquivos `**/*.test.ts`.

Ao atribuir a issue `Code lacks documentation`, observe os comentários TSDoc, as convenções de TypeScript e os cabeçalhos de comentário no PR gerado. Essas orientações vêm dos arquivos de instruções; você as revisará novamente em um exercício posterior.

## Configurar o ambiente de desenvolvimento do agente

O agente de nuvem usa [GitHub Actions][github-actions] para preparar o ambiente. Você pode personalizá-lo com um workflow especial em `.github/workflows/copilot-setup-steps.yml`, executado antes do trabalho. O arquivo já está configurado neste laboratório para instalar Node.js e dependências, baixar os navegadores do Playwright e preparar o banco SQLite:

```yaml
name: "Copilot Setup Steps"

# Permite testar as etapas de configuração na guia "Actions" do repositório
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Defina as permissões no nível mínimo necessário para *suas etapas*. O Copilot receberá um token próprio para as operações dele.
    permissions:
      # Para clonar o repositório durante a configuração, por exemplo, para instalar dependências, você precisará da permissão `contents: read`. Se não clonar o repositório nas etapas de configuração, o Copilot fará isso automaticamente depois que elas terminarem.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuração do front-end/aplicativo - Node.js (todo o aplicativo agora usa Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migre e popule o banco SQLite local para que compilações e testes tenham dados.
      - name: Set up the database
        run: npm run db:setup
```

Esse arquivo se parece com outros workflows do GitHub, mas contém alguns pontos importantes:

- Há um único job, `copilot-setup-steps`, executado no GitHub Actions antes de o Copilot começar o PR.
- O gatilho `workflow_dispatch` permite executar o workflow manualmente na guia **Actions** para testá-lo sem esperar que o Copilot o inicie.

## Adicionar documentação

Documentação desatualizada ou ausente é uma dívida técnica que reduz a produtividade e dificulta a manutenção. O Copilot pode ajudar a criar documentação, então esta é uma boa tarefa para delegar.

1. Em uma nova guia, acesse o repositório no github.com.
2. Selecione **Issues** e depois **New issue**.
3. Selecione **Blank issue**.
4. Defina **Title** como `Code lacks documentation`.
5. Defina **Description** como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. Selecione **Create** e, à direita, **Assign to Copilot**.

   ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

7. Selecione **Assign**.
8. Abra a guia **Pull Requests**.
9. Abra o PR recém-criado, com título semelhante a `[WIP]: Code lacks documentation`. Se não aparecer, aguarde um ou dois minutos e atualize a página.
10. Aguarde a lista de tarefas do Copilot no PR. Isso pode levar alguns minutos enquanto o agente configura o ambiente, executa o workflow e analisa o projeto.
11. Revise a lista de tarefas e o que o Copilot pretende fazer.
12. No cronograma do PR, procure a atualização indicando que o agente começou a trabalhar.
13. Selecione **View session**.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Talvez seja necessário atualizar a janela para ver o indicador atualizado.

14. Acompanhe a sessão ao vivo para observar o Copilot explorar o código, entender o estado do projeto, planejar e criar código. Isso pode levar vários minutos. Enquanto trabalha, você pode atribuir outra tarefa e cuidar de outras atividades.

## Adicionar uma seção de jogos relacionados

1. No GitHub.com, abra **Issues** e selecione **New issue** e **Blank issue**.
2. Defina o título como `Show related games on the game details page`.
3. Use esta descrição:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. Selecione **Create**. À direita, selecione **Assign to Copilot** para abrir a caixa de atribuição e depois **Assign**.

   ![Atribuição de uma issue ao Copilot](../../../_images/shared-assign-copilot.png)

   ![Detalhes da atribuição da issue ao Copilot](../../../_images/ex4-assign-copilot-details.png)

Pouco depois, o emoji 👀 no primeiro comentário da issue indica que o Copilot começou a trabalhar.

![O Copilot usa o emoji de olhos para indicar que está trabalhando na issue](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot trabalha de forma semelhante a uma pessoa desenvolvedora. Você não precisa acompanhá-lo continuamente; revise o resultado quando estiver pronto e continue com os agentes personalizados.

## Resumo e próximos passos

Você explorou o agente de nuvem do GitHub Copilot e atribuiu issues para resolver dívida técnica e criar recursos de forma assíncrona. Também examinou o ambiente de execução, as instruções e a criação de issues bem delimitadas.

Com o agente trabalhando em segundo plano, agora você pode criar e usar agentes personalizados. O agente de nuvem também pode usar servidores MCP; as instruções personalizadas foram abordadas em lições anteriores.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Boas práticas para o workflow de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
