WebApp/2 は Docker, HTTP/2, ESModules を使いやすくパッケージ化した WebApplication の開発環境です。
WebApp/2 を採用することでWebフロントエンドのプログラミングは劇的にシンプルになります。

WebApp/2 の目標は **標準化** と **省力化** にあります。

- **標準化**
  - 標準技術を使用することで流行り廃りや個人の趣向が入る余地を減らしたい。余計な心配を減らしたい。
- **省力化**
  - 誰がやっても同じ結果になる環境構築のような定形作業を減らし、よりコアな開発に専念するための時間を作りたい。

## これまでのWebフロントエンド開発手法

JavaScript には、部品を import するという重要な仕様が欠落していました。

このせいで、JavaScirpt コードを一つに纏めたり、
ES5 しか動作しないブラウザに合わせてコードを変換する作業はプログラマー側の責務となっており、
多くのツールを組み合わせてパイプラインを構築する必要がありました。

import 仕様の欠落は **「本来はコンテンツを創る作業に集中すべきなのに、
開発環境の構築や更新に追われて集中できない」** という重税(Tax)として、
Web開発に関わるプログラマー全員の作業時間を削り続けています。

## ESModules実装までの流れ

ESModules は ES6 の仕様の一部で、部品化のためのSyntax( import / export )を標準化したものです。

ブラウザに ESModules の実装が入るまでの歴史をたどると、このような流れになります。

- 1998年頃からブラウザの利用者が増え、ブラウザ上でアプリケーションを実装する仕事が生まれました
- 2009年に Node.js と npm が生まれ「JavaScript で部品を作ろう」「様々な環境で動くようにしよう」という流れが発生しました
- ユーザベースの増加により変化が生まれました
  - JavaScript の使いづらさを解決しようと AltJS と呼ばれる類似言語が沢山生まれました
  - 部品を作りたいというニーズを満たすため AMD, CommonJS, UMD, Babel, Browserify, webpack といった発明や実装が多数行われ、これらを組み合わせることで、動く物をなんとかビルドするという **ワークアラウンド** が流行しました
  - これらの変化をうけ **「あれが良い」「いやこっちが良い」「この組み合わせでは動かない」「どれを使えばいいのか」「変化が速くて追いつけない」「WebFrontEndはなぜこんなに面倒なのか」** という声が増加します
- 2011年に[ES6(Harmony)の策定がスタート](https://brendaneich.com/2011/01/harmony-of-my-dreams/)しました
- 2017/05 になると、[主要なブラウザで ESModules が動作する](https://jakearchibald.com/2017/es-modules-in-browsers/)状態になりました

ESModules はこれまでの問題を抜本的に解決する標準化された仕様です。
これまでのようなワークアラウンドに頼る必要も無くなって行くでしょう。

## HTTPS と HTTP/2 化の流れ

2014年頃から「**これからは HTTP は使わず HTTPS を使いましょう**」という流れが発生します。

- HTTPS を使うために必要となる無料のサーバSSL証明書を発行する [Let's encrypt](https://letsencrypt.org/) が 2016年に運用を開始しました
- [GeoLocation](https://developers.google.com/web/updates/2016/04/geolocation-on-secure-contexts-only), [WebRTC](https://developers.google.com/web/updates/2015/10/chrome-47-webrtc) や [ServiceWorker](https://developer.mozilla.org/ja/docs/Web/API/ServiceWorker_API/Using_Service_Workers) といった先進的な JavaScript API は HTTPS のみで動作するように制限が加えられています。また、**今後実装されるパワフルな API は基本的に HTTP では動作させない方針**との発表があります
- [今後「HTTPサイトは安全ではないと明示する」という発表](https://www.chromium.org/Home/chromium-security/marking-http-as-non-secure)がChromeセキュリティチームからありました。
  - [Chrome 62 から HTTP ページにフォームがあると警告を出す](http://www.itmedia.co.jp/news/articles/1704/28/news069.html) ようになります
- 2015年になると Chrome, Safari 9+, Firefox, Edge といった[主要な全てのブラウザで HTTP/2 が動作する](https://caniuse.com/#feat=http2)ようになります

HTTPS の利用はほぼ義務化されています。そして HTTP/2 も現場で活用できる段階に突入しています。

## WebApp/2

HTTP/2 と ESModule の準備が整った事で、WebApp/2 も実用可能な段階に突入しました。

WebApp/2 は開発者が抱えていた復数の問題を同時に解決します。

- ESModules は ECMAScript で標準化された仕様です。流行り廃りとは一定の距離をおけるようになります
- コンテナを使うことで、開発環境以外の場所での動作確認が簡略化されます。考えなければならない事を減らす事ができます
- 開発中は transpiler, bundler, minify, sourceMap は不要です(npm で管理されているモジュールを使う場合は rollup.js が必要になります)

以下は、これまでの開発と、WebApp/2 を使った開発の違いを要約したものです。

|                      | これまでの開発                           | WebApp/2 を使った開発   |
|----------------------|------------------------------------------|-------------------------|
| Protocol             | HTTP, HTTPS                              | HTTPS, HTTP/2           |
| Debug proxy          | Charles 3/4                              | Charles 4 (HTTP/2対応)  |
| Browser              | Chrome, Safari,<br>Firefox, Edge, IE9/11 | Chrome, Safari,<br>Firefox, Edge, ~~IE11~~ _(#3)_ |
| Transpiler           | Babel, Browserify                        | 不要 _(#1)_  |
| Bundler              | gulp, webpack,<br>Browserify             | 不要 _(#1)_ |
| CSS Transpiler       | Sass, PostCSS など                       | そのまま利用可能        |
| Programming<br>Language | ES5, ES6, ES6 + flow,<br>TypeScript      | ES6 + ESModules _(#2)_  |
| Linter               | ESLint, TSLint                           | ESLint                  |

> _#1_: ES6+ESModules 形式で書かれていないコードや、 node_modules 以下にインストールされる npm モジュールを WebApp から読み込む場合は
 rollup.js の助けが必要です。   
> _#2_: ES5, ES6 + flow, TypeScript 形式のコードも rollup.js を経由すると併用可能です。  
> _#3_: rollup.js があれば、後から IE11 のサポートを追加することも可能です。ですが、その道はできるだけ避けるべきです

WebApp/2 は旧来の手法から大きくジャンプしてしまうため、整っていない部分や弱点もあります

- IE 対応が必須とされる案件では WebApp/2 は利用できません  
  (開発の初期段階からIE11対応はしない前提で話を進める必要があります)
- TypeScript や ES6 + Flow といった環境との親和性もまだ考えられていません
- npm との親和性もまだまだです(npm モジュール側が ES6+ESModules に対応する必要があります)。過渡期の間は [rollup.js](rollup.js) をマイグレーションのためのツールとして使い、なんとかしのぐ必要があります

また、パフォーマンスを測定した結果、従来の手法(bundler, transpile)を採用したほうが良い結果となる事もあると思います。

このように弱点やクリアになっていない点もありますが、レガシーブラウザを切り捨てられる新規の開発案件がありましたら、ぜひ採用してみてください。

これまでのような多数の部品で組まれた(異様に作り込まれた)ビルド周りはあっという間に負債化します。作り込みを最小限に留める事で結果的にシステムは長持ちします。そして開発の立ち上がりは従来よりもずっと速くなります。

ルートとなる js に import を1つ書くだけで、必要なモジュールが五月雨でロードされ実行される様を見ると、 **「今までの苦労は一体なんだったんだ…」** とため息が出てしまう事でしょう。

## さぁ始めましょう

ここまで読み進める事ができた方や、使ってみたいと思われた方は [インストールと設定](Install-and-Setup) を行い、
WebApp/2 を下敷きとした [あなただけの最高のWebApp](Devlopment)の開発を開始してください。

HTTP/2, ESModules, Docker に実際に触れ、その使い方を学んでください。
