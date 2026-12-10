---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。特定の方法でタスクを実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、その情報を参照できるようにします。Copilot に特定のコンテキストを伝える方法はいくつかあります。中でも重要なのが、コード生成の指針を伝える[命令ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム命令とパスで対象を指定した命令ファイルを使い、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準を Copilot に伝える方法を確認する。
- 現在の命令を使って、フィルター機能の最初のデータ部分 (publishers helper) を生成する。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加する。
- 同じプロンプトを再実行し、生成コードが新しい標準に従うことを確認する。
- 命令の更新とフィルター機能のデータ部分を `main` にコミットし、次の演習で新しい指針を使えるようにする。

> [!CAUTION]
> 生成コードが設定した標準から外れることがあります。Copilot は確率的に動作します。この演習の目的は、命令を更新した後の動作の傾向を確認することであり、出力を1文字ずつ一致させることではありません。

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
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドでは、リポジトリルートからの相対 glob を使って、命令が適用されるファイルを指定します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルが対象です。
5. このプロジェクトのユニットテスト作成に関する命令を確認します。
6. `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。`unit-tests.instructions.md` などの命令ファイルや、プロジェクト内の既存ファイルへのリンクに注目してください。命令を再利用しやすい単位に分け、コード生成時に参照する例を示せます。記載されているパスは、リポジトリルートではなく命令ファイルからの相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメントに関する要件はありません。次の手順で、TSDoc コメントとファイルヘッダーの規則を追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する*前に* Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

カスタム命令の影響を確認するため、まず現在の命令を使ってプロンプトを送信します。その後、命令を更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いたエディタータブを閉じ、Copilot が必要なコンテキストだけを取得するようにします。
2. `src/lib/publishers.ts` を開き、helper の配置場所を Copilot に示します。
3. Chat ビューのエージェントのドロップダウンから **Agent** を選び、ファイルの変更を適用できるようにします。

   ![Chat ビューの agent picker を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。helper とテストなど、複数のファイルが変更されることがあります。
6. 提案された helper が型付き関数で、最初の引数に `db` クライアントを受け取り、型付き publishers 配列を返すことを確認します。これは `.github/instructions/drizzle.instructions.md` に記載されたデータレイヤーの規約 (`src/lib/*.ts` に適用) によるものです。
7. 提案されたコードに TSDoc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示しなくてもドキュメントコメントを追加することがあります。その場合も問題ありません。この演習では、命令の更新後に一貫性が高まることを確認します。

## リポジトリ全体に新しい標準を追加する

先ほど説明したとおり、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を提供するファイルです。リポジトリのコーディング標準を文書化して、コードの提案を改善しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27行目付近にある **Code formatting requirements** セクションを探します。コーディング標準が記述されていますが、コード内ドキュメントの規則はありません。そのため、生成された helper にはドキュメントコメントがありませんでした。
3. 既存の標準の直後に、次の Markdown を追加します。ファイルヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、命令ファイルはグローバルな指針を置くリポジトリレベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` としても作成できます。今回追加したドキュメントコメントの規則のようなプロジェクト全体の標準は、リポジトリレベルのファイルに記述します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話をクリアします。
2. `src/lib/publishers.ts` をもう一度選び、Copilot が適切なファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントがあることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準を伝え、次の演習の基礎となるコードに適用できました。

## 命令とブランチをコミットして push する

命令ファイルも、ほかのリポジトリアセットと同様にソース管理します。変更をコミットしてブランチを push しましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで、命令の更新と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルで命令ファイルと Copilot が helper の基礎として変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加ファイルが表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリに push します。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチを push したら、バックログにあるドキュメント標準の Issue と関連付けて pull request を作成します。手動で作成する代わりに、すでにプロジェクトに接続されている GitHub ツールを使って Copilot に依頼できます。該当する Issue を見つけ、PR で Issue を解決することを示してからマージするよう依頼します。

> [!NOTE]
> Copilot が GitHub 上で操作するのは、これが初めてです。プロジェクトテンプレートでは、GitHub ツールがすでにワークスペースに接続されています。Copilot が初めてツールを使うときに、VS Code でサインインを求められることがあります。画面の指示に従って認証してください。後の演習では、この接続の仕組みである Model Context Protocol について説明します。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントの一覧で **Agent** が選択されていることを確認します。
3. 命令ファイルの更新に関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。命令の更新と、今後のフィルター機能のために追加した publishers helper の基礎の両方を説明に含めます。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成します。
5. Copilot に GitHub 操作を許可するよう求められたら、コマンドを確認して、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトでマージし、ローカルのブランチを `main` に戻すよう依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作とシェルコマンドの実行を許可するよう求められたら、コマンドを確認して、適切な場合に **Allow** を選択します。

GitHub Copilot の助けを借りて pull request を作成し、マージできました。

## まとめと次のステップ

Copilot がこのプロジェクトの命令ファイルからコンテキストを取得する方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の命令を使ってコード生成プロンプトを送信し、Copilot が作成する内容を確認した。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加した。
- 同じプロンプトを再実行し、提案コードが新しい標準に従うことを確認した。
- 命令の更新と helper の基礎を `main` にコミットし、次の演習で使えるようにした。

次は、agent mode で命令を活用し、[Copilot がコードベース全体に機能を追加します][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズ用命令ファイル][instruction-files]
- [カスタム命令作成のベストプラクティス][instructions-best-practices]
- [Copilot 向けのカスタム命令をより良く書くための5つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
