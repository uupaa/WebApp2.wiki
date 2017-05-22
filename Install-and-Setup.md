このエントリでは、WebApp/2 を使用するための環境設定について説明します。

WebApp/2 は mac をホストOSとして想定しています。他の OS をホストOSとして開発する場合は適時読み替えを行ってください。

1. Docker, Node.js, ESLint, Chrome Canary をインストールします。以下のリンクからインストールと設定を行ってください
    - [Docker](Install-Docker)
    - [Node.js](Install-Node.js)
    - [ESLint](Install-ESLint) 
    - [Chrome Canary 60 + chrome://flags](Install-Chrome)
    - [Nginx](Install-Nginx) - 省略可能です。ホストOS(mac)で開発を行う場合にインストールしてください

2. 次に WebApp/2 環境を構築します。

    ```sh
    git clone https://github.com/uupaa/WebApp2.git
    ```

    clone 直後は、このようなディレクトリ構成になります。

    ```
    tree WebApp2

      ▾ WebApp2/
        ▾ app/                 # /usr/share/nginx/html/app としてコンテナ側から参照されるディレクトリです
          ▸ assets/            # CSS/jpeg/png/mp4 など、静的なファイルを格納する場所です
          ▾ lib/               # ESModules で書かれたコードを格納する場所です
            ▸ modules/         # 内製した Module を格納する場所です
            ▸ vendor/          # 外部の Module を格納する場所です
              App.js           # WebApp/2 の Bootstrap ファイルです
              AppGlobal.js     # WebApp/2 全体から利用する変数と設定を管理するモジュールです
            bundle.js          # ESModules を利用できないブラウザ用に事前結合したファイルです
            index.html         # アプリケーションのエントリポイントです
        ▾ conf/                # webapp2-nginx image 用の設定ファイルを設置する場所です
            webapp2-nginx.conf # webapp2-nginx 用の nginx.conf です
          Dockerfile           # webapp2-nginx 用の Dockerfile です
          LICENSE
          package.json
          README.md
    ```

3. `cd WebApp2` で WebApp2 ディレクトリに移動し、`npm run create:server:certificate` でサーバの[自己署名証明書](Self-signed-certificate)を作成/更新します。以下のコマンドが展開され実行されます。作成したファイルは conf/ ディレクトリに格納されます

    ```sh
    openssl genrsa -out webapp2-server.key 2048
    openssl req -new -key webapp2-server.key -out webapp2-server.csr -subj "/C=JP/ST=Tokyo/L=Tokyo/CN=localhost"
    openssl x509 -in webapp2-server.csr -days 3650 -req -signkey webapp2-server.key > webapp2-server.crt
    ```

4. WebApp2 ディレクトリで Docker Image を作成します。以下のリンクからイメージの作成を行ってください
    - [webapp2-nginx](webapp2-nginx#create-image)

5. 必要に応じて conf/webapp2-nginx.conf を編集します。この手順は省略可能です。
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

6. `npm start` で webapp2-nginx イメージを元にコンテナ(**app**)が生成され起動します。以下のコマンドが展開され実行されます

    ```sh
    docker run --name app -d -p 80:80 -p 443:443 \
               -v $(pwd)/app:/usr/share/nginx/html/app:ro webapp2-nginx
    ```

Chrome を起動し、 https://localhost/app/ にアクセスしてみてください。

警告画面が表示された場合は [自己署名証明書使用時にブラウザに警告が表示される問題について](Self-signed-certificate#problem)を参照してください。
