WebApp/2 では [rollup.js](https://rollupjs.org/) を使って、事前結合コード(app/bundler.js)を生成します。

## Install

`npm i` コマンドを実行すると自動的にインストールされます。

`npm i` でインストールされる rollup.js と rollup.js の[プラグイン](https://github.com/rollup/rollup/wiki/Plugins) は以下のようになっています(バージョン番号は実際の環境と違っている可能性があります)

```json
  "devDependencies": {
    "eslint": "^3.19.0",
    "rollup": "^0.41.6",
    "rollup-watch": "^3.2.2",
    "rollup-plugin-buble": "^0.15.0",
    "rollup-plugin-cleanup": "^1.0.0",
    "rollup-plugin-commonjs": "^8.0.2",
    "rollup-plugin-eslint": "^3.0.0",
    "rollup-plugin-license": "^0.4.0",
    "rollup-plugin-node-resolve": "^3.0.0"
  }
```

その他の[プラグイン](https://github.com/rollup/rollup/wiki/Plugins) が必要な場合は、 `npm i -D rollup-plugin-プラグイン名` で個別にインストールしてください。

```sh
npm i -D rollup-plugin-typescript2    # TypeScript 用のプラグインをインストールします
npm i -D rollup-plugin-flow           # Flow type 用のプラグインをインストールします
```

独自にプラグインをインストールした場合は、後述する `.rollup.es6` や `.rollup.es5` ファイルにも設定を追加してください。

## Configuration file

WebApp/2 には 2つの設定ファイル( `.rollup.es6`, `.rollup.es5` )が同梱されています。

### ES6 bundle setting

ES6 が動作する環境向けに bundle する場合は、以下のように設定してください。

```js
import path from "path";
import resolve from "rollup-plugin-node-resolve"; // resolve node_modules/index.js to ES6
import commonjs from "rollup-plugin-commonjs";    // convert CommonJS -> ES6
//import buble from "rollup-plugin-buble";          // convert ES6 -> ES5
import eslint from "rollup-plugin-eslint";        // ESLint
import cleanup from "rollup-plugin-cleanup";      // clear comments and empty lines
import license from "rollup-plugin-license";      // add License header

// --- ES5/ES6/CommonJS/ESModules -> ES6 bundle ---
export default {
  format: "es",
  entry: "app/lib/AppMain.js",
  dest: "app/bundle.js",
  plugins: [
    resolve({ jsnext: true }),
    commonjs(),
  //buble(), // ES6 -> ES5
    eslint({ configFile: path.resolve("./.eslintrc") }),
    cleanup(),
    license({
      banner: "Copyright 2017 @uupaa",
      //thirdParty: {
      //  output: path.join(__dirname, "dependencies.txt"),
      //  includePrivate: true, // Default is false.
      //},
    }),
  ],
  intro: "",
  outro: "",
  banner: "if (typeof WebApp2 === \"undefined\") { // avoid duplicate running",
  footer: "}",
}
```

上記の設定で生成されるコードは ES6 ベースになります。import と export は含まれていません。

### ES5 bundle setting

ES6 が動作しない環境向けに bundle する場合は、以下のように設定してください。

```js
import path from "path";
import resolve from "rollup-plugin-node-resolve"; // resolve node_modules/index.js to ES6
import commonjs from "rollup-plugin-commonjs";    // convert CommonJS -> ES6
import buble from "rollup-plugin-buble";          // convert ES6 -> ES5
import eslint from "rollup-plugin-eslint";        // ESLint
import cleanup from "rollup-plugin-cleanup";      // clear comments and empty lines
import license from "rollup-plugin-license";      // add License header

// --- ES5/ES6/CommonJS/ESModules -> ES5 bundle ---
export default {
  format: "iife", // wrap (function(){ code })();
  entry: "app/lib/AppMain.js",
  dest: "app/bundle.js",
  plugins: [
    resolve({ jsnext: true }),
    commonjs(),
    buble(), // ES6 -> ES5
    eslint({ configFile: path.resolve("./.eslintrc.es5") }),
    cleanup(),
    license({
      banner: "Copyright 2017 @uupaa",
      //thirdParty: {
      //  output: path.join(__dirname, "dependencies.txt"),
      //  includePrivate: true, // Default is false.
      //},
    }),
  ],
  intro: "",
  outro: "",
  banner: "if (typeof WebApp2 === \"undefined\") { // avoid duplicate running",
  footer: "}",
}
```

上記の設定で生成されるコードは ES5 ベースになります。import と export は含まれていません。
`(function() { ... })();` でラップされます。

## app/index.html

app/index.html の初期状態は以下のようになっています。

```html
<!DOCTYPE html><head><title>WebApp/2</title>
</head><body>
  <h1>WebApp/2 it Works!</h1>
  <script type="module" src="./lib/AppMain.js"></script>
  <script defer nomodule src="./assets/modules/es6.polyfill.js"></script><!-- if you need IE11 support -->
  <script defer nomodule src="./bundle.js"></script><!-- if you need supporting ESModule unavailable browsers -->
</body>
</html>
```

このままでも動作しますが、以下の説明を元にチューニングを行ってください。

- ESModules が利用できない環境では AppMain.js は読み込まれますが実行はされません、その場合は AppMain.js の代わりに bundler.js が実行されます。
- ファイルの読み込みパフォーマンスを測定した結果、1つに結合したファイルを読み込んだほうが良いと判断した場合は AppMain.js を使わず、bundle.js のみを使うようにしてください
- IE 11 対応が必要な場合
  - es6.polyfill.js が必要です
  - [ES5 bundle setting](#es5-bundle-setting) で bundle.js を作成します
- IE 11 対応が不要な場合
  - es6.polyfill.js は不要です
  - [ES6 bundle setting](#es6-bundle-setting) で bundle.js を作成します


### Modern Browser

ES6+ESModules が利用できる最新のブラウザと、ES6 は利用できるが ESModules が利用できないブラウザの両方に対応する例です。

```html
<script type="module" src="./lib/AppMain.js"></script>
<script defer nomodule src="./bundle.js"></script>
```

### IE 11 support

ES6+ESModules が利用できる最新のブラウザと、IE 11 の両方に対応する例です。

```html
<script type="module" src="./lib/AppMain.js"></script>
<script defer nomodule src="./assets/modules/es6.polyfill.js">
<script defer nomodule src="./bundle.js"></script>
```

### use bundle.js only

読み込みパフォーマンスがボトルネックになっているため AppMain.js は使わず、bundle.js のみを使用する例です。

```html
<script defer src="./bundle.js"></script>
```

## Overview

rollup.js は、以下の特徴をもっています。

- ESModules(ES6) のコードをうまく扱う事を出発点に開発された bundler です
    > ES5 で書かれた Node.js のコードを Browser でも動作するように変換し結合する機能を出発点にしたのが Browserify で、  
    > 様々なフォーマット(CommonJS, AMD, UMD, ES5/ES6, CSS, image...)を変換し一つに結合する機能を出発点にしたのが webpackです  
- CommonJS, AMD, UMD 形式で書かれたコードを一旦 ESModules(ES6) 形式に変換する transpiler としての機能をもっています
- ESModules で書かれたコードを結合する bundler としての機能をもっています

つまり、 rollup.js を通すことで、 ESModules(ES6)で書かれたコードならそのまま結合できますし、
npm に存在する ESModules 以外の形式で書かれたコードも rollup.js で一旦 ES6 に変換することで、 ESModules を前提とした WebApp/2 のコードと結合することができます。

[Rollupがちょうどいい感じ](http://qiita.com/cognitom/items/e3ac0da00241f427dad6) が参考になるでしょう。

ESModules は始まったばかりなので、既存のコードと WebApp/2 用の ES6 native なコードを結合する何らかのマイグレーションパスが暫くの間は必要となると考えています。

## Migration

WebApp/2 はマイグレーションパスとして rollup.js を採用しています。
rollup.js を使用することで、以下の対応が可能になります。

- ES6+ESModules で書かれたコードと、ES5, ES6, TypeScript, ES6+FlowType なコードを混在させることも可能です
  - rollup.js を使い ES6+ESModules 形式に変換することで対応します
  - さらに ES5 形式に変換することもできますが、おそらくそれは WebApp/2 でやるべきではないでしょう

- npm で管理されている ESModules に対応していないモジュールを WebApp/2 でも利用できます
  - node_modules 以下に配置されている ES5/ES6 なコードを import { ... } from "モジュール名"; で呼び出す事が可能です(rollup-plugin-node-resolveプラグインの機能です)

- 後から IE11 のサポートを追加することも可能です
  - WebApp/2 の建前は「IE 11 は非対応」ですが、開発の終盤や、運用開始後に IE 11 への対応を要請される事もあるでしょう。そのような場合は [rollup.js で ES5 な app/bundle.js を作る](#es5-bundle-setting)事になります

    > CSS で利用できる機能が大幅に制限されたり、ブラウザが提供している API が足りないなどの問題も発生するでしょう。  
    > そして、IEサポートの強要は **パワハラ** です。 簡単に「やります」と約束してしまう前に、実際にどれぐらいのユーザが IE でアクセスしてきているか、ちゃんと **数字の裏付け** を取りましょう。 [StatCounter](http://gs.statcounter.com/) の数字を見せましょう。 IE 11 をサポートすることで発生するコードの分岐点やテスト工数を、[IEで利用できるJavaScript APIの一覧](https://kangax.github.io/compat-table/es6/)や[CSS, ブラウザAPIの一覧](https://caniuse.com/#compare=ie+11,edge+15) を元に調べましょう。たとえ技術的にそれが可能で、導入も簡単だからやるという判断をしてしまう前に、IEにリソースを割くことで、サービスやプロダクトの成長を長期的に鈍化させる事がないかを事前に良く考えましょう。懸念点がある場合は、きちんと事情を事実を交えて説明しましょう。

