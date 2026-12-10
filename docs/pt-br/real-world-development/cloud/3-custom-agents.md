---
title: "Exercício 3 - Agentes personalizados"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## O que são agentes personalizados?

[Agentes personalizados][custom-agents-concept] do GitHub Copilot são assistentes de IA especializados em tarefas ou domínios do fluxo de desenvolvimento. Arquivos Markdown na pasta `.github/agents` do repositório fornecem instruções, práticas recomendadas, padrões de código e conhecimento específico. Uma equipe pode transformar sua experiência em agentes reutilizáveis, como agentes de acessibilidade, segurança ou testes.

Os agentes podem ser definidos em `.github/agents` no projeto ou globalmente em `~/.copilot/agents`. Cada arquivo tem frontmatter YAML com pelo menos `name` e `description`, seguido de um prompt Markdown que descreve o comportamento, a especialização e as instruções.

### Agentes personalizados e skills de agente

Agentes personalizados e [skills de agente][agent-skills-concept] se sobrepõem: ambos costumam usar arquivos Markdown para orientar a IA. A distinção prática é que o **agente personalizado** é o executor e as **skills** são ferramentas. Agentes têm sua própria janela de contexto e podem orquestrar skills ou outros agentes. Neste laboratório, o agente de acessibilidade revisará e atualizará o site conforme as diretrizes e poderá usar skills de fluxo de PR ou de testes.

> [!NOTE]
> Não existe uma única forma correta de criar um agente. Teste e itere para encontrar o que funciona nos seus ambientes e cenários.

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## Cenário

A Tailspin Toys quer que sua plataforma de financiamento coletivo seja acessível a pessoas com diferentes capacidades visuais e preferências. Comentários de usuários apontam que o tema escuro tem contraste insuficiente. A equipe de design solicitou um modo de alto contraste que possa ser ativado e desativado. Você usará um agente personalizado para implementar esse recurso.

Neste exercício, você examinará como agentes personalizados são definidos e atribuirá uma tarefa a um deles.

## Revisar o agente personalizado de acessibilidade

O agente de acessibilidade já foi criado.

1. Volte ao Codespace e abra `.github/agents/accessibility.md`.
2. Observe o frontmatter YAML com `name` e `description`.

> [!CAUTION]
> O frontmatter com `name` e `description` é obrigatório para agentes personalizados.

3. Revise as seções sobre responsabilidades para gerar código acessível, práticas recomendadas, exemplos de HTML, CSS e JavaScript e erros comuns.

## Criar e atribuir uma issue

O painel de agentes é um ponto central para atribuir tarefas e acompanhar sessões. Crie uma issue para o modo de alto contraste e atribua-a ao agente personalizado.

1. Acesse o repositório.
2. Selecione **Issues**, **New issue** e **Blank issue**.
3. Defina **Title** como `Add high contrast mode to website`.
4. Defina **Description** como:

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

5. Selecione **Create** e depois **Assign to Copilot**.
6. Selecione **Accessibility agent** na lista de agentes.

   ![Atribuição do agente de nuvem com o agente de acessibilidade selecionado](../../../_images/ex5-select-custom-agent.png)

7. Selecione **Assign**. O Copilot começará a trabalhar em segundo plano.

## Resumo e próximos passos

Você explorou agentes personalizados, assistentes especializados que permitem transformar a experiência e os padrões da equipe em orientações reutilizáveis. Aprendeu como são definidos e atribuiu uma tarefa ao agente personalizado.

Agora, [acompanhe e oriente a sessão do agente][next-lesson] no painel de agentes.

## Recursos

- [Sobre agentes personalizados][custom-agents]
- [Preparar o uso de agentes personalizados na organização][org-custom-agents]
- [Preparar o uso de agentes personalizados na empresa][enterprise-custom-agents]

---

| [← Lição anterior: Agente de nuvem do GitHub Copilot][previous-lesson] | [Próxima lição: Monitorar e gerenciar agentes →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
