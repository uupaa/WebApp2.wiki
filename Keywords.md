## WebApp/2

Container(Docker) + HTTP/2 + ESModules で構成される WebApp の略語です。

最新の主要なブラウザで WebApp/2 ベースの WebApp を利用できます。

| Browser               | WebApp/2 | ESModules | HTTP/2 |
|-----------------------|----------|-----------|--------|
| Chrome                | :ok:     | 60+ (exp) | :o:    |
| Chrome for Android    | :ok:     | 60+ (exp) | :o:    |
| Mac Safari            | :ok:     | 10.1+     | 9+     |
| Mobile Safari         | :ok:     | 10.3+     | 9+     |
| Firefox               | :ok:     | 54+ (exp) | 34+    |
| Edge                  | :ok:     | 15+ (exp) | :o:    |
| IE 11 (windows 10)    |          | :x:       | :o:    |
| IE 11 (windows 7/8.1) |          | :x:       | :x:    |

## Docker

[Docker](https://www.docker.com/) はコンテナと呼ばれるVMに似た軽量な仮想化環境です。
ポータビリティに優れており、既存の開発環境を汚染せずに開発が行えます。

Docker コンテナは Docker イメージを元に生成します。 イメージを class ならコンテナは instance です。

Docker イメージは [DockerHub](https://hub.docker.com/) で公開されている Dockerfile をベースに、各自がカスタマイズを施し作成することができます。 

## HTTP/2

新しいHTTPの仕様です。

- ヘッダが圧縮され、Cookieなどの余計なデータの送信が減ります
- 接続を維持したまま連続でデータを送受信できます

といった特徴があります。

以下のブラウザで HTTP/2 を利用できます。

| Browser | HTTP/2 |
|--------|-----|
| Chrome | :o: |
| Chrome for Android | :o: |
| Mac Safari 9+ | :o: |
| Mobile Safari 9+ | :o:  |
| Firefox 34+ | :o: |
| Edge | :o: |
| IE 11 (windows 10) | :o: |
| IE 11 (windows 7/8.1) | :x: |

## ESModules

ESModules([import](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/import) / [export](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/export)) は、ES6 で追加された仕様です。

import と export キーワードを使い、他の言語のようにプログラミングが可能になります。

[各ブラウザの実装状況](https://jakearchibald.com/2017/es-modules-in-browsers/)は以下のようになります。

| Browser | Version | Shipped   | State        |
|--------|----|-------|--------------|
| Chrome | 60 | 2017/05 | experimental |
| Chrome for Android | 60 | 2017/05 | experimental |
| Mac Safari | 10.1 | 2017/03 | Stable |
| Mobile Safari | 10.3 | 2017/03 | Stable  |
| Firefox | 54 | 2017/06 | experimental |
| Edge    | 15 |         | experimental |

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
また、IE 11 の開発は2015年で正式に終了し、IE はブラウザからランタイム(企業内アプリケーションを実行するための環境)に格下げになりました。

WebApp/2 は IE11 では利用できません。

Webフロントエンドの開発に直接携わらない方々は、IEに関する知識が更新されておらず「IE対応は当然でしょ?」という反応を示す事がありますが、
このような方々を相手に WebApp/2 を利用したい場合は、客観的な数字を根拠に説明と説得が必要となるでしょう。

## Browsers

Chrome, Safari, Firefox, Edge が現在の主要なブラウザです。 IE は既に主要なブラウザから外れています。

- Chromium は Chrome の元となる OSS のブラウザです
- Opera, Vivaldi は Chromium をベースにUI部分を構築した Chrome based browser です
- Android 4.4 以上の Android System WebView は Chromium based browser です。 Android 4.4 以下では WebKit をベースとした独自のブラウザが使用されていました
- Safari は WebKit を元に UI部分を構築した WebKit based browser です
- iOS で利用できるブラウザは Safari または、UIWebKit, WKWebKit をベースとしたブラウザに限定されています。iOS Chrome も WKWebKit をベースにUI部分を構築したブラウザです
- IE 6/7/8/9/10 の開発とサポートは既に終了しています
- IE 11 は Windows 7/8.1/10 で利用できますが既に開発は終了しています。 IE 11 に搭載されている機能は 2012年相当の水準しかありません
- IE 11 は Windows 7/8.1 のデフォルトブラウザです。Windows 10 では Edge がデフォルトブラウザです


