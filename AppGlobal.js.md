AppGlobal.js は App 全体から利用する変数と設定を管理するモジュールです。

```js
var vars = new WeakMap();

var flags = {
  debug:    0, // debug mode
  verbose:  0, // verbose mode
  set: function(options = { debug: 0, verbose: 0 }) {
    this.debug   = options.debug   || 0;
    this.verbose = options.verbose || 0;
    if (this.debug) {
      window.vars = vars; // publish to window.vars
    }
    Object.freeze(this);
  }
};

export var AppGlobal = {
  vars:  vars,  // AppGlobal.vars
  flags: flags, // AppGlobal.flags
};
```


## AppGlobal.flags

AppGlobal.flags は、アプリ全体で使用する設定情報(Application level global flags)です。

値の設定は AppGlobal.flags.set({ **debug**:UINT8 = 0, **verbose**: UINT8 = 0 }) で行います。一度設定したら変更できません。

値の参照は `AppGlobal.flags.debug` や `AppGlobal.flags.verbose` で出来ます。

| AppGlobal.flags       |                                        |
|-----------------------|----------------------------------------|
| **debug**:UINT8 = 0   | 0 = デバッグモードをOFFにします        |
|                       | 1 = AppGlobal.vars を window.vars として公開します |
|                       | 2 = 上記に加え、型と値のチェックを行います |
| **verbose**:UINT8 = 0 | 0 = デバッグ用の情報を出力しません     |
|                       | 1 = デバッグ用の情報を出力します       |
|                       | 2 = デバッグ用の情報を過剰に出力します |

```js
// App.js
import { AppGlobal } from "./AppGlobal.js";

// 設定
AppGlobal.flags.set({ debug: 2, verbose: 0 });

// 参照
AppGlobal.flags.debug   // -> 2
AppGlobal.flags.verbose // -> 0
```

## AppGlobal.vars

AppGlobal.vars は、アプリ全体で使用するグローバル変数(Application level global variables)を保持する [WeakMap](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Global_Objects/WeakMap) です。

AppGlobal.vars に要素を設定すると、他のモジュールから要素を参照することができます。削除は delete(key) で行います。

```js
import { AppGlobal } from "./AppGlobal.js";

// 要素を設定
AppGlobal.vars.set("center", { lat: 35.658, lng: 139.702 });
```

```js
import { AppGlobal } from "./AppGlobal.js";

// 要素を参照
if ( AppGlobal.vars.has("center") ) {
  console.dir( AppGlobal.vars.get("center") );
}
```

```js
import { AppGlobal } from "./AppGlobal.js";

// 要素を削除
AppGlobal.vars.delete("center");
```
