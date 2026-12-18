# AGENTS.md

AIが作業するときに守る、このリポジトリ固有の最低限のルールです。仕様や使い方の詳細は [README.md](README.md)、変更履歴は [CHANGELOG.md](CHANGELOG.md) を正本とし、ここでは重複して説明しません。

## 構成と正本

* アプリ本体の正本は、リポジトリ直下の `iclock.html`（HTML・CSS・JavaScriptを含む単一ファイル）のみです。
* ローカルで直接開いて動く状態と、外部依存なし（サーバー、ビルド、npm、CDN、外部API、外部フォント、外部ライブラリを使わない）を維持します。外部通信を追加しません。
* `index.html` はGitHub Pages用の成果物で、workflow（`.github/workflows/pages.yml`）が `iclock.html` から生成します。リポジトリに追加せず、別の正本として管理しません。
* `reference/` と `l-signage-ui.zip` は参照用です。要件がない限り変更しません。

## 守る仕様

* タイマーの残り時間は、画面更新回数ではなく経過時刻から計算します（描画遅延や非アクティブタブからの復帰でずれないようにするため）。
* 設定と予定は `localStorage`（キー `iclock.settings.v1`）に保存されています。保存形式や操作の互換性を保ち、既存の保存値を読み込めなくしません。変更が必要なら、その旨をPRに明記します。
* 単体HTMLとして配布しても、`iclock.html` 冒頭のMITライセンス表示と、標示板テーマ（design-skills `l-signage-ui`）の取り込み元表示を残します。Pages成果物にも `LICENSE` を同梱します。

## 作業の進め方

* Issueの範囲を守り、要件外の再設計や、過剰なテスト・ルールの追加をしません。
* 主要な変更は、既存の運用に従って [CHANGELOG.md](CHANGELOG.md) にも追記します。仕様が変わる場合はREADMEも該当箇所だけ更新します。
* 確認できなかった事項は、推測で補わずPRに書きます。
* PRは作成しても、マージせずレビューを待ちます。
* この `AGENTS.md` はアプリの配備対象に含めません（Pages workflowに追加しません）。
