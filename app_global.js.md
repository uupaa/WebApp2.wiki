app_global.js は App 全体のグローバルな設定と、グローバル変数を管理するモジュールです。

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

export var app_global = {
  flags: flags,
  vars: vars,
};
```

[app.js](app.js) からは、このように使用します。

```js
// app.js

import { app_global } from "./app_global.js";

app_global.flags.set({ debug: 2, verify: 1, verbose: 0 });
app_global.vars.publish();
```

他のモジュールからは、このように使用します。

```js
import { app_global } from "./app_global.js";

app_global.vars["map"] = new google.maps.Map(...);
```


## app_global.flags

app_global.flags は、アプリ全体で使用する設定情報(Application level global flags)です。

app_global.flags に対する設定は、
app_global.flags.set({ **debug**:UINT8 = 0, **verify**:UINT8 = 0, **verbose**: UINT8 = 0 }) で行います。

個々の値の参照は、 app_global.flags.{ debug | verify | verbose } で直接参照してください。


| app_global.flags.* |                      |
|-------------------|-----------------------|
| **debug**:UINT8   = 0 | デバッグを行う場合に 1 以上の値にします |
| **verify**:UINT8  = 0 | 型や値のチェックを行う場合に 1 以上の値にします |
| **verbose**:UINT8 = 0 | VERBOSE モードにする場合に 1 以上の値にします |

- app_global.flags.debug
  - 0 = リリースモード
  - 1 = 通常のデバッグモード
  - 2 = 詳細なデバッグモード

- app_global.flags.verify
  - 0 = 型や値のチェックをしない
  - 1 = 通常のチェック
  - 2 = 詳細なチェック(配列やオブジェクトの内部まで再帰的にチェック)

- app_global.flags.verbose
  - 0 = デバッグ用の情報を出力しない
  - 1 = 通常のVERBOSE情報を出力
  - 2 = 詳細なVERBOSE情報を出力

Appの起動直後に一度だけ app_global.flags.set(...) を行ってください。通常これは [app.js](app.js) で実行するのが良いでしょう。
一度設定すると app_global.flags 以下は変更不能になります。

## app_global.vars

app_global.vars は、アプリ全体で使用するグローバル変数(Application level global variables)です。

あるモジュールで app_global.vars に要素を追加すると、別のモジュールからその値を参照することができます。

```js
// Module A
import { app_global } from "./app_global.js";

app_global.vars.center = { lat: 35.658, lng: 139.702 }; // add AppGlobalVars
```

```js
// Module B
import { app_global } from "./app_global.js";

console.log( app_global.vars.center ); // ref AppGlobalVars
```

### DevTools で AppGlobalVars を参照できるようにする

app_global.vars.publish() を実行すると、
`window.vars` で app_global.vars を参照することができます。

```js
import { app_global } from "./app_global.js";

app_global.vars.publish(); // window.vars が生える
```

DevTools のコンソールで `vars.` とタイプすると AppGlobalVars を参照することができます。

