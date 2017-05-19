このwikiでは、これまでのWebフロントエンドの開発手法と、私達が提案する新しい開発手法(WebApp2)について説明していきます。

## これまでのWebフロントエンド開発手法

JavaScript にはソースコードという概念はありましたが、
コンポーネントやモジュールといった部品化や、部品を import / export するという概念が欠落していました。

import / export が無いため、JavaScirpt コードを一つにまとめたり、
ES5 しか動作しないブラウザに合わせてコードを変換する作業はプログラマー側の責務となっており、
多くのツールを組み合わせてパイプラインを構築する必要がありました。

また、この大きく欠落している言語仕様が、**「本来はコンテンツを創る作業に集中すべきなのに、
開発環境の更新に追われてそれができない。」** という、見えない重税(Tax)として、
Web開発に関わるプログラマー全員の作業時間を削り続ける事になります。

## ESModules実装までの流れ

ブラウザに ESModules([import](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/import) / [export](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/export))の実装が入るまでの歴史をたどると、このような流れになります。

- 1998年頃からブラウザの利用者が増え、ブラウザ上でアプリケーションを実装する仕事が生まれました
- 2009年にNode.jsとnpmが生まれた事で「JavaScriptで部品を作ろう」「様々な環境で動くようにしよう」という流れが発生しました
- JavaScriptのユーザベースは大きく成長しましたが、言語の成長は停滞していたため、言語の使いづらさを解決しようとAltJSと呼ばれるJavaScriptに類似する言語が復数生まれました。
  - AltJSの一つTypeScriptは型の強化を中心に据えた言語で人気を集めていますが、import/exportについては解決が先送りされていました
- 部品を作りたいというニーズを満たすため AMD, CommonJS, UMD といった発明や実装がなされ「あれが良い」「いやこっちが良い」という論争が繰り返し行われました

2011年頃に[ES6(Harmony)の策定がスタート](https://brendaneich.com/2011/01/harmony-of-my-dreams/)し ESModulesの仕様も策定が開始しました。
そしていよいよ2017/05に Chrome, Safari, Firefox, Edge に実装が入り、試験的利用可能な状況になりました。

## これからのWebフロントエンド開発手法

2014年頃から、 **これからは HTTP を使わず HTTPS を使いましょう** という流れが発生します。

- HTTPS を使うために必要となる無料のサーバSSL証明書を発行する [Let's encrypt](https://letsencrypt.org/) が 2016/4 に運用を開始しました
- [GeoLocation](https://developers.google.com/web/updates/2016/04/geolocation-on-secure-contexts-only), [WebRTC](https://developers.google.com/web/updates/2015/10/chrome-47-webrtc) や [ServiceWorker](https://developer.mozilla.org/ja/docs/Web/API/ServiceWorker_API/Using_Service_Workers) といった先進的な JavaScript API は HTTPS のみで動作するように制限が加えられています。また、**今後実装されるパワフルな API は基本的に HTTP では動作させない方針**との発表があります
- [今後「HTTPサイトは安全ではないと明示する」という発表](https://www.chromium.org/Home/chromium-security/marking-http-as-non-secure)がChromeセキュリティチームからありました

また、2017/05 頃から HTTP/2 と ESModules を活用する環境が整っていきます。
- Chrome, Firefox 34+, Edge, Safari 9+ で HTTP/2 が利用できます
- [主要なブラウザ](Keywords#browsers) で [ES6 が利用できます](https://kangax.github.io/compat-table/es6/)
- [主要なブラウザ](Keywords#browsers) で [ESModules が試験的に利用できます](https://jakearchibald.com/2017/es-modules-in-browsers/)

これからの開発に必要なのは、コードを一つにまとめたり ES5 に変換する手法ではなく、 Container(Docker), HTTP/2, import, export の使い方を学ぶことです。

> もちろんパフォーマンスを測定した結果、 従来の手法(bundler, transpile)を採用したほうが良い結果となる場合もあると思いますが、それはあくまで実際の環境で測定してからになります


## WebApp2

WebApp2 は Container(Docker) + HTTP/2 + ESModules で構成された WebApplication の略称です。
WebApp2 を採用することでWebフロントエンドのプログラミングは劇的にシンプルになります。

WebApp2 は開発現場が抱えていた復数の問題を同時に解決します。

- ESModules は ECMAScript で標準化された仕様です。これまでのような「これが最新のベスト・プラクティスだ!!」といった煽り文句や、流行り廃りとは一定の距離をおけるようになります
- コンテナを使う事で個人の開発環境に依存せず開発できます。他の人に環境をそのまま渡す事もできます
- 開発中は transpile, bundle は不要です
  - 個人の趣向やこだわりを持ち込まずに開発できます。チームビルドが簡単になります
  - 異様に作り込まれたコンパイルシステムやツールチェーンはあっという間に負債化します。必要最小限に留める事で結果的にシステムは長持ちします

WebApp2 を採用することで変化する点と変化しない点をまとめるとこのようになります。

|                 | 2017 までの開発手法  | WebApp2 を使った開発    |
|-----------------|----------------------|-------------------------|
| protocol        | HTTP/HTTPS           | HTTP/2                  |
| debug proxy     | Charles 3/4          | Charles 4 (HTTP/2対応)  |
| browser         | Chrome, Safari,<br>Firefox, Edge, IE9/11 | Chrome, Safari,<br>Firefox, Edge, ~~IE11~~ |
| bundler         | gulp, webpack        | 基本的に不要            |
| transpiler      | babel                | 基本的に不要            |
| css transpiler  | Sass, PostCSS など   | そのまま利用可能        |
| programming language | ES5, ES6, ES6 + flow, TypeScript | ES6, ES6 + flow, TypeScript |

弱点もあります、[IE 対応が必須とされる案件で WebApp2 を使うのはおすすめできません](Keywords#ie-11)、用法用量を守って導入してください。
このように弱点もありますが、レガシーブラウザを切り捨てられる、新規の開発案件がありましたら、ぜひ採用してみてください。

ESModules を使い、トップの js に import を1つ書くだけで、必要なモジュールが五月雨でロードされ実行される様を見ると、**「今までの苦労はなんだったんだ…」**とため息が出てしまう事でしょう。
