このエントリでは、自己署名証明書(aka オレオレ証明書)の作り方について説明しています。

## 自己証明書を作成する

以下のコマンドで有効期限が10年の自己証明書を作成します。

以下のコマンドで作成されるファイルは、 webapp2-server.key, webapp2-server.crt, webapp2-server.csr の3つです。

```sh
openssl genrsa -out webapp2-server.key 2048
openssl req -new -key webapp2-server.key -out webapp2-server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/CN=localhost"
openssl x509 -in webapp2-server.csr -days 3650 -req -signkey webapp2-server.key > webapp2-server.crt
```