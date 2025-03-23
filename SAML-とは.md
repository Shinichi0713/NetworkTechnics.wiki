## 概要
SAML (読み方：さむる) とは Security Assertion Markup Language。
Web アプリのシングルサインオン (SSO) を実現する XML ベースの規格。
SAML は IdP (ID Provider: ユーザ ID を提供するもの) と呼ばれるサーバが中心となり、Assertion (SSO の肝となる認証トークン) の発行など SAML のやり取り指す。
※IdP のユーザ情報を格納するバックエンド DB として LDAP サーバを使うことが可能。LDAP ではユーザの認証情報を使うだけでなく、SAML で扱うユーザの属性情報も引っ張ってくることができます。

SSO で認証されるサーバを SP (Service Provider: Web サービスを提供するもの) と呼びます。SP は認証モジュールとして SAML に対応してさえいれば、他は通常の Web アプリでよいです。SAML 認証モジュールは IdP から発行された Assertion に含まれるデジタル署名の検証に成功すれば、その Assertion に記載されたユーザを認証成功とみなします。

## Assertionとは？
トークンのこと。
RFC7522で以下の通り記載されている。

>The Assertion, an XML security token, is a fundamental construct of SAML that is often adopted for use in other protocols and specifications.

## SAML のメリット
ひと昔前の SSO というと『リバースプロキシ型』や『エージェント型』等が主流でしたが、ここでの問題は「規格化されていないためうまく動作するかどうかを対象サーバごとに検証しなければならない」ことでした。
特にリバースプロキシ型は URL が実際のものと異なるため全ての画面遷移を検証する必要がありました。

#### 規格化された信頼性
SAML により SSO を行うサーバ、SSO されるサーバのそれぞれでどのように振る舞えばよいかが明確に規定されたため、安定性が高まりました。
さらに SSO されるサーバは『認証モジュール』だけ意識すればよいため、検証や動作確認も行いやすくなりました。うまく動作しないときはどちらが悪いか明確になるため、バグ修正も進みやすいです。

#### 通信はhttpベース
http でやり取りするため、Web アプリサービスとの親和性が高いです。最近はオンプレだけでなく SaaS やクラウドサービスでも Web アプリが主流ですので、それらとの相性が良いです。

