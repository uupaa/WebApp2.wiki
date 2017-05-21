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
  COPY app                      /usr/share/nginx/html

  EXPOSE 443
  EXPOSE 80

  CMD ["nginx", "-g", "daemon off;"]
  ```

  デフォルトでは `[*]` のファイルおよびディレクトリがコンテナ起動時にコンテナ側にコピーされます。

  ```
     ▾ WebApp2/
        ▾ app/                      [*] -> /usr/share/nginx/html
          ▸ assets/                 [*] -> /usr/share/nginx/html/assets/
          ▸ lib/                    [*] -> /usr/share/nginx/html/lib/
            index.html              [*] -> /usr/share/nginx/html/index.html
        ▾ conf/
            docker.nginx.conf       [*] -> /etc/nginx/nginx.conf
            webapp2-server.crt      [*] -> /etc/nginx/webapp-server.crt
            webapp2-server.csr
            webapp2-server.key      [*] -> /etc/nginx/webapp-server.key
          Dockerfile
          LICENSE
          package.json
          README.md
  ```

3. `npm run build:app:image` で webapp2-nginx Docker Image を作成します。以下のコマンドが実行されます

  ```sh
  docker build -t webapp2-nginx .
  docker images
  ```

4. 必要に応じて conf/docker.nginx.conf を編集します。この手順は省略可能です。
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
  docker stop app;
  docker rm app; 
  docker run --name app -d -p 80:80 -p 443:443 webapp2-nginx
  docker ps -a
  ```

Chrome を起動し、ホスト側のOSから https://localhost/ にアクセスしてみてください。
[自己署名証明書使用時にブラウザに警告が表示される問題について](Self-signed-certificate#problem)も参照してください。

起動中の **app** コンテナを停止するには、 `npm stop` を実行します。