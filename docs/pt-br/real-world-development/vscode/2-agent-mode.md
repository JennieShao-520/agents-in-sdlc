---
title: "Exercício 2 - Adicionar funcionalidades com o modo de agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até atualizações simples de um aplicativo podem exigir alterações em vários arquivos e a execução de testes. Uma pessoa desenvolvedora precisa localizar os arquivos, fazer as mudanças, testar, depurar e descobrir o que ficou faltando. O modo de agente do Copilot ajuda a executar esse fluxo: explora a estrutura do projeto, faz alterações coordenadas, executa tarefas como testes e corrige problemas encontrados.

> [!NOTE]
> Embora os nomes sejam parecidos, o modo de agente e o agente de nuvem atendem a experiências diferentes. O modo de agente trabalha no IDE, com ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como uma pessoa parceira da equipe, usando issues e pull requests.

Neste exercício, você verá como o modo de agente explora o projeto, identifica arquivos e implementa recursos na interface e na camada de dados. Você também revisará alterações e testes antes do merge.

## Cenário

À medida que a lista de jogos cresce, você quer permitir filtros por categoria e editora. Na lição anterior, você adicionou um helper de editoras. Agora, concluirá o trabalho restante na camada de dados, na interface e nos testes.

## Executar o site Tailspin Toys

O site é uma plataforma de financiamento coletivo para jogos de tabuleiro com tema de desenvolvimento. É um aplicativo Astro que gera páginas HTML estáticas durante a compilação. As páginas consultam diretamente um banco SQLite local usando Drizzle ORM; não há API de back-end separada nem framework de interface do lado do cliente. Os helpers reutilizáveis de acesso a dados ficam em `src/lib/`, e a interatividade usa um `<script>` do Astro com APIs padrão do DOM.

### Iniciar o site

1. Volte ao Codespace. Depois da lição anterior, você deve estar em `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

   Quando o servidor Astro estiver pronto, será exibido um endereço semelhante a `http://localhost:4321`.
5. Abra o endereço no terminal mantendo pressionada a tecla <kbd>Command</kbd> (Mac) ou <kbd>Ctrl</kbd> (Windows/Linux).

> [!NOTE]
> Se um diálogo solicitar a abertura de `http://localhost:4321`, feche-o selecionando **x**. No Codespaces, o URL localhost é redirecionado para `https://<your-codespace-name>-4321.app.github.dev/`, um túnel privado para o servidor.

### Explorar o site

Na página inicial, a lista apresenta jogos de tabuleiro com títulos, imagens e descrições. Ao selecionar um jogo, você verá a página de detalhes com informações como título, descrição, editora e categoria.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> No Codespace, abra o Copilot Chat e selecione **New Chat** para começar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa informa a configuração necessária.

O modelo do projeto cria automaticamente um backlog de issues. Peça ao GitHub Copilot para exibi-lo.

1. No seletor de agentes da visualização Chat, escolha **Agent**.

   ![Seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

2. Selecione **Claude Sonnet 4.5** na lista de modelos.

> [!CAUTION]
> A inclusão desse modelo não representa uma preferência dos autores. Ele foi usado para criar o workshop e manter as sugestões relativamente consistentes. Como modelos de linguagem são probabilísticos, os resultados podem variar.

> [!NOTE]
> O Copilot pode usar um comando MCP diferente, mas ainda deve concluir a tarefa.

3. Envie:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para permitir que o comando liste as issues.
5. Revise a lista priorizada.

## Revisar arquivos de instruções

Antes de pedir ao agente que gere código, revise `.github/instructions/ui.instructions.md`, que orienta a implementação de recursos do site.

1. No Codespace, abra `.github/instructions/ui.instructions.md`.
2. Observe a arquitetura, os princípios de design de componentes, testabilidade e acessibilidade, além dos links para instruções de Astro, Tailwind CSS e Drizzle.

> [!TIP]
> Arquivos de instruções podem referenciar outros arquivos e exemplos do projeto. Os caminhos são relativos ao próprio arquivo de instruções, o que permite reutilizar instruções e dividir conjuntos complexos.

## Implementar a funcionalidade de filtragem

A filtragem exige alterações na lógica da camada de dados (`src/lib/`), nos testes e na interface da página de listagem de jogos. Os testes precisam passar antes do merge.

1. Continue a conversa atual ou selecione **New Chat**.
2. Selecione **Add Context**, **Instructions** e **ui**.

   ![Selecionar o arquivo de instruções de UI](../../../_images/ex3-select-instructions-file.png)

3. Confirme que **Agent** continua selecionado.
4. Confirme que o modelo **Claude Sonnet 4.5** continua selecionado.
5. Envie:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Observe o Copilot explorar o projeto, localizar a camada de dados, a interface e os testes, editar os arquivos e executar os testes.

   ![Copilot explorando os arquivos do projeto](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> O processo pode levar alguns minutos. Enquanto trabalha, o Copilot explora, modifica arquivos e executa testes. Os controles **Keep** e **Undo** podem aparecer no editor; aguarde a conclusão antes de decidir sobre todas as alterações.

7. Quando solicitado, selecione **Continue** para executar os testes.

   ![Solicitação para executar testes no painel Copilot Chat](../../../_images/ex3-agent-mode-run-tests.png)

8. Alguns testes podem falhar durante o processo. O Copilot alterna entre a geração de código e os testes até concluir a tarefa sem detectar erros.
9. Examine o código gerado.

   ![Sessão concluída do modo de agente do Copilot](../../../_images/ex3-agent-mode-proposed-changes.png)

> [!CAUTION]
> Revise sempre o código gerado pelo Copilot ou por outras ferramentas de IA.

10. Volte ao navegador com o site em execução e explore o recurso.
11. Depois de confirmar o funcionamento e revisar o código, selecione **Keep** na janela do Copilot Chat.

## Resumo e próximos passos

Você usou o modo de agente para implementar um recurso na interface e na camada de dados, explorar e alterar arquivos relacionados e revisar as alterações e os testes.

Agora, [teste o recurso com o servidor MCP do Playwright][next-lesson] e abra um pull request.

### Exercício bônus – Implementar paginação

À medida que a lista de jogos cresce, será necessário implementar paginação. Use as práticas deste exercício e as instruções existentes. Decida se a pessoa usuária poderá escolher o tamanho da página ou se ele será fixo, forneça ao Copilot o contexto necessário e itere sobre as alterações.

## Recursos

- [Modos ask, edit e agent do Copilot: o que fazem e quando usar cada um][choose-mode]
- [Modo de agente no VS Code][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
