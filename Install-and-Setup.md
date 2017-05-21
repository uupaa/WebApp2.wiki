このエントリでは、WebApp/2 を使用するための環境設定について説明します。

WebApp/2 では以下のソフトウェアを使用しています。

- Node.js
- Nginx
- Docker
- WebApp/2

## Install Node.js

`brew install node` で node.js と npm をインストールします。

```sh
brew install node

node --version

> v7.10.0

npm --version

> 4.2.0
```

## Install Nginx with HTTP/2

`brew install nginx` で HTTP/2 を利用可能な nginx をインストールします。

インストール後に `nginx -V` で configure を確認します。 HTTP/2 を利用するためには `--with-http_v2_module` で configure されている必要があります。

```sh
nginx -V

> nginx version: nginx/1.12.0
> built by clang 8.1.0 (clang-802.0.42)
> built with OpenSSL 1.1.0e  16 Feb 2017
> TLS SNI support enabled
> configure arguments:
>    --prefix=/usr/local/Cellar/nginx/1.12.0
>    --with-http_ssl_module
>    --with-pcre
>    --sbin-path=/usr/local/Cellar/nginx/1.12.0/bin/nginx
>    --with-cc-opt='-I/usr/local/opt/pcre/include -I/usr/local/opt/openssl@1.1/include'
>    --with-ld-opt='-L/usr/local/opt/pcre/lib -L/usr/local/opt/openssl@1.1/lib'
>    --conf-path=/usr/local/etc/nginx/nginx.conf
>    --pid-path=/usr/local/var/run/nginx.pid
>    --lock-path=/usr/local/var/run/nginx.lock
>    --http-client-body-temp-path=/usr/local/var/run/nginx/client_body_temp
>    --http-proxy-temp-path=/usr/local/var/run/nginx/proxy_temp
>    --http-fastcgi-temp-path=/usr/local/var/run/nginx/fastcgi_temp
>    --http-uwsgi-temp-path=/usr/local/var/run/nginx/uwsgi_temp
>    --http-scgi-temp-path=/usr/local/var/run/nginx/scgi_temp
>    --http-log-path=/usr/local/var/log/nginx/access.log
>    --error-log-path=/usr/local/var/log/nginx/error.log
>    --with-http_gzip_static_module
>    --with-ipv6
>    --with-http_v2_module
```

brew でインストールした nginx の nginx.conf は /usr/local/etc/nginx/nginx.conf に存在します。

nginx をインストールすると、一緒に openssl もインストールされます。

## Install Docker

[Docker Community Edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac?tab=description) から Docker.dmg をダウンロードしインストールします。

```sh
docker --version

> Docker version 17.03.1-ce, build c6d412e
```

特定のディレクトリをコンテナと共有するには、 Docker for Mac -> preferences -> Fire Sharing で共有したいディレクトリを追加し、 Apply & Restart ボタンをクリックします。

Docker に割り当てる CPU と RAM は preferences -> Advanced で変更できます。 Disk Image の格納場所も確認できます。

## Install WebApp/2

```sh
git clone https://github.com/uupaa/WebApp2.git
cd WebApp2
```

clone 直後は、このようなディレクトリ構成になります。

```
    ▾ WebApp2/
      ▾ app/
        ▸ assets/            # CSS/jpeg/png/mp4 など、静的なファイルを格納する場所です
        ▾ lib/               # ESModules で書かれたコードを格納する場所です
          ▸ modules/         # 内部 Module を格納する場所です
          ▸ vendor/          # 外部 Module を格納する場所です
            App.js           # WebApp/2 の Bootstrap ファイルです
            AppGlobal.js     # WebApp/2 全体から利用する変数と設定を管理するモジュールです
          index.html         # アプリケーションのエントリポイントです
      ▾ conf/                # webapp2-nginx image 用の設定ファイルを設置する場所です
          webapp2-nginx.conf # webapp2-nginx 用の nginx.conf です
        Dockerfile           # webapp2-nginx 用の Dockerfile です
        LICENSE
        package.json
        README.md
```