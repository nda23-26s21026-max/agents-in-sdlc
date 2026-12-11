---
title: "演習 3 - カスタム agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム agent とは

GitHub Copilot の[カスタム agent][custom-agents-concept]を使うと、開発ワークフローの特定のタスクや分野に特化した AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを置いて agent を定義し、特定の作業を効果的に行うための指示、ベスト プラクティス、コーディング パターン、専門知識を Copilot に伝えます。たとえば、[WCAG][wcag] 準拠を確認するアクセシビリティ agent、安全なコーディング手法に従うセキュリティ agent、一貫したテスト パターンを維持するテスト agent など、チームの専門知識を再利用可能な agent にできます。

カスタム agent は、プロジェクト内の `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある Markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML フロントマターと、agent の動作、専門性、指示を記述する Markdown プロンプトが必要です。

### カスタム agent と agent skills の比較

カスタム agent と [agent skills][agent-skills-concept] には共通点があります。どちらも主に Markdown ファイルで定義し、AI に作業方法を伝えます。簡潔に言うと、**カスタム agent は作業者、skill はツール**です。

カスタム agent は専用のコンテキスト ウィンドウを持ち、作業の一部として skill（他の agent も含む）を調整します。このラボのアクセシビリティ カスタム agent は、アクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業でプルリクエスト ワークフロー skill やテスト実行・管理 skill などを呼び出せます。

> [!NOTE]
> カスタム agent の作成に唯一の正解はありません。AI を使う他の作業と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

この演習では、カスタム agent を使って次のことを学びます。

- カスタム agent の定義方法。
- タスクをカスタム agent に割り当てる方法。

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを使えるようにしたいと考えています。最近のフィードバックによると、テキストと背景色のコントラストが不十分なため、現在のダーク テーマが読みにくい利用者がいます。このアクセシビリティの課題に対応するため、デザイン チームは利用者が切り替えられる高コントラスト モードを求めています。

アクセシビリティは重要なため、カスタム agent を使ってこの機能をすばやく作成します。

## アクセシビリティ カスタム agent を確認する

アクセシビリティ用のカスタム agent はすでに用意されています。内容を確認して、Copilot への指示を把握しましょう。

Codespace に戻り、アクセシビリティ カスタム agent ファイルを確認します。

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドが含まれる YAML フロントマターを確認します。

> [!CAUTION]
> `name` と `description` を含むフロントマターは、カスタム agent に必須です。

3. 続くセクションを確認します。アクセシブルな Web サイトのコード生成に関する主要な責務、アクセシビリティのベスト プラクティス、HTML・CSS・JavaScript のコード例、よくある問題と間違いが記載されています。

## Issue を作成して割り当てる

ミッション コントロールは、環境内のすべての agent を操作する場所です。Copilot cloud agent にタスクを割り当て、進捗を監視し、追加の指示を与えられます。まず、高コントラスト モードの作成を Copilot に依頼します。

1. リポジトリに移動します。
2. **Issues** タブを選択します。
3. **New issue** を選択して新しい issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Add high contrast mode to website` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
    ```

7. **Create** を選択して issue を作成します。
8. 右側の **Assign to Copilot** を選択して割り当てダイアログを開きます。
9. 一覧から **Accessibility agent** を選択します。

    ![カスタム agent とアクセシビリティ agent が強調表示された cloud agent 割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign** を選択します。
11. Copilot がバックグラウンドで作業を開始します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に特化した AI アシスタントである GitHub Copilot の[カスタム agent][custom-agents]を学びました。カスタム agent を使うと、チームの専門知識や標準を再利用可能な形にまとめ、Copilot が効果的に作業できるようにします。

次の概念を確認しました。

- カスタム agent の定義方法。
- タスクをカスタム agent に割り当てる方法。

Copilot が高コントラスト モードを実装している間に、次はミッション コントロールから[agent セッションを監視して誘導][next-lesson]します。

## リソース

- [カスタム agent について][custom-agents]
- [組織でカスタム agent を使うための準備][org-custom-agents]
- [Enterprise でカスタム agent を使うための準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: agent の監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
