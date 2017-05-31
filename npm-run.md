このエントリでは、WebApp/2 の開発で使用するイメージ(webapp2-nginx)と、イメージから作成するコンテナ(app)を操作する npm run コマンドについて説明します。

|  npm run                | function                     |
|-------------------------|------------------------------|
| `npm run create:server:certificate` | [自己署名証明書を作成](Self-signed-certificate)します |
| `npm run build:image`   | webapp2-nginx をビルドします |
| `npm run remove:image`  | webapp2-nginx を削除します |
| `npm start`             | app コンテナを起動します |
| `npm stop`              | app コンテナを停止します |
| `npm restart`           | app コンテナを再起動します |
| `npm run bundle`        | app/bundle.js を作成します |
| `npm run watch`         | app/lib 以下を監視し app/bundle.js の再作成を行います |
| `npm run unwatch`       | app/lib 以下の監視を止めます |
| `npm run zip`           | 開発環境一式を zip に固めます。<br>node_modules/* は除外されます |
| `npm run eslint`        | ESLint で app/lib 以下のチェックを行います |


## npm run build:image

`npm run build:image` は webapp2-nginx イメージをビルドします。

## npm run remove:image

`npm run remove:image` は webapp2-nginx イメージを削除します。

app コンテナが起動している場合は、`docker stop app; docker rm app` を行ってから `npm run remove:image` を実行してください。

## npm start

`npm start` は webapp2-nginx イメージから app コンテナを作成し、app コンテナを起動します。

## npm stop

`npm stop` は app コンテナの停止と削除を行います。

## npm restart

`npm restart` は app コンテナの再起動(停止→削除→生成→起動)を行います。




