---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2つの pull request、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

一連の Tailspin Toys ワークフローで GitHub Copilot CLI を活用しました。具体的には、次の作業を行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、用意されているフィルター機能の Issue を見つけた。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初の pull request (PR) を手動でマージした。
- フィルター機能の Issue から始め、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューした。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、単体テスト、lint、型チェックを実行した。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認した。
- 品質保証 (QA) 用のカスタムエージェントを作成して選び、要件、テスト範囲、スキルの結果、ブラウザーでの検証根拠を評価した。
- フィルター機能全体をレビューし、その PR で Agent Merge を有効にした。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュコマンドを確認した。

## リリースした内容

ワークショップでは、更新済みの `main` からそれぞれブランチを作り、2つの PR を作成します。

1. **星評価:** ゲームカードに既存の `starRating` と、評価がない場合の明示的な表示を追加します。
2. **フィルター機能と品質確認のワークフロー:** フィルター機能を実装し、命令を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルと関連テストを追加します。

フィルター機能の計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、これらの作業を1つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` スキルは単体テスト、lint、型チェックを実行し、指定した形式で結果を報告します。QA エージェントは、PR の前にこれらの結果と要件、テスト範囲のレビューをまとめます。

追加するテストは、実際の不足を補うものである必要があります。QA の実行で追加テストが不要と判断される場合もあります。マージを許可する前に、コードと検証の根拠を確認してください。変更を加えたら、影響する検証結果も更新します。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業の結果を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを設定しました。これらのカスタマイズを会話をまたいで再利用し、チームのニーズに合わせて調整できます。命令は標準を設定し、スキルは再利用可能なタスクを定義し、カスタムエージェントは専門的な役割を定め、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに応じて**モードとモデル**を選びます。構築前に方針を考えるには **Plan**、範囲を絞った変更に参加しながら進めるには **Interactive**、明確に定義したタスクを任せるには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

コンテキストは、インフラストラクチャと同じくらい重要です。*何を*作りたいか、*なぜ*必要か、*どのように*進めたいかを明確に伝えると、出力が大きく変わります。

## さらに確認する

主要なワークフローを学びました。Copilot CLI には、ほかにも確認する価値のある機能があります。

- `/review` で code review agent に変更を分析してもらう。
- `/rubber-duck` で問題を整理し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して実行する。
- `/worktree` で別のタスクを分離する。
- `/delegate` でタスクを Copilot cloud agent に送る。

## 次のステップ

どのツールでも、上達するには使い続けるのが一番です。本番コード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してください。チームと学びを共有し、お互いに学びましょう。そして、ドキュメントも確認してください。

ターミナルから Tailspin Toys をさらに拡張する場合は、オプションの[Foundry Backer Concierge シリーズ][foundry]に進んでください。ほかの環境も試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI で pull request を管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
