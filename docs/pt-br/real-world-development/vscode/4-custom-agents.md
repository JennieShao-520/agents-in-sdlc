---
title: "Exercício 4 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios do fluxo de desenvolvimento. Arquivos Markdown na pasta `.github/agents` do repositório fornecem instruções direcionadas, práticas recomendadas, padrões de código e conhecimento específico. Assim, equipes podem transformar sua experiência em agentes reutilizáveis de acessibilidade, segurança ou testes.

Agentes personalizados são definidos em arquivos Markdown dentro de `.github/agents` no projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que define o comportamento, a especialização e as instruções.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] se sobrepõem: ambos costumam usar arquivos Markdown para orientar a IA. A distinção prática é que o **agente personalizado** é o executor e as **skills** são ferramentas. Agentes têm sua própria janela de contexto e podem orquestrar skills ou outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes e poderá usar uma skill de fluxo de PR ou de testes.

> [!NOTE]
> Não existe uma única forma correta de criar um agente. Teste e itere para encontrar o que funciona nos seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer que sua plataforma de financiamento coletivo seja acessível a pessoas com diferentes capacidades visuais e preferências. Comentários de usuários apontam que o tema escuro tem contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado. Você usará um agente personalizado para implementar esse recurso.

Neste exercício, você revisará um agente de acessibilidade existente e o usará no modo de agente do Copilot Chat.

## Revisar o agente personalizado de acessibilidade

O agente de acessibilidade já foi criado.

1. Volte ao Codespace e, no terminal, crie uma branch baseada em `main` para manter o PR de filtragem separado:

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. Abra `.github/agents/accessibility.md` e observe os campos `name` e `description` no frontmatter YAML.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Revise as responsabilidades, as práticas de acessibilidade, os exemplos de HTML, CSS e JavaScript e as armadilhas comuns.

## Usar o agente personalizado no Copilot Chat

O VS Code mostra os agentes de `.github/agents` no seletor de agentes, na parte inferior da visualização Copilot Chat.

> [!TIP]
> **Abrir o Copilot Chat**
>
> No Codespace, abra o Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa. O modo e o modelo variam por exercício.

1. Se ainda não estiver selecionado, escolha **Agent**.
2. No seletor de agentes, que mostra o agente ativo — por padrão, **default** — escolha **Accessibility agent**.
3. Envie:

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. O Copilot explorará o código, proporá alterações e editará arquivos, como componentes Astro, CSS e testes.
5. Acompanhe os arquivos modificados pelo indicador **Files changed**.

> [!NOTE]
> O processo pode levar alguns minutos. O Copilot está alterando arquivos reais do repositório; cada edição aparece no Chat para revisão.

Você acompanhará e orientará o trabalho na próxima lição.

## Resumo e próximos passos

Você explorou agentes personalizados, assistentes que codificam a experiência e os padrões da equipe em papéis reutilizáveis. Aprendeu como são definidos e usou um agente personalizado no modo de agente do Copilot Chat.

Em seguida, [acompanhe e oriente o trabalho do agente][next-lesson], revise as alterações e peça um controle de modo claro na mesma sessão.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Criar agentes personalizados no IDE][creating-custom-agents-ide]
- [Agentes personalizados no VS Code][custom-agents-vscode]
- [Configuração de agentes personalizados][custom-agents-config]
- [Agentes personalizados no awesome-copilot][awesome-copilot-agents]

---

| [← Lição anterior: Testar o recurso com o servidor MCP do Playwright][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
