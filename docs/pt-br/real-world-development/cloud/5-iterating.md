---
title: "Exercício 5: Iterar no trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Durante este laboratório, você pediu ao GitHub Copilot que documentasse o código, criasse o recurso de jogos relacionados e implementasse recursos de acessibilidade, incluindo modos de alto contraste e claro. Revise as alterações e, se necessário, dê feedback ao Copilot antes de solicitar revisão ao restante da equipe.

### Cenário

Os fundamentos de design de software e DevOps não mudam com a IA generativa. Revise o código gerado e siga o processo normal de DevOps. Você examinará os PRs de documentação, jogos relacionados e acessibilidade antes de habilitar a revisão da equipe.

## Segurança e agente de nuvem do GitHub Copilot

O agente de nuvem executa tarefas de forma assíncrona. Para manter a segurança:

- O Copilot tem acesso de leitura ao repositório e acesso de escrita **somente** à branch usada para o trabalho.
- O agente é executado no GitHub Actions em um ambiente efêmero separado.
- Um ser humano precisa aprovar a execução de workflows do GitHub Actions.
- [O acesso a recursos externos é limitado por padrão](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluindo servidores MCP.

## Revisar a documentação gerada

Comece pelo PR do agente que adiciona documentação ao código.

> [!NOTE]
> Você pode ver um aviso de que o Copilot está bloqueado por um firewall. Isso é esperado, pois o acesso a recursos externos, incluindo servidores MCP, é limitado por padrão. Se quiser, [personalize ou desabilite o firewall][agent-firewall].

1. Acesse o repositório no GitHub.com e abra **Pull Requests**.
2. Abra o PR com um título semelhante a **Add missing documentation**.

> [!NOTE]
> Se o agente ainda estiver trabalhando, o PR terá a indicação **[WIP]**. Aguarde a conclusão, que pode levar alguns minutos.

3. Abra **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

4. Procure comentários TSDoc, convenções de TypeScript e cabeçalhos de arquivo, definidos nas instruções personalizadas examinadas no Exercício 2.
5. Na guia **Conversation**, confira se há workflows aguardando aprovação. Se houver, selecione **Approve and run workflows**.

   ![Aprovar e executar workflows](../../../_images/shared-approve-workflows.png)

6. Aguarde as verificações do aplicativo Astro nos checks do PR.

## Solicitar alterações ao GitHub Copilot

Você pode mencionar `@copilot` em comentários gerais ou em comentários sobre linhas de código no PR. O Copilot iniciará outra sessão para tratar do feedback. Por exemplo, peça cabeçalhos de comentário nos arquivos, comentários TSDoc em TypeScript e Astro ou um README que descreva a estrutura do aplicativo.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**.
2. Selecione **View Session** para acompanhar a nova sessão.
3. Use **Back to pull request** para voltar ao PR.

   ![Voltar ao pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o agente concluir, revise o novo commit na guia **Files changed**.

Continue iterando até ficar satisfeito. Depois, marque o PR como pronto para revisão e faça o merge, se apropriado.

![Marcar o PR como pronto para revisão](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

1. No GitHub.com, abra **Pull Requests** e selecione o PR com título semelhante a **Show related games on the game details page**.
2. Revise o código em **Files changed**.
3. Na guia **Conversation**, selecione **Approve and run workflows** caso haja workflows aguardando aprovação.
4. Aguarde as verificações do aplicativo Astro.
5. **Opcional:** teste o recurso no Codespace. Substitua `<branch-name>` pelo nome da branch criada pelo Copilot, por exemplo `copilot/fix-8`:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Você também pode solicitar alterações com um comentário na guia **Conversation**, por exemplo, para ajustar a quantidade de jogos relacionados ou adicionar cabeçalhos e comentários TSDoc. Observe que essa issue foi atribuída antes de atualizar as instruções personalizadas.

## Revisar os recursos de acessibilidade

O PR do agente de acessibilidade deve incluir o modo de alto contraste solicitado no Exercício 3 e o modo claro adicionado no painel de agentes no Exercício 4.

1. No GitHub.com, abra **Pull Requests** e selecione o PR com título semelhante a **Add high contrast mode to website**.
2. Revise o código em **Files changed**, observando os controles de modo, a persistência com armazenamento local, os estilos, os atributos de acessibilidade, a navegação por teclado e o código que alterna os modos.
3. Na guia **Conversation**, aprove os workflows, se necessário, e aguarde os checks do aplicativo Astro.
4. **Opcional:** teste manualmente no Codespace:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Inicie o aplicativo e teste os controles de alto contraste e modo claro no navegador, inclusive a persistência após recarregar a página.

Se encontrar problemas de acessibilidade, mencione **@copilot** em um comentário e solicite alterações.

## Exercício opcional — continuar delegando

O agente de nuvem funciona bem com itens reais do backlog. Crie outras issues e atribua-as ao Copilot, por exemplo:

- Criar um formulário para manifestar interesse em jogos.
- Implementar paginação na lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o percurso do agente de nuvem: examinou as instruções personalizadas, atribuiu issues ao agente e acompanhou a preparação e o trabalho assíncrono, criou e usou um agente personalizado de acessibilidade, orientou uma sessão ativa e revisou e aprimorou PRs do Copilot, incluindo a aprovação dos workflows.

## Revisão e próximos passos

Os outros percursos complementam o que você praticou:

- 🖥️ **[Percurso do VS Code](../../vscode/)** — explore o modo de agente do Copilot Chat e a integração MCP no IDE.
- 💻 **[Percurso da CLI](../../cli/)** — entregue duas alterações revisadas pelo terminal com Plan, Autopilot, skills, agentes personalizados, MCP do Playwright, Agent Merge e delegação opcional.

No seu repositório, atribua ao agente uma issue de refatoração ou cobertura de testes, crie outro agente personalizado ou configure `copilot-setup-steps.yml` para outra stack.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre os agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Boas práticas do workflow de configuração do agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
