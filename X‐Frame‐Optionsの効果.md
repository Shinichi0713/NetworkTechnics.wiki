
**`X-Frame-Options` ヘッダ**は、Webアプリケーションのレスポンスに付与する **セキュリティ関連HTTPレスポンスヘッダ** のひとつで、
ページが `<iframe>`・`<frame>`・`<object>` などのコンテナ要素に読み込まれるのを制御します。

主に **クリックジャッキング攻撃対策** として利用されます。

---

## 🔹 X-Frame-Options の役割

クリックジャッキング攻撃とは：

* 攻撃者が自分のサイトに「透明な iframe」で被害者サイトを埋め込み
* ユーザーに気づかせず「ボタンやリンク」をクリックさせる攻撃

`X-Frame-Options` を適切に設定すると、**攻撃者のサイトで自分のページが iframe に埋め込まれるのを防げる**ようになります。

---

## 🔹 指定できる値

1. **`DENY`**
   → どのサイトからも iframe 埋め込みを禁止

   ```
   X-Frame-Options: DENY
   ```

2. **`SAMEORIGIN`**
   → 同一オリジン（同じドメイン）のページからの埋め込みのみ許可

   ```
   X-Frame-Options: SAMEORIGIN
   ```

3. **`ALLOW-FROM <origin>`**（※古い仕様でブラウザ対応は限定的）
   → 指定したオリジンからの埋め込みだけを許可

   ```
   X-Frame-Options: ALLOW-FROM https://example.com/
   ```

---

## 🔹 注意点

* `ALLOW-FROM` は **Chrome や Safari では非対応**（使うなら後述の CSP を使うべき）
* 現在はより柔軟な **Content-Security-Policy (CSP) の `frame-ancestors` ディレクティブ**を推奨されます
  例:

  ```
  Content-Security-Policy: frame-ancestors 'self' https://example.com
  ```

---

✅ まとめると
`X-Frame-Options` は **iframe への埋め込みを制御し、クリックジャッキングを防ぐためのHTTPレスポンスヘッダ**です。
ただし新規実装では **CSP の `frame-ancestors`** を使うのが推奨されています。

