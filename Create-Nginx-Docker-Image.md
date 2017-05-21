WebApp2/Dockerfile は、独自の Docker Image( webapp2-nginx ) を作成する手順について説明します。

## Base Image

webapp2-nginx のベースイメージには [DockerHub](https://hub.docker.com/) 公式の [nginx](https://hub.docker.com/_/nginx/) を使用します。

Docket公式の nginx の Dockerfile は [github リポジトリ](https://github.com/nginxinc/docker-nginx/) から参照することができます。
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

1. 必要に応じて `npm run create:server:certificate` で[自己証明書](https://github.com/uupaa/WebApp2/wiki/HTTP2-Settings#%E8%87%AA%E5%B7%B1%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%82%92%E4%BD%9C%E6%88%90%E3%81%99%E3%82%8B)を更新します。この手順は省略可能です。実行すると以下のコマンドが実行されます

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
            mac.nginx.conf
            docker.nginx.conf       [*] -> /etc/nginx/nginx.conf
            webapp2-server.crt      [*] -> /etc/nginx/webapp-server.crt
            webapp2-server.csr
            webapp2-server.key      [*] -> /etc/nginx/webapp-server.key
          Dockerfile
          LICENSE
          package.json
          README.md
  ```

3. `npm run build:docker:image` で webapp2-nginx Docker Image を作成します。以下のコマンドが実行されます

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
        ssl_certificate     server.crt;
        ssl_certificate_key server.key;
        ssl_session_cache   shared:ssl_session_cache:10m;
  }
  ```

5. `npm run app:docker` でコンテナが起動します。以下のコマンドが実行されます

  ```sh
  docker run --name app -d -p 80:80 -p 443:443 webapp2-nginx
  docker ps -a
  ```

Chrome を起動し、ホスト側のOSから https://localhost/ にアクセスしてみてください。

自己署名証明書を使用しているため "証明書に問題があります" といった警告がブラウザの画面やアドレスバーに表示されるかと思いますが、これは規定の動作です。

![](https://gyazo.com/164c7f29659f92ac553e486d9e7ec02d.png)

localhost を例外としてアクセスを許可することでアクセスが可能になります。

![](https://gyazo.com/258f9b2195a0993f43958bda0109d78c.png)



