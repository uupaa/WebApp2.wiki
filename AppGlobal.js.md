AppGlobal.js は App 全体から利用するグローバル変数と設定を管理するモジュールです。

```js
var vars = {
};

var flags = {
  debug:    0, // debug mode
  verbose:  0, // verbose mode
  set: function(options = { debug: 0, verbose: 0 }) {
    this.debug = options.debug;
    this.verbose = options.verbose;
    Object.freeze(this);
    if (flags.debug >= 0) {
      window.vars = vars; // publish to window.vars
    }
  }
};

export var AppGlobal = {
  vars:  vars,  // AppGlobal.vars
  flags: flags, // AppGlobal.flags
};
```

[App.js](App.js) からは、このように使用します。

```js
// App.js

import { AppGlobal } from "./AppGlobal.js";

AppGlobal.flags.set({ debug: 2, verbose: 0 });
AppGlobal.vars.publish();
```

他のモジュールから利用する場合は、このようにします。

```js
import { AppGlobal } from "./AppGlobal.js";

AppGlobal.vars["map"] = new google.maps.Map(...);
```


## AppGlobal.flags

AppGlobal.flags は、アプリ全体で使用する設定情報(Application level global flags)です。

値の設定は AppGlobal.flags.set({ **debug**:UINT8 = 0, **verbose**: UINT8 = 0 }) で行い、
参照は `AppGlobal.flags.debug` と `AppGlobal.flags.verbose` で行います。

| AppGlobal.flags       |                       |
|-----------------------|-----------------------|
| **debug**:UINT8 = 0   | デバッグモードを使用する場合に 1 以上の値にします |
| **verbose**:UINT8 = 0 | VERBOSE モードを使用する場合に 1 以上の値にします |

| AppGlobal.flags.debug   | publish | verify |
|-------------------------|---------|--------|
| 0                       | no      | no     |
| 1                       | yes     | no     |
| 2                       | yes     | yes    |

| AppGlobal.flags.verbose | verbose |
|-------------------------|---------|
| 0                       | no      |
| 1                       | yes     |
| 2                       | yes     |

- publish
  - AppGlobal.vars を window.vars として公開します
  - DevTools のコンソールで `vars.` とタイプすると AppGlobalVars を参照することができます
- verify
  - 型と値を実行時にチェックします
- verbose
  - デバッグ用の情報を出力します
    - 1 で最低限の情報を出力します
    - 2 で過剰に情報を出力します

App の起動直後に AppGlobal.flags.set(...) を行ってください。通常これは [App.js](App.js) の中で実行するのが良いでしょう。
値の再設定はできません。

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
