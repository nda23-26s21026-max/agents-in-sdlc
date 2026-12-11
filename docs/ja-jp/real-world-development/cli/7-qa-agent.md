---
title: "レッスン 7 - QA agent を作成して使う"
description: "Issue の要件、quality-checks skill、Playwright MCP を組み合わせた QA カスタム agent を作成します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

`quality-checks` skill で自動チェックを実行し、Playwright MCP でブラウザーのフィルター操作を確認しました。今度はこれらの機能を、明確な QA プロセスを持つカスタム agent にまとめます。

このレッスンでは、指示、skill、MCP ツールと連携するカスタム agent の仕組みを確認し、再利用可能な品質保証プロファイルを作成して、フィルター issue に照らした結果を確認します。

## シナリオ

Tailspin Toys はプルリクエスト (PR) を作成する前に、要件、コード品質、自動チェック、テスト カバレッジ、ブラウザーでの動作を一貫して確認したいと考えています。カスタム agent に QA プロセスを調整させ、再利用可能なレポートを作成します。

## カスタム agent とは

カスタム agent は、Markdown プロファイルで定義する Copilot の専門的な役割です。プロファイルには目的、指示、利用可能なツールを記述します。このワークショップでは `.github/agents/qa.agent.md` に QA 役割を定義し、Copilot CLI で選択します。

カスタマイズにはそれぞれ異なる役割があります。リポジトリの指示はチーム標準を説明し、`quality-checks` skill は繰り返し実行するチェックをまとめ、Playwright MCP はブラウザー ツールを提供します。QA プロファイルはこれらを使って要件を評価し、結果を報告するよう Copilot に指示します。これらの機能を置き換えるものではなく、別の会話も必要ありません。

## QA プロファイルを作成する

機能 PR を作成する前に、Copilot に再利用可能な QA プロファイルを作成させます。実施するチェックと守るべき境界の両方を定義します。

1. Codespace に戻り、フィルターの会話が Interactive mode であることを確認します。
2. default agent に次のカスタム agent を作成するよう依頼します。

   ```plaintext
   Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

   Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

   Just create the profile for now so I can review it.
   ```

## プロファイルを確認する

新しい agent を使う前に、プロファイルが目的の QA ワークフローと境界を反映していることを確認します。確認だけを依頼したのに、agent が機能を変更する事態を防げます。

1. `/diff` を入力し、`.github/agents/qa.agent.md` を開きます。
2. フロントマターを読みます。`description` は必須で、`name` は省略できますが、設定すると agent の表示名が明確になります。
3. 要件から始め、リポジトリの指示に従い、`quality-checks` skill を実行して Playwright MCP を使うことを確認します。
4. 根拠を示した報告を行い、実装コードを変更する前に確認を求め、コミットやプルリクエスト作成を行わないことを確認します。
5. 必要な役割や境界が不足している場合は、続行する前に default agent に修正を依頼します。

## Issue に対して QA を実行する

Copilot CLI は会話開始時にプロジェクトの agent を読み込みます。プロファイルを作成した後、同じフィルター会話を再開して QA を選択すると、issue と計画の決定を引き継げます。

1. 次のプロンプトで agent を有効にします。

   ```plaintext
   /agent QA
   ```

> [!NOTE]
> 作成直後は、利用可能な agent の一覧に表示されない場合があります。上記のコマンドで有効化できます。

2. 次のプロンプトで機能を確認します。

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. QA agent が作業を開始します。
4. 完了したらレポートを読みます。

## まとめと次のステップ

ワークフローに再利用できる専門的な役割を追加し、その成果を確認しました。カスタム agent が指示、skill、MCP ツールと連携する仕組みを確認し、QA プロファイルを作成して、フィルター issue に照らした結果を確認しました。

実装、skill の更新、QA プロファイル、テスト、検証レポートが揃いました。次は[機能 PR にまとめて Agent Merge を使います][next-lesson]。

## リソース

- [Copilot CLI 用カスタム agent を作成する][create-agents]
- [カスタム agent の構成][agent-config]

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
[create-agents]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/create-custom-agents-for-cli
[agent-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
