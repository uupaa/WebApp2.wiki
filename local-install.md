`npm run local:install` は外部のモジュールを WebApp 配下のディレクトリにコピーします。

# .local.install.js

`.local.install.js` は `npm run local:install` 経由で実行される JavaScript ファイルです。

`.local.install.js` にコピー元(**from**)とコピー先(**to**)のリストを追加していくことで、外部モジュールを WebApp から利用可能になります。

```js
require("webapp2-node-tools").module.copy([

  { from: "https://github.com/owner/repo", to: "./app/assets/modules/foo.es6.js" },

]);
```

# from

from にはコピー元のファイルパス または ファイルパスが書かれた package.json を指定します。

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


# build local installable module

`npm run local:install` を使うと簡単に外部のモジュールをローカルにインストールすることが出来ますが、
モジュールの提供と利用には、ちょっとした準備と手順が必要です。


### モジュールの提供

モジュールの提供は以下のようにします。

1. ES6 Modules スタイルでビルドしたファイルを用意します。
    - 提供する機能を1ファイル化しファイルの拡張子を `.es6.js` にします。推奨のファイル名は `bundle.es6.js` です
    - CommonJS の `module.exports + require` ではなく、ES6 の `export + import` で呼べるようにビルドします
2. package.json に `es6js` プロパティを追加し、bundle.es6.js のパスを明記します。 例: `{ "es6js": "./bundle.es6.js" }`
3. github に package.json と bundle.es6.js をコミットします


### モジュールの利用

モジュールの利用は以下のようにします。

1. `.install.local.js` のリストに利用したい外部モジュールを追加し、`npm run local:install` を実行します

    ```js
    require("webapp2-node-tools").module.copy([

      { from: "https://github.com/owner/repo", to: "./app/assets/modules/foo.es6.js" },

    ]);
    ```

2. `import { foo } from "./app/assets/modules/foo.es6.js"` で呼び出して使用します

# 拡張設定

通常利用では使用しなすはずの、より高度な設定について説明します。

`require("webapp2-node-tools").module.copy(list, options)` は、第二引数 **options** を指定することでデフォルトの動作を上書きできます。

```js
options = {
  json: "package.json",
  property: "es6js",
  branch: "master",
}
```

| options                      | function                                        |
|------------------------------|-------------------------------------------------|
| json:String = "package.json" | package.json 以外のファイルを参照可能になります |
| property:String = "es6js"    | es6js 以外のプロパティを参照可能になります |
| branch:String = "master"     | パス省略時に補完するデフォルトのブランチ名を "master" 以外に変更できます |

`{ from: "https://github.com/owner/repo/blob/master/package.json#es6jsalt" }` のように from で指定した URL または ローカルパスに hash を追加することで、
es6js ではなく hash で指定したプロパテイ(この例では es6jsalt )をコピー元のファイルパスとして参照するようになります。

