---
title: "演習 4 - agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の数回の演習では、ユーザー エクスペリエンスの改善や機能追加を目的に、Copilot cloud agent に 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

GitHub.com の [agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理する方法はいくつかあります。このミッション コントロールでは、オープンなプルリクエスト (PR) があるすべての agent タスクを確認できます。実行内容を調べたり、進行中のセッションに追加の指示を送ったりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視する。
- 実行中のセッションに指示を送り、追加機能を依頼する。

## シナリオ

高コントラスト モードの作成を agent に依頼した後、チームはライト モードも追加するとよいと気付きました。サイトのスタイルと切り替え機能を更新しているため、ライト モードを含めるのが自然です。agent に追加の指示を送り、高コントラストに加えてライト モードも実装するよう誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスクリストを確認します。次のようなタスクが表示されます。
    - コードベースのドキュメントを更新する。
    - ゲーム変更用の API を生成する。
    - Web サイトに高コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行したタスクを確認します。コードをチェックアウトする、Copilot の環境を作成する、MCP サーバーをセットアップする、割り当てたタスクを完了するための各手順を実行する、といった操作が含まれます。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更ファイルを確認して、作業をさらに監視できます。

## Cloud agent に指示を送る

実行中のタスクを確認したので、高コントラスト モードの作業中にライト モードの切り替えも追加するよう依頼します。

1. 高コントラスト モードの追加に関するセッションを選択します。正確なタイトルは Copilot が使用する名前と作業状況によって異なります。

    ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが示されるまで数分待ちます。次のようなメッセージが表示されたら作業開始の合図です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Copilot が作業中のセッションに指示を送るダイアログを強調表示した agents ページ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加する様子を確認します。

## Copilot に作業を任せる

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順を終えた後、新しい依頼を作業に反映します。

今回も完了まで数分かかります。ここで一度休憩して、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視し、指示するための中心的な場所である Copilot agents ページを学びました。ミッション コントロールで、進行中および完了したタスクを追跡し、作業を確認し、実行中のタスクに追加の指示を送れます。

次の概念を確認しました。

- ミッション コントロールと agents ページで cloud agent のタスクを監視する。
- 実行中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成した[プルリクエストを反復][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム agent について][custom-agents]

---

| [← 前のレッスン: カスタム agent][previous-lesson] | [次のレッスン: Copilot の作業を反復 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
