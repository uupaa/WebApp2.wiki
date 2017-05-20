HTTP/2 + ESModules で開発を進めるためには、 nginx や h2o などのサーバを用意し HTTP/2 を有効にするための設定を追加する必要があります。

このエントリでは nginx を使用する場合を想定した設定方法について説明します。

最初にサーバの自己証明書を作成し、 次に nginx.conf にHTTP/2 の設定を追加することで行います。

## 自己証明書を作成する

以下のコマンドで有効期限が10年の自己証明書を作成します。
作成されるファイルは、 server.key, server.crt, server.csr の3つです。

```sh
openssl req -days 365 -new -nodes -newkey rsa:4096 -x509 -keyout cert.pem -out cert.pem
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/CN=localhost"
openssl x509 -in server.csr -days 3650 -req -signkey server.key > server.crt
```

## nginx.conf に HTTP/2 の設定を追加する

作成した自己証明書と HTTP/2 の設定を nginx.conf に追記します。

```diff
+        listen              443 ssl http2;
+        ssl_prefer_server_ciphers on;
+        ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
+        ssl_certificate     server.crt;
+        ssl_certificate_key server.key;
+        ssl_session_cache   shared:ssl_session_cache:10m;
```

使用している環境に応じて追加してください。

または、以下の nginx.conf も参考にしてください。

- [DockerHub 公式の nginx イメージの nginx.conf](nginx.conf#dockerhub)
- [Mac brew でインストールした nginx の nginx.conf](nginx.conf#mac-brew) 

