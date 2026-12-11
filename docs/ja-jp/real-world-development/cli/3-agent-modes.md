---
title: "レッスン 3 - Agent mode: Plan と Autopilot"
description: "Plan で進め方を合意し、Autopilot で issue からフィルター機能を構築して、Interactive mode で結果をレビューします。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

まず小さな機能を追加しました。より大きな変更には、さらにしっかりしたプロセスが必要です。GitHub Copilot CLI は組織の既存の開発フローに沿って作業できます。このレッスンでは issue から始め、新しい機能を実装し、コードが正しいことと機能が期待どおりに動作することを確認して、最終的にマージする開発プロセスを進めます。

> [!NOTE]
> 機能の開発を続ける間、同じ会話とブランチを使います。通常はファイルの種類ごとにブランチや PR を分けますが、ここでは主要な概念に集中するため手順を簡略化します。

このレッスンでは、次のことを行います。

- GitHub issue から Copilot の新しい会話を始める。
- Plan mode で要件を定義する。
- Autopilot mode で新機能を実装する。
- コードをレビューする。
- 転送されたブラウザーで機能を手動確認する。

機能開発を続けながら、リポジトリの指示を更新し、既存の `quality-checks` skill をカスタマイズし、MCP による確認を追加して QA agent を作成し、機能 PR を作成します。

## シナリオ

Tailspin Toys のカタログが増え、利用者はカテゴリや publisher でゲームを絞り込みたいと考えています。バックログの issue には機能が記載されていますが、カテゴリを組み合わせる方法など、コーディング前に合意が必要です。Plan mode で判断を整理し、範囲を決めた実装を Autopilot に許可します。

## 背景

AI コーディング agent を開発フローに導入しても、基本は変わりません。一般的な流れは次のとおりです。

1. 必要な作業を説明する issue から始める。
2. 実装する内容を計画する。
3. コードを作成してレビューする。
4. テストを実行して検証する。
5. 新機能を手動で確認する。
6. プルリクエスト (PR) を作成する。
7. コードレビューと継続的インテグレーションが成功したら、コードをマージする。

> [!NOTE]
> チームや組織によって詳細は異なりますが、多くは上記の流れを基にしています。

標準的な手順に従い、AI が生成したコードが要件を満たし、手作業のコードと同じレビュー プロセスを通るようにします。

## 会話 mode

**会話 mode** は、agent がどの程度自律的に作業するかを制御します。<kbd>Shift</kbd>+<kbd>Tab</kbd> で mode を切り替えます。

- **Interactive**: agent と一緒に作業します。agent は変更を提案し、次に進む前に入力を待ちます。
- **Plan**: agent が最初に計画を作成します。プロジェクト ファイルは編集できません。
- **Autopilot**: agent が自律的にコードを書き、テストを実行し、タスクが完了するまで反復します。

最初に Plan mode で計画を確認し、その後 Autopilot で実装します。

## Issue から始める

1. Codespace に戻ります。停止している場合は再起動します。
2. 星評価の PR がマージされていることを確認します。
3. ターミナルが開いていない場合は、<kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押します。
4. `main` を更新してフィルター作業用のブランチを作成します。

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Copilot CLI を起動します。

   ```bash
   copilot --yolo
   ```

6. <kbd>Tab</kbd> を 2 回押して **Issues** タブを開きます。
7. <kbd>A</kbd> を押してすべての issue を表示します。
8. 矢印キーで **Allow users to filter games by category and publisher** という issue を選択します。
9. <kbd>C</kbd> を押して issue をプロンプトに追加し、**Session** タブに戻ります。

プロンプトが `#7`（または類似の番号）で始まることを確認します。`#` を使うと GitHub の issue やプルリクエスト (PR) をコンテキストに追加できます。

## フィルター機能を計画する

計画を作ると、機能の実装やタスクの実行方法を Copilot に依頼する前に、進め方を決められます。複雑な作業では、事前に計画することをお勧めします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Plan mode に切り替え、プロンプトの下に **Plan** と表示されることを確認します。
2. issue の参照の後に、次のプロンプトを入力します。

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot はプロジェクトを確認し、適切な方法を計画します。

3. Copilot からフィルターの動作について質問された場合は、希望に沿って回答します。
4. 計画が完成したら <kbd>Control</kbd>+<kbd>E</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) を押して展開します。
5. 計画を確認します。
6. 判断と異なる箇所があれば、Copilot に修正を依頼します。

## Autopilot を承認する

計画をレビューしたら、実装に進みます。Autopilot mode で Copilot に作業を任せます。Autopilot は完了したと判断するまで問題に取り組みます。

1. **Accept plan and build on autopilot (recommended)**（またはインストールしたバージョンにある同等の選択肢）を選択します。
2. プロンプトの下に **Autopilot** と表示されることを確認します。
3. Copilot が計画に沿って反復し、コードを生成してテストを実行する様子を確認します。

> [!NOTE]
> 承認するとすぐに実装が始まる場合があります。事前に計画を確認してください。依存関係が不足している場合やポートが競合している場合は、チェック完了と見なす前にセットアップの問題を解決します。

## 実装をレビューして検証する

生成されたコードは、他のコードと同様にマージ前にレビューします。

1. <kbd>Shift</kbd>+<kbd>Tab</kbd> を押して Interactive mode に切り替え、mode 表示に **Plan** または **Autopilot** がないことを確認します。
2. `/diff` を入力し、フィルター実装とテストを確認します。
3. 結果を issue と計画中に決めた内容と比較します。
4. コードのレビュー後、<kbd>Esc</kbd> を押して差分表示を閉じます。
5. プロジェクトのチェック結果を確認し、失敗があれば Copilot に修正を依頼します。

## 新機能を試す

アプリを起動し、Codespaces から転送されたポートを通じてサイトを確認します。

1. Copilot に次のプロンプトでアプリを起動するよう依頼します。

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Codespaces でポート `4321` が利用可能になったら **Open in Browser** を選択します。
3. 計画で決めたカテゴリ、publisher、組み合わせでフィルターを試します。
4. リセットと結果がない場合の動作が issue と決定内容に合っていることを確認します。
5. Codespace に戻り、Copilot に起動した開発サーバーを停止するよう依頼します。

## まとめと次のステップ

異なる会話 mode を使って機能を作成し、レビューしました。GitHub issue から会話を始め、Plan mode で要件を定義し、Autopilot mode で実装し、コードをレビューして、転送されたブラウザーで機能を手動確認しました。

次は[カスタム指示を使って][next-lesson]、コードが記録された開発手法に従うようにします。

## リソース

- [GitHub Copilot CLI の Autopilot][autopilot]
- [Copilot CLI コマンド リファレンス][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
