---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o MCP do Playwright."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você usou a skill `quality-checks` para executar verificações automatizadas e o MCP do Playwright para observar a filtragem no navegador. Agora reunirá esses recursos em um agente personalizado com um processo de QA definido.

Nesta lição, você vai explorar como agentes personalizados trabalham com instruções, skills e ferramentas MCP, criar e examinar um perfil reutilizável de garantia de qualidade (QA) e selecionar o agente para revisar o recurso de filtragem.

## Cenário

A Tailspin Toys quer revisar requisitos, qualidade do código, verificações automatizadas, cobertura de testes e comportamento no navegador antes de abrir um pull request (PR). Um agente personalizado pode coordenar esse processo e gerar um relatório reutilizável.

## O que é um agente personalizado?

Um agente personalizado é uma versão especializada do Copilot definida em um perfil Markdown. O perfil descreve a finalidade, as instruções e as ferramentas disponíveis. Neste workshop, você definirá a função de QA em `.github/agents/qa.agent.md` e a selecionará no Copilot CLI.

Cada personalização tem uma função: as instruções do repositório descrevem os padrões da equipe; a skill `quality-checks` reúne verificações repetíveis; o MCP do Playwright fornece ferramentas de navegador; e o perfil de QA orienta o Copilot para avaliar requisitos e relatar conclusões. O perfil não substitui esses recursos nem exige outra conversa.

## Criar o perfil de QA

1. Volte ao Codespace e confirme que a conversa de filtragem está no modo Interactive.
2. Peça ao agente padrão que crie o agente personalizado:

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## Examinar o perfil

Revise o perfil antes de usar o agente para confirmar o processo e os limites de autoridade.

1. Digite `/diff` e abra `.github/agents/qa.agent.md`.
2. Leia o frontmatter. `description` é obrigatório; `name` é opcional, mas fornece um nome de exibição claro.
3. Confirme que QA começa pelos requisitos, segue as instruções do repositório, executa a skill `quality-checks` e usa o MCP do Playwright.
4. Confirme que o relatório inclui evidências, que o agente pede permissão antes de alterar código de implementação e que não faz commits nem abre PRs.
5. Se o perfil não incluir alguma dessas responsabilidades ou restrições, peça ao agente padrão que o revise.

## Executar QA em relação à issue

O Copilot CLI carrega os agentes do projeto quando uma conversa começa. Retome a conversa de filtragem depois de criar o perfil e selecione QA para que ele use a issue e as decisões de planejamento já presentes no contexto.

1. Ative o agente:

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> Como o agente acabou de ser criado, talvez ele ainda não apareça na lista. O comando acima o ativa.

2. Peça ao agente que revise o recurso:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Confirme que QA usa a issue e as decisões corretas. Forneça a URL da issue ou o contexto ausente, se solicitado.
4. Leia o relatório quando o trabalho terminar.

## Resumo e próximos passos

Você adicionou uma função especialista reutilizável ao fluxo e revisou seu trabalho: explorou a interação entre agentes personalizados, instruções, skills e ferramentas MCP; criou e examinou um perfil de QA; e revisou as conclusões em relação à issue.

Agora a implementação, a atualização da skill, o perfil de QA, os testes e o relatório de verificação estão prontos para revisão. Em seguida, você [reunirá tudo em um PR e usará o Agent Merge][next-lesson].

## Recursos

- [Criar agentes personalizados para o Copilot CLI][create-agents]
- [Configuração de agentes personalizados][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
