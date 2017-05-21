このエントリでは、[DockerHub](https://hub.docker.com/)公式の [nginx](https://hub.docker.com/_/nginx/) イメージをベースに、 WebApp/2 用の webapp2-nginx イメージを作成する手順について説明します。

## Base Image

DockerHub公式の nginx の Dockerfile は [github リポジトリ](https://github.com/nginxinc/docker-nginx/) から参照することができます。
(
[Dockerfile](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/Dockerfile),
[nginx.conf](https://github.com/nginxinc/docker-nginx/blob/master/stable/alpine/nginx.conf)
)

このエントリを記載した時点では、このような構成になっています。

|                   |        |
|-------------------|--------|
| OS                | alpine linux version 3.5 |
| nginx version     | 1.12.0 |
| HTTP/2            | enable (--with-http_v2_module) |
| install path      | /etc/nginx |
| nginx.conf path   | /etc/nginx/nginx.conf  |
| publish directory | /usr/share/nginx/html/ |

## Create Image

1. 必要に応じて `npm run create:server:certificate` でサーバの[自己署名証明書](Self-signed-certificate)を更新します。この手順は省略可能です。実行すると以下のコマンドが実行されます

  ```sh
  cd conf
  openssl genrsa -out webapp2-server.key 2048
  openssl req -new -key webapp2-server.key -out webapp2-server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/CN=localhost"
  openssl x509 -in webapp2-server.csr -days 3650 -req -signkey webapp2-server.key > webapp2-server.crt
  ```

2. 必要に応じて Dockerfile を編集します。この手順は省略可能です。デフォルトの Dockerfile は以下のようになっています

  ```dockerfile
  FROM nginx
  MAINTAINER uupaa

  COPY conf/docker.nginx.conf   /etc/nginx/nginx.conf
  COPY conf/webapp2-server.crt  /etc/nginx/webapp2-server.crt
  COPY conf/webapp2-server.key  /etc/nginx/webapp2-server.key
  COPY app                      /usr/share/nginx/html/app

  EXPOSE 443
  EXPOSE 80

  CMD ["nginx", "-g", "daemon off;"]
  ```

  デフォルトでは `[*]` のファイルおよびディレクトリがコンテナ起動時にコンテナ側にコピーされます。

  ```
     ▾ WebApp2/
        ▾ app/                      [*] -> /usr/share/nginx/html/app/
          ▸ assets/                 [*] -> /usr/share/nginx/html/app/assets/
          ▸ lib/                    [*] -> /usr/share/nginx/html/app/lib/
            index.html              [*] -> /usr/share/nginx/html/app/index.html
        ▾ conf/
            webapp2-nginx.conf      [*] -> /etc/nginx/nginx.conf
            webapp2-server.crt      [*] -> /etc/nginx/webapp-server.crt
            webapp2-server.csr
            webapp2-server.key      [*] -> /etc/nginx/webapp-server.key
          Dockerfile
          LICENSE
          package.json
          README.md
  ```

3. `npm run build:image` で webapp2-nginx Docker Image を作成します。以下のコマンドが実行されます

  ```sh
  docker build -t webapp2-nginx .
  ```

4. 必要に応じて conf/webapp2-nginx.conf を編集します。この手順は省略可能です。
   デフォルトのHTTP/2の設定は以下のようになっています

  ```nginx
  server {
    listen              443 ssl http2;
    ssl_prefer_server_ciphers on;
    ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
    ssl_certificate     webapp2-server.crt;
    ssl_certificate_key webapp2-server.key;
    ssl_session_cache   shared:ssl_session_cache:10m;
  }
  ```

5. `npm start` で webapp2-nginx イメージを元にコンテナ(**app**)が生成され起動します。以下のコマンドが実行されます。

  ```sh
  docker run --name app -d -p 80:80 -p 443:443 webapp2-nginx
  docker cp app app:/usr/share/nginx/html/
  ```

Chrome を起動し、ホスト側のOSから https://localhost/app/ にアクセスしてみてください。
[自己署名証明書使用時にブラウザに警告が表示される問題について](Self-signed-certificate#problem)も参照してください。

## まとめ

- webapp2-nginx をビルドするには `npm run build:image` を行います
- webapp2-nginx を削除するには `npm run remove:image` を行います
- app コンテナを起動するには `npm start` を行います
- app コンテナを停止するには `npm stop` を行います
- app コンテナを再起動するには `npm restart` を行います
- コンテンツを更新したら `npm run cp` を行い、コンテナ側にファイルをコピーしてください
  - import ... で読み込まれる js はブラウザにキャッシュされます。`npm run cp` 後にブラウザキャッシュもクリアしてください
  - Chrome DevTools の Network tab で [x] Disable cache をチェックしておいてください

## Debug Image

conf/webapp2-nginx.conf や Dockerfile の内容に問題があると、app コンテナは起動直後に停止してしまいます。
ここでは、問題を特定する手法について説明します。

### nginx.conf の問題を特定する

nginx.conf の問題を特定するには以下の2つ方法が考えられます。

1. ホストOS(mac)上で conf/webapp2-nginx.conf をテスト
  - 作業を行う前に /usr/local/etc/nginx/nginx.conf を退避し conf/webapp-2-nginx.conf で上書きします。後で忘れずに戻してください
    - 退避: `mv    /usr/local/etc/nginx/nginx.conf     /usr/local/etc/nginx/nginx.conf.org`
    - 上書: `cp -i conf/webapp2-nginx.conf /usr/local/etc/nginx/nginx.conf`
    - 戻す: `mv -f /usr/local/etc/nginx/nginx.conf.org /usr/local/etc/nginx/nginx.conf`
  - mac と docker ではインストール先が異なるため /usr/local/etc/nginx/nginx.conf のパスを調整します
    - 公開ディレクトリを変更する: /usr/share/nginx/html → /Users/uupaa/workspace などに変更します
    - ログの出力先を変更する: /var/log/nginx/*.log → logs/*.log に変更するか出力設定をコメントアウトします
  - sudo nginx -t で nginx.conf をテストします。エラーがある場合は修正します

2. コンテナ上で conf/webapp2-nginx.conf をテスト
  - `docker run -it --name app webapp2-nginx bash` を使い対話モードで app コンテナを起動します(ログインした状態になります)
  - `cat /etc/nginx/nginx.conf | more` で nginx.conf の内容を確認します
  - `nginx -t` で nginx.conf をテストします。エラーがある場合は修正します

    ```sh
    root@4f07e280b7ff:/# nginx -t
    2017/05/21 09:56:59 [warn] 5#5: conflicting server name "localhost" on 0.0.0.0:80, ignored
    nginx: [warn] conflicting server name "localhost" on 0.0.0.0:80, ignored
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful
    ```


### Dockerfile の問題を特定する

Dockerfile に問題がある場合は対話モードでコンテナにログインして作業を進めます。

`docker run -it --name app webapp2-nginx bash` で app コンテナを起動します(ログインした状態になります)。

別のターミナルを開き Dockerfile の内容を上から順番に一つずつ手作業で実行してみます。

- COPY コマンドは docker cp コマンドで代用します

  ```dockerfile
  COPY conf/webapp2-nginx.conf  /etc/nginx/nginx.conf
  COPY conf/webapp2-server.crt  /etc/nginx/webapp2-server.crt
  COPY conf/webapp2-server.key  /etc/nginx/webapp2-server.key
  COPY app                      /usr/share/nginx/html/app
  ```

  ```sh
  docker cp conf/webapp2-nginx.conf  app:/etc/nginx/nginx.conf
  docker cp conf/webapp2-server.crt  app:/etc/nginx/webapp2-server.crt
  docker cp conf/webapp2-server.key  app:/etc/nginx/webapp2-server.key
  docker cp app                      app:/usr/share/nginx/html/
  ```

- CMD コマンドは、コンテナ上で実際にコマンドを実行してみます

失敗する箇所を特定し、Dockerfile の構成を見直していきます。

リトライする場合は以下の手順で、webapp2-nginx イメージを再生成します。

- `docker ps -a` でコンテナの状態を確認します。 起動していたら `docker stop app` で停止させます
- `docker rm app` でコンテナを削除します
- `docker images` で webapp2-nginx のイメージID を探し、 `docker rmi {イメージID}` で削除します
- `docker build -t webapp2-nginx .` で webapp2-nginx を再生成します

