---
title: "実践的な開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完全なアプリケーション、共有バックログを使って、ソフトウェア開発ライフサイクル全体で GitHub Copilot を試します。変更の計画、コード作成、動作確認、プルリクエストのレビュー、agent を使った作業管理を反復的に進めます。

## シナリオ

架空の会社 Tailspin Toys に新しく参加した開発者として作業します。Tailspin Toys は、開発者向けのテーマを使ったボード ゲームのクラウドファンディングを提供しています。チームのバックログは GitHub issue として用意されており、すぐに取り組めます。フィルターやページネーションなどの機能に加え、アクセシビリティやコーディング標準などの品質改善が含まれます。

## 作業環境を選ぶ

GitHub Copilot は、普段の作業環境で利用できます。開発方法に合った環境を選択してください。各ワークショップは個別のセットアップから始まり、共通の Tailspin Toys シナリオを使います。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使います。Plan と Autopilot mode、指示、skill、カスタム agent、Playwright MCP、Agent Merge、実用的な slash command を扱います。

### [GitHub Copilot app][app]

デスクトップ アプリで複数の agent セッションを並行して実行し、セッション mode を切り替え、Canvas で共同作業を行い、GitHub issue とプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub issue を非同期 agent に割り当て、作業を誘導して進捗を監視し、作成されたプルリクエストをレビューします。

### [Visual Studio Code][vscode]

エディターを離れずに Visual Studio Code と GitHub Codespaces で GitHub Copilot を使います。Copilot Chat の agent mode、MCP サーバー、カスタム agent を扱います。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
