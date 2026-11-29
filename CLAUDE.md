# rails_ec

Docker + PostgreSQL で動作する Rails 7.0 の EC サイト。本ファイルは AI コーディングエージェント向けの地図である。ロケールは日本語（ja）、タイムゾーンは Asia/Tokyo。

## 技術スタック

- Ruby 3.2.1 / Rails 7.0、データベースは PostgreSQL 14（`pg` gem）
- フロントエンドは Hotwire（Turbo + Stimulus）+ Bootstrap 5、ビルドは esbuild（JS）と sass（CSS）
- ビューは Draper デコレーター、静的データは active_hash、ページネーションは kaminari
- テストは RSpec（単体・リクエスト）と Capybara + Selenium（システム）
- 実行環境は Docker Compose（web / db / mailcatcher）

## ディレクトリ構成

- `app/` — アプリ本体。`models/`（ドメインロジック）、`controllers/`、`decorators/`（ビューロジック）、`views/`、`helpers/`、`mailers/`、`jobs/`
- `app/javascript/` — Stimulus コントローラなど。esbuild でバンドル
- `spec/` — テスト。`models/`、`requests/`、`factories/`
- `.claude/rules/` — 開発ルール。作業前に下表の該当ファイルを読むこと

## 主要コマンド

すべて Docker Compose 経由で実行する。

```bash
# セットアップ
docker compose build
docker compose run --rm web bin/setup
docker compose run --rm web yarn install

# アプリ起動（http://localhost:3000、メール確認は http://localhost:1080）
docker compose up

# テスト
docker compose run --rm web bundle exec rspec
docker compose run --rm web bundle exec rspec spec/models/user_spec.rb      # ファイル指定
docker compose run --rm web bundle exec rspec spec/models/user_spec.rb:10   # 行番号指定

# リント
docker compose run --rm web bundle exec rubocop -A
docker compose run --rm web bin/htmlbeautifier

# データベース
docker compose run --rm web bin/rails db:migrate
docker compose run --rm web bin/rails db:seed

# コンソール
docker compose run --rm web bin/rails console
```

## 設計方針

- コントローラは DHH スタイルに従い、標準 7 アクション（index, show, new, edit, create, update, destroy）のみに限定する
- ビューロジックは Draper デコレーター（`app/decorators/`）とヘルパーに分離し、モデルやビューに書かない
- 静的データ（Prefecture など）には active_hash を使用する
- カスタムフォームビルダー `ApplicationFormBuilder` を使用する

## コード品質

- **Rubocop**：`rubocop-rails`、`rubocop-rspec`、`rubocop-hc`（Rails 標準アクション名を強制）を使用
- **lefthook**：プリコミットフックで ERB ファイルに erb-lint と htmlbeautifier を実行
- **reviewdog**：PR 時に Rubocop と rails_best_practices を CI でチェック

## 開発ルールの適用

ファイルを読む・変更する・レビューするときは、対象パスに一致するルールを先に読む。
複数一致した場合はすべて適用する。

| 対象 | 必ず読むルール |
| --- | --- |
| `app/**`（配置・責務分割の判断） | `.claude/rules/architecture.md` |
| `app/controllers/**` | `.claude/rules/controllers.md` |
| `app/models/**` | `.claude/rules/models.md` |
| `spec/**`、テストの追加・変更 | `.claude/rules/testing.md` |
| ログ出力を伴うコード | `.claude/rules/logging.md` |
| `db/migrate/**`、`db/schema.rb`、制約の追加・変更 | `.claude/rules/database.md` |
| プルリクエスト作成前・レビュー実行時 | `.claude/rules/review.md` |

- ルールと仕様が矛盾した場合は、推測で進めず作業を止めて矛盾を報告する
