CNAMEレコードは、**DNS (Domain Name System) のリソースレコードの一種**で、
あるドメイン名に対して「別名（Canonical Name）」を設定するための仕組みです。

---

### 🎯 役割

* **ドメインの別名を定義する**

  * 例：`www.example.com` → `example.com`
    （ユーザーが `www.example.com` を入力すると、内部的に `example.com` に変換される）
* **1つのサーバーに複数のドメイン名を割り当てられる**

  * 例：`blog.example.com` → `sites.example.net`
* **負荷分散サービスやCDNで利用**

  * Cloudflare, AWS CloudFront などでよく使われる
  * 例：`cdn.example.com` → `d12345.cloudfront.net`

---

### ✅ 注意点

* CNAMEレコードは **必ず別のドメイン名に対して指定**する（直接IPアドレスにはできない）
* **同じホスト名にCNAMEと他のレコード（A, MXなど）は共存できない**
* ルートドメイン（例: `example.com`）にCNAMEは設定できない（DNSの仕様）

---

### 簡単なイメージ

```
www.example.com   CNAME   example.com
mail.example.com  CNAME   ghs.google.com
cdn.example.com   CNAME   d12345.cloudfront.net
```

→ つまり **「この名前はあっちの名前の別名ですよ」** と教えるのがCNAMEレコードの役割です。

<html>
<body>
<!--StartFragment--><html><head></head><body><p>了解です！😊<br>
では <strong>AレコードとCNAMEレコードの違いと使い分け</strong> を整理します。</p>
<hr>
<h1>📝 Aレコード vs CNAMEレコード</h1>
<h2>🔹 Aレコード</h2>
<ul>
<li>
<p><strong>役割</strong>：ドメイン名 → <strong>IPアドレス</strong> を直接対応付ける</p>
</li>
<li>
<p><strong>例</strong></p>
<pre><code>example.com      A   192.0.2.10
api.example.com  A   192.0.2.11
</code></pre>
</li>
<li>
<p><strong>特徴</strong></p>
<ul>
<li>
<p>名前解決の最終ゴール（IPアドレスを返す）</p>
</li>
<li>
<p>サーバーのIPが変わると、Aレコードを更新する必要がある</p>
</li>
<li>
<p>ルートドメイン（example.com）でも利用できる</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>🔹 CNAMEレコード</h2>
<ul>
<li>
<p><strong>役割</strong>：ドメイン名 → <strong>別のドメイン名</strong> を対応付ける<br>
（その後、最終的にAレコードなどをたどってIPに解決される）</p>
</li>
<li>
<p><strong>例</strong></p>
<pre><code>www.example.com  CNAME   example.com
cdn.example.com  CNAME   d12345.cloudfront.net
</code></pre>
</li>
<li>
<p><strong>特徴</strong></p>
<ul>
<li>
<p>別名（Alias）を作るだけで、IPに直接対応しない</p>
</li>
<li>
<p>本体（Canonical Name）のIPが変わっても自動で追随する</p>
</li>
<li>
<p>ルートドメイン（example.com）には使えない（仕様上制限あり）</p>
</li>
<li>
<p>同じホストにAレコードなど他のレコードと共存できない</p>
</li>
</ul>
</li>
</ul>
<hr>
<h1>⚖️ 使い分けの指針</h1>

シーン | 適したレコード | 理由
-- | -- | --
ルートドメインをサーバーに割り当てたい | Aレコード | ルートにCNAMEは使えない
www などのサブドメインをルートにリダイレクトしたい | CNAMEレコード | www.example.com → example.com
外部サービス（CDN, SaaS, Google, AWSなど）に委任したい | CNAMEレコード | サービス側のホスト名が変わっても追随できる
サーバーのIPを直接指定して管理したい | Aレコード | CNAMEはIPを持てない


<hr>
<h3>🎯 まとめイメージ</h3>
<ul>
<li>
<p><strong>Aレコード</strong> = 「このドメインはこのIPのサーバーへ」</p>
</li>
<li>
<p><strong>CNAMEレコード</strong> = 「このドメインはあのドメインの別名」</p>
</li>
</ul>
<hr>

</body>
</html>

