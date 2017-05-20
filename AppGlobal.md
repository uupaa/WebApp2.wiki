AppGlobal.js は WebApp/2 全体から利用する変数と設定を管理するモジュールです。

```js
// --- technical terms / data structures -------------------
// [AppGlobal.js]( https://github.com/uupaa/ESModules/wiki/AppGlobal.js )
// [WebModuleGlobalIdiom]( https://github.com/uupaa/WebModule/wiki/WebModuleGlobalIdiom )
// [EnvironmentDetection]( https://github.com/uupaa/WebModule/wiki/EnvironmentDetection )
// --- dependency modules ----------------------------------
// --- define / local variables ----------------------------
const GLOBAL = (this || 0).self || (typeof self !== "undefined") ? self : global; // WebModuleGlobalIdiom

const hasGlobal   = !!GLOBAL.global;              // Node.js, NW.js, Electron
const processType = !!(GLOBAL.process || 0).type; // Electron(render or main)
const nativeTimer = !!/native/.test(setTimeout);  // Node.js, Electron(main)
let env = { // EnvironmentDetection
  isBrowser:  !hasGlobal && "document"       in GLOBAL,   // Browser, Worker
  isWorker:   !hasGlobal && "WorkerLocation" in GLOBAL,   // Worker
  isNode:      hasGlobal && !processType && !nativeTimer, // Node.js
  isNW:        hasGlobal && !processType &&  nativeTimer, // NW.js
  isElectron:  hasGlobal &&  processType,                 // Electron(render or main)
};

let vars = Object.create(null); // has not prototype

let flags = {
  debug:   0, // debug mode (0: no debug, 1: publish vars, 2: type assert)
  verbose: 0, // verbose mode (0: no verbose, 1: verbose, 2: verbose verbose)
  set: function(options = { debug: 0, verbose: 0 }) {
    this.debug   = options.debug   || 0;
    this.verbose = options.verbose || 0;
    if (this.debug) {
      GLOBAL.vars = vars; // publish to window.vars
    }
    Object.freeze(this);
  }
};

// --- class / interfaces ----------------------------------
// --- implements ------------------------------------------
// --- exports ---------------------------------------------
export let AppGlobal = {
  env:    env,     // AppGlobal.env
  vars:   vars,    // AppGlobal.vars
  flags:  flags,   // AppGlobal.flags
  global: GLOBAL,  // AppGlobal.global
};
```


## AppGlobal.env

AppGlobal.env には [EnvironmentDetection](EnvironmentDetection) から得た、動作環境に関する情報が設定されています。

| values                   |                                 |
|--------------------------|---------------------------------|
| AppGlobal.env.isBrowser  | Browser または Worker で true    |
| AppGlobal.env.isWorker   | Worker で true                  |
| AppGlobal.env.isNode     | Node.js で true                 |
| AppGlobal.env.isNW       | NW.js で true                   |
| AppGlobal.env.isElectron | Electron で true                |

```
import { AppGlobal } from "./AppGlobal.js";

let env = AppGlobal.env;

if (env.isElectron || env.isNW) { // Electron または NW.js
    ...
} else if (env.isBrowser) { // Browser または Worker
    ...
} 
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

## AppGlobal.global

AppGlobal.global は [WebModuleGlobalIdiom](https://github.com/uupaa/WebModule/wiki/WebModuleIdiom) で得られた Global Object です。現在の動作環境で利用可能なAPIの判定や呼び出しの際に使用します。

```js
import { AppGlobal } from "./AppGlobal.js";

if ("alert" in AppGlobal.global) { // window.alert が存在するか?
  alert("HELLO WORLD");
}
```

