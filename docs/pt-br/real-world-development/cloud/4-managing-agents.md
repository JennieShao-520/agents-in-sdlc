---
title: "Exercício 4 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Nos últimos exercícios, você atribuiu ao agente de nuvem três tarefas para melhorar a experiência e adicionar funcionalidades. Embora o agente trabalhe de forma autônoma e assíncrona, ainda é importante acompanhar as tarefas.

Você pode gerenciar tarefas na [página de agentes][agents-page] do GitHub.com. Esse painel central mostra tarefas com pull requests (PRs) abertos, permite examinar as operações realizadas e orientar sessões em andamento.

Neste exercício, você explorará a página de agentes para acompanhar tarefas e orientará uma sessão ativa para solicitar uma funcionalidade adicional.

## Cenário

Depois de atribuir ao agente a implementação do modo de alto contraste, a equipe decidiu adicionar também um modo claro. Como o agente já está trabalhando nos estilos do site e nos controles de alternância, você pedirá que inclua o modo claro.

## Revisar as tarefas do agente de nuvem

1. Acesse a [página de agentes do Copilot](https://github.com/copilot/agents).
2. Observe as tarefas no painel principal e no painel esquerdo, incluindo documentação, APIs para modificar jogos e o modo de alto contraste.
3. Selecione uma tarefa em andamento e examine as etapas executadas: obtenção do código, preparação do ambiente, configuração de servidores MCP e operações para concluir a tarefa.

> [!NOTE]
> As etapas exibidas variam conforme o estado do trabalho e a abordagem do Copilot.

4. Examine também o painel de PR à direita, que mostra o PR e os arquivos alterados.

## Orientar o agente de nuvem

1. Selecione a sessão do modo de alto contraste. O título exato depende do nome escolhido pelo Copilot e do estado do trabalho.

   ![Sessão de acessibilidade no painel de agentes](../../../_images/ex6-accessibility-session.png)

2. Aguarde até que o agente conclua a configuração e comece o trabalho.
3. Na caixa de diálogo **Steer active session while Copilot is working**, envie:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Tarefa do agente de nuvem com a caixa de orientação da sessão ativa destacada](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pressione <kbd>Enter</kbd> para enviar o prompt.
5. Observe o Copilot reconhecer a solicitação e incorporá-la ao fluxo.

## Deixar o Copilot trabalhar

O Copilot incorporará a nova solicitação depois de concluir a etapa em andamento. Isso pode levar alguns minutos; aproveite o tempo para refletir sobre o que aprendeu.

## Resumo e próximos passos

Você explorou a página de agentes, o painel central para monitorar e orientar tarefas do agente de nuvem. Acompanhou tarefas ativas e concluídas e redirecionou uma sessão em andamento para pedir uma funcionalidade adicional.

Com o Copilot trabalhando nos recursos de acessibilidade, agora você pode [iterar nos pull requests que ele criou][next-lesson].

## Recursos

- [Página de agentes do Copilot][agents-page]
- [Sobre agentes personalizados][custom-agents]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
