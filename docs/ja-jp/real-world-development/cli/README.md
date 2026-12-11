---
slug: ja-jp/real-world-development/cli
title: "GitHub Copilot CLI"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI][about-copilot-cli]** は、ターミナルで動作するエージェント型コーディング アシスタントです。コードベースを探索し、コードを生成し、コマンドを実行し、外部ツールに接続します。コマンド ラインから離れずに作業を続けられます。

このワークショップでは、Tailspin Toys の一連の作業を進めます。GitHub Codespaces でプロジェクトを準備し、Copilot CLI をインストールして、まず星評価を追加します。次にフィルター issue から始め、Plan mode で進め方を決め、Autopilot mode で実装し、Interactive mode でレビューします。その後、リポジトリの指示を更新し、既存の `quality-checks` skill をカスタマイズしてチェックを実行します。Playwright MCP サーバーでブラウザーから動作を確認し、QA カスタム agent で要件、カバレッジ、検証根拠を評価します。最後に変更全体を確認して Agent Merge を使い、コンテキスト、モデル、共有、省略可能な cloud agent への委任に使う slash command を試します。

作業を分かりやすくするため、PR は 2 つ作成します。1 つ目は星評価、2 つ目は指示、skill の更新、QA プロファイル、テストを含むフィルター機能です。フィルター機能と品質確認の作業は、同じ会話とブランチで進めます。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと codespace を作成する |
| [1. Copilot CLI のインストール][ex1] | インストール | Copilot CLI をインストールして認証し、使い方を確認する |
| [2. 星評価を追加する: 手早い改善][ex2] | 最初の変更 | 既存の評価と null の場合の表示を追加し、最初の PR をマージする |
| [3. Agent mode: Plan と Autopilot][ex3] | Agent mode | issue から機能を計画し、Autopilot で作成して Interactive mode でレビューする |
| [4. カスタム指示で Copilot を導く][ex4] | コンテキスト | 指示を確認・更新してフィルター作業に適用する |
| [5. quality-checks skill をカスタマイズして使う][ex5] | 再利用可能なチェック | 既存 skill を確認し、レポートを変更して実行する |
| [6. Playwright MCP で機能を検証する][ex6] | ブラウザー確認 | CLI で MCP を構成し、フィルター動作を確認する |
| [7. QA agent を作成して使う][ex7] | 要件とカバレッジ | 専門プロファイルを作成して選び、最終検証の根拠を集める |
| [8. 機能 PR を作成してマージする][ex8] | レビューとマージ | 変更全体をレビューし、PR を作成して Agent Merge を使う |
| [9. GitHub Copilot CLI の slash command][ex9] | CLI 機能 | コンテキスト、モデル、共有、省略可能な cloud agent への委任を確認する |
| [10. 振り返りと次のステップ][ex10] | まとめ | ワークフロー、再利用可能なカスタマイズ、追加リソースを確認する |
| [オプション: Foundry を組み込む][foundry] | ホスト型エージェント | モデルを準備し、カタログに基づいた Backer Concierge を構築してデプロイし、Web サイトに接続する |

## 前提条件

このワークショップに参加する前に、次を準備してください。

- [ ] **Copilot Student、Pro、Pro+、Business、Enterprise** のいずれかの有効なプランがある GitHub アカウント
- [ ] リポジトリと Codespace を作成する権限
- [ ] ターミナル / コマンド ライン操作の基本的な知識

> [!TIP]
> 有料プランがありませんか。認証済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用する agent、MCP、code review、Copilot CLI の機能が含まれているため、すべての harness を完了できます。

[callout-student-plan-education]: https://github.com/education/students
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli

> [!NOTE]
> Copilot Business または Copilot Enterprise を使用している場合は、管理者が Copilot CLI を有効にしていることを確認してください。

## はじめる

**[演習 0: 前提条件から始める →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
