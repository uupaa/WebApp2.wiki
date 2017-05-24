App.js は WebApp 全体で利用する変数や設定を管理するモジュールです。

**app** を export します。

```js
// --- technical terms / data structures -------------------
// App.js             - https://github.com/uupaa/WebApp2/wiki/AppGlobal.js
// GlobalObject Idiom - https://github.com/uupaa/WebApp2/wiki/GlobalObject-Idiom

// --- dependency modules ----------------------------------
import { UserAgent } from "./UserAgent.js";

// --- define / local variables ----------------------------
const GlobalObject = (this || 0).self || (typeof self !== "undefined") ? self : global;

// --- class / interfaces ----------------------------------
class Globals extends Map {
  get object() {
    return GlobalObject;
  }
}

class App {
  constructor() {
    this.module    = new Map();     // app.module:Map
    this.global    = new Globals(); // app.global:Map
    this.debug     = 0;             // app.debug:Uint8 - debug mode (0: no debug, 1: publish vars, 2: type assert)
    this.verbose   = 0;             // app.verbose:Uint8 - verbose mode (0: no verbose, 1: verbose, 2: verbose verbose)
    this.userAgent = UserAgent();   // app.userAgent:Object|null
  }
  init(fn) {
    if (this.debug) {
      GlobalObject.app = this;      // publish. window.app = app;
    }
    if (this.userAgent.browser) {
      document.addEventListener("DOMContentLoaded", fn);
    } else {
      fn();
    }
  }
}

export let app = new App();
```



## app.module

app.module はアプリ内から参照するclassやfunctionを格納するための [Map](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Map) オブジェクトです。
WebApp/2 における namespace の役割を持ちます。

ESModules の import ... from "./path" 構文には弱点もあり、設置場所(path)を意識せずモジュールを使用することができません。
app.module を使うとこの弱点を補う事ができます。

app.module.set("name", class) で app.module に class を登録し、
app.module.get("name") で取り出します。 他には has(), delete(), keys() といった Map オブジェクトが持つメソッドを利用できます。

```js
// FooBar.js
import { app } from "./App.js";

export class FooBar {}
export function FooBar2000() {}

app.module.set("FooBar", FooBar);
app.module.set("FooBar2000", FooBar2000);
```

以下のようにすることで、 FooBar.js の実際のパスを気にせず(import 構文を使わず)モジュールを利用することができます。
循環参照の解決や、一部モジュールのみ遅延ロードしたい場合もこの方法で解決が可能です。

```js
// Buzz.js
import { app } from "./App.js";

if ( app.module.has("FooBar") ) {
  let FooBar = app.module.get("FooBar");
  let fooBar = new FooBar();
}

if ( app.module.has("FooBar2000") ) {
  let FooBar200 = app.module.get("FooBar2000");
  let fooBar200 = new FooBar200();
}

console.log( [... app.module.keys()] ); // -> ["FooBar", "FooBar2000"]

app.module.delete("FooBar");
app.module.delete("FooBar2000");
```



## app.global

app.global はアプリ内から参照する変数の格納や、利用可能な API の判定/呼び出しの際に使用する
[Map](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/Map) を拡張したオブジェクトです。

`app.global` はいわゆるグローバル変数置き場として利用できます

```js
import { app } from "./App.js";

app.global.set("MyGlobalVars", { a: 1, b: 2 });

app.global.get("MyGlobalVars") // -> { a: 1 , b: 2 }
```

`app.global.object` は [WebApp/2 GlobalObject Idiom](GlobalObject) で得られる Global Object です。ブラウザではこの値は window になります

```js
import { app } from "./App.js";

if ("alert" in app.global.object) { // window.alert が存在するか?
  alert("HELLO WORLD");
}
```



## app.userAgent

app.userAgent は OS, Browser, Runtime, Device, WebView, WebGL に関する情報を保持しているオブジェクトです。
[app.userAgent](app.userAgent) を参照してください。

## app.debug
## app.verbose

- app.debug = level でDebugModeのレベルを指定します
- app.verbose = level でVerboseModeのレベルを指定します

|                           |                                        |
|---------------------------|----------------------------------------|
| **app.debug**:UINT8 = 0   | 0 = デバッグモードをOFFにします        |
|                           | 1 = app.init() を実行すると app を window.app として公開します |
|                           | 2 = 上記に加え、型と値のチェックを行います |
| **app.verbose**:UINT8 = 0 | 0 = デバッグ用の情報を出力しません     |
|                           | 1 = デバッグ用の情報を出力します       |
|                           | 2 = デバッグ用の情報を過剰に出力します |

```js
import { app } from "./App.js";

app.debug = 2;
app.verbose = 2;
app.init(() => {
  console.log( window.app ) // -> app.debug = 2 なので、app が window.app として公開されます
});
```

## app.init

app.init(fn:Function):void は、DOMContentLoaded のタイミングでコールバックします。

- app.userAgent.browser = true の環境(ブラウザ)では DOMContentLoaded を待ちます。その他の環境ではすぐにコールバックします

```js
import { app } from "./App.js";

app.debug = 2;
app.verbose = 2;
app.init(() => {
  console.log("HELLO WebApp/2");
});
```
