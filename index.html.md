このエントリでは、WebApp/2 のスタートページ(app/index.html) と `<script type="module">`, `<script nomodule>` について説明します。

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

## type="module" and nomodule attribute

`<script>` の `type="module"`, `nomodule` 属性は ESModules で追加された新しい属性です。

[ESModules 対応ブラウザ](Keywords#esmodules)における動作

- `<script type="module" src="AppMain.js">`
    - サーバから AppMain.js を取得します。取得後に **実行します**
- `<script nomodule src="bundler.js">`
    - サーバから bundler.js を **取得しません**

[ESModules 非対応ブラウザ](Keywords#esmodules)における動作

- `<script type="module" src="AppMain.js">`
    - サーバから AppMain.js を取得します。取得後に **実行しません**
- `<script nomodule src="bundler.js">`
    - サーバから bundler.js を取得します。取得後に **実行します**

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

## bundler.js

bundler.js は WebAppのコードを事前に単一のコードに結合したファイル(事前結合ファイル)です。

ファイルの読み込み速度を測定した結果、個別のファイルを読み込ませず bundler.js のみを使用したほうが良いと判断する場合もあると思います。

そのような場合は `<script type="module" src="./lib/AppMain.js">` を削除し、 bundle.js を使用してください。
また、 `<script defer nomodule src="bundler.js">` から nomodule 属性を削ってください。

```html
before:
  <script type="module" src="./lib/AppMain.js"></script>
  <script defer nomodule src="./bundle.js"></script>

after:
  <script defer src="./bundle.js"></script>
```

## IE 11

IE 11 に対応が不要なら `<script defer nomodule src="es6.polyfill.js">` を削ってください。

es6.polyfill.js は古いブラウザに Map, WeakMap, Set 等を追加するためのものです。ES6 対応ブラウザでは不要です。

```html
before:
  <script type="module" src="./lib/AppMain.js"></script>
  <script defer nomodule src="./assets/modules/es6.polyfill.js"></script>
  <script defer nomodule src="./bundle.js"></script>

after:
  <script type="module" src="./lib/AppMain.js"></script>
  <script defer nomodule src="./bundle.js"></script>
```

## Examples

それぞれの状況に応じた `<script>` タグの設定例です。

- Modern Browser
    - ESModules が利用可能な最新ブラウザと、ESModules は利用できないが ES6 は利用できるブラウザの両方に対応する例です

      ```html
      <script type="module" src="./lib/AppMain.js"></script>
      <script defer nomodule src="./bundle.js"></script>
      ```

- IE 11 support
    - ESModules が利用可能な最新のブラウザと、IE 11 の両方に対応する例です

      ```html
      <script type="module" src="./lib/AppMain.js"></script>
      <script defer nomodule src="./assets/modules/es6.polyfill.js"></script>
      <script defer nomodule src="./bundle.js"></script>
      ```

- bundle.js only
  - 読み込み速度がボトルネックになっている場合に AppMain.js を削り bundle.js のみを使用する例です

      ```html
      <script defer src="./bundle.js"></script>
      ```

