https://localhost/app で開発を進めていると、 **サーバ側が提供しているAPIを呼び出せない** という問題にぶつかるはずです。

これは、WebApp をホストしているドメイン(localhost) と、APIサーバのドメイン(api.example.com)が異なるために発生しています。

以下に紹介する3つの方法で回避が可能です。

### 1. Chrome の拡張機能で制限を突破する

Chrome の拡張機能をインストールし、Allow-Control-Allow-Origin ヘッダ等を付与することで、ブラウザの制限突破を試みます。運が良ければ5〜10分で問題を解決できます。

- [Origin & CORS Changer](https://chrome.google.com/webstore/detail/moesif-origin-cors-change/digfbfaphojjndkpccljibejjbppifbc)
- [Allow-Control-Allow-Origin](https://chrome.google.com/webstore/detail/allow-control-allow-origi/nlfbmbojpeacfghkpbjhddihlkkiljbi)


### 2. Chrome Canary を起動オプション付きで起動し、ブラウザの制限をOFFにする


Chrome Canary を全て終了させ(Dock に常駐している Chrome Canary も終了させてください) 以下のコマンドを実行すると、CORS が OFF になっている状態で起動します。

`open -a Google\ Chrome\ Canary --args --allow-cross-origin-auth-prompt --disable-web-security --user-data-dir ~/ --flag-switches-begin --enable-experimental-web-platform-features --flag-switches-end`

Chrome Canary を普段使いしている方には厳しい選択肢になりますが、最も確実な方法です。

### 3. nginx の proxy を使用する

[nginx の proxy で頑張る](nginx.conf#api-proxy)方法です。

- nginx の proxy 設定を行い、リモートのAPIを実行します
- 時間を掛けても突破できず努力が報われない事がよくあります。あまりおすすめしません










