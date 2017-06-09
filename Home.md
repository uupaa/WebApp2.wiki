WebApp/2 は Docker, HTTP/2, ES6+ESModules を使いやすくパッケージ化し、開発者のための地図を添えた WebApplication の開発環境です。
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

import 仕様の欠落は、"開発環境の構築や更新に手間がかかりすぎ、コンテンツ作りに集中できない" という税金(**Tax**)として、
Web開発に関わるプログラマー全員の作業時間を削り続けています。

## ESModules実装までの流れ

ESModules は ES6 の仕様の一部で、部品化のためのSyntax( import / export )を標準化したものです。

ブラウザに ESModules の実装が入るまでの歴史をたどると、このような流れになります。

- 1998年頃からブラウザの利用者が増え、ブラウザ上でアプリケーションを実装する仕事が生まれました
- 2009年に Node.js と npm が生まれ「JavaScript で部品を作ろう」「様々な環境で動くようにしよう」という流れが発生しました
- ユーザベースの増加により変化が生まれました
  - JavaScript の使いづらさを解決しようと AltJS と呼ばれる類似言語が沢山生まれました
  - 部品を作りたいというニーズを満たすため AMD, CommonJS, UMD, Babel, Browserify, webpack といった発明や実装が多数行われ、これらを組み合わせることで動く物をビルドするという **ワークアラウンド** が流行しました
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

## Migration to WebApp/2

HTTP/2 と ESModule の準備が整った事で、WebApp/2 も実用可能な段階に突入しました。

しかし、 **これまでの開発(before)** と **ESModules を使ったこれからの開発(after)** の間には大きな隔たり(ジャンプ)があるため、それらをつなぐ **移行期間(migration)** も必要です。WebApp/2 では次のように定義しています。

|                      | before                                   | migration        | after                   |
|----------------------|------------------------------------------|------------------|-------------------------|
| Protocol             | HTTP, HTTPS                              | HTTPS, HTTP/2    | HTTP/2                  |
| Debug proxy          | Charles 3/4                              | Charles 4        | → |
| Browser              | Chrome, Safari,<br>Firefox, Edge, IE9/11 | Chrome, Safari,<br>Firefox, Edge, [~~IE11~~](rollup.js#migration) | Chrome, Safari,<br>Firefox, Edge |
| Transpiler           | Babel, Browserify                        | rollup.js + plugin | → |
| Bundler              | gulp, webpack,<br>Browserify             | rollup.js + plugin | → |
| CSS Transpiler       | Sass, PostCSS, etc...                    | →               | → |
| Code Syntax          | ES5, ES6, FlowType,<br>TypeScript        | →               | ES6<br>([混在も可能](rollup.js#migration)) |
| Module System        | CommonJS, AMD, UMD                       | ESModules,<br>CommonJS | ESModules |
| Linter               | ESLint, TSLint                           | →               | ESLint |

## Pros/Cons

WebApp/2 は HTTP/2 と ES6/ESModules を採用することで、開発者が抱えていた復数の問題を同時に解決します。

- ESModules は ECMAScript で標準化された仕様です。流行り廃りとは一定の距離をおけるようになります
- コンテナを使うことで、開発環境以外の場所での動作確認が簡略化されます。考えなければならない事を減らす事ができます
- とりあえず開発を始められます。パイプライン構築ツール( Transpiler, Bundler, Minifier, Compiler, SourceMap )の知識は後回しにできます
    - 必要な時期(開発中期〜後期)になったら [rollup.js](rollup.js) と、そのプラグインの使い方を学んでください
    - rollup.js の設定ファイルは WebApp/2 にも同梱されており[使用例](rollup.js)もあります
    - rollup.js を使うと [ES6+ESModules で書かれたコードと ES5, ES6, TypeScript, ES6+FlowType なコードを混ぜて使用できます](rollup.js#migration)

これまでのような多数の部品で組まれた(異様に作り込まれた)パイプラインやビルド周りはあっという間に負債化します。作り込みを最小限に留める事で結果的にシステムは長持ちし、開発の立ち上がりも速くなります。

WebApp/2 にはまだ弱点もあり、クリアになっていない点もあります。
パフォーマンスを詳細に測定してみると、従来の transpile + bundler による事前結合を採用したほうが良い結果となる事もあると思います。

ですが、このように状況を織り込んだ上で、レガシーブラウザを切り捨てられる新規の開発案件がありましたら、
ぜひ HTTP/2, ESModules, Docker に実際に触れ、その使い方を学んでみてください。

## さぁ始めましょう

ここまで読み進める事ができた方や、使ってみたいと思われた方は [インストールと設定](Install-and-Setup) を行い、
WebApp/2 を下敷きとした [あなただけの最高のWebApp](Devlopment)の開発を開始してください。

ルートとなる js に import を1つ書くだけで、必要なモジュールが五月雨でロードされ実行される様を見ると、 **「今までの苦労は一体なんだったんだ…」** とため息が出てしまう事でしょう。


