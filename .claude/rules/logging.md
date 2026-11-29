# ロギング

構造化・要約・秘密値禁止。エラーを後から追える形にしつつ、ログをノイズと情報漏えいの温床にしないためのルール。

## ルール

1. 業務コードで `puts` / `p` / `pp` を使わない。ログは `Rails.logger`（または共通ロガー）を経由する。直接標準出力に書くと、リクエスト相関 ID の付与やマスク処理を迂回してしまう
2. 例外のラップ（`rescue`）は外部 IO・副作用・失敗しうる処理だけに絞る（DB・外部 API・メール送信・ジョブ）。純粋な計算にはラップを足さない（ノイズになるだけ）
3. エラーは記録したあと必ず再スロー（`raise`）する。握りつぶして正常系を返さない
4. ログに渡す引数は要約だけにする（ID など）。ActiveRecord オブジェクトやパラメータを丸ごと渡さない
5. `info` を出すのは外部 API の成功・一定時間を超える処理・重要な業務イベントだけ。それ以外の成功は黙る（ログのノイズを増やさない）

## 標準キー

ログは文字列の連結ではなく、キー付き（構造化）で出す。

| キー | 内容 |
| --- | --- |
| event | `ドメイン.アクション` 形式（例：`checkout.create`） |
| user_id | 関連する主体の ID |
| request_id | リクエスト単位の相関 ID（`request.request_id`） |
| err | 例外を `{ class, message, backtrace }` に整形 |
| ms | 所要時間（ミリ秒） |

```ruby
# 良い例（キー付き・要約のみ）
Rails.logger.info(
  event: "checkout.create",
  user_id: user.id,
  request_id: request.request_id,
  ms: elapsed_ms,
)
```

## 秘密値をログに流さない

認証トークン・パスワード・パスワード再設定リンク・API キー・カード/口座情報・生の個人情報は、いかなるログにも書かない。

```ruby
# ❌ リンクは実質パスワード。ログに残してはいけない
Rails.logger.info("reset link generated #{email} #{reset_url}")

# ✅ 要約のみ。リンク自体やメールアドレスの生値は記録しない
Rails.logger.info(event: "auth.send_reset_link", email_domain: email.split("@").last)
```

- Rails の `config.filter_parameters` に機密パラメータ（password, token, card など）を登録し、パラメータログからも除外する
