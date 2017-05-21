このエントリでは、WebApp/2 の開発で使用するイメージ(webapp2-nginx)と、イメージから作成するコンテナ(app)を操作する npm run コマンドについて説明します。

|  npm run                | function                     |
|-------------------------|------------------------------|
| `npm run build:image`   | webapp2-nginx をビルドします |
| `npm run remove:image`  | webapp2-nginx を削除します |
| `npm run start:app`     | app コンテナを起動します |
| `npm run stop:app`      | app コンテナを停止します |
| `npm run restart:app`   | app コンテナを再起動します |
| `npm run cp:app`        | app コンテナにファイルをコピーします |


## npm run build:image

`npm run build:image` は webapp2-nginx イメージをビルドします。

## npm run remove:image

`npm run remove:image` は webapp2-nginx イメージを削除します。

appコンテナが起動している場合は、`docker stop app; docker rm app` を行ってから `npm run remove:image` を実行してください。

## npm run start:app

`npm run start:app` は app コンテナを起動します。

## npm run stop:app

`npm run stop:app` は app コンテナを停止します。

## npm run restart:app

`npm run restart:app` は、app コンテナを再起動(npm run stop:app; npm run start:app)を行います。

## npm run cp:app

`npm run cp:app` コマンドは、WebApp2/app 以下のファイルを app コンテナ側にコピーします。
コンテンツを更新したら `npm run cp:app` を実行してください。

- import { ... } from "..." で読み込まれる js はブラウザにキャッシュされます。`npm run cp:app` 後にブラウザキャッシュもクリアしてください
- 開発中はブラウザのキャッシュをOFFにしておいてください
  - Chrome は DevTools の Network tab で [x] Disable cache をチェックするとキャッシュをクリアできます



