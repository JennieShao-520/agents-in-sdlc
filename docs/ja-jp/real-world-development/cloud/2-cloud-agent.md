---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩んでいない組織は、ほとんどありません。未解決のセキュリティ課題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能要望などがあります。GitHub Copilot cloud agent は、コードの更新や機能の追加を自律的に実行できます。作業が終わると、エージェントは人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、より重要な作業に集中できます。

Copilot cloud agent を使って、次の内容を確認します。

- コード生成環境をカスタマイズする。
- 操作を安全に行う方法を理解する。
- Issue の範囲を明確に定める重要性を学ぶ。
- Issue を Copilot に割り当てる。

## シナリオ

Tailspin Toys には、対応したい技術的負債があります。最初のサイトを構築した請負業者が、ドキュメントを十分に作成していませんでした。まず、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメントコメントを追加します。

また、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーの別のゲームを関連ゲームとして表示し、利用者がほかのゲームも見られるようにします。完成度の高い実装はまだ必要なく、UX の受け入れテストに使えるものを求めています。この作業は現在のブロッカーですが、優先度がより高い Issue もあります。

どちらも、優先度が下がりやすいタスクです。Copilot cloud agent に割り当てると、開発者が別の作業をしている間に非同期で進められます。その後、戻って成果をレビューし、期待どおりか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様に、バックグラウンドでタスクを実行できます。[GitHub Issue を Copilot に割り当てる][assign-issue]など、いくつかの方法で作業を依頼できます。割り当てると、Copilot は進捗を記録するドラフト pull request を作成し、環境を準備してタスクに取りかかります。作業中も完了後もセッションを確認できます。提案された解決策のレビュー準備ができると、Copilot が pull request で通知します。

## 適切な範囲の命令の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単な作業にも、詳細を調べると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階を踏んで学び、試し、調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

これまでの演習で、カスタム命令と Copilot のガイド方法を確認しました。カスタム命令の演習に取り組んだ場合は `.github/copilot-instructions.md` の動作を確認したはずです。まだの場合は、この機会に内容を簡単に見ておきましょう。Copilot cloud agent に作業を割り当てる前に、リポジトリに用意されている命令ファイルを読むだけで確認し、後でその影響を見つけられるようにします。

GitHub の Web UI または、起動済みの場合は Codespace で次のファイルを開きます。

- `.github/copilot-instructions.md`: **Code standards** セクションを確認します。特に TypeScript の規約と TSDoc のドキュメントコメントに関する指示に注目してください。
- `.github/instructions/unit-tests.instructions.md`: `applyTo` frontmatter を確認します。この命令は `**/*.test.ts` ファイルに適用されます。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てると、生成された pull request に、命令ファイルに由来する TSDoc コメント、TypeScript 規約、ファイルヘッダーが反映されます。後の演習で PR をレビューするときに、改めて確認します。

## Copilot cloud agent の開発環境を準備する

誰が作業する場合でも、コードの作成には通常、特定の環境と初期化スクリプトが必要です。Copilot にタスクを割り当てる場合も同様で、cloud agent はソフトウェアエンジニアのように作業します。

Cloud agent は作業環境に [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定する[専用のセットアップワークフロー][setup-workflow]を作成すると、作業開始前に実行するツールや依存関係をカスタマイズできます。ラボの流れと学習のため、あらかじめ設定済みです。単一の Astro アプリで Node.js、プロジェクトの依存関係、エンドツーエンドテスト用ブラウザーバイナリ、マイグレーションとシード済みの SQLite データベースを利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの Actions タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 独自の手順に必要な最小限の権限を設定します。Copilot は操作用のトークンを別に受け取ります。
    permissions:
      # たとえば依存関係をインストールするためにセットアップ手順でリポジトリを clone する場合は、`contents: read` 権限が必要です。セットアップ手順で clone しない場合は、完了後に Copilot が自動的に実行します。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体は Astro + Drizzle/libSQL)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテスト用にローカル SQLite データベースをマイグレーションし、シードします。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルと同じですが、重要な点がいくつかあります。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは、Copilot が pull request の作業を開始する前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブからワークフローを手動実行できるため、Copilot が実行するのを待たずに正常動作を確認できます。

## ドキュメントを追加する

ドキュメントの重要性は広く認識されていますが、多くのプロジェクトで情報が古かったり、不足していたりします。このような技術的負債は対応されずに残り、生産性を下げ、コードベースの保守や新しいメンバーの参加を難しくします。Copilot はドキュメント作成が得意なため、cloud agent に依頼するのに適した Issue です。バックグラウンドで必要なドキュメントを作成します。後の演習で成果を確認します。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. **Create** を選択して Issue を作成します。
8. 右側にある **Assign to Copilot** を選び、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。
10. **Pull Requests** タブを選択します。
11. 新しく作成された pull request (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。PR が一覧にない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が todo リストを作成したことを確認します。

> [!NOTE]
> Copilot の todo リストが PR に表示されるまで、数分かかることがあります。Copilot は環境を準備し (先ほど確認したワークフローを実行します)、プロジェクトを分析して、問題への最適な取り組み方を決めています。

13. todo リストを確認し、Copilot が実行するタスクを見ます。
14. pull request のタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot セッションの表示](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 表示が更新されない場合は、ウィンドウを更新してください。

16. ライブセッションをスクロールして、Copilot の作業を確認します。コードを調査して状態を把握し、計画を考えて決定し、コードを作成する様子を見られます。

完了まで数分かかることがあります。Copilot cloud agent の主な利点は、非同期で作業を行い、開発者が別のタスクに集中できることです。別のタスクも Copilot cloud agent に割り当ててから、アプリケーションへの機能追加に取り組みましょう。

## ゲーム詳細ページに関連ゲームを追加する

GitHub Copilot cloud agent の利点の1つは、作業を分担できることです。デザインチーム向けに関連ゲームを追加する作業が短時間で終わるとしても、その時間をほかのタスクに使えます。Copilot cloud agent に割り当ててみましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択し、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択し、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことが分かります。

![目の絵文字で Copilot が Issue に対応中であることを示す](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は2つ目の依頼に取りかかっています。Copilot cloud agent はソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。作業完了後に確認できます。次は、カスタムエージェントの作成と使用を見ていきましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents] を確認しました。Issue を Copilot に割り当て、非同期に作業を進めてもらえます。技術的負債の解消、新機能の作成、別のフレームワークからのコード移行などに利用できます。

次の内容を確認しました。

- コード生成環境をカスタマイズする。
- 操作を安全に行う方法を理解する。
- Issue の範囲を明確に定める重要性を学ぶ。
- Issue を Copilot に割り当てる。

cloud agent がバックグラウンドで作業する間、カスタムエージェントの作成と使用に取り組めます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、前のモジュールで確認したカスタム命令も使えます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
