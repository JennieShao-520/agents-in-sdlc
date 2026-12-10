---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo de agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa deve ser feita de determinada maneira — ou se o Copilot precisa conhecer informações adicionais — torne esse contexto acessível. Os [arquivos de instruções][instruction-files] orientam a geração de código.

Neste exercício, você explorará como contexto do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot; gerará a primeira parte dos dados de filtragem com as instruções atuais; adicionará um padrão a `.github/copilot-instructions.md`; repetirá o prompt para observar o efeito; e fará commit das instruções e da parte inicial da filtragem em `main`.

> [!CAUTION]
> O código gerado pode não seguir todos os padrões, pois o Copilot é não determinístico. O objetivo é observar a tendência de mudança após atualizar as instruções, não obter resultados idênticos caractere por caractere.

## Arquivos de instruções

### Cenário

A Tailspin Toys tem diretrizes de desenvolvimento: a camada de dados precisa de testes unitários, a interface deve ter modo escuro e visual moderno, o código deve incluir comentários TSDoc e cada arquivo deve começar com um bloco de comentários que explique sua finalidade.

### Instruções personalizadas

Instruções personalizadas fornecem contexto e preferências sobre estilo e requisitos de programação. Elas podem definir convenções, bibliotecas e comentários preferidos, para todo o repositório ou para tipos específicos de arquivo.

- `.github/copilot-instructions.md` é enviado ao Copilot em **todas** as solicitações do repositório e deve conter contexto geral do projeto.
- `.github/instructions/*.instructions.md` fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> No IDE, instruções são usadas para gerar código no Copilot Chat, não para conclusões de código ou sugestões da próxima edição. O Copilot Chat, o Copilot CLI e o agente de nuvem usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`. Também há suporte a formatos como `AGENTS.md` e `CLAUDE.md`.

### Boas práticas para gerenciar instruções

- Mantenha `copilot-instructions.md` focado em contexto do projeto, estrutura e padrões globais.
- Use arquivos `*.instructions.md` para tipos de arquivo ou tarefas específicas.
- Escreva orientações claras em linguagem natural e inclua exemplos.

Não existe uma única forma de criar instruções. Experimente para descobrir o que funciona no projeto.

> [!TIP]
> O projeto inclui instruções para tarefas como [atualizações de UI][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode gerar instruções; cada ambiente apresenta esse recurso de uma forma diferente. Para modelos, consulte [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizadas do projeto

1. Abra `.github/copilot-instructions.md` no editor ou na interface web do GitHub.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação aninhada **GitHub Actions Workflows**.
3. Explore `.github/instructions`, que contém instruções para arquivos Astro, a camada Drizzle, testes e outros tópicos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe `applyTo`, um glob relativo à raiz do repositório. Por exemplo, arquivos TypeScript que correspondam a `**/*.test.ts` são incluídos.
5. Observe as instruções para criar testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e confira os links para outros arquivos de instruções e do projeto. Esses caminhos são relativos ao arquivo de instruções.

> [!NOTE]
> **Code formatting requirements** documenta os padrões atuais, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Criar uma branch para as alterações

1. Volte ao Codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat *antes* de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> No Codespace, abra o Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício; cada etapa indica a configuração necessária.

Envie um prompt com as instruções atuais; depois, atualize as instruções e repita o mesmo prompt.

1. Feche as guias antigas do editor para que o Copilot use somente o contexto desejado.
2. Abra `src/lib/publishers.ts` para indicar onde o helper deve ficar.
3. No seletor de agentes do Chat, escolha **Agent**.

   ![Seletor de agentes na visualização Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. O Copilot explorará o projeto e aplicará alterações, possivelmente ao helper e aos testes.
6. Observe que a função proposta é tipada, recebe um cliente `db` como primeiro argumento e retorna um array tipado de editoras. Essas convenções vêm de `.github/instructions/drizzle.instructions.md`, aplicável a `src/lib/*.ts`.
7. Observe que o código **não inclui** comentários TSDoc nem cabeçalho no arquivo.

> [!CAUTION]
> Como o Copilot é probabilístico, talvez ele inclua comentários mesmo sem essa exigência. O objetivo é observar a melhoria de consistência após atualizar as instruções.

## Adicionar um novo padrão ao repositório

1. Abra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**, perto da linha 27.
3. Adicione estas linhas logo abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> Instruções do repositório são o local adequado para padrões gerais; use arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Repetir o prompt e observar a mudança

1. No Copilot Chat, selecione **New Chat** para limpar o histórico.
2. Selecione `src/lib/publishers.ts` novamente.
3. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe que o arquivo proposto começa com um bloco semelhante a:

   ```typescript
   /**
    * Helpers de acesso a dados de editoras para a plataforma de financiamento coletivo Tailspin Toys.
    * Fornece funções para recuperar informações de editoras do banco de dados.
    */
   ```

5. Observe que a função inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Retorna uma lista de todas as editoras com id e nome.
    *
    * @param db - O cliente de banco de dados Drizzle.
    * @returns Uma promessa que resolve para um array de objetos de editora.
    */
   ```

O Copilot agora segue um novo padrão do projeto. O exercício seguinte usará esse código.

## Fazer commit das instruções e enviar a branch

1. Abra o terminal e verifique as alterações:

   ```bash
   git status
   ```

2. Adicione as instruções e todos os arquivos alterados pelo Copilot para o helper:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # Se git status mostrar outras alterações relacionadas (por exemplo, testes), adicione esses arquivos também.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

3. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e fazer merge de um pull request

Peça ao Copilot que encontre a issue das instruções, crie um PR associado e depois faça o merge e atualize `main`.

1. Abra um terminal e, no Copilot Chat do Codespace, selecione **Agent**.
2. Pressione <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) para abrir o Chat.
3. Envie:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Revise cada ação do GitHub solicitada e selecione **Allow** quando apropriado. Na primeira utilização das ferramentas do GitHub já conectadas ao projeto, talvez o VS Code solicite que você entre na sua conta.
5. Depois da criação do PR, peça:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

6. Revise as solicitações de ações do GitHub e comandos de shell e permita-os quando apropriado.

Você criou e integrou um pull request com a ajuda do GitHub Copilot.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto das instruções e usou o Copilot Chat para observar a geração com as instruções existentes, adicionar um padrão geral, repetir o prompt e integrar a atualização e o helper em `main`.

Em seguida, você usará as instruções no [modo de agente][next-lesson] para implementar um recurso do backlog.

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Boas práticas para instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Instruções personalizadas pessoais para o GitHub Copilot][personal-instructions]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
