このエントリでは、WebApp/2 をベースにした独自の WebApp 開発を進める手順を説明します。

> [必要なソフトウェアのインストールと設定](Install-and-Setup) がまだの方は、先にそちらを行ってください。  
> ここから先は環境構築が完了しているものとして話を進めます。

あなた独自の WebApp の開発を進めるために、まずは環境を整えましょう。
以下のディレクトリとファイルの内容を確認し、削除または更新を行ってください。

```
   ▾ WebApp2/
      ▸ .git/                   -> git clone や git init で作成されるファイルです
                                   このディレクトリをまるごと削除し、
                                   あなたが作成する WebApp の .git で置き換えます
      ▾ app/
        ▸ assets/               -> ここに静的なアセットを追加していきます
        ▾ lib/
          ▾ modules/            -> ここにWebAppで利用するモジュールを追加していきます
              UserAgent.js
              WebGLDetector.js
          ▾ vendor/             -> ここにWebAppで利用する外部モジュールを追加していきます
            App.js              -> 必要に応じて変更します
            AppGlobal.js
          index.html            -> 必要に応じて変更します
      ▾ conf/
          webapp2-nginx.conf
          webapp2-server.crt
          webapp2-server.csr
          webapp2-server.key
        .eslintignore           -> 必要に応じて変更します
        .eslintrc               -> 必要に応じて変更します
        .gitignore              -> 必要に応じて変更します
        .npmignore              -> 必要に応じて変更します
        Dockerfile              -> 必要に応じて変更します
        LICENSE                 -> 必要に応じて変更します
        package.json            -> 必要に応じて変更します
        README.md               -> 必要に応じて変更します
```

必要な処置が終わりましたら、WebApp の肉付け(開発)を進めてください。

## ホストOSを使った開発

開発初期段階ではコンテナを使って実装を進めるよりも、ホストOS(mac)上で開発を進めたほうが効率が良いでしょう。

例えば以下のようにします。

- nginx.conf の設定
    - `/usr/local/etc/nginx/nginx.conf` を [mac nginx.conf](nginx.conf#mac) を参考に設定し、 webapp2-nginx.conf とほぼ同じ構成になるようにします
    - 設定が終わったら `sudo nginx -t` でテストし問題が無いことを確認します
- `sudo nginx` で nginx を 80/443 ポートで起動し開発を進めます
- `sudo nginx -s stop` で nginx を停止できます

ある程度実装が固まってきたら、 [webapp2-nginx](webapp2-nginx) イメージを使ってコンテナを作成し、コンテナ側でも動作を確認します。

## コンテナを使った開発

コンテナでの開発は、以下のコマンドを多用することになると思います。

- [npm run start:app](npm-run#npm-run-startapp) でコンテナ起動
- [npm run stop:app](npm-run#npm-run-stopapp) でコンテナ停止
- [npm run cp:app](npm-run#npm-run-cpapp) でコンテナ側にファイルをコピー

`npm run` で利用可能な [npm run](npm-run) コマンドが表示されます。ぜひ活用なさってください。



