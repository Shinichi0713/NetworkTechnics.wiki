いい質問です 👍
DOM型XSS（DOM-based Cross-Site Scripting）の脆弱性確認方法は、通常の反射型や格納型XSSと違って **サーバにリクエストを送ったレスポンスではなく、クライアント側（ブラウザ内）のJavaScript処理の仕方** に依存します。
そのため「サーバのレスポンスにスクリプトが含まれているか」ではなく、「JavaScriptがユーザー入力をどう扱っているか」を確認する必要があります。

---

## DOM型XSSの確認手順

### 1. **疑わしい箇所を特定**

* JavaScriptコードで以下のような「ユーザー入力をDOMに反映する処理」がないか確認します。

  * `document.write()`
  * `innerHTML` / `outerHTML`
  * `document.location`, `location.hash`, `location.search` の値を直接埋め込み
  * `eval()`, `setTimeout()` に文字列を渡している箇所
  * jQuery の `.html()`、`.append()`、`.before()` など

---

### 2. **動的に生成されるDOMの観察**

* ブラウザの開発者ツール（Chrome DevToolsなど）で

  * `Elements` タブ: DOMが動的に変化していないか
  * `Sources` タブ: JavaScript内でユーザー入力をどう扱っているか
  * `Console` タブ: `location.hash` などを操作して影響を与えてみる

---

### 3. **入力値にペイロードを埋め込んで挙動を確認**

* URLのクエリパラメータやハッシュ値を改変してテストします。

例:

```
http://example.com/page.html#<img src=x onerror=alert(1)>
http://example.com/page.html?user=<script>alert(1)</script>
```

* もしページ内に反映されてアラートが出ればDOM型XSSが存在する可能性があります。
* フィルタリングされていても、`"><svg/onload=alert(1)>` などエスケープを工夫して確認します。

---

### 4. **ツールを使った確認**

* **Burp Suite** の DOM Invader 機能 → 自動的にDOMベースの挙動をチェック
* **OWASP ZAP** → 自動・手動でDOM型XSSを検知可能
* **手動ペネトレーションテスト**と組み合わせるのがベストです

---

### 5. **検証ポイント**

* DOM型XSSは **サーバのレスポンスにスクリプトが含まれなくても発生する** ため、静的コードレビューと動的テストの両方が重要です。
* 典型的な確認フローは：

  1. ユーザー入力 → URLフラグメントやクエリに仕込む
  2. JavaScriptがそれをどう使っているか観察
  3. HTML生成系APIに直結していれば脆弱性の可能性あり

---

✅ まとめると
「DOM型XSSが存在するかを確認する方法」は

1. **ソースコード調査**（入力をDOMに挿入してないか）
2. **ブラウザで挙動観察**（パラメータやハッシュを改変）
3. **攻撃ペイロードを試す**（alert(1) など）
4. **ツールで補助検査**（Burp, ZAP など）

という流れで行うのがベストプラクティスです。

