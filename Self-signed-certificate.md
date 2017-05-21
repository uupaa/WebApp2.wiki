このエントリでは、自己署名証明書(aka オレオレ証明書)の作り方と、初回アクセス時に警告が表示される問題について説明しています。

## Create

以下のコマンドで有効期限が10年の自己署名証明書を作成します。

以下のコマンドで作成されるファイルは、 webapp2-server.key, webapp2-server.crt, webapp2-server.csr の3つです。

```sh
openssl genrsa -out webapp2-server.key 2048
openssl req -new -key webapp2-server.key -out webapp2-server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/CN=localhost"
openssl x509 -in webapp2-server.csr -days 3650 -req -signkey webapp2-server.key > webapp2-server.crt
```

## Problem

**自己署名証明書使用時にブラウザに警告が表示される** という問題があります。

自己署名証明書を使用していると、初回アクセスで "証明書に問題があります" といった警告がブラウザの画面やアドレスバーに表示されるかと思いますが、これは規定の動作です。 **localhost** にアクセス許可を与えると(警告表示は出続けますが)アクセスは可能になります。

![](https://gyazo.com/164c7f29659f92ac553e486d9e7ec02d.png)


![](https://gyazo.com/258f9b2195a0993f43958bda0109d78c.png)


