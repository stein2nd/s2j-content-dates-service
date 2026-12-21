# S2J Content Dates Service - CHANGELOG

## unreleased

## 0.0.1 - 2026-12-21

### Added

* `.cursor/rules/japanese-locale.mdc`: Cursor エージェント向け日本語ロケールルール (中国語・簡体字語彙の混入防止。README、`docs/**`、CHANGELOG 等)
* `scripts/sync-package-lock-version.mjs` と npm `version:sync:lock` / `version:check:lock`: `package.json` の `version` を `package-lock.json` のルートバージョンに同期 (`--check` で差分のみ検証)
* `scripts/apply-heading-tags.py` と npm `docs:heading-tags`: `docs_mod/**`・`docs/**` の ATX 見出しに `{@<doc>:s…}` 形式のタグを付与 (`CHANGELOG.md` は対象外。コードブロック内、各ファイル先頭見出しも対象外)

### Changed

* **repo**: `.gitignore`: ローカル向け `*.code-workspace` を除外し、共有 `.cursor/rules/**` を追跡対象に含める
* **dev**: `@s2j/docs-linter` ^1.0.41、`package-lock.json` 更新 (公開 API、`src/` 変更なし)
* **dev**: `composer.lock` — 開発用 PHPStan / PHPUnit 関連を更新 (`phpstan/phpstan` v2.4.0、`phpunit/phpunit` v13.5.4、`php-code-coverage` v14.6.4)

## 0.0.1 - 2026-11-20

### Changed

* ドキュメント lint の `@s2j/docs-linter` を ^1.0.34に更新
* 開発用 PHPStan / PHPUnit 関連を更新 (`phpstan/phpstan` v2.3.7、`phpunit/phpunit` v13.4.8、`php-code-coverage` v14.5.2)

## 0.0.1 - 2026-11-07

### Changed

* GitHub Actions の `docs-lint.yml` でランナーを `ubuntu-24.04` に固定
* `lint-docs` の Node を v24に、`actions/checkout` / `actions/setup-node` を v5に更新

## 0.0.1 - 2026-11-05

### Changed

* ドキュメント lint の `@s2j/docs-linter` を ^1.0.32に更新
* 開発用 PHPStan / PHPUnit 関連を更新 (`phpstan/phpstan` v2.3.5、`phpunit/phpunit` v13.4.6、`php-code-coverage` v14.5.1)

## 0.0.1 - 2026-10-29

### Changed

* ドキュメント lint の `@s2j/docs-linter` を ^1.0.31に更新
* 開発用 PHPStan / PHPUnit 関連を更新 (`phpstan/phpstan` v2.3.4、`phpunit/phpunit` v13.4.5)

## 0.0.1 - 2026-10-24

### Changed

* Composer の `version` フィールドを削除 (`composer validate --strict` の警告を解消)
* `composer.lock` を `composer.json` の変更に合わせて更新

* 対応 PHP の下限を `>=8.3` に引き上げ (WordPress 必須要件の推奨に合わせる)
* サービス仕様に実行環境 PHP v8.3以上を明記
* `phpcs.xml.dist` を追加し、PSR-12の解析対象 PHP を v8.3に合わせる
* npm に Composer 経由の PHP lint / test 用スクリプトを追加
* ドキュメント lint の `@s2j/docs-linter` を ^1.0.30に更新
* 開発用 PHPUnit を v13.4.3に更新
* GitHub Actions の `docs-lint.yml` に PHP v8.3で `composer validate` する `composer-platform` ジョブを追加

## 0.0.1 - 2026-10-15

### Changed

* ドキュメント lint の `@s2j/docs-linter` を ^1.0.29に更新
* 開発用 PHPStan / PHPUnit 関連を更新 (`phpstan/phpstan` v2.3.1、`phpunit/phpunit` v13.4.2、`php-code-coverage` v14.4.1)
* textlint の許容語に `#status-` で始まるアンカーを追加

## 0.0.1 - 2026-10-10

### Changed

* サービス仕様のロードマップで「本 repo へ寄せる」を「本 repo に寄せる」に言い換える

## 0.0.1 - 2026-10-08

### Changed

* サービス仕様の「次」を「下記」、「とき」を「場合」に言い換える

## 0.0.1 - 2026-10-05

### Changed

* 親への集約に渡す子は、`post_parent` で結ばれた投稿だけにする
* 設定の表には、`show_ui` だけで `public` ではない CPT も含む

## 0.0.1 - 2026-10-04

### Changed

* 呼び出し側を S2J Content Dates に確定し、仕様詳細は当該リポジトリの `docs_mod/specs.md` に委ねる
* プラグインの役割からメタ、テンプレート、メディア UI を外す
* ドキュメント lint の `@s2j/docs-linter` を ^1.0.27に更新

## 0.0.1 - 2026-10-03

### Changed

* ドキュメント lint の `@s2j/docs-linter` を ^1.0.26に更新
* 開発用 PHPUnit 関連を更新 (`phpunit/phpunit` v13.4.0、`php-code-coverage` v14.4.0、`sebastian/environment` v9.3.3)
* VS Code の `npm.enableScriptExplorer` を `json.schemaDownload.enable` に置き換える

## 0.0.1 - 2026-10-01

### Changed

* Composer の homepage と support を改名後のリポジトリ URL に合わせる
* 公開日と更新日が同日、または差が閾値未満でも、「更新日」欄は隠さない
* 親への集約は汎用 API とし、利用者が個々に on/off できる
* 新規コンテンツタイプのデフォルトは off。未保存 (`null`) は off として読む
* 個別コンテンツごとの指定は持たない。更新日の表示はコンテンツタイプの on/off だけに従う
* 表示の整形は WordPress「設定 > 一般」の日付形式・時刻形式に従う。ライブラリは表示用の日付文字列を作らない

## 0.0.1 - 2026-09-29

### Added

* サービス仕様ドラフトを `docs_mod/service_spec.md` に記載 (算出とプラグインの境界、コンテンツタイプ表、未決事項)
* `docs_mod/specs.md` からサービス仕様ドラフトへの参照を追加

### Changed

* textlint の許容語に `kis-wordpress` と旧名 `s2j-post-dates-service` / `post-dates-service` を追加
* npm プロジェクト名を `s2j-content-dates-service` に変更
* Composer ライブラリ名を `s2j/content-dates-service` に変更
* 表示名を `S2J Content Dates Service` に変更
* オートロード名前空間を `S2J\ContentDatesService\` に変更

## 0.0.1 - 2026-09-28

### Added

* `composer.json` を追加 (v0.0.1、`s2j/post-dates-service`)。PHP `>=8.0`、オートロードは `S2J\PostDatesService\` → `src/`
* 開発用依存に `phpunit/phpunit` ^13.1、`phpstan/phpstan` ^2.1、`squizlabs/php_codesniffer` ^4.0を追加

* `package.json` を追加 (v0.0.1)。説明は公開日・更新日の算出と表示ロジック (WordPress 非依存)
* ドキュメント lint を追加 (`@s2j/docs-linter` ^1.0.25、`npm run lint:docs`)
* npm v12以降向けに `.npmrc` の `allow-git=all` と `package.json` の `allowScripts` を追加

### Changed

* README の見出しを `S2J Post Dates Service` に変更
* `.gitignore` を Composer、Node、テスト成果物向けに拡張
