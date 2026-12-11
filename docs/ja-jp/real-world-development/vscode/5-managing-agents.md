---
title: "演習 5 - agent の監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム agent][previous-lesson] |
|:--|

GitHub Copilot を agent mode で使うと、コードベースを調べ、変更を提案し、ファイルを編集してコマンドを実行します。VS Code の Copilot Chat では、その作業をリアルタイムで確認できます。差分をインラインでレビューし、個々の変更を採用または取り消し、エディターを離れずに追加のプロンプトで作業を調整できます。

この演習では、次のことを行います。

- アクセシビリティ agent の作業をリアルタイムで監視する。
- 提案されたファイル編集を確認して採用する。
- セッションの途中で agent に指示し、高コントラスト モードにライト モードの切り替えを追加する。

## シナリオ

[演習 4][previous-lesson]で使ったアクセシビリティ カスタム agent は、高コントラスト モードを実装しています。作業中にデザイン チームから、既定のテーマが暗すぎると感じる利用者向けにライト モードの切り替えも追加してほしいと依頼がありました。新しい会話を始めるのではなく、既存のセッションに追加の指示を送ります。

## Copilot の進捗を監視する

Copilot Chat ビューには、agent が確認したファイル、実行したコマンド、提案した編集などの各手順が表示されます。ファイル編集は差分と **Keep** / **Undo** の操作とともに表示されます。

1. 演習 4 で使った Copilot Chat ビューに戻ります。
2. agent の作業中にチャットをスクロールし、各ツールの実行を確認します。ファイルの読み取りや編集、実行を求めるターミナル コマンドが表示されます。
3. agent がファイル編集を提案すると、差分がインラインで表示されます。
    - **Keep** を選択すると変更を採用します。
    - **Undo** を選択すると変更を元に戻し、agent に再度作業させます。
4. チャット上部の **Files changed** インジケーターを開くと、このセッション中に agent が変更したファイル全体を確認できます。

> [!NOTE]
> ツールの実行（ターミナル コマンドなど）に許可が必要な場合、agent は一時停止して **Allow** を表示します。内容を確認し、許可してもよいコマンドだけを承認してください。

5. 高コントラスト モードの実装が完了するまで待ちます。agent が変更内容をまとめた最終メッセージを表示します。

## ライト モードを追加するよう agent に指示する

高コントラスト モードができたら、同じ会話でライト モードの切り替えを追加します。同じチャット セッションを続けるため、agent は前の作業で変更したコンポーネント、スタイル、local storage の使用方法などのコンテキストを保持しています。

1. Copilot Chat の入力欄に次の追加プロンプトを送信します。

    ```plaintext
    Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
    ```

2. agent は前の変更を調べ、ライト モードの追加を提案します。
3. 高コントラスト モードのときと同じように、新しい編集を確認し、各差分で **Keep** または **Undo** を選択します。
4. agent が意図しない方向に進んだ場合（例: 気に入らない方法で切り替え UI をリファクタリングする場合）は、チャット入力欄の隣にある **Stop** ボタンで停止し、補足のプロンプトを送ります。

> [!TIP]
> 進行中のセッションに指示を送ると、最初からやり直すより速く作業できます。追加のプロンプトで調整（「CSS を簡潔にするため、セレクターの重複ではなく CSS 変数を使う」）、方向の修正（「3 つ目の切り替えを追加せず、既存の設定パネルにライト モードを統合する」）、範囲の拡張（「両方の切り替えにキーボード ショートカットも追加する」）を依頼できます。

## 作業内容をレビューする

変更をコミットする前に、agent が変更したファイルを確認します。

1. VS Code で **Source Control** ビューを開きます。
2. 変更されたファイルの一覧を確認します。Astro コンポーネント、スタイル、関連テストが更新されているはずです。
3. 変更されたファイルをいくつか開き、差分を確認します。ARIA 属性、キーボード ナビゲーション、セマンティック HTML、local storage への保存など、カスタム agent のアクセシビリティ パターンが反映されていることを確認します。
4. 問題がなければ、Source Control パネルで変更をステージしてコミットします。次の[レッスン][next-lesson]で公開します。

## まとめと次のステップ

Copilot Chat の agent mode で進行中のセッションを監視して誘導しました。ファイル編集を確認し、個々の変更を採用または取り消し、コンテキストを維持しながら追加プロンプトで作業を拡張しました。

このレッスンでは、次のことを行いました。

- agent の作業をリアルタイムで監視する。
- 個々のファイル編集を採用または取り消す。
- 作業中のセッションに追加プロンプトを送り、方向を調整する。

次の[レッスン][next-lesson]では、アクセシビリティ作業をプルリクエストとして公開し、このラボでローカルのカスタム agent が作成した変更をレビューします。

## リソース

- [VS Code の Copilot Chat][copilot-chat-vscode]
- [Agent mode の使用][agent-mode]

---

| [← 前のレッスン: カスタム agent][previous-lesson] | [次のレッスン: Copilot の作業を反復 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
