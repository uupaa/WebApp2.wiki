このエントリでは、自己署名証明書(aka オレオレ証明書)の作り方について説明しています。

## 自己証明書を作成する

以下のコマンドで有効期限が10年の自己証明書を作成します。

以下のコマンドで作成されるファイルは、 server.key, server.crt, server.csr の3つです。

```sh
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/CN=localhost"
openssl x509 -in server.csr -days 3650 -req -signkey server.key > server.crt
```