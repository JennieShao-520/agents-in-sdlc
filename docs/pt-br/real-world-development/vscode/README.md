---
slug: pt-br/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

O **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** no VS Code leva o GitHub Copilot ao editor que você já usa. No Visual Studio Code e no GitHub Codespaces, você trabalhará com o modo de agente do Copilot Chat, conectará ferramentas externas por MCP e usará agentes personalizados sem sair do IDE, onde o Copilot tem acesso aos arquivos, ao terminal e aos problemas.

Você começará adicionando instruções personalizadas e observando o Copilot segui-las; depois, usará o modo de agente para criar um recurso de filtragem na interface, na camada de dados e nos testes. Em seguida, conectará o servidor MCP do Playwright para testar o recurso no navegador antes de abrir um pull request. Por fim, revisará e usará um agente personalizado de acessibilidade e acompanhará, orientará e iterará nas alterações do Copilot sem sair do editor.

## Exercícios

| Exercício | Tópico | Descrição |
|----------|-------|-------------|
| [0. Pré-requisitos][ex0] | Configuração | Crie seu repositório e Codespace |
| [1. Instruções personalizadas][ex1] | Contexto | Adicione e verifique instruções personalizadas no VS Code |
| [2. Modo de agente][ex2] | Geração de código | Crie um recurso de filtragem com o modo de agente |
| [3. MCP com Playwright][ex3] | Ferramentas externas | Teste o recurso no navegador com o servidor MCP do Playwright |
| [4. Agentes personalizados][ex4] | Agentes especialistas | Revise e use agentes personalizados |
| [5. Gerenciar agentes][ex5] | Monitoramento | Acompanhe e oriente sessões de agentes |
| [6. Iterar][ex6] | Revisão | Revise o trabalho do Copilot localmente e escolha os próximos passos |
| [Opcional: incorporar o Foundry][foundry-toolkit] | Agentes de IA | Prepare um modelo, implante um agente e conecte-o ao site com VS Code e Foundry Toolkit |

## Pré-requisitos

Antes do workshop, confirme que você tem:

- [ ] Uma conta do GitHub com um plano ativo **Copilot Student, Pro, Pro+, Business ou Enterprise**
- [ ] Acesso ao GitHub Codespaces

> [!TIP]
> Estudantes verificados podem obter o GitHub Copilot gratuitamente pelo [GitHub Education][student-plan]. O plano **Copilot Student** inclui os recursos de agente, MCP, revisão de código e Copilot CLI usados neste workshop.

[student-plan]: https://github.com/education/students

## Comece

**[Comece pelos pré-requisitos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
