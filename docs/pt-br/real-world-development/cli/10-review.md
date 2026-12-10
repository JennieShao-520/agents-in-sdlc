---
title: "Lição 10 - Encerramento e próximos passos"
description: "Recapitule o fluxo do Copilot CLI, os dois pull requests, as personalizações reutilizáveis e outros recursos."
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

Você usou o GitHub Copilot CLI em um fluxo contínuo de trabalho na Tailspin Toys. Você preparou um Codespace, instalou a CLI, explorou o projeto e encontrou a issue de filtragem; adicionou avaliações por estrelas, revisou a alteração no navegador e integrou manualmente seu primeiro pull request (PR); planejou a filtragem, implementou-a com Autopilot e revisou-a no modo Interactive; orientou o agente com instruções personalizadas; personalizou a skill `quality-checks` para executar testes, lint e verificação de tipos; usou o servidor Model Context Protocol (MCP) do Playwright no navegador; criou e selecionou um agente de garantia de qualidade (QA); revisou a alteração e autorizou o Agent Merge; e explorou comandos de barra para contexto, modelos, compartilhamento e delegação opcional.

## O que você entregou

O workshop inclui dois marcos de PR, cada um em sua própria branch baseada em `main` atualizada:

1. **Avaliações por estrelas:** exiba o `starRating` existente e um estado explícito para jogos sem avaliação nos cards.
2. **Filtragem e fluxo de qualidade:** implemente a filtragem, atualize as instruções e aplique-as ao recurso, personalize o relatório de `quality-checks`, crie um perfil de QA e inclua os testes relacionados.

Do planejamento da filtragem até a abertura do PR, você usou a mesma conversa e branch. Esse trabalho foi reunido em um PR para simplificar o workshop.

## Diferentes formas de verificação

Você verificou o código com testes automatizados, examinou o site no navegador e usou o Copilot com MCP para explorar o comportamento. A skill `quality-checks` executou testes unitários, lint e verificação de tipos no novo formato de relatório. O agente de QA reuniu os resultados e revisou requisitos e cobertura antes do PR.

Os testes adicionados devem preencher lacunas reais; uma execução de QA sem novos testes pode estar correta. Revise o código e as evidências antes de autorizar o merge e atualize as evidências afetadas após mudanças.

## Boas práticas

O contexto e as ferramentas fornecidos influenciam o trabalho do Copilot. Neste workshop, você atualizou instruções, personalizou uma skill, criou um perfil de QA e configurou um servidor MCP. Reutilize essas personalizações entre conversas e ajuste-as conforme as necessidades da equipe. Instruções definem padrões, skills descrevem tarefas repetíveis, agentes personalizados definem funções especialistas e servidores MCP conectam ferramentas externas. Revise as alterações e os resultados das ferramentas, não apenas o resumo do agente.

Escolha o **modo e o modelo** de acordo com a tarefa. Use **Plan** para definir a abordagem, **Interactive** para acompanhar alterações focadas e **Autopilot** para tarefas bem delimitadas. Escolha um modelo mais rápido para edições rotineiras e outro mais capaz para trabalhos complexos.

O contexto continua sendo tão importante quanto a infraestrutura. Descrever com clareza *o que* deseja criar, *por que* e *como* altera significativamente o resultado.

## Mais para explorar

Alguns outros recursos da CLI:

- `/review` para pedir ao agente de revisão de código que analise as alterações.
- `/rubber-duck` para discutir um problema e obter outra perspectiva.
- `/fleet` para coordenar subtarefas independentes em paralelo.
- `/worktree` para isolar outra tarefa.
- `/delegate` para enviar uma tarefa ao agente de nuvem do Copilot.

## Próximos passos

A melhor maneira de melhorar com qualquer ferramenta é continuar usando-a. Use-a em código de produção, projetos pessoais ou naquele pequeno aplicativo que você sempre quis criar. Compartilhe o que aprendeu com a equipe e explore a documentação.

Para ampliar a Tailspin Toys pelo terminal, continue com a série opcional [Foundry Backer Concierge][foundry]. Para comparar ambientes, explore os workshops de [VS Code][vscode], do [aplicativo GitHub Copilot][app] ou do [agente de nuvem][cloud].

## Recursos

- [Sobre o GitHub Copilot CLI][about-cli]
- [Referência de comandos do Copilot CLI][cli-reference]
- [Personalizar o Copilot CLI][customize-cli]
- [Gerenciar pull requests com o Copilot CLI][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
