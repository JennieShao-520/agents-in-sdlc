---
title: "Exercício 3 - Testar o recurso com o servidor MCP do Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo de agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você acabou de criar o recurso de filtragem com o modo de agente. Antes de abrir um pull request, confirme se ele funciona no navegador. Em vez de navegar pelo aplicativo manualmente, conecte o **servidor MCP do Playwright** e deixe o Copilot controlar um navegador real. Depois, publique a branch e abra o PR.

Neste exercício, você conhecerá o Model Context Protocol (MCP), adicionará o servidor Playwright ao workspace, pedirá ao Copilot que teste a filtragem e publicará a branch para abrir um PR.

## O que é o Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) é uma forma padronizada de agentes de IA se comunicarem com ferramentas e serviços externos. Ele permite acessar informações atualizadas por meio de recursos e executar ações em nome da pessoa usuária por meio de ferramentas.

![Diagrama da interação do modo de agente com contexto, LLM e ferramentas, incluindo ferramentas de servidores MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

Um servidor MCP funciona como ponte entre o agente de IA e as ferramentas externas, como APIs existentes ou ferramentas locais. Cada servidor representa um conjunto diferente de ferramentas e recursos.

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: fornece APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: automatiza o navegador, incluindo navegação por páginas, preenchimento de formulários e seleção de botões.

Há muitos outros servidores MCP. O GitHub mantém um [registro MCP](https://github.com/mcp) para facilitar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência. Revise cuidadosamente o código-fonte, verifique quem o publicou e considere as implicações de segurança. Use servidores confiáveis e tenha cautela ao conceder acesso a recursos ou operações confidenciais.

## Revisar a configuração MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no Codespace.
2. Observe o servidor `github` já configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Essa configuração vem do modelo do projeto e permitiu que o Copilot lesse o backlog na lição anterior. Ela usa o [servidor MCP remoto do GitHub][remote-github-mcp-server], acessado por HTTP e autenticado na primeira utilização.

## Adicionar o servidor MCP do Playwright

Adicione um segundo servidor. O [servidor MCP do Playwright][playwright-mcp-server] fornece ao Copilot um navegador controlável.

1. Em `.vscode/mcp.json`, adicione `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

O servidor `playwright` é local: o VS Code o inicia na máquina com `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível, necessário no Codespace, que não tem uma área de trabalho para exibi-la.

> [!NOTE]
> A Tailspin Toys já usa Playwright nos testes de ponta a ponta, portanto o navegador normalmente já está instalado. Se o Copilot informar que falta um navegador, peça que execute `npx playwright install chromium` e tente novamente.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP sob demanda e solicita confirmação de confiança na primeira vez que o Copilot usa as ferramentas.

1. Em `.vscode/mcp.json`, selecione **Start** acima de `playwright` para iniciar o servidor e confirmar a configuração.
2. Se o VS Code solicitar confirmação de confiança, revise a configuração e escolha confiar no servidor.

Iniciá-lo manualmente é opcional: se você pular essa etapa, o VS Code iniciará o servidor e solicitará confiança quando o Copilot precisar das ferramentas.

## Testar o recurso de filtragem

Com o servidor conectado e o aplicativo em execução, peça ao Copilot que exercite a filtragem:

1. Se o servidor de desenvolvimento não estiver em execução, abra um terminal separado no Codespace e execute:

   ```bash
   npm run dev
   ```

2. No Copilot Chat, envie o prompt:

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

3. O agente abrirá o navegador, aplicará os filtros e relatará o que observou. Compare o resumo com os critérios de aceitação da issue; se encontrar um problema, faça perguntas ou peça uma correção antes de abrir o PR.

O servidor MCP do Playwright usa a [árvore de acessibilidade][playwright-mcp-server] da página, em vez de capturas de tela. O agente analisa elementos estruturados e rotulados, como botões, links e itens de lista, da mesma forma que tecnologias assistivas; assim, a verificação funcional também oferece uma checagem básica de acessibilidade.

> [!NOTE]
> O aplicativo precisa estar em `http://localhost:4321`. Se o servidor de desenvolvimento estiver parado, inicie-o antes de enviar o prompt. Na primeira utilização, o Playwright pode precisar baixar um navegador. Se faltar um, peça ao Copilot que execute `npx playwright install chromium`.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar a branch e criar um pull request

1. No Codespace, abra **Source Control** e revise as alterações do Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.

   ![Painel Source Control com as alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Criar o pull request

1. No Copilot Chat, selecione **New Chat**.
2. No seletor de agentes, confirme que **Agent** está selecionado para permitir o uso das ferramentas do GitHub.
3. Peça ao Copilot que crie o PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Se necessário, selecione **Continue** para permitir as ações. Na primeira utilização de uma ferramenta do GitHub, talvez seja solicitado que você se autentique.
5. Confira se o Copilot localizou a issue correta e criou o PR.
6. Abra o link do PR para revisá-lo, mas **não faça o merge ainda**.

## Resumo e próximos passos

Você conheceu o MCP, adicionou o servidor Playwright, testou a filtragem no navegador e publicou a branch para abrir um PR.

Você usou um servidor MCP para testar o recurso. Em seguida, [crie um agente personalizado][next-lesson] para agilizar tarefas focadas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todo mundo está falando sobre isso?][mcp-blog-post]
- [Servidor MCP do Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP do GitHub][github-mcp-server]
- [Registro MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
