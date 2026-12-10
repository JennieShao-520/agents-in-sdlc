---
title: "レッスン 4 - カスタム命令で Copilot を導く"
description: "リポジトリの命令を確認し、ドキュメント標準を追加して、フィルター機能のコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合、その指針を Copilot が参照できるようにします。[命令ファイル][instruction-files]では、書いてほしいコードだけでなく、その構成方法も指定できます。フィルター機能を実装したので、Copilot が参照した命令を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの命令ファイルとパスで対象を指定した命令が、エージェントにどう適用されるかを確認する。
- コーディング標準に従うよう命令ファイルを更新する。
- 命令ファイルがコードに与える影響を確認する。

## シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- コメントには、コードの言い換えではなく、目的や自明でない判断を記述します。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数も説明します。
- 再利用可能な Astro コンポーネントでは `Props` の契約を説明し、関連コードが変わったときはコメントも更新します。
- 既存のフォーマットと lint の指針を維持します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行できるようにします。

## 命令ファイル

カスタム命令を使うと、コーディングスタイルや要件に関するコンテキストを Copilot に伝えられます。命令ファイルでは、推奨するコーディング規約やライブラリ、コメントの書き方などを指定でき、より適切な提案やコード生成に役立ちます。リポジトリ全体に適用する命令と、特定のファイルを対象とする命令を作成できます。

命令ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリに関するすべてのリクエストで Copilot に渡される命令ファイルです。多くのリクエストに関係するプロジェクト全体の情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイル種別、タスクに関する指針を定義します。

> [!NOTE]
> ほかの命令形式のサポート状況は、環境によって異なります。特定の形式を使う前に、[カスタム命令のサポート状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム命令ファイルを確認する

スタータープロジェクトには、いくつかの命令ファイルが用意されています。変更を加える前に、既存の内容とその影響を確認しましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング指針を確認します。この命令は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、ファイルを確認します。Astro ファイル、Drizzle データレイヤー、テストなどの命令が含まれています。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドでは、命令を適用するファイルの glob を指定します。
6. `.github/instructions/drizzle.instructions.md` を開き、他の命令ファイルや既存プロジェクトファイルへのリンクを確認します。大きな命令セットを再利用しやすい単位に分け、Copilot が参考にできる例を示せます。

## チームの指針に合わせて命令ファイルを更新する

既存の命令は有用ですが、TypeScript にドキュメントコメントを追加する指示がありません。`copilot-instructions.md` に標準を追加します。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクションを探します。35行目付近にあります。
2. 最後の箇条書きとして、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新した指針を使う

Copilot CLI は会話の開始時にリポジトリの命令を読み込みます。フィルター機能のコンテキストを保ったまま、新しい指針を読み込ませるために、会話を終了して再開します。

1. フィルター機能の会話が開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートにある `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたら、フィルター機能の会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトで、更新した指針を適用するよう依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、内容がコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が命令ファイルからコンテキストを取得する方法を確認し、機能に新しい標準を適用しました。具体的には、次の作業を行いました。

- リポジトリの命令ファイルとパスで対象を指定した命令が、エージェントにどう適用されるかを確認した。
- コーディング標準に従うよう命令ファイルを更新した。
- 命令ファイルがコードに与える影響を確認した。

次は、再利用可能な `quality-checks` スキルを[カスタマイズして実行し][next-lesson]、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI のカスタム命令を追加する][instruction-files]
- [カスタム命令のサポート][custom-instructions-support]
- [効果的なカスタム命令を作成するためのベストプラクティス][instructions-best-practices]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
