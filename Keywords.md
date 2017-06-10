## WebApp/2

WebApp/2 は Docker, HTTP/2, ESModules を使いやすくパッケージ化した WebApplication の開発環境です。

最新の主要なブラウザで WebApp/2 ベースの WebApp を利用できます。

| Browser               | WebApp/2 | ESModules | HTTP/2 |
|-----------------------|----------|-----------|--------|
| Chrome                | :o:      | 60+ (exp) | :o:    |
| Chrome for Android    | :o:      | 60+ (exp) | :o:    |
| Mac Safari            | :o:      | 10.1+     | 9+     |
| Mobile Safari         | :o:      | 10.3+     | 9+     |
| Firefox               | :o:      | 54+ (exp) | 34+    |
| Edge                  | :o:      | 15+ (exp) | :o:    |
| IE 11 (windows 10)    | :x:      | :x:       | :o:    |
| IE 11 (windows 7/8.1) | :x:      | :x:       | :x:    |
| IE 8/9/10             | :x:      | :x:       | :x:    |

## Docker

[Docker](https://www.docker.com/) はコンテナと呼ばれるVMに似た軽量な仮想化環境です。
ポータビリティに優れており、既存の開発環境を汚染せずに開発が行えます。

Docker コンテナは Docker イメージを元に生成します。 

> DockerImage を class とすると、 DockerContainer は instance に相当します。

Docker イメージは [DockerHub](https://hub.docker.com/) で公開されている Dockerfile をベースに、各自がカスタマイズを施し作成することができます。 

## HTTP/2

新しいHTTPの仕様です。

- ヘッダが圧縮され、Cookieなどの余計なデータの送信が減ります
- 接続を維持したまま連続でデータを送受信できます

といった特徴があります。

以下のブラウザで HTTP/2 を利用できます。

| Browser            | HTTP/2 |
|--------------------|--------|
| Chrome             | :o:    |
| Chrome for Android | :o:    |
| Mac Safari 9+      | :o:    |
| Mobile Safari 9+   | :o:    |
| Firefox 34+        | :o:    |
| Edge               | :o:    |
| IE 11 (windows 10) | :o:    |
| IE 11 (windows 7/8.1) | :x: |
| IE 8/9/10          | :x:    |

## ESModules

ESModules([import](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/import) / [export](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/export)) は、ES6 で追加された仕様です。

import と export キーワードを使い、他の言語のようにプログラミングが可能になります。

[各ブラウザの実装状況](https://jakearchibald.com/2017/es-modules-in-browsers/)は以下のようになります。

| Browser            | Version | type="module" | nomodule | Shipped | Current State |
|--------------------|---------|---------------|----------|---------|---------------|
| Chrome             | 60      | :o:           | :o:      | 2017/05 | experimental  |
| Chrome for Android | 60      | :o:           | :o:      | 2017/05 | experimental  |
| Mac Safari         | 10.1    | :o:           | :x:      | 2017/03 | Stable        |
| Mobile Safari      | 10.3    | :o:           | :x:      | 2017/03 | Stable        |
| Firefox            | 55      | :o:           | :o:      | 2017/06 | experimental  |
| Edge               | 16?     | :o:           | :o:      | 2017/0? | experimental  |

## transpile

ES6 を古いブラウザでも動作するように ES5 に変換する仕組みです。
ESModules と HTTP/2 を利用できる環境では基本的に不要になります。 IE 11 を相手にする場合は必要になります。

## bundle

復数のjsを一つのファイルに結合する仕組みです。
ESModules と HTTP/2 を利用できる環境では基本的に不要ですが、パフォーマンス・チューニングが必要となった場合に使用することもあります。

有名な bundler には、gulp や Webpack があります。

Webpack は js 以外にも css, png といったアセットを Base64 化して js と一緒に埋め込む事ができます。

## TypeScript

JavaScript に不足している言語機能をモリモリにトッピングした AltJS の一つです。型やジェネリクスのサポートが追加されています。

## runtime

いわゆるアプリケーションを動作させる環境の事です。.NETランタイムや、VB6ランタイムなどが有名です。
IE11は開発終了によりランタイムになりました。

## IE 11

IE 11 のシェアは PC で 6%, PC+モバイルで 3% です([2017/05](http://gs.statcounter.com/browser-version-partially-combined-market-share#monthly-201604-201704))。この値は企業内からの利用が主で、今後も減少し続けます。
また、IE の開発は2015年で正式に終了し、IE はブラウザからランタイム(企業内アプリケーションを実行するための環境)に格下げになりました。

WebApp/2 は IE 11 では利用できません。


