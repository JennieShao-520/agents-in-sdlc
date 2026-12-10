---
slug: ja-jp/real-world-development/vscode
title: "Visual Studio Code"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code の **[GitHub Copilot Chat](https://code.visualstudio.com/docs/copilot/chat/copilot-chat)** を使うと、普段使っているコードエディターで GitHub Copilot を利用できます。Visual Studio Code と GitHub Codespaces で Copilot Chat の agent mode を操作し、MCP 経由で外部ツールに接続し、カスタムエージェントを使います。IDE を離れる必要はありません。Copilot はファイル、ターミナル、問題をすべて確認できます。

まずカスタム命令を追加して、Copilot がそれに従うことを確認します。次に agent mode で UI、データレイヤー、テストを横断するフィルター機能を実装します。続いて Playwright MCP サーバーを接続し、pull request を作成する前に Copilot にブラウザーを操作させて機能をテストします。最後にアクセシビリティ用のカスタムエージェントを確認して使い、エディターを離れずに Copilot の変更を監視、調整、反復します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成する |
| [1. カスタム命令][ex1] | コンテキスト | VS Code でカスタム命令を追加して確認する |
| [2. Agent mode][ex2] | コード生成 | agent mode でフィルター機能を構築する |
| [3. Playwright MCP][ex3] | 外部ツール | Playwright MCP サーバーを使い、ブラウザーで機能をテストする |
| [4. カスタムエージェント][ex4] | 専門エージェント | カスタムエージェントを確認して使う |
| [5. エージェントの管理][ex5] | 監視 | エージェントセッションを監視して方向を調整する |
| [6. 反復][ex6] | レビュー | Copilot の作業をローカルでレビューし、次の手順を選ぶ |
| [オプション: Foundry を組み込む][foundry-toolkit] | AI エージェント | VS Code と Foundry Toolkit を使う3つのモジュールでモデルを準備し、エージェントをデプロイしてサイトに接続する |

## 前提条件

このワークショップを始める前に、次のものを用意してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] GitHub Codespaces へのアクセス

> [!TIP]
> 有料プランをお持ちでない場合、認証済みの学生は [GitHub Education][student-plan] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使う agent、MCP、code review、Copilot CLI の機能が含まれているため、すべてのハーネスを完了できます。

[student-plan]: https://github.com/education/students
## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-agent-mode/
[ex3]: 3-mcp/
[ex4]: 4-custom-agents/
[ex5]: 5-managing-agents/
[ex6]: 6-iterating/
[foundry-toolkit]: 7-foundry-toolkit/
