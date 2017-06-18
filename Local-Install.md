`npm run local:install` コマンドを使用すると、 ES6 Modules スタイルでビルドされた外部モジュールを WebApp から利用可能なローカルディレクトリにコピーし、 `import { foo } from "..."` で利用することが可能になります。

# build local installable module

`npm run local:install` を使うと簡単に外部のモジュールをローカルにインストールすることが出来ますが、
モジュールの提供と利用には、ちょっとした準備と手順が必要です。


## モジュールの提供

モジュールの提供は以下のようにします。

1. ES6 Modules スタイルでビルドしたファイルを用意します。
    - 提供する機能を1ファイル化し、ファイルの拡張子を `.es6.js` にします。推奨のファイル名は `bundle.es6.js` です
    - CommonJS の `module.exports + require` ではなく、ES6 の `export + import` で呼べるようにビルドします
    - ファイルの先頭部分にライセンス表記とバージョン番号を埋め込みます
2. package.json に `es6js` プロパティを追加し、bundle.es6.js のパスを明記します
    - 例: `{ "es6js": "./bundle.es6.js" }`
3. github に package.json と bundle.es6.js をコミットします


## モジュールの利用

モジュールの利用は以下のようにします。

1. `.install.local.js` のリストにモジュールを追加し、`npm run local:install` を実行します

    ```js
    require("webapp2-node-tools").module.copy([

      { from: "https://github.com/owner/repo", to: "./app/assets/modules/foo.es6.js" },

    ]);
    ```

2. `import { foo } from "./app/assets/modules/foo.es6.js"` で呼び出して使用します


# .local.install.js

`.local.install.js` は `npm run local:install` から間接的に実行される JavaScript ファイルです。

`.local.install.js` にコピー元のパス( **from** )とコピー先のパス( **to** )のリストを追加していくことで、外部モジュールを WebApp から利用可能になります。

```js
require("webapp2-node-tools").module.copy([

  { from: "https://github.com/owner/repo", to: "./app/assets/modules/foo.es6.js" },

]);
```

# from

from にはコピー元のファイルパスや、ファイルパスが書かれた package.json のパスを指定します。

- GitHub リポジトリURL または package.json の URL を指定できます
    - URL は一部省略可能です。以下は同じ結果になります
    - `{ from: "https://github.com/owner/repo/blob/master/package.json" }`
    - `{ from: "https://github.com/owner/repo/blob/master" }`
    - `{ from: "https://github.com/owner/repo" }`

- GitHub のファイル URL を直接指定できます
    - `{ from: "https://github.com/owner/repo/blob/master/bundle.es6.js" }`

- ローカルのファイルパスを指定できます
    - パスは一部省略可能です。以下は同じ結果になります
    - `{ from: "~/dir/module-foo/package.json" }`
    - `{ from: "~/dir/module-foo" }`
    - `{ from: "~/dir/module-foo/bundle.es6.js" }`

package.json と解釈できる場合は、package.json の es6js プロパティをコピー元のファイルパスとして参照します。

# to

to にはコピー先のファイルパスを指定します。

`{ to: "./app/assets/modules/foo.es6.js" }`


# Appendix

より高度な設定について説明します。

`require("webapp2-node-tools").module.copy(list, options)` は、第二引数 **options** を指定することでデフォルトの動作を上書きできます。

```js
const options = {
  json: "package.json",
  branch: "master",
  property: "es6js",
};

require("webapp2-node-tools").module.copy([
  { from: "https://github.com/owner/repo", to: "./app/assets/modules/foo.es6.js" },
], options);
```

| options                      | function                                        |
|------------------------------|-------------------------------------------------|
| json:String = "package.json" | from省略時に補完するファイル名を指定します      |
| branch:String = "master"     | from省略時に補完するブランチ名を指定します      |
| property:String = "es6js"    | 参照するプロパティを指定します                  |

`{ from: "https://github.com/owner/repo/blob/master/package.json#xx_es6js" }` とすると、
es6js の代わりに xx_es6js プロパティを参照するように指定も可能です。

## 特定の Version の外部モジュールを使用する

最新のバージョンではなく、特定のバージョンの外部モジュールを取得するには以下のようにします。

> 前提として、npm で過去のバージョンのモジュールが提供されている物として説明します。

1. package.json の devDependencies にバージョンを明記し、 `npm i` で npm モジュールをローカルに取得します

    ```json
    "devDependencies": {
      "foo-bar": "^1.0.0"
    }
    ```

2. `npm i` でインストールされた foo-bar モジュールのパスを `.install.local.js` に記述し、 `npm run local:install` でコピーします

    ```js
    require("webapp2-node-tools").module.copy([
      { from: "./node_modules/foo-bar/bundle.es6.js", to: "./app/assets/modules/foo-bar.es6.js" },
    ]);
    ```

このようにすることで、特定のバージョンのコードを WebApp/2 ベースの WebApp でも利用可能になります。