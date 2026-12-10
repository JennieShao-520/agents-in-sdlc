---
title: "第 12 课 - 使用 GitHub Pages 部署网站"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审查拉取请求，并验证 Space Quiz 已上线。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

使用 GitHub Pages 部署 Space Quiz，为它提供公开访问入口。Copilot 可以准备工作流并引导部署，但你仍需负责审查更改并确认网站已上线。

本课将介绍如何：

- 要求 Copilot 配置 GitHub Pages 部署。
- 在合并前审查工作流和拉取请求。
- 跟进部署并验证已发布的网站。

## 场景

Space Quiz 已保存在 GitHub 存储库中，但人们还需要一种简单的方式来体验它。使用 GitHub Pages 发布这个单文件网站，就能通过公开 URL 访问，而无需添加服务器或运行时依赖项。

## 要求 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送此提示词前，请检查批准设置和目标存储库。如果选择 **Approve all**，不要期待系统再单独请求确认。

在 `space-quiz` 的 Copilot app 会话中，发送以下提示词：

```plaintext
为此存储库准备 GitHub Pages 部署。创建一个 GitHub Actions 工作流：如有需要，先构建网站；当更改进入默认分支后，将网站部署到 GitHub Pages。如果存储库中尚无 README，请添加一份，介绍此应用以及如何在本地运行。使用这些更改创建拉取请求，并报告拉取请求链接以及任何必需的 Pages 设置或权限。不要合并、启用 auto-merge、更改 Pages 设置或部署。停止并等待我审查。
```

## 审查工作流和拉取请求

1. 确认只有在存储库尚无 README 时才添加 README。
2. 审查拉取请求中的更改，包括工作流的构建和部署步骤、触发条件及权限。
3. 确认工作流从默认分支部署，而不是从尚未合并的拉取请求部署。
4. 要求修正任何问题，并审查更新后的差异。授权合并前，等待必需的拉取请求检查全部通过。

## 批准合并并部署

> [!WARNING]
> 以下提示词授权智能体合并已审查的拉取请求、更改存储库的 Pages 设置并发布网站。只有在完成审查并确认存储库和拉取请求后，才发送此提示词。根据批准设置，这些操作可能不会再次请求确认。

将 `<PR_NUMBER>` 替换为已审查的拉取请求编号，然后单独发送以下提示词：

```plaintext
我已审查此存储库中的拉取请求 <PR_NUMBER>，并授权合并和部署。使用 GitHub Actions 启用 GitHub Pages；只有必需检查全部通过后才合并该拉取请求，并持续监控部署，直到成功。报告已上线网站的最终 URL。如果你没有启用 Pages 或合并的权限，请准确告知我需要批准或执行什么操作；在网站实际上线前，不要报告成功。
```

![三阶段示意图：已合并的 space-quiz 拉取请求；GitHub Actions 中成功运行的 Deploy website 工作流，包含 Build website、Upload artifact 和 Deploy to Pages 步骤；以及位于 yourname.github.io/space-quiz/ 的在线 Space Quiz。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 跟踪 GitHub Actions 部署运行，直到成功。
2. 打开报告的 URL，确认 Space Quiz 已加载。

如果智能体无权启用 Pages 或合并拉取请求，请按照它提供的具体说明操作。只有部署成功且网站可以访问后，才能将任务视为完成。

## 总结与后续步骤

Space Quiz 现已作为在线网站发布。你还亲自验证了部署，而不是只依赖智能体的报告。继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
