---
title: "レッスン 4 - カスタム指示で Copilot を導く"
description: "リポジトリの指示を確認してドキュメント標準を追加し、フィルター コードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使ううえで、コンテキストは重要です。タスクを特定の方法で進めたい場合は、そのガイダンスを Copilot が利用できるようにします。[指示ファイル][instruction-files]には、求めるコードだけでなく、その構成方法も記述できます。フィルター機能を実装したので、Copilot が参照した指示を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの指示とパスを対象とする指示が agent に届く仕組みを確認する。
- コーディング標準に従うよう指示ファイルを更新する。
- 指示ファイルがコードに与える影響を確認する。

## シナリオ

Tailspin Toys には開発手法に関するガイドラインがあります。コメントはコードの言い換えではなく意図や判断理由を説明する、`db/` と `src/lib/` のエクスポート関数は TSDoc/JSDoc で目的・引数・戻り値を説明する（`db` 引数がある場合はそれも含む）、再利用可能な Astro コンポーネントは `Props` の契約を文書化し関連コードの変更時にコメントを更新する、既存の書式と lint の指示を維持する、などです。

指示ファイルを使い、Copilot がこの開発手法に沿ってタスクを実行できるようにします。

## 指示ファイル

カスタム指示を使うと、コーディング スタイルや要件を Copilot に伝えられます。規約、ライブラリ、コードに含めるコメントなどを指定できます。リポジトリ全体、または特定のファイルの種類やタスクを対象にできます。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送信される指示ファイルです。ほとんどのリクエストに関係するプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、言語、ファイル種類、タスクに固有のガイダンスを記載します。

> [!NOTE]
> 指示ファイル形式や対応状況は環境によって異なります。形式を利用する前に、[カスタム指示の対応状況][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム指示ファイルを確認する

スターター プロジェクトに含まれる指示ファイルを確認します。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの説明とコーディング ガイダンスを確認します。リポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開き、Astro、Drizzle データ層、テストなどの指示を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` が指示の適用対象を定めることを確認します。
6. `.github/instructions/drizzle.instructions.md` のリンクから、再利用可能な小さな指示ファイルや既存ファイルの例を参照できることを確認します。

## チームのガイダンスに合わせて指示ファイルを更新する

既存のファイルにはよい出発点がありますが、TypeScript の新しいコードに TSDoc コメントを追加する標準が不足しています。`.github/copilot-instructions.md` を変更します。

1. **Code formatting guidance** セクションを探します。
2. 最後の項目として、次の行を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

変更は自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話開始時にリポジトリの指示を読み込みます。更新した指示を読み込ませつつ機能のコンテキストを保つため、会話を終了して再開します。

1. フィルターの会話が開いている場合は `/exit` を入力します。Copilot CLI は会話を自動保存します。
2. リポジトリ ルートの `game-filters-cli` ブランチから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   求められた場合はフィルターの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。

3. Copilot に次のプロンプトを送信し、更新したガイダンスを適用します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。追加された TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が指示ファイルを読み込む方法を確認し、新しい標準を機能に適用しました。次は[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストを一貫して実行します。

## リソース

- [Copilot CLI にカスタム指示を追加する][instruction-files]
- [カスタム指示の対応状況][custom-instructions-support]
- [カスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
