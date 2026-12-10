---
title: "Lição 8 - Criar e integrar o PR do recurso"
description: "Revise a filtragem, as instruções, a skill, o perfil de QA e os testes; depois, crie o PR e use o Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

A implementação da filtragem, as atualizações de instruções e da skill, o perfil de garantia de qualidade (QA) e os testes estão salvos em uma única branch. É hora de revisar tudo em conjunto e abrir um pull request. Você fez o merge do PR das avaliações por estrelas manualmente; desta vez, permitirá que o **Agent Merge** gerencie o processo.

> [!NOTE]
> Normalmente, dividiríamos o recurso, as atualizações de instruções e da skill e o agente de QA em alguns PRs. Para simplificar o workshop, todo o fluxo de filtragem e qualidade ficou em uma conversa e branch.

Nesta lição, você vai aprender o que é o Agent Merge, examinar a alteração completa e as evidências de verificação, criar o PR de filtragem e habilitar o Agent Merge somente depois da revisão.

## Cenário

Você usou o Copilot para planejar, implementar e verificar um recurso. Agora a Tailspin Toys quer automatizar o trabalho restante do PR, mantendo a autorização do merge sob o controle da pessoa desenvolvedora.

## Apresentação do Agent Merge

O **Agent Merge** automatiza o trabalho necessário para integrar um pull request. Quando habilitado, o Copilot resolve os bloqueios do PR — como verificações de integração contínua (CI) com falha, comentários de revisão e necessidade de rebase — e habilita o merge automático do GitHub quando o repositório permite.

Até aqui, você selecionou **Merge pull request** manualmente. Revise o trabalho e confirme que está pronto antes de habilitar o Agent Merge.

## Usar o Agent Merge para gerenciar o PR

1. Volte ao Codespace.
2. Abra o seletor de agentes com `/agent`.
3. Na lista, selecione **Default** e pressione <kbd>Enter</kbd>.
4. Revise o diff completo com `/diff`. Compare a filtragem, as instruções, a skill, o perfil de QA e os testes com a issue e o plano. Confirme que as verificações e as evidências de QA estão atualizadas e revise quaisquer falhas ou verificações ignoradas.
5. Crie um PR com `/pr create`.
6. Ative o Agent Merge com `/pr agentmerge`.
7. O Copilot acompanhará a integração contínua no PR e fará o merge quando tudo for aprovado.
8. Confirme que recebeu uma mensagem semelhante a `PR #14 was squash-merged successfully.`

> [!IMPORTANT]
> O Agent Merge não ignora aprovações obrigatórias, proteção de branches, filas de merge, configurações do repositório ou permissões ausentes. Se houver um bloqueio, leia o motivo e faça manualmente o merge revisado quando o repositório permitir.

## Resumo e próximos passos

Você automatizou várias etapas do desenvolvimento: geração, teste e validação de código e o processo do pull request. Aprendeu sobre o Agent Merge, revisou a alteração e as evidências, criou o PR e confirmou o merge.

Em seguida, você [explorará outros comandos de barra do Copilot CLI][next-lesson] para contexto, modelos, compartilhamento e delegação opcional à nuvem.

## Recursos

- [Gerenciar pull requests com o Copilot CLI][manage-prs]
- [Referência de comandos do Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
