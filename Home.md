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

ブラウザに ESModules(import / export)の実装が入るまでの歴史をたどると、このような流れになります。

- 1998年頃からブラウザの利用者が増え、ブラウザ上でアプリケーションを実装する仕事が生まれました
- 2009年にNode.jsとnpmが生まれた事で「JavaScriptで部品を作ろう」「様々な環境で動くようにしよう」という流れが発生しました
- JavaScriptのユーザベースは大きく成長しましたが、言語の成長は停滞していたため、言語の使いづらさを解決しようとAltJSと呼ばれるJavaScriptに類似する言語が復数生まれました。
  - AltJSの一つTypeScriptは型の強化を中心に据えた言語で人気を集めていますが、import/exportについては解決が先送りされていました
- 部品を作りたいというニーズを満たすため AMD, CommonJS, UMD といった発明や実装がなされ「あれが良い」「いやこっちが良い」という論争が繰り返し行われました

2011年頃に[ES6(Harmony)の策定がスタート](https://brendaneich.com/2011/01/harmony-of-my-dreams/)し ESModulesの仕様も策定が開始しました。
そしていよいよ2017/05に Chrome, Safari, Firefox, Edge に実装が入り、試験的に利用可能な状況になりました。

## これからのWebフロントエンド開発手法

2017/05 から状況は一変し、HTTP/2 と ESModules を活用する環境が整っていきます。

- HTTP/HTTPS ではなく、HTTP/2 になります
- [主要なブラウザ](Keywords#browsers) で ES6 が動作します
- [主要なブラウザ](Keywords#browsers) で ESModules が試験的に動作します

これからの開発に必要なのは、コードを一つにまとめたり ES5 に変換する手法ではなく、 Docker, HTTP/2, import, export の使い方を学ぶことです。そして後述する WebApp2 を使う事です。

> もちろんパフォーマンスを測定した結果、 従来の手法(bundler, transpile)を採用したほうが良い結果となる場合もあると思いますが、それはあくまで実際の環境で測定してからになります


## WebApp2

WebApp2 は Container(Docker) + HTTP/2 + ESModules で構成された WebApplication の略称です。
WebApp2 を採用することでWebフロントエンドのプログラミングは劇的にシンプルになります。

WebApp2 は開発現場が抱えていた復数の問題を同時に解決します。

- ECMAScriptで標準化された仕様なため流行り廃りがありません
- コンテナを使う事で個人の開発環境に依存せず開発できます。他の人に環境を渡す事もできます
- 開発中は transpile, bundle は不要です
  - 個人の趣向やこだわりを持ち込まずに開発できます
  - 異様に作り込まれたツールチェーンはあっという間に負債化します。WebApp2にはその心配がありません

「今までの苦労はなんだったんだ…」とため息が出てしまう事でしょう。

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

なお、[IE 対応が必須とされる案件で WebApp2 を使うのはおすすめできません](Keywords#ie-11)、用法用量を守って導入してください。

