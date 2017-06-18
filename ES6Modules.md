このエントリでは、ES6 Modules を構成する [import](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/import) / [export](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/export) 構文や、`<script type="module">`, `<script nomodule>` 属性について説明します。

ES6 Modules では、import と export キーワードを使い、他の言語のようなモジュールプログラミングが可能になります。

- ES6 における import / export 構文は静的解析によるチェックが行われます
- モジュール内部では strict mode がデフォルトになります
- モジュールは一度しか実行されません
- import / export は最上位ブロックに書くことができます。if の中や function の中に import / export 構文を記述することはできません。現段階の仕様では、動的に import することはできません

    ```js
    function foo() {
      export let bar = 1; // -> error
    }
    ```

ES6 Modules をサポートするブラウザは `<script type="module">`, `<script nomodule>` 属性もサポートします。

- `<script type="module">` は ES6 Modules のために追加された仕様です。ES6 Modules をサポートするブラウザは type="module" 属性が設定されている script 要素を読み込み実行します。
    - type="nomodule" が設定された script 要素は defer属性が設定されているものとして動作します
    - script要素はどこからでも読み込めますが、type="module"が設定されたscript要素はCORSの影響を受けます
    - script要素はcookie付きでサーバにアクセスしますが、type="module"が設定されたscript要素はcookieを付与しません(No credentials)
    - [適切なMimeType](https://html.spec.whatwg.org/multipage/scripting.html#javascript-mime-type)がレスポンスヘッダで与えられない場合は実行に失敗します
- `<script nomodule>` は ES6 Modules のために追加された仕様です。ES6 Modules をサポートするブラウザは nomodule 属性が設定されている script 要素を読み込まず、実行もしません。

| Browser            | Version    | import / export | type="module" | nomodule |
|--------------------|------------|--------------------|---------------|----------|
| Chrome             | 60         | :o:                | :o:           | :o:      |
| Chrome for Android | 60         | :o:                | :o:           | :o:      |
| Mac Safari         | 10.1       | :o:                | :o:           | :x:      |
| Mobile Safari      | 10.3       | :o:                | :o:           | :x:      |
| Firefox            | 55         | :o:                | :o:           | :o:      |
| Edge               | 16 (maybe) | :o:                | :o:           | :o:      |


## import / export syntax

ES6 Modules の import 構文は node.js の CommonJS に似せて作られました(より洗練された構文になっています)。

export の方法は "default export" と "named export" の2つ存在します。

名前を指定せず1つだけキーワードを export するのが "default export" です。復数のキーワードを名前付きで export するのが "named export" です。これらの混在も可能です。
一つもキーワードを export しないモジュールも記述できます。

### Path rule

import 構文の path の指定は絶対パスまたは相対パスで指定します。相対パスの先頭は `./` `../` または `/` で始まっている必要があります。拡張子(.js)は省略できません。

```js
import { foo } from "bar";                        -> ERROR(相対パスの先頭が . または / ではない)
import { foo } from "./bar";                      -> ERROR(.js がない)
import { foo } from "../bar.js";                  -> OK
import { foo } from "./bar.js";                   -> OK
import { foo } from "/bar.js";                    -> OK
import { foo } from "http://example.com/bar.js";  -> OK
```

### default export

`export default` で宣言された関数は、app.js 内では lib という名前で export され、lib() で呼び出す事ができます。

```js
{ // lib.js
  export default 1; // literal に限らず, object, array, function, class を export できます
}

{ // app.js
  import lib from "./lib.js"; // 1 を lib という名前で参照しています
  console.log(lib); // -> 1
}
```

```js
{ // lib.js
  export default function foo() { console.log("foo"); } // 関数fooを default という名前で export しています
}

{ // app.js
  import lib from "./lib.js"; // default(function foo) を lib という名前で参照しています
  console.log(lib()); // -> "foo"
}
```

`import lib from...` の部分は `import { default as lib } from ...` と書くこともできます。

```js
{ // app.js
  import { default as lib } from "./lib.js"; // default(function foo) を lib という名前で参照しています
  console.log(lib()); // -> "foo"
}
```

### named export

named export を使い export することができます。

```js
{ // lib.js
  exports let foo = 1;
  exports function bar() {}
}

{ // app.js
  import { foo, bar } from "./lib.js";
  console.log(foo, bar); // -> 1, function bar
}
```

`export { keyword, ... }` の形でまとめて export もできます。

```js
{ // lib.js
  let foo = 1;
  function bar() {}

  export { foo, bar };
}
```

### unexported

モジュール内部で完結している場合は、export を省略できます。

```js
{ // lib.js
  document.body.style.backgroundColor = "red";
}

{ // app.js
  import "./lib.js";
}
```

### Tips

- `import name from "./lib.js"` 構文は default export 限定で使用できます。named export では、`import { name } from "./lib.js"` のように記述します
- `import { name as localname } from "./lib.js"` のように as キーワードを使うと、そのスコープでは name を localname で参照できます
- `export default` は module の中に一つだけ記述できます。復数あるとエラーになります
- 以下のコードは構文エラーになります。 `export default` キーワードと `let`, `const`, `var` は一緒に使えません

    ```js
    export default let 1;    // -> ERROR
    export default const 1;  // -> ERROR
    export default var 1;    // -> ERROR
    ```



