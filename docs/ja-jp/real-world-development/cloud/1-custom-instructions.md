---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。[命令ファイル][instruction-files]を使うと、何をしてほしいかだけでなく、どのように実行してほしいかも Copilot に伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスで対象を指定した命令ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前後のプロンプトを比較しません。Copilot cloud agent は GitHub Issue に対して非同期で作業するため、影響をリアルタイムで並べて示すのが難しいためです。命令ファイルの影響は、このハーネスの後半で cloud agent が作成した pull request をレビューするときに確認します。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードにし、現代的な印象にします。
- コードに TSDoc のドキュメントコメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメントブロックを追加します。

命令ファイルを使い、Copilot がこれらのプラクティスに沿ってタスクを実行するための情報を伝えます。

### カスタム命令

カスタム命令を使うと、コンテキストや設定を Copilot に伝えられるため、コーディングスタイルや要件をより正確に理解させられます。推奨するコーディング規約、ライブラリ、コメントの書き方などを指定でき、より適切な提案やコードスニペットを得るのに役立ちます。命令は、リポジトリ全体または特定のファイル種別に対して作成できます。

命令ファイルには次の2種類があります。

- `.github/copilot-instructions.md`: リポジトリに関する**すべて**のリクエストで Copilot に送られる命令ファイルです。プロジェクト全体の情報、つまり Copilot に送るほとんどのチャットや CLI リクエストに関係する情報を記述します。技術スタック、開発中のものの概要、ベストプラクティス、全体に関わる指針などが該当します。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイル種別向けの命令ファイルです。TypeScript や Astro などの言語、UI コンポーネントの作成やユニットテストの追加などのタスクに関する指針を記述できます。

> [!NOTE]
> IDE では、命令ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリレベルの命令と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は、AGENTS.md や CLAUDE.md など、[ほかの標準を使った命令ファイル][custom-instructions-support]もサポートしています。

### 命令ファイルを管理するためのベストプラクティス

命令ファイルの作成に関する詳しい説明は、このワークショップの範囲外です。ただし、サンプルプロジェクトの例から、一般的な方法を確認できます。

- `copilot-instructions.md` には、開発中のもの、プロジェクトの構造、全体的なコーディング標準など、プロジェクト全体に関わる指針を記述します。
- `*.instructions.md` ファイルは、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル種別や、特定のタスクに関する詳しい命令に使います。
- 自然な言葉で明確に書き、望ましいコードと望ましくないコードの例を示します。

命令ファイルの作成方法は1つではありません。AI の使い方にも決まった形はありません。試しながら、プロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトでは、充実した命令ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions] など、多くのタスク向けのファイルがあります。
>
> Copilot に命令ファイルを生成してもらうこともできます。環境によって方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。詳細は、該当する環境のレッスンで説明します。
>
> テンプレートや出発点を探す場合は、命令ファイル、カスタムエージェントなどのリソースが集まった [awesome-copilot][awesome-copilot] を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに含まれる命令ファイルを確認しましょう。中核となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** 内の **GitHub Actions Workflows** の指針にも注目してください。これらの内容は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて確認します。Astro ファイル、Drizzle データレイヤー、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。ここでは、リポジトリルートからの相対 glob を使って、適用対象のファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトのユニットテスト作成に関する命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルや、プロジェクト内の既存ファイルへのリンクに注目してください。命令を再利用しやすい単位に分け、コード生成時に参照する例を示せます。記載されているパスは、リポジトリルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はありません。次の手順で、TSDoc コメントとファイルヘッダーの規則を追加します。

## リポジトリ全体に新しい標準を追加する

この演習で行う編集は、コード内に TSDoc コメントとファイルレベルのコメントヘッダーを追加するよう、プロジェクト全体に適用する規則を追加することです。以降の演習で Issue を割り当てると、cloud agent はこの規則を読み込みます。

編集の前に、作業用ブランチを作成します。cloud agent は Issue の対象ブランチから命令を読み込みますが、変更を整理してコミットします。

1. Codespace のターミナルで新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供するファイルです。リポジトリのコーディング標準を文書化して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` を開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。コーディング標準が記述されていますが、コード内ドキュメントの規則はありません。そのため、生成された helper にドキュメントコメントがありませんでした。
3. 既存の標準の直後に、次の Markdown を追加します。ファイルヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、命令ファイルはグローバルな指針を置くリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` としても作成できます。今回追加したドキュメントコメントの規則のようなプロジェクト全体の標準は、リポジトリレベルのファイルに記述します。

## 命令の更新をコミット、push、マージする

cloud agent は、Issue が対象としているブランチの命令ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。cloud agent に命令を読み込ませるには、変更を `main` にマージする必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチを push します。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けた pull request を作成し、マージします。次の演習で Issue に取り組む際、cloud agent はこの命令を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業する場合は、ブランチの作成を省略して `main` に直接コミットできます。ここでは実際のプロジェクトに近い手順にするため、ブランチを使っています。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の標準を追加しました。このハーネスの後半で、cloud agent が生成する pull request にその標準が反映されていることを確認します。

次は、[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用命令ファイル][instruction-files]
- [カスタム命令作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けのカスタム命令をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
