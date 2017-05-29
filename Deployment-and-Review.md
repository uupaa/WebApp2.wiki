## Deployment

TODO:


## Review

WebApp を開発環境ごと他の人に渡し、試してもらう方法について説明します。


1. WebApp 開発環境のコピーを渡します
    - ルートフォルダごと zip して渡します
    - 自己署名証明書( `conf/webapp2-server.{crt|csr|key}` ) も一緒にコピーして渡してください

2. Docker, Chrome Canary がインストールされていない場合はインストールしてもらい、ESModules を有効にしてもらいます
    - [Docker](Install-Docker)
    - [Chrome Canary 60 + chrome://flags](Install-Chrome)

3. DockerImage を作成し、コンテナを起動します
    - node.js(npm) が利用できる場合は、以下のコマンドを実行してください

        ```sh
        cd MyWebApp
        npm run build:image
        npm start
        ```

    - node.js(npm) が利用できない場合は、以下の Docker コマンドを直接実行してください

        ```sh
        cd MyWebApp
        docker build -t webapp2-nginx .
        docker run --name app -d -p 80:80 -p 443:443 -v $(pwd)/app:/usr/share/nginx/html/app:ro webapp2-nginx
        ```

4. Chrome Canary を起動し、 https://localhost/app にアクセスします。
    - CORS アクセスが必要な場合は、[こちら](CORS#chrome-canary-%E3%82%92%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3%E4%BB%98%E3%81%8D%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%97%E7%AA%81%E7%A0%B4%E3%81%99%E3%82%8B)を参考に、セキュリティをOFFにした状態で Chrome Canary を起動してください

        ```sh
        open -a Google\ Chrome\ Canary --args --allow-cross-origin-auth-prompt --disable-web-security --user-data-dir ~/ --flag-switches-begin --enable-experimental-web-platform-features --flag-switches-end
        ```
