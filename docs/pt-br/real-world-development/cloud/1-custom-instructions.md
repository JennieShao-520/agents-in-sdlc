---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa deve ser feita de determinada maneira — ou se o Copilot precisa conhecer informações de contexto — torne essas informações acessíveis. Os [arquivos de instruções][instruction-files] orientam o Copilot sobre *o que* fazer e *como* fazer.

Neste exercício, você explorará como contexto do projeto, diretrizes de programação e padrões de documentação chegam ao Copilot por meio de instruções do repositório e instruções com escopo por caminho. Também adicionará um padrão geral a `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos percursos de VS Code e CLI, aqui você não fará uma comparação de prompts antes e depois. O agente de nuvem trabalha de forma assíncrona em issues do GitHub, então é mais difícil demonstrar o impacto lado a lado. Você verá a influência das instruções ao revisar os PRs do agente mais adiante.

## Arquivos de instruções

### Cenário

A Tailspin Toys mantém diretrizes de desenvolvimento: a camada de dados precisa de testes unitários, a interface deve ter modo escuro e visual moderno, o código deve incluir comentários TSDoc e cada arquivo deve começar com um bloco de comentários que explique sua finalidade.

### Instruções personalizadas

As instruções personalizadas fornecem contexto e preferências sobre estilo e requisitos de programação. Elas podem definir convenções, bibliotecas e comentários preferidos, para todo o repositório ou para tipos específicos de arquivo.

- `.github/copilot-instructions.md` é enviado ao Copilot em **todas** as solicitações do repositório e deve conter contexto geral do projeto.
- `.github/instructions/*.instructions.md` fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> No IDE, os arquivos de instruções são usados para gerar código no Copilot Chat, não para conclusões de código ou sugestões da próxima edição. O Copilot Chat, o Copilot CLI e o agente de nuvem usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo`. O Copilot também aceita formatos como `AGENTS.md` e `CLAUDE.md`.

### Boas práticas para gerenciar instruções

- Mantenha `copilot-instructions.md` focado em contexto do projeto, estrutura e padrões globais.
- Use arquivos `*.instructions.md` para tipos de arquivo ou tarefas específicas.
- Escreva orientações claras em linguagem natural e inclua exemplos.

Não existe uma única forma de criar instruções. Experimente para descobrir o que funciona no projeto.

> [!TIP]
> O projeto inclui instruções para tarefas como [atualizações de UI][ui-instructions] e [Astro][astro-instructions]. O Copilot também pode ajudar a gerar instruções; a interface varia conforme o ambiente. Para modelos, consulte [awesome-copilot][awesome-copilot].

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções personalizadas do projeto

1. Abra `.github/copilot-instructions.md` na interface web do GitHub ou no Codespace.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**, incluindo a orientação aninhada **GitHub Actions Workflows**.
3. Explore `.github/instructions`, que contém instruções para arquivos Astro, a camada de dados Drizzle, testes e outros tópicos.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe `applyTo`, que define um glob relativo à raiz do repositório. Por exemplo, arquivos TypeScript que correspondam a `**/*.test.ts` são incluídos.
5. Observe as instruções específicas para criar testes unitários.
6. Abra `.github/instructions/drizzle.instructions.md` e confira os links para outros arquivos de instruções e arquivos do projeto. Esses caminhos são relativos ao próprio arquivo de instruções.

> [!NOTE]
> **Code formatting requirements** descreve os padrões atuais, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de arquivo.

## Adicionar um padrão ao repositório

O agente de nuvem lerá as instruções da branch de destino da issue. Crie uma branch e faça merge das alterações em `main` antes de atribuir trabalho no próximo exercício.

1. No terminal do Codespace, crie uma branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. Abra `.github/copilot-instructions.md` e localize **Code formatting requirements**, perto da linha 27.
3. Adicione estas linhas abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> Instruções do repositório são o local adequado para padrões gerais; use arquivos `*.instructions.md` para linguagens, tipos de arquivo ou tarefas específicas.

## Fazer commit, push e merge da atualização

1. Prepare e faça commit da alteração:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. No GitHub.com, abra um pull request da branch `custom-instructions-cloud` para `main` e faça o merge.

> [!TIP]
> Se preferir trabalhar diretamente em `main` neste workshop, você pode ignorar a etapa de branch e fazer commit diretamente nela.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto das instruções do projeto e adicionou um padrão geral a `.github/copilot-instructions.md`. Verá o efeito desse padrão nos PRs gerados pelo agente de nuvem nas próximas lições.

Em seguida, [atribua sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalizar o GitHub Copilot][instruction-files]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever instruções melhores para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
