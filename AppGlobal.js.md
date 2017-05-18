AppGlobal.js は App 全体から利用する変数と設定を管理するモジュールです。

```js
var vars = {
};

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

値の設定は AppGlobal.flags.set({ **debug**:UINT8 = 0, **verbose**: UINT8 = 0 }) で行い、
参照は `AppGlobal.flags.debug` と `AppGlobal.flags.verbose` で行います。

| AppGlobal.flags       |                       |
|-----------------------|-----------------------|
| **debug**:UINT8 = 0   | デバッグモードにする場合に 1 以上の値にします |
| **verbose**:UINT8 = 0 | デバッグ用の情報を出力する場合に 1 以上の値にします |

| AppGlobal.flags.debug   | publish | verify |                       |
|-------------------------|---------|--------|-----------------------|
| 0                       | no      | no     | デバッグモードをOFFにします |
| 1                       | yes     | no     | AppGlobal.vars を window.vars として公開します |
| 2                       | yes     | yes    | 上記に加えて、型と値のチェックを行います |

| AppGlobal.flags.verbose | verbose |                       |
|-------------------------|---------|-----------------------|
| 0                       | no      | デバッグ用の情報を出力しません     |
| 1                       | yes     | デバッグ用の情報を出力します       |
| 2                       | yes     | デバッグ用の情報を過剰に出力します |


App の起動直後に AppGlobal.flags.set(...) を行い値を設定してください。
一度設定したら値の変更はできません。

```js
// App.js
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.flags.set({ debug: 2, verbose: 0 });
```

## AppGlobal.vars

AppGlobal.vars は、アプリ全体で使用するグローバル変数(Application level global variables)です。

あるモジュールで AppGlobal.vars に要素を追加すると、別のモジュールからその値を参照することができます。

```js
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.vars["center"] = { lat: 35.658, lng: 139.702 }; // 追加
```

```js
import { AppGlobal } from "./AppGlobal.js";

console.dir(AppGlobal.vars.center); // 参照
```
