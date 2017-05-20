HTTP/2 + ESModules で開発を進めるためには、 nginx や h2o などのサーバを用意し HTTP/2 を有効にするための設定を追加する必要があります。

このエントリでは nginx を使用する場合を想定した設定方法について説明します。

まずはサーバの自己証明書を作成し、nginx.conf にHTTP/2 の設定を追加することで行います。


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

以下が参考になるでしょう。

- [DockerHub 公式の nginx イメージ用の nginx.conf](nginx.conf#dockerhub)
- [Mac brew でインストールした nginx用の nginx.conf](nginx.conf#mac-brew) 

