---
title: "Lição 4 - Orientar o Copilot com instruções personalizadas"
description: "Explore as instruções do repositório, adicione um padrão de documentação e aplique-o ao código de filtragem."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisar ser feita de uma maneira específica, disponibilize essa orientação ao Copilot. Os [arquivos de instruções][instruction-files] descrevem não apenas *qual* código você quer, mas também *como* ele deve ser estruturado. Agora que você criou a filtragem, explore as instruções usadas pelo Copilot, adicione um padrão de documentação e aplique-o ao código.

Nesta lição, você vai explorar instruções do repositório e instruções com escopo por caminho, atualizar o arquivo de instruções para documentar os padrões de programação e observar o impacto dessas instruções no código.

## Cenário

A Tailspin Toys tem diretrizes de desenvolvimento, incluindo:

- Comentários devem explicar a intenção e decisões não óbvias, em vez de repetir o código.
- Funções exportadas em `db/` e `src/lib/` devem documentar finalidade, parâmetros e valores retornados com TSDoc/JSDoc, incluindo um argumento `db` injetável quando houver.
- Componentes reutilizáveis do Astro devem documentar seus contratos `Props`; os comentários devem continuar atualizados quando o código relacionado mudar.
- As orientações existentes de formatação e lint devem ser preservadas.

## Arquivos de instruções

As instruções personalizadas fornecem contexto e preferências para que o Copilot entenda melhor o estilo e os requisitos de programação. Elas podem especificar convenções, bibliotecas e comentários preferidos. Você pode criar instruções para todo o repositório ou para tipos específicos de arquivo.

- `.github/copilot-instructions.md` é o único arquivo de instruções enviado em **todas** as solicitações do repositório. Inclua nele informações gerais do projeto, como a pilha tecnológica, o que está sendo criado e as práticas recomendadas.
- `.github/instructions/*.instructions.md` fornece orientações para linguagens, tipos de arquivo ou tarefas específicas.

> [!NOTE]
> O suporte a outros formatos de instrução varia entre ambientes. Consulte a [referência de suporte a instruções personalizadas][custom-instructions-support] antes de depender de um formato específico.

## Explorar os arquivos de instruções deste projeto

1. Volte ao Codespace.
2. No editor do Codespaces, abra `.github/copilot-instructions.md`.
3. Observe a descrição do projeto e as seções **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. As orientações aninhadas de **GitHub Actions Workflows** em **Code standards** também se aplicam às interações com o Copilot.
4. Explore `.github/instructions`, que contém instruções para arquivos Astro, a camada Drizzle, testes e outros tópicos.
5. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`, que define um glob relativo à raiz do repositório. Por exemplo, arquivos TypeScript que correspondam a `**/*.test.ts` são incluídos.
6. Abra `.github/instructions/drizzle.instructions.md` e observe os links para outros arquivos de instruções e arquivos do projeto. Esses links permitem dividir instruções extensas em arquivos menores e reutilizáveis e mostrar exemplos ao Copilot. Os caminhos são relativos ao arquivo de instruções.

## Atualizar as instruções conforme as orientações da equipe

Os arquivos existentes são um bom começo, mas falta indicar que novos arquivos TypeScript devem ter comentários TSDoc.

1. No mesmo Codespace, abra `.github/copilot-instructions.md`.
2. Localize **Code formatting guidance**, aproximadamente na linha 35.
3. Adicione este item ao final da seção:

   ```plaintext
   All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

O arquivo será salvo automaticamente.

## Usar as orientações atualizadas

O Copilot CLI carrega as instruções do repositório quando uma conversa começa. Depois de salvar as instruções, saia e retome a conversa de filtragem para carregá-las sem perder o contexto do recurso.

1. Se a conversa de filtragem ainda estiver aberta, digite `/exit`. O Copilot CLI salva as conversas automaticamente.
2. Na raiz do repositório, na branch `game-filters-cli`, retome a conversa:

   ```bash
   copilot --resume
   ```

   Se solicitado, selecione a conversa de filtragem e confirme que a branch `game-filters-cli` está selecionada.
3. Peça ao Copilot que aplique as orientações atualizadas:

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. Digite `/diff` e revise os arquivos TypeScript alterados. Observe os novos comentários TSDoc e confirme que descrevem o código corretamente.

## Resumo e próximos passos

Você explorou como o Copilot CLI obtém contexto dos arquivos de instruções e aplicou um novo padrão ao recurso. Explorou instruções do repositório e com escopo por caminho, atualizou o arquivo de instruções e observou o impacto no código gerado.

Em seguida, você [personalizará e executará a skill reutilizável de verificações de qualidade][next-lesson] para executar lint e testes de maneira consistente.

## Recursos

- [Adicionar instruções personalizadas ao Copilot CLI][instruction-files]
- [Suporte a instruções personalizadas][custom-instructions-support]
- [Boas práticas para criar instruções personalizadas][instructions-best-practices]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
