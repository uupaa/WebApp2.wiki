AppGlobal.js は App 全体のグローバルな設定と、グローバル変数を管理するモジュールです。

```js
var flags = {
  debug:    0, // vars publish to global ( window.vars[key] = value )
  verify:   0, // type assert
  verbose:  0, // verbose mode
  set: function(options = { debug: false, verify: false, verbose: false }) {
    this.debug = options.debug;
    this.verify = options.verify;
    this.verbose = options.verbose;
    Object.freeze(this);
  },
};

var vars = {
  publish: () => {
    if (flags.publish) {
      window.vars = vars;
    }
  },
};

export var AppGlobal = {
  flags: flags,
  vars: vars,
};
```

[app.js](app.js) からは、このように使用します。

```js
// app.js

import { AppGlobal } from "./AppGlobal.js";

AppGlobal.flags.set({ debug: 2, verify: 1, verbose: 0 });
AppGlobal.vars.publish();
```

他のモジュールからは、このように使用します。

```js
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.vars["map"] = new google.maps.Map(...);
```


## AppGlobal.flags

AppGlobal.flags は、アプリ全体で使用する設定情報(Application level global flags)です。

AppGlobal.flags に対する設定は、
AppGlobal.flags.set({ **debug**:UINT8 = 0, **verify**:UINT8 = 0, **verbose**: UINT8 = 0 }) で行います。

個々の値の参照は、 AppGlobal.flags.{ debug | verify | verbose } で直接参照してください。


| AppGlobal.flags.*     |                      |
|-----------------------|-----------------------|
| **debug**:UINT8   = 0 | デバッグを行う場合に 1 以上の値にします |
| **verify**:UINT8  = 0 | 型や値のチェックを行う場合に 1 以上の値にします |
| **verbose**:UINT8 = 0 | VERBOSE モードにする場合に 1 以上の値にします |

- AppGlobal.flags.debug
  - 0 = リリースモード
  - 1 = 通常のデバッグモード
  - 2 = 詳細なデバッグモード

- AppGlobal.flags.verify
  - 0 = 型や値のチェックをしない
  - 1 = 通常のチェック
  - 2 = 詳細なチェック(配列やオブジェクトの内部まで再帰的にチェック)

- AppGlobal.flags.verbose
  - 0 = デバッグ用の情報を出力しない
  - 1 = 通常のVERBOSE情報を出力
  - 2 = 詳細なVERBOSE情報を出力

Appの起動直後に一度だけ AppGlobal.flags.set(...) を行ってください。通常これは [app.js](app.js) で実行するのが良いでしょう。
一度設定すると AppGlobal.flags 以下は変更不能になります。

## AppGlobal.vars

AppGlobal.vars は、アプリ全体で使用するグローバル変数(Application level global variables)です。

あるモジュールで AppGlobal.vars に要素を追加すると、別のモジュールからその値を参照することができます。

```js
// Module A
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.vars.center = { lat: 35.658, lng: 139.702 }; // add AppGlobalVars
```

```js
// Module B
import { AppGlobal } from "./AppGlobal.js";

console.log( AppGlobal.vars.center ); // ref AppGlobalVars
```

### DevTools で AppGlobalVars を参照できるようにする

AppGlobal.vars.publish() を実行すると、
`window.vars` で AppGlobal.vars を参照することができます。

```js
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.vars.publish(); // window.vars が生える
```

DevTools のコンソールで `vars.` とタイプすると AppGlobalVars を参照することができます。


