このエントリでは、自己証明書と HTTP/2 を有効にした nginx.conf の例です。 

- [DockerHub nginx image](#dockerbub)
- [Mac brew nginx](#mac-brew)

## DockerHub

DockerHub 公式 nginx イメージを使って HTTP/2 を有効にする場合の nginx.conf の例です。

使用する場合は、以下の Dockerfile のように /etc/nginx/ 以下に server.crt と server.key をコピーします。

```dockerfile
COPY nginx.conf   /etc/nginx/nginx.conf
COPY server.crt   /etc/nginx/server.crt
COPY server.key   /etc/nginx/server.key
```

```nginx
user  nginx;
worker_processes  1;

error_log  /var/log/nginx/error.log warn;
pid        /var/run/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    #include /etc/nginx/conf.d/*.conf;

    server {
        listen          80;
        server_name     localhost;
        autoindex       on;
        charset         UTF-8;

        listen              443 ssl http2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
        ssl_certificate     server.crt;
        ssl_certificate_key server.key;
        ssl_session_cache   shared:ssl_session_cache:10m;

        location / {
            root   /usr/share/nginx/html;
            index  index.html index.htm;
        }

        #error_page  404              /404.html;

        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
```

## Mac brew

Mac で brew を使ってインストールした nginx の場合は、 /usr/local/etc/nginx/ 以下に server.crt と server.key を設置します。

```nginx
#user  nobody;
worker_processes  1;

#error_log  logs/error.log;
#error_log  logs/error.log  notice;
#error_log  logs/error.log  info;

#pid        logs/nginx.pid;

events {
    worker_connections  1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    log_format  main '$remote_addr - $remote_user [$time_local] "$request" '
                     '$status $body_bytes_sent "$http_referer" '
                     '"$http_user_agent" "$http_x_forwarded_for"';

    #access_log  logs/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    #keepalive_timeout  0;
    keepalive_timeout  65;

    #gzip  on;

    server {
        listen      80;
        server_name localhost;
        autoindex   on;
        charset     UTF-8;

        # access_log  logs/host.access.log  main;

        listen              443 ssl http2;
        ssl_prefer_server_ciphers on;
        ssl_ciphers         AESGCM:HIGH:!aNULL:!MD5;
        ssl_certificate     server.crt;
        ssl_certificate_key server.key;
        ssl_session_cache   shared:ssl_session_cache:10m;

        location / {
            root   /Users/{YOUR-USER-NAME}/{PUBLIC-DIR};  # eg: /Users/uupaa/workspace
            index  index.html index.htm;
        }
        #error_page  404              /404.html;
        # redirect server error pages to the static page /50x.html
        #
        error_page   500 502 503 504  /50x.html;
        location = /50x.html {
            root   html;
        }
    }
}
```


