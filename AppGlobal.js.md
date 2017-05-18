AppGlobal.js は App 全体から利用する変数と設定を管理するモジュールです。

```js
var vars = Object.create(null);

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

## AppGlobal.vars

AppGlobal.vars は、アプリ全体で使用するグローバル変数(Application level global variables)を保持する Object です。

AppGlobal.vars に要素を設定すると他のモジュールから参照することができます。

```js
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.vars.center = { lat: 35.658, lng: 139.702 }; // 要素を設定
```

```js
import { AppGlobal } from "./AppGlobal.js";

if ( "center" in AppGlobal.vars ) { // 要素の存在を確認
  console.dir(AppGlobal.vars.center); // 要素を参照
}
```

```js
import { AppGlobal } from "./AppGlobal.js";

delete AppGlobal.vars.center; // 要素を削除
```

## AppGlobal.flags

AppGlobal.flags は、アプリ全体で使用する設定情報(Application level global flags)です。

AppGlobal.flags.set({ **debug**:UINT8 = 0, **verbose**: UINT8 = 0 }) で設定します(設定は一度だけ行えます)。
設定した値は、`AppGlobal.flags.debug` や `AppGlobal.flags.verbose` で参照できます。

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

AppGlobal.flags.set({ debug: 2, verbose: 0 }); // 設定

// 参照
AppGlobal.flags.debug   // -> 2
AppGlobal.flags.verbose // -> 0
```

