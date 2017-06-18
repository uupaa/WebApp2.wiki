このエントリでは、WebApp/2 のスタートページ(app/index.html) と `<script type="module">`, `<script nomodule>` について説明します。

app/index.html の初期状態は以下のようになっています。

```html
<!DOCTYPE html><head><title>WebApp/2</title>
</head><body>
  <h1>WebApp/2 it Works!</h1>
  <script type="module" src="./lib/AppMain.js"></script>
  <script defer nomodule src="./assets/modules/es6.polyfill.js"></script><!-- if you need IE11 support -->
  <script defer nomodule src="./bundle.es6.js"></script><!-- if you need supporting ES6 Modules unavailable browsers -->
</body>
</html>
```

## type="module" and nomodule attribute

`<script>` の `type="module"`, `nomodule` 属性は ES6 Modules で追加された新しい属性です。

[ES6 Modules 対応ブラウザ](ES6-Modules)における動作

- `<script type="module" src="AppMain.js">`
    - サーバから AppMain.js を取得します。取得後に **実行します**
- `<script nomodule src="bundler.es6.js">`
    - サーバから bundler.es6.js を **取得しません**

[ES6 Modules 非対応ブラウザ](ES6-Modules)における動作

- `<script type="module" src="AppMain.js">`
    - サーバから AppMain.js を取得します。取得後に **実行しません**
- `<script nomodule src="bundler.es6.js">`
    - サーバから bundler.es6.js を取得します。取得後に **実行します**

過渡期のため `<script type="module">` はサポートするが `<script nomodule>` はサポートしていないブラウザも存在します。
そのようなブラウザに対する対策として WebApp/2 では以下のコードで2重起動を抑止しています。

```js
if (typeof window.WebApp2 === "undefined") {  // avoid duplicate running
  class App {
    constructor() {
      window.WebApp2 = {};
    }
  }
}
```

## bundler.es6.js

bundler.es6.js や bundler.es5.js は WebAppのコードを事前に単一のコードに結合したファイル(事前結合ファイル)です。

ファイルの読み込み速度を測定した結果、個別のファイルを読み込ませず bundled ファイルのみを使用したほうが良いと判断する場合もあると思います。

そのような場合は `<script type="module" src="./lib/AppMain.js">` を削除し、 bundle.es6.js のみを使用してください。
また、 `<script defer nomodule src="bundler.es6.js">` から nomodule 属性を削ってください。

```html
before:
  <script type="module" src="./lib/AppMain.js"></script>
  <script defer nomodule src="./bundle.es6.js"></script>

after:
  <script defer src="./bundle.es6.js"></script>
```

## Examples

それぞれの状況に応じた `<script>` タグの設定例です。

- Modern Browser
    - ES6 Modules が利用可能な最新ブラウザと、ES6 Modules は利用できないが ES6 は利用できるブラウザの両方に対応する例です
    - IE 11 対応が不要な場合は `<script defer nomodule src="es6.polyfill.js">` を削ってください。

      ```html
      <script type="module" src="./lib/AppMain.js"></script>
      <script defer nomodule src="./bundle.es6.js"></script>
      ```

- IE 11 support
    - ES6 Modules が利用可能な最新のブラウザと、IE 11 の両方に対応する例です

      ```html
      <script type="module" src="./lib/AppMain.js"></script>
      <script defer nomodule src="./assets/modules/es6.polyfill.js"></script>
      <script defer nomodule src="./bundle.es5.js"></script>
      ```

- bundled file only
  - 読み込み速度がボトルネックになっている場合に AppMain.js を削り bundle.es6.js のみを使用する例です

      ```html
      <script defer src="./bundle.es6.js"></script>
      ```



