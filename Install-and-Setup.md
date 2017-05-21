このエントリでは、WebApp/2 を使用するための環境設定について説明します。

まずは、[Nginx](Install-Nginx), [Docker](Install-Docker), [Node.js](Install-Node.js) をインストールしてください。

次に、WebApp/2 環境を構築します。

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

