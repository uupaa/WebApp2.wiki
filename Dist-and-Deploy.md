## Distribution

開発中の WebApp/2 ベースの WebApplication (MyWebApp) を開発環境ごと他の人に渡して、試してもらうための手順について説明します。

1. MyWebApp をフォルダごと zip して渡します
    - 自己署名証明書( `conf/webapp2-server.{crt|csr|key}` ) も一緒にコピーして渡してください

2. 必要に応じて Docker, Chrome Canary をインストールしてもらいます
    - [Docker Community Edition for Mac](https://store.docker.com/editions/community/docker-ce-desktop-mac?tab=description) から Docker.dmg をダウンロードしインストールします
    - [Chrome Canary](https://www.google.co.jp/chrome/browser/canary.html) をインストールします
    - Chrome Canary で **chrome://flags/#enable-experimental-web-platform-features** にアクセスし **Experimental Web Platform features** を **有効にする** をクリックした後に **今すぐ再起動** で Chrome を再起動します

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
    - CORS アクセスが必要な場合は、一度全ての Chrome Canary を終了させ、以下のコマンドで Chrome Canary を起動してから https://localhost/app にアクセスしてください

        ```sh
        open -a Google\ Chrome\ Canary --args --allow-cross-origin-auth-prompt --disable-web-security --user-data-dir ~/ --flag-switches-begin --enable-experimental-web-platform-features --flag-switches-end
        ```

インストールの方法や設定の方法で不明な点がありましたら [Docker](Install-Docker), [Chrome](Install-Chrome), [CORS](CORS#chrome-canary-%E3%82%92%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3%E4%BB%98%E3%81%8D%E3%81%A7%E8%B5%B7%E5%8B%95%E3%81%97%E7%AA%81%E7%A0%B4%E3%81%99%E3%82%8B) を参照してください。

## Deployment

TODO: write

