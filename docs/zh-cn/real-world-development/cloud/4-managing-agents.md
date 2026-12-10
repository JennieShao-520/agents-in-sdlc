---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前两项练习中，你要求 Copilot cloud agent 处理了三项独立任务，用于改进用户体验和添加功能。Cloud agent 虽然可以异步、自主地工作，但监控这些任务仍然很重要。

你可以使用多种工具管理分配给 cloud agent 的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个任务控制中心，你可以查看所有拥有未关闭拉取请求 (PR) 的智能体任务，检查已执行的操作，并在会话进行中提供指导。

本课将介绍如何：

- 使用智能体页面监控 cloud agent 任务。
- 在会话进行中提出额外功能要求。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到现在也是添加浅色模式的好时机。由于网站样式和切换功能已经需要更新，团队希望同时添加此功能。你将指导智能体，让它在实现高对比度模式的同时也添加浅色模式。

## 查看 Copilot cloud agent 任务

查看当前分配给 Copilot cloud agent 的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主区域和左侧区域中的任务列表。列表中应包含你分配给 Copilot 的任务，例如：
   - 更新代码文档。
   - 生成用于修改游戏的 API。
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码。
   - 为 Copilot 创建工作环境。
   - 设置 MCP 服务器。
   - 执行完成分配任务所需的各项步骤。

> [!NOTE]
> 实际显示的步骤因 Copilot 的工作状态和处理方式而异。

4. 同时查看右侧显示的 PR 面板。你可以在此查看 PR 和已更改文件，进一步跟踪任务。

## 指导 cloud agent

了解当前活动任务后，要求 Copilot 在实现高对比度模式的同时添加浅色模式切换功能。

1. 选择负责添加高对比度模式的会话。确切标题会根据 Copilot 使用的名称和当前工作状态而异。

    ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 观察会话几分钟，直到它显示设置已完成并开始执行任务。此时应能看到类似下方的消息。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示词：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面上的 cloud agent 任务，突出显示 Steer active session while Copilot is working 对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 注意 Copilot 如何确认收到提示词，并将它加入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务。收到消息时，它正在进行的步骤完成后，会把新要求加入工作流程。

这可能还需要几分钟。等待时，可以停下来回顾目前学到和探索的内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，这是监控和指导 GitHub Copilot cloud agent 任务的中心位置。在此任务控制中心中，你可以跟踪所有活动和已完成的任务、审查正在进行的工作，并重定向会话以调整范围或提供额外指导。

本课介绍了：

- 使用任务控制中心和智能体页面监控 cloud agent 任务。
- 重定向正在运行的会话，要求添加额外功能。

Copilot 正在完成无障碍功能。接下来，[迭代改进 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代改进 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
