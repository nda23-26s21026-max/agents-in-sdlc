---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で進めたい場合や、Copilot に背景情報を伝えたい場合は、その情報にアクセスできるようにします。[指示ファイル][instruction-files]を使うと、コード生成の「何を」だけでなく「どのように」も伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパスを対象とする指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認する。
- 現在の指示を使って、フィルター用の最初のデータ スライス（publishers ヘルパー）を生成する。
- `.github/copilot-instructions.md` に新しいリポジトリ共通の標準を追加する。
- 同じプロンプトをもう一度実行し、生成コードが新しい標準に従う様子を確認する。
- 次の演習で Copilot が更新したガイダンスを使えるよう、指示の更新とフィルターの一部を `main` にコミットする。

> [!CAUTION]
> 生成コードが設定した標準から逸脱する場合があります。Copilot の動作は確定的ではありません。この演習では、指示の更新後に動作がどのように変化するかを確認します。同じ文字列の出力を得ることが目的ではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には開発手法に関するガイドラインと要件があります。データ層には常に単体テストが必要、UI はダーク モードで現代的な印象にする、コードには TSDoc のドキュメント コメントを追加する、各ファイルの先頭に内容を説明するコメント ブロックを置く、といった要件です。

指示ファイルを使い、Copilot がこれらの開発手法に沿ってタスクを実行できるようにします。

### カスタム指示

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝えられます。規約、ライブラリ、コードに含めるコメントなどを指定し、提案の関連性を高められます。リポジトリ全体または特定のファイルの種類を対象にできます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送信される単一の指示ファイルです。技術スタック、開発内容の概要、ベスト プラクティスなど、プロジェクト全体に関する情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類に使います。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成などを対象にできます。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、リポジトリ レベルの指示と `applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、[他の標準形式の指示ファイル][custom-instructions-support]にも対応しています。

### 指示ファイルを管理するためのベスト プラクティス

サンプル プロジェクトには、代表的な指示ファイルの使い方が含まれています。

- `copilot-instructions.md` には、プロジェクトの説明、構成、全体的なコーディング標準などを記載します。
- `*.instructions.md` には、単体テスト、Astro コンポーネント、データ層など、特定のファイル種類やタスクに関する指示を記載します。
- 自然な言葉を使い、明確なガイダンスやコード例を示します。

指示ファイルの作成方法は 1 つではありません。試しながらプロジェクトに合う方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意することをお勧めします。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスクの指示があります。Copilot に生成を依頼することもできます。VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` など、各環境で方法が異なります。テンプレートを探す場合は、[awesome-copilot][awesome-copilot] をご覧ください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

プロジェクトに含まれる中心的な `copilot-instructions.md` と `*.instructions.md` ファイルを確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの説明や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** には **GitHub Actions Workflows** の指示もあり、Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの指示を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドがリポジトリ ルートからの glob を指定することを確認します。例として `**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトで単体テストを作成する際の指示を確認します。
6. `.github/instructions/drizzle.instructions.md` の末尾までスクロールし、`unit-tests.instructions.md` などの他の指示や既存ファイルへのリンクを確認します。指示を再利用可能な小さなファイルに分け、生成時に参照する例を指定できます（パスは指示ファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにプロジェクトのコーディング標準がありますが、コード内のドキュメントはまだ必須ではありません。次の手順で TSDoc コメントとファイル ヘッダーの規則を追加します。

## 変更用ブランチを作成する

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押してターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルの選択は演習によって異なります。必要な場合は各手順に記載されています。

現在の指示ファイルでプロンプトを実行し、その後、指示を更新して同じプロンプトを再送信します。

1. 前の演習のエディター タブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、ヘルパーの配置場所を Copilot に知らせます。
3. Chat ビューの agent ドロップダウンで **Agent** を選び、ファイル変更を適用できるようにします。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを確認し、ヘルパーとテストなどのコードを更新します。
6. 提案されたヘルパーが、`db` クライアントを最初の引数として受け取り、型付きの publisher 配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` の規約によるものです。
7. 生成されたコードに TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確定的ではないため、指示がなくてもドキュメント コメントを追加する場合があります。その場合も問題ありません。指示の更新後に一貫性が高まることが、この演習の要点です。

## 新しいリポジトリ標準を追加する

`.github/copilot-instructions.md` は、プロジェクト レベルの情報を Copilot に伝えます。コード提案の質を高めるため、リポジトリのコーディング標準を追加します。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。既存の標準は記載されていますが、コード内のドキュメントに関する規則はありません。
3. 既存の標準の直後に、ファイル コメント ヘッダーと TSDoc コメントを追加する次の行を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> プロジェクト全体の標準にはリポジトリ レベルの `.github/copilot-instructions.md`、特定の言語やファイル種類、タスクには `*.instructions.md` を使います。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を選択し、Copilot に対象ファイルを知らせます。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

これで新しいプロジェクト標準を Copilot に伝え、次の演習で使うコードに適用できました。

## 指示をコミットしてブランチをプッシュする

指示ファイルも他のリポジトリ資産と同様に、ソース管理で管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して新しいターミナルを開きます。
2. 指示の更新とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示の更新と Copilot がヘルパー用に変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status に追加の変更 (テストなど) が表示される場合は、それらのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

プッシュしたブランチから PR を作成し、バックログにあるドキュメント標準の issue に関連付けます。GitHub ツールがプロジェクトに接続されているため、issue の検索、PR の作成、issue のクローズを Copilot に依頼できます。

> [!NOTE]
> この演習では、Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートでは GitHub ツールがすでにワークスペースに接続されています。Copilot が初めてツールを使うときに、VS Code で GitHub へのサインインを求められる場合があります。指示に従って許可します。後の演習で、この接続の仕組みである Model Context Protocol を学びます。

1. Codespace の Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、agent picker で **Agent** を選択します。
3. 指示ファイル更新の issue を探し、現在のブランチから PR を作成して、指示の更新と publisher ヘルパーの追加を説明するよう Copilot に依頼します。

   ```text
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub の操作を許可するよう求められたら、コマンドを確認して必要に応じて **Allow** を選択します。
6. PR の作成後、次のプロンプトを使って PR をマージし、ローカル ブランチを `main` に戻します。

   ```text
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作やシェル コマンドを許可するよう求められたら、内容を確認して必要に応じて **Allow** を選択します。

これで GitHub Copilot の支援を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

指示ファイルが Copilot にコンテキストを伝える仕組みを確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の指示を使ってコード生成プロンプトを送信した。
- `.github/copilot-instructions.md` にリポジトリ共通の標準を追加した。
- 同じプロンプトを再送信し、生成コードが新しい標準に従う様子を確認した。
- 次の演習で利用できるよう、指示とヘルパーの土台を `main` にコミットした。

次は [agent mode][next-lesson]を使って、コードベース全体にわたる新機能を Copilot に追加してもらいます。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot 向けのよりよいカスタム指示を書く 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
