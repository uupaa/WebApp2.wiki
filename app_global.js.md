App のグローバルな設定と、グローバル変数を管理するファイルです。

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

## app_global.flags

app_global.flags は、アプリ全体で使用する設定情報(Application level global flags)です。

値の設定は、app_global.flags.set({ **debug**:UINT8 = 0, **verify**:UINT8 = 0, **verbose**: UINT8 = 0 }) で行い、
値の参照は、直接 app_global.flags.* で行います。

Appの起動直後に app_global.flags.set(...) を行い設定を行います。
一度設定するとこれらの値は変更不能の状態になります。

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

