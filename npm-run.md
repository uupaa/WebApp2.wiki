このエントリでは、WebApp/2 の開発で使用するイメージ(webapp2-nginx)と、イメージから作成するコンテナ(app)を操作する npm run コマンドについて説明します。

|  npm run                | function                     |
|-------------------------|------------------------------|
| `npm run build:image`   | webapp2-nginx をビルドします |
| `npm run remove:image`  | webapp2-nginx を削除します |
| `npm run start`         | app コンテナを起動します |
| `npm run stop`          | app コンテナを停止します |
| `npm run restart`       | app コンテナを再起動します |


## npm run build:image

`npm run build:image` は webapp2-nginx イメージをビルドします。

## npm run remove:image

`npm run remove:image` は webapp2-nginx イメージを削除します。

appコンテナが起動している場合は、`docker stop app; docker rm app` を行ってから `npm run remove:image` を実行してください。

## npm run start

`npm run start` は app コンテナを起動します。

## npm run stop

`npm run stop` は app コンテナを停止します。

## npm run restart

`npm run restart` は app コンテナを再起動します。




