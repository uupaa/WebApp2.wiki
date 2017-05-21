このエントリでは、開発中に多用する npm run コマンドについて説明しています。

|                         |                              |
|-------------------------|------------------------------|
| `npm run build:image`   | webapp2-nginx をビルドします |
| `npm run remove:image`  | webapp2-nginx を削除します |
| `npm start`             | app コンテナを起動します |
| `npm stop`              | app コンテナを停止します |
| `npm restart`           | app コンテナを再起動します |
| `npm run cp`            | コンテナ側にファイルをコピーします |


## npm run build:image

`npm run build:image` は webapp2-nginx イメージをビルドします。

## npm run remove:image

`npm run remove:image` は webapp2-nginx イメージを削除します。

appコンテナが起動している場合は、`docker stop app; docker rm app` を行ってから `npm run remove:image` を実行してください。

## npm start

`npm start` は app コンテナを起動します。

## npm stop

`npm stop` は app コンテナを停止します。

## npm restart

`npm restart` は、app コンテナを再起動(npm stop; npm start)を行います。

## npm run cp

`npm run cp` コマンドは、コンテナ側にファイルをコピーします。
コンテンツを更新したら `npm run cp` を実行してください。

- import { ... } from "..." で読み込まれる js はブラウザにキャッシュされます。`npm run cp` 後にブラウザキャッシュもクリアしてください
- 開発中はブラウザのキャッシュをOFFにしておいてください
  - Chrome は DevTools の Network tab で [x] Disable cache をチェックするとキャッシュをクリアできます



