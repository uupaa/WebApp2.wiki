HTTP/2 + ESModules で開発を進めるためには、 Nginx や H2O などの HTTP/2 対応のサーバを用意し、さらに HTTP/2 を有効にするための設定を追加する必要があります。

このエントリでは nginx を使用する場合を想定した設定方法について説明します。

まずは[サーバの自己署名証明書](Self-signed-certificate)を作成します。次に nginx.conf にHTTP/2 の設定を追加します。

## nginx.conf に HTTP/2 の設定を追加する

作成した自己署名証明書と HTTP/2 の設定を nginx.conf に追記します。

```nginx
server {
  :
  :
        listen              443 ssl http2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
        ssl_certificate     server.crt;
        ssl_certificate_key server.key;
        ssl_session_cache   shared:ssl_session_cache:10m;
  :
  :
}
```

