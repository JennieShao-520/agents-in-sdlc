---
title: "Exercício 5 - Monitorar e gerenciar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Agentes personalizados][previous-lesson] |
|:--|

No modo de agente, o Copilot explora o código, propõe alterações, edita arquivos e executa comandos. Como esse trabalho acontece na sua máquina em tempo real, o Copilot Chat no VS Code mostra cada chamada de ferramenta e edição. Você pode revisar diffs, aceitar ou rejeitar mudanças individuais e orientar a conversa com prompts de acompanhamento sem sair do editor.

Neste exercício, você acompanhará o trabalho do agente de acessibilidade em tempo real, revisará e aceitará as edições propostas e pedirá que ele adicione um controle de modo claro ao lado do controle de alto contraste.

## Cenário

O agente personalizado de acessibilidade da [Lição 4][previous-lesson] está implementando o modo de alto contraste. Enquanto o trabalho acontece, a equipe de design também solicita um controle de modo claro. Em vez de começar uma nova conversa, você orientará a sessão atual.

## Acompanhar o progresso do Copilot

1. Volte à visualização Copilot Chat da Lição 4.
2. Acompanhe as chamadas de ferramentas, leituras, edições e comandos de terminal.
3. Para cada diff exibido, selecione **Keep** para aceitar a alteração ou **Undo** para revertê-la.
4. Abra **Files changed** na parte superior do Chat para ver todos os arquivos alterados.

> [!NOTE]
> Se uma ferramenta solicitar permissão, por exemplo, para executar um comando de terminal, o agente pausará e mostrará **Allow**. Aprove apenas comandos que você considerar seguros.

5. Aguarde o agente concluir o modo de alto contraste e resumir as alterações.

## Orientar o agente para adicionar o modo claro

1. No Copilot Chat, envie:

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. O agente examinará as alterações existentes e proporá as mudanças para o modo claro.
3. Revise cada edição e use **Keep** ou **Undo**.
4. Se o agente seguir uma direção indesejada, como refatorar os controles de modo, interrompa-o com **Stop** ao lado da entrada do Chat e envie uma orientação mais clara.

> [!TIP]
> Prompts de acompanhamento permitem ajustar ou ampliar o trabalho sem começar outra conversa. Por exemplo, solicite CSS mais simples com variáveis, integração do modo claro ao painel de configurações existente ou atalhos de teclado.

## Revisar o conjunto de alterações

1. Abra **Source Control** no VS Code.
2. Revise todos os arquivos alterados, incluindo componentes Astro, estilos e testes.
3. Examine os diffs e confirme os atributos ARIA, a navegação por teclado, o HTML semântico e a persistência no armazenamento local.
4. Quando estiver satisfeito, prepare e faça commit das alterações no painel Source Control. Você as publicará na próxima lição.

## Resumo e próximos passos

Você acompanhou e orientou uma sessão em andamento, revisou cada edição e aceitou ou rejeitou alterações. Também pediu ao agente que ampliasse o trabalho com o modo claro sem perder o contexto.

Na [próxima lição][next-lesson], publique seu trabalho de acessibilidade como um pull request e revise as alterações feitas pelo agente local durante o laboratório.

## Recursos

- [Copilot Chat no VS Code][copilot-chat-vscode]
- [Usar o modo de agente][agent-mode]

---

| [← Lição anterior: Agentes personalizados][previous-lesson] | [Próxima lição: Iterar no trabalho do Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
