---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys で一連の作業を進めました。Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、あらかじめ用意されたフィルター issue を見つけました。星評価を追加し、転送されたブラウザーで確認して、最初のプルリクエスト (PR) を手動でマージしました。続いてフィルター issue から始め、Plan mode で進め方を定め、Autopilot mode で実装し、Interactive mode でレビューしました。

また、カスタム指示で agent を導き、既存の `quality-checks` skill をカスタマイズして単体テスト、lint、型チェックを実行し、Playwright Model Context Protocol (MCP) サーバーで実際のブラウザーからフィルター機能を確認しました。要件、テスト カバレッジ、skill の結果、ブラウザーの根拠を評価する品質保証 (QA) カスタム agent を作成して選択し、フィルター PR をレビューして Agent Merge を許可しました。最後に、コンテキスト、モデル、共有、省略可能な cloud agent への委任に使う slash command を確認しました。

## 提出した内容

ワークショップには、それぞれ更新済みの `main` から作成する 2 つの PR があります。

1. **星評価:** 既存の `starRating` と未評価状態をゲーム カードに表示する。
2. **フィルターと品質ワークフロー:** フィルターを実装し、指示を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成して関連テストを追加する。

フィルターの計画から PR 作成までは、同じ会話とブランチを使用しました。ワークショップを簡潔にするため、これらの作業を 1 つの PR にまとめています。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP 経由で Copilot が行うブラウザー確認を組み合わせました。`quality-checks` skill は単体テスト、lint、型チェックを実行し、新しい形式で報告しました。QA はこれらの結果と要件、テスト カバレッジの確認をまとめました。

追加するテストは実際の不足を補うものである必要があります。QA 実行で新しいテストが不要と判断される場合もあります。マージを許可する前にコードと根拠を確認し、変更後は影響する検証結果を更新します。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが作業の質に影響します。このワークショップでは、指示を更新し、skill をカスタマイズし、QA プロファイルを作成して MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整します。指示は標準を、skill は繰り返し実行するタスクを、カスタム agent は専門的な役割を定義し、MCP サーバーは外部ツールに接続します。agent の要約だけでなく、実際の変更とツールの結果を確認します。

タスクに合った **mode と model** を選びます。**Plan** で実装前に方針を考え、**Interactive** で対象を絞った変更に参加し、範囲の明確なタスクには **Autopilot** を使います。定型的な編集には高速な model、複雑な作業にはより高性能な model を選びます。

環境と同様にコンテキストも重要です。何を、なぜ、どのように作るかを明確に伝えると、結果が大きく変わります。

## さらに確認する

主要なワークフローは完了しました。Copilot CLI の次の機能も試せます。

- `/review` でコード レビュー agent に変更の分析を依頼する。
- `/rubber-duck` で問題を整理し、別の視点を得る。
- `/fleet` で独立したサブタスクを並行して調整する。
- `/worktree` で別のタスクを分離する。
- `/delegate` で Copilot cloud agent にタスクを送信する。

## 次のステップ

どのツールも、使い続けることが上達への近道です。プロダクション コード、趣味のコード、何年も作りたいと思っていた小さなアプリなどで活用してください。チームと学びを共有し、他の人からも学びましょう。ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、省略可能な [Foundry Backer Concierge シリーズ][foundry]に進みます。他の環境については、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]をご覧ください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI のカスタマイズ][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
