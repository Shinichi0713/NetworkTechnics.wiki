## linuxとは
Linux（リナックス）は、コンピュータのオペレーティングシステム（OS）で、特にオープンソースであることが特徴。
1991年にリーナス・トーバルズさんが開発を始めて、それ以来、多くの人々によって協力して開発された。
スマホのAndroidやサーバーのシステムもLinuxを基にしてる。


## コマンド
#### sudo
sudoコマンドは、一般ユーザーが一時的に特権（root権限）を取得して特定のコマンドを実行するためのツールです。以下はその基本的な使用法です：
基本的な使用法: sudo <コマンド>の形式で使用します。

[pystyle.info](https://www.bing.com/ck/a?!&&p=bda274cb542140bab2a87e203d806aa17bb9f290a2d733826c5973672cd79aabJmltdHM9MTc0MjY4ODAwMA&ptn=3&ver=2&hsh=4&fclid=05959615-f31c-6eb3-3934-99b8f2f66f49&psq=sudo+%e3%82%b3%e3%83%9e%e3%83%b3%e3%83%89&u=a1aHR0cHM6Ly9weXN0eWxlLmluZm8vbGludXgtc3Vkby8&ntb=1)
特定のユーザーとして実行: sudo -u <ユーザー名> <コマンド>で特定のユーザーとしてコマンドを実行できます。

[pystyle.info](https://www.bing.com/ck/a?!&&p=bda274cb542140bab2a87e203d806aa17bb9f290a2d733826c5973672cd79aabJmltdHM9MTc0MjY4ODAwMA&ptn=3&ver=2&hsh=4&fclid=05959615-f31c-6eb3-3934-99b8f2f66f49&psq=sudo+%e3%82%b3%e3%83%9e%e3%83%b3%e3%83%89&u=a1aHR0cHM6Ly9weXN0eWxlLmluZm8vbGludXgtc3Vkby8&ntb=1)
特定のグループとして実行: sudo -g <グループ名> <コマンド>で特定のグループとしてコマンドを実行できます。

[pystyle.info](https://www.bing.com/ck/a?!&&p=bda274cb542140bab2a87e203d806aa17bb9f290a2d733826c5973672cd79aabJmltdHM9MTc0MjY4ODAwMA&ptn=3&ver=2&hsh=4&fclid=05959615-f31c-6eb3-3934-99b8f2f66f49&psq=sudo+%e3%82%b3%e3%83%9e%e3%83%b3%e3%83%89&u=a1aHR0cHM6Ly9weXN0eWxlLmluZm8vbGludXgtc3Vkby8&ntb=1)
セキュリティ向上: 一般ユーザーにrootユーザーのパスワードを知らせる必要がないため、セキュリティが向上します。

[engineer-ninaritai.com](https://www.bing.com/ck/a?!&&p=dbb4c2d15a5c3b6eb73caa97ea60a5437030416d249bfda34bbb53ea4f211cf7JmltdHM9MTc0MjY4ODAwMA&ptn=3&ver=2&hsh=4&fclid=05959615-f31c-6eb3-3934-99b8f2f66f49&psq=sudo+%e3%82%b3%e3%83%9e%e3%83%b3%e3%83%89&u=a1aHR0cHM6Ly9lbmdpbmVlci1uaW5hcml0YWkuY29tL2xpbnV4LXN1ZG8v&ntb=1)
Ubuntuでの使用: Ubuntuでは、デフォルトでrootユーザーにログインできないため、sudoコマンドを使用してroot権限を取得します。

[qiita.com](https://www.bing.com/ck/a?!&&p=5e30c8c4f0f4c837ec06ded73599d5a34393ebdec4b0961997a92f565cde7dc3JmltdHM9MTc0MjY4ODAwMA&ptn=3&ver=2&hsh=4&fclid=05959615-f31c-6eb3-3934-99b8f2f66f49&psq=sudo+%e3%82%b3%e3%83%9e%e3%83%b3%e3%83%89&u=a1aHR0cHM6Ly9xaWl0YS5jb20vSnVpY2UvaXRlbXMvMjZmMDNmYzc0YjM2YWEyMGNhYjE&ntb=1)

このように、sudoコマンドはLinux管理の基本的な部分となります。

###### sudo コマンドの設定
「sudo」コマンドが使えるように許可する設定は「/etc/sudoers」というファイルに記述されています。

この「/etc/sudoers」というファイルは「vi」コマンドなどで直接編集してはなりません。編集する場合は「visudoコマンド」を使用することになっています。「visudo」コマンドでは保存するときに設定ファイルのエラーをチェックしてくれます。

一般ユーザーの設定を個別に記述する場合は「/etc/sudoers.d」ディレクトリの下にユーザー毎のファイルを作成して設定内容を記述することをおすすめします。例えばユーザー「hoge」の設定はviコマンドを用いて「/etc/sudoers.d/hoge」ファイルに記述します。

## レジストリ
レジストリとは、ドメインのシステムを管理し、ドメイン情報を持つデータベースを運営する機関のことです。  
レジストリは「.com」「.net」「.jp」など、「トップレベルドメイン（TLD）」を管理しています。  
#### レジストラとの違い
レジストリと似た言葉で「レジストラ」があります。レジストラとは、ユーザーからのドメインの登録申請受付や販売を行う機関のことです。  
レジストリはTLDごとに1つしかないため、ユーザー1人1人へ対応することはできません。レジストリとユーザーの間を取り持つのがレジストラです。  
具体的には、レジストラはレジストリが管理するドメインのデータベースへアクセスし、ドメインの登録・変更・削除を行う役割を担っています。  
#### ドメインの発行と管理
レジストリはレジストラからの申請を受け付けて、新しいドメインの発行、登録情報の管理、更新を行います。これにより、インターネット上で各ドメインが一意に識別され、ユーザーが特定のWebサイトにアクセスする際の基盤が提供されます。  
ドメインの一意性を保証することは、インターネットの機能性と安全性を確保する上で非常に重要です。また、ドメインには有効期限があり、レジストリはドメインの更新や利用停止などの管理も手掛けています。
#### 代表的なドメインのレジストリ
インターネット上で使用される代表的なドメインには、国際的に認知されているいくつかのレジストリが存在します。  
![image](https://github.com/user-attachments/assets/e142786a-093f-4314-8493-9c2e0253642e)

## CDNサーバー
コンテンツ配信ネットワーク（CDN）は、エンドユーザーの近くでコンテンツをキャッシュする地理的に分散したサーバー群.  
CDNを使用すると、HTMLページ、JavaScriptファイル、スタイルシート、画像、動画を含むインターネットコンテンツの読み込みに必要となるアセットを素早く転送することができるようになります。  
CDNサービスの人気は高まる一方で、Facebook、Netflix、Amazonなどの主要サイトからのトラフィックを含め、多数のWebトラフィックがCDNを介して提供されています。  
#### CDNは、Webホストと同じですか？
CDNはコンテンツをホストせず、必要とされる適切なWebホスティングサービスの代わりにはなりませんが、[ネットワーク Edge](https://www.cloudflare.com/learning/serverless/glossary/what-is-edge-computing/)でコンテンツを[キャッシュ](https://www.cloudflare.com/learning/cdn/what-is-caching/)するために役立ち、それがWebサイトのパフォーマンスを向上させています。  
多くのWebサイトが従来のホスティングサービスで[パフォーマンス](https://www.cloudflare.com/learning/cdn/performance/)のニーズを満たそうと苦労しています。これが、CDNが選ばれる理由です。  
CDNを利用すると、キャッシングを活用してホスティング帯域幅を減らすこと、[サービスの中断を防止する](https://www.cloudflare.com/learning/cdn/cdn-load-balance-reliability/)こと、[セキュリティを向上させる](https://www.cloudflare.com/learning/cdn/cdn-ssl-tls-security/)ことが可能なため、従来のWebホスティングに付随する大きな難問を解決するためによく選ばれています。  
#### DDoS攻撃への対策
DDoS攻撃でやっかいなのは、対策が極めて難しい点です。たとえばWebサイトへの不正侵入を試みるサイバー攻撃であれば、通常のアクセスとは異なる異常な通信を検出したり、あるいは特定した攻撃元からのアクセスを遮断したりすることで対策することが可能です。　　
しかしDDoS攻撃は正常な通信で大量のデータをサーバーに送り込むため、正常な通信と見分けることができません。また攻撃元も多数存在するため、そのすべてをリストアップしてアクセスを遮断することも難しいのが実情です。  
仮にサーバー側で何らかの対策を行ったとしても、インターネットに接続している回線が詰まってしまうという問題もあります。DDoS攻撃によって大量の[パケット](https://www.ntt.com/bizon/glossary/j-h/packet.html)が送り込まれ、それによってインターネット接続回線の帯域が消費されてしまうと、正当なユーザーもWebサイトにアクセスすることは不可能になります。つまりサーバーにダメージを与えなくても、大量の通信によって回線を詰まらせることができればDDoS攻撃は成功になるわけです。  
DDoS攻撃からWebサイトを守るため、脚光を浴びているのがCDN（Contents Delivery Network）と呼ばれるサービスです。これは世界中に配置されたキャッシュサーバーを利用してWebサイトのコンテンツを配信するというサービスであり、もともとWebサイトのレスポンス向上を目的として利用されていました。  


