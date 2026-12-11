---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルター、指示、skill の更新、QA プロファイル、テストを確認し、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルターの実装、指示の更新、skill の更新、品質保証 (QA) プロファイル、テストはすべて 1 つのブランチにあります。まとめて確認してプルリクエストを作成しましょう。星評価のプルリクエスト (PR) は手動でマージしました。今回は **Agent Merge** にプロセスを任せます。

> [!NOTE]
> 通常は機能、指示の更新、skill の更新、QA agent を複数の PR に分けます。このワークショップでは手順を簡潔にするため、フィルターと品質ワークフローを 1 つの会話とブランチにまとめました。

このレッスンでは、Agent Merge が PR のライフサイクルを自動化する仕組みを学び、機能全体と検証結果を確認して、フィルター PR を作成します。レビュー後に Agent Merge を有効化し、PR がマージされたことを確認します。

## シナリオ

フィルター機能の開発では、Copilot を使って計画、実装、検証を行いました。Tailspin Toys では、マージを許可するかどうかは開発者が管理しながら、PR の残りの作業を自動化したいと考えています。

## Agent Merge とは

**Agent Merge** は、プルリクエストをマージ可能にするための残りの作業を自動化します。有効にすると、Copilot は CI チェックの失敗やレビュー コメントなど、PR を止めている問題を解決し、必要に応じて rebase します。その後、リポジトリが許可している場合は GitHub auto-merge を有効にします。

これまでは自分で **Merge pull request** を選択しました。Agent Merge に任せることもできますが、有効化する前に必ず変更をレビューし、マージしてよいことを確認します。

## Agent Merge で PR を管理する

コードの作成が終わったら、全体をレビューし、PR を作成して Agent Merge に残りの手順を任せます。

1. Codespace に戻ります。
2. `/agent` を入力して agent ダイアログを開きます。
3. 一覧から **Default** を選択し、<kbd>Enter</kbd> を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` で Agent Merge を有効にします。
6. Copilot は PR の継続的インテグレーションを確認します。すべて成功するとマージします。
7. `PR #14 was squash-merged successfully.` のような Copilot のメッセージを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限の不足を回避しません。ブロックされた場合は報告された理由を確認し、リポジトリで許可されていればレビュー済み PR を手動でマージします。

## まとめと次のステップ

コード生成、テストと検証、プルリクエストのプロセスなど、開発の複数の段階を自動化しました。Agent Merge の仕組み、機能全体と検証結果の確認、フィルター PR の作成、レビュー後の Agent Merge の有効化とマージ確認を行いました。

次は[Copilot CLI の便利な slash command][next-lesson]を確認します。コンテキスト、モデル、共有、省略可能な cloud agent への委任を扱います。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
