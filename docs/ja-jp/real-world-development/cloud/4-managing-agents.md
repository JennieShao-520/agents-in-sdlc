---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー体験の改善と機能追加を目的とする3つのタスクを GitHub Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。GitHub.com の[agents ページ][agents-page]もその1つです。この mission control では、オープンな pull request (PR) があるエージェントのタスクを確認できます。エージェントの作業内容を調べたり、進行中のセッションに指示を出して方向を調整したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視する。
- 実行中のセッションに指示を出し、機能を追加で依頼する。

## シナリオ

ハイコントラストモードの作成をエージェントに依頼した後、チームはライトモードも追加することにしました。サイトのスタイル更新と切り替え機能をすでに実装しているため、同時に追加するのが合理的です。エージェントに作業中の指示を出し、ハイコントラストに加えてライトモードも追加してもらいます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状況を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方に表示されるタスク一覧を確認します。次のようなタスクが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを1つ選択し、Copilot が実行した作業を確認します。次のような操作が含まれる場合があります。
   - リポジトリからコードをチェックアウトする。
   - Copilot の作業環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するための各種手順を実行する。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示される pull request (PR) ペインも確認します。ここでは、PR と変更されたファイルを確認できます。

## cloud agent の方向を調整する

実行中のタスクを確認できたので、ハイコントラストモードの作業中にライトモードも追加するよう Copilot に依頼します。

1. ハイコントラストモードの追加に関するセッションを選択します。正確なタイトルは Copilot が付けた名前と作業状況によって異なります。

    ![mission control でアクセシビリティセッションを表示する](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まるまで、数分セッションを確認します。以下のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページで、作業中の cloud agent に指示するダイアログを表示する](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot に作業を続けてもらう

前回と同じように、Copilot は更新されたタスクに取りかかります。プロンプトを送信した時点で実行していた手順が終わると、新しい依頼が作業に反映されます。

完了まで数分かかります。その間に、ここまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して案内する中心的な場所である、Copilot agents ページを確認しました。この mission control では、進行中と完了済みのタスクを追跡し、実行中の作業をレビューし、進行中のタスクに指示を出して範囲や方針を変更できます。

次の内容を確認しました。

- mission control と agents ページで cloud agent のタスクを監視した。
- 実行中のセッションに指示を出し、機能を追加で依頼した。

Copilot がアクセシビリティ機能を完成させたら、次は[作成された pull request を反復して改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
