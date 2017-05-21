AppGlobal.js は WebApp/2 全体から利用する変数と設定を管理するモジュールです。

```js
// --- technical terms / data structures -------------------
// AppGlobal.js           - https://github.com/uupaa/WebApp2/wiki/AppGlobal.js
// GlobalObject Idiom     - https://github.com/uupaa/WebApp2/wiki/GlobalObject-Idiom
// Environment Detection  - https://github.com/uupaa/WebApp2/wiki/Environment-Detection

// --- dependency modules ----------------------------------

// --- define / local variables ----------------------------
const GlobalObject = (this || 0).self || (typeof self !== "undefined") ? self : global;
const hasGlobal    = !!GlobalObject.global;              // Node.js, NW.js, Electron
const processType  = !!(GlobalObject.process || 0).type; // Electron(render or main)
const nativeTimer  = !!/native/.test(setTimeout);        // Node.js, Electron(main)

// --- implements ------------------------------------------
let env = { // Environment Detection
  isBrowser:  !hasGlobal && "document"       in GlobalObject, // Browser, Worker
  isWorker:   !hasGlobal && "WorkerLocation" in GlobalObject, // Worker
  isNode:      hasGlobal && !processType && !nativeTimer,     // Node.js
  isNW:        hasGlobal && !processType &&  nativeTimer,     // NW.js
  isElectron:  hasGlobal &&  processType,                     // Electron(render or main)
};

let vars = Object.create(null); // has not prototype

let flags = {
  debug:   0, // debug mode (0: no debug, 1: publish vars, 2: type assert)
  verbose: 0, // verbose mode (0: no verbose, 1: verbose, 2: verbose verbose)
  set: function(options = { debug: 0, verbose: 0 }) {
    this.debug   = options.debug   || 0;
    this.verbose = options.verbose || 0;
    if (this.debug) {
      GlobalObject.vars = vars; // publish to window.vars
      GlobalObject.modules = modules;
    }
    Object.freeze(this);
  }
};

let modules = {
  add: function(name, entity) {
    this[name] = entity;
  }
};

export let AppGlobal = {
  env:      env,          // AppGlobal.env
  vars:     vars,         // AppGlobal.vars
  flags:    flags,        // AppGlobal.flags
  global:   GlobalObject, // AppGlobal.global
  modules:  modules,      // AppGlobal.modules
};
```


## AppGlobal.env

AppGlobal.env には [動作環境の判別結果](Environment-Detection)が格納されています。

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

AppGlobal.vars はアプリ全体で使用するグローバル変数(Application level global variables)を保持する Object です。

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

AppGlobal.flags はアプリ全体で使用する設定情報(Application level global flags)を格納するオブジェクトです。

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

AppGlobal.global は [WebApp/2 GlobalObject Idiom](GlobalObject) で得られた Global Object です。

現在の動作環境で利用可能な API の判定や、呼び出しの際に使用します。

```js
import { AppGlobal } from "./AppGlobal.js";

if ("alert" in AppGlobal.global) { // window.alert が存在するか?
  alert("HELLO WORLD");
}
```

## AppGlobal.modules

AppGlobal.modules はアプリ全体で使用するインスタンスやクラス, 関数を格納するためのオブジェクトです。 WebApp/2 における namespace の役割を持ちます。

ESModules の import ... from "./path" 構文には弱点があり、モジュールの設置場所(path)を意識せずモジュールを使用することができません。
AppGlobal.modules はその弱点を補うためのものです。

```js
let modules = {
  add: function(name, entity) {
    this[name] = entity;
  }
};
```

AppGlobal.modules.add("name", value) で AppGlobal.modules にオブジェクトを格納し使用します。

```js
// FooBar.js
import { AppGlobal } from "./AppGlobal.js";

export class FooBar {}
export function FooBar2000() {}

AppGlobal.modules.add("FooBar", FooBar);
AppGlobal.modules.add("FooBar2000", FooBar2000);
```

以下のようにすることで、 FooBar.js の実際のパスを気にせず(import 構文を使わず)モジュールを利用することができます。
循環参照の解決や、一部モジュールのみ遅延ロードしたい場合もこの方法で解決が可能です。

```js
// Buzz.js
import { AppGlobal } from "./AppGlobal.js";

let fooBar = new AppGlobal.modules["FooBar"]();
let fooBar200 = new AppGlobal.modules["FooBar2000"]();
```
