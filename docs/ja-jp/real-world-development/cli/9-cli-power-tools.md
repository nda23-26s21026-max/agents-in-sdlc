---
title: "レッスン 9 - GitHub Copilot CLI の slash command"
description: "コンテキスト、モデル、セッション共有、cloud agent への省略可能な委任に使う slash command を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

多くの CLI ツールと同様に、GitHub Copilot CLI には対話に使う slash command が多数あります。高度な機能、内部情報、追加の構成オプションを利用できます。これまでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使いました。他の便利なコマンドも確認しましょう。

このレッスンでは、`/context` と `/compact` で会話コンテキストを確認し、`/model` でモデルを選び、`/share` でセッションをエクスポートまたは共有します。また、並列作業、worktree、cloud agent への委任に使う省略可能なコマンドも確認します。

## シナリオ

CLI の主なワークフローを完了しました。次にコンテキストの管理、モデルの切り替え、セッションの共有、省略可能な [Copilot cloud agent][about-cloud-agent] への委任などを確認します。

## Copilot CLI のコンテキストを確認する

大規模または複雑なタスクでは、モデルの最大コンテキスト ウィンドウに達することがあります。Copilot CLI は必要に応じて会話を自動的に圧縮します。slash command を使って、手動で確認または圧縮することもできます。

1. Codespace に戻り、Copilot CLI が起動していない場合はリポジトリ ルートから起動します。
2. 次のコマンドを入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、システム指示、ツール、メッセージ、空き領域にコンテキストがどのように分けられているかを確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. もう一度 `/context` を入力して結果を比較します。会話が短い場合は、大きな違いがないこともあります。

> [!NOTE]
> コンテキスト ウィンドウが埋まると、Copilot CLI は自動で圧縮します。自分でタイミングを選ぶ場合は `/compact` を使います。関係のない別タスクを始める場合は `/clear` または `/new` で新しい会話を開始します。

## モデルを選ぶ

モデルごとに得意分野が異なり、開発者ごとに好みも異なります。Copilot CLI で利用可能なモデルを一覧表示し、選択できます。

1. 次のコマンドを入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況の情報を確認します。
3. 現在のモデルを使うか、別のモデルを選ぶか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力して学びを共有すると、AI ツールの活用方法を改善できます。`/share` コマンドを使うと、Markdown または HTML ファイルへのエクスポート、共有リンクの作成、GitHub gist の公開ができます。

1. `/help` を入力し、インストール済みのバージョンにある `/share` オプションを確認します。
2. 共有する場合は、ローカルの Markdown へのエクスポートに使う `/share file` など、目的に合う方法を選びます。
3. エクスポートした内容を誰かに送ったり公開したりする前に確認します。プロンプト、応答、プロジェクトの詳細が含まれる場合があります。

リンクや gist の公開は省略可能です。チームが共有を意図していないリポジトリや会話の内容を公開しないでください。

## 省略可能: 作業の拡張や委任

このワークショップの主要な内容は完了しました。Copilot CLI には大きなタスク向けのコマンドもあります。

- `/fleet` は独立したサブタスクを複数の subagent に割り当て、並列実行できます。
- `/worktree` は別のタスク用に独立した Git worktree を作成できます。
- `/delegate` はタスクを Copilot cloud agent に送り、非同期で処理してプルリクエストを作成できます。

これらのコマンドは追加の worktree やリモート作業を作成する場合があるため、省略可能です。試す場合は、範囲の明確な新しいタスクから始め、通常のワークフローで結果を確認してください。非同期 agent 作業について詳しく知りたい場合は、[cloud agent ワークショップ][cloud-workshop]に進みます。

## まとめと次のステップ

Copilot CLI の slash command を使うと、構成、セッション共有、内部状態の確認ができます。このレッスンでは、`/context` と `/compact` でコンテキストを確認し、`/model` でモデルを選び、`/share` で会話をエクスポートまたは共有し、並列作業、worktree、cloud agent への委任に使う省略可能なコマンドを確認しました。

Copilot CLI には他にも多くの slash command があります。次は[学んだことを振り返り][next-lesson]、学習を続ける方法を確認します。

## リソース

- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agent について][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
