---
title: "演習 4 - カスタム agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム agent とは

GitHub Copilot の[カスタム agent][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置いて agent を定義し、指示、ベスト プラクティス、コーディング パターン、専門知識を Copilot に伝えます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディング手法に従うセキュリティ agent、一貫したテスト パターンを維持するテスト agent など、チームの専門知識を再利用可能な agent にできます。

カスタム agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML フロントマターと、agent の動作、専門性、指示を記述する Markdown プロンプトが必要です。

### カスタム agent と agent skills の比較

カスタム agent と [agent skills][agent-skills-concept] には共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。簡潔に言うと、**カスタム agent は作業者、skill はツール**です。

カスタム agent は専用のコンテキスト ウィンドウを持ち、作業の一部として skill（他の agent も含む）を調整します。このラボのアクセシビリティ カスタム agent は、アクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業でプルリクエスト ワークフロー skill やテスト実行・管理 skill などを呼び出せます。

> [!NOTE]
> カスタム agent の作成に唯一の正解はありません。AI を使う他の作業と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近のフィードバックによると、テキストと背景色のコントラストが不十分なため、現在のダーク テーマが読みにくい利用者がいます。このアクセシビリティの課題に対応するため、デザイン チームは利用者が切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なため、カスタム agent を使ってこの機能をすばやく作成します。

この演習では、次のことを学びます。

- 既存のアクセシビリティ カスタム agent を確認する。
- Copilot Chat でアクセシビリティ agent を使い、高コントラスト モードを実装する。

## アクセシビリティ カスタム agent を確認する

アクセシビリティ用のカスタム agent はすでに用意されています。内容を確認して、Copilot への指示を把握しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティ作業専用に `main` から新しいブランチを作成します。Exercise 3 のフィルター PR とは分けて作業します。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドが含まれる YAML フロントマターを確認します。

> [!CAUTION]
> `name` と `description` を含むフロントマターは、カスタム agent に必須です。

3. 続くセクションを確認します。アクセシブルな Web サイトのコード生成に関する主要な責務、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript のコード例、よくある問題と間違いが記載されています。

## Copilot Chat でカスタム agent を使う

VS Code の Copilot Chat ビュー下部にある agent のドロップダウンには、`.github/agents` で定義されたすべてのカスタム agent が表示されます。カスタム agent を選択すると、その指示とツールに基づいてチャット セッションを進められます。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。mode と model の選択は演習によって異なります。必要な場合は各手順に記載されています。

1. Chat ビューの agent ドロップダウンで、まだ選択されていない場合は **Agent** を選択します。

   ![Chat ビューの agent picker](../../../_images/shared-chat-mode-selector.png)

2. Chat ビューの下部にある agent ドロップダウンを選択します。現在の agent（既定では **default**）が表示されます。
3. 利用可能な agent の一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ agent に送信します。

    ```plaintext
    Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
    ```

5. Copilot Chat がコードベースを調べ、変更を提案してプロジェクト ファイルに適用します。各編集はファイル パスと差分とともにチャットに表示されます。
6. 編集が適用されると **Files changed** の表示が更新され、このセッション中に agent が変更したファイルを確認できます。

> [!NOTE]
> この作業には数分かかることがあります。Copilot はリポジトリに実際の変更を加えます。Astro コンポーネント、CSS、関連テストなど既存ファイルを編集することがあります。

次の演習では、この作業の進行中に内容を確認し、指示を追加します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に特化した AI アシスタントである GitHub Copilot の[カスタム agent][custom-agents]を学びました。カスタム agent を使うと、チームの専門知識や標準を再利用可能な形にまとめ、Copilot が効果的に作業できるようにします。

次の概念を確認しました。

- カスタム agent の定義方法。
- Copilot Chat の agent mode でカスタム agent を使う方法。

次は[agent の作業を監視して誘導][next-lesson]し、変更を確認しながら、同じセッションにライト モードの切り替えを追加します。

## リソース

- [カスタム agent について][custom-agents]
- [IDE でカスタム agent を作成する][creating-custom-agents-ide]
- [VS Code のカスタム agent][custom-agents-vscode]
- [カスタム agent の構成][custom-agents-config]
- [awesome-copilot のカスタム agent][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
