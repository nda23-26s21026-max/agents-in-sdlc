---
title: "演習 2 - Copilot Agent Mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの簡単な更新でも、複数ファイルの変更やテスト実行が必要になることがあります。必要なファイルを探し、変更し、テストし、問題を直し、見落としたファイルを見つけてもう一度修正する作業が続きます。

Copilot Agent Mode は、IDE 内でより自律的に作業するための機能です。開発者と同様にプロジェクト構成を調べ、必要な更新を行い、テストなどのタスクを実行し、見つかった問題を自動で修正します。Agent Mode を使ってサイトに機能を追加しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途の機能です。Agent mode は IDE 内で動作し、すばやいフィードバックと対話を可能にします。Cloud agent は issue やプルリクエストを通じてやり取りし、チームの一員のように非同期で作業します。

この演習では、次のことを学びます。

- Copilot Agent Mode がプロジェクトを調べ、関連ファイルを特定して、複数ファイルの変更を行う方法。
- UI とデータ層にわたって機能を実装する方法。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする方法。

## シナリオ

ゲームの一覧が増えてきたため、カテゴリや publisher で絞り込めるようにします。前の演習では publisher ヘルパーを追加しました。今回は Copilot Agent Mode を使ってデータ層、UI、テストの残りを完成させます。

## Tailspin Toys Web サイトを実行する

変更を加える前に、Tailspin Toys Web サイトを確認して現在の機能を把握します。

この Web サイトは、ボード ゲームのクラウドファンディング プラットフォームです。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページはフロントマターで Drizzle ORM を通じてローカル SQLite データベースを直接参照します。独立したバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` にあり、インタラクティブな機能は標準 DOM API を使った小規模な Astro `<script>` で追加します。

### Web サイトの起動

`npm run dev` タスクで Astro 開発サーバーを起動できます。

1. 前の演習の後で `main` に戻っている Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して Codespace 内に新しいターミナルを開きます。
3. フィルター作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL が表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルで <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら Astro サーバーのアドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace のターミナルで localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的にリダイレクトされます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら機能を確認します。主なページは次のとおりです。

- **ホーム ページ**: タイトル、画像、説明を含むボード ゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、publisher、カテゴリなどの情報を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択します。モードとモデルの選択は演習によって異なります。必要な場合は各手順に記載されています。

Web サイトの初期実装は動作しますが、新しい機能を加えます。テンプレートからプロジェクトを作成したときに、issue のバックログも自動的に作成されています。GitHub Copilot に内容を表示してもらいましょう。

1. Chat ビューの agent ドロップダウンから **Agent** を選択します。**Agent** agent は自律的に計画し、複数ファイルの変更、ターミナル コマンド、ツールの実行を行います。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップは、特定のモデルを推奨するものではありません。作成時に Claude Sonnet 4.5 を使用したため、手順に含めています。LLM は確率的に動作するため、提案が記載例と異なる場合があります。これは通常の動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が異なる MCP コマンドを使用する場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを送信して、issue のバックログを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. すべての issue を一覧表示するコマンドを実行するため、**Continue** を選択します。
5. 生成された issue の一覧を確認します。

Copilot が利用者にとって有益だと考える順に優先順位も付けていることを確認します。

## 指示ファイルを確認する

コード生成を agent に依頼する前に、Copilot にコンテキストを伝える指示ファイルを確認します。[user interface (UI)][ui-instructions] ファイルには、Web サイトの機能追加に関するガイダンスがあります。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の進め方に関する全体的なガイダンスを確認します。アーキテクチャの概要、コンポーネントの設計、テスト可能性、アクセシビリティの原則、Astro、Tailwind CSS、Drizzle などの指示ファイルへのリンクが含まれます。

> [!TIP]
> 指示ファイルから別の指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルからの相対パスです。指示を再利用し、大きな指示を小さく分け、コード生成の例を提供できます。

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の 3 つの更新が必要です。

- データ層 (`src/lib/`) にフィルター ロジックを追加または調整する。
- フィルター動作のテストを追加または更新する。
- ゲーム一覧ページにフィルター UI を追加する。

さらに、コードベースにマージする前にテストを実行して成功させる必要があります。Copilot Agent Mode に依頼しましょう。

1. Copilot の現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択して指示ファイルを追加します。

   ![UI 指示ファイルを選択する例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューの agent ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. 関連する issue の要件に基づいて機能を実装するよう、次のプロンプトを送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot が関連ファイルを調べ、データ層、UI、テストを更新して実行する様子を確認します。

   ![Copilot がプロジェクト ファイルを調べる画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、変更、テストなど複数の作業を行います。複雑さやコードベースによって数分かかることがあります。作業中、エディターに **Keep** と **Undo** のボタンが表示される場合があります。作業中に選択する必要はなく、完了後に変更全体を確認できます。

7. Copilot から求められたら **Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテスト実行を確認するダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したりテストが失敗したりする場合があります。Copilot はタスクが完了し、エラーがなくなるまでコード生成とテストを繰り返します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成コードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを表示しているブラウザーに戻り、新機能を試します。
11. 動作とコードを確認した後、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

この演習では、GitHub Copilot Agent Mode を使って Tailspin Toys Web サイトに機能を追加しました。

- GitHub Copilot Agent Mode で UI とデータ層にわたる新機能を実装する。
- プロジェクトを調べ、関連ファイルを特定し、複数の変更を調整する。
- コードベースにマージする前に、Agent Mode が生成した変更とテストをレビューする。

次は [Playwright MCP サーバー][next-lesson]で機能をテストし、プルリクエストを作成します。

### 追加の演習 — ページネーションを実装する

ゲーム一覧が増えるとページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを追加するよう依頼します。既存のベスト プラクティスと指示ファイルに従い、ページ サイズを選べるようにするか固定するかを決め、実装に必要なガイダンスをプロンプトに含めてください。Copilot に追加の指示やコンテキストを伝え、何度かやり取りすることもあります。これは Copilot と作業する通常の流れです。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
