このエントリでは動作環境の特定方法と、その結果を格納した AppGlobal.env について説明します。

## Environment detection

JavaScript の実行環境における特徴点を洗い出したものが以下の表になります。

|                        | Browser    | ESModules  | Worker     | Node.js    | NW.js       | Electron<br>render | Electron<br>main |
|------------------------|------------|------------|------------|------------|-------------|--------------------|------------------|
| typeof this            | **object** | -          | -          | -          | object      | object             | -                |
| typeof window          | **object** | **object** | -          | -          | object      | object             | -                |
| typeof self            | **object** | **object** | object     | -          | object      | object             | -                |
| typeof global          | **-**      | **-**      | -          | **object** | **object**  | **object**         | **object**       |
| typeof GLOBAL          | -          | -          | -          | object     | -           | object             | object           |
| typeof document        | **object** | **object** | -          | -          | object      | object             | -                |
| typeof WorkerLocation  | -          | -          | **object** | -          | -           | -                  | -                |
| typeof __dirname       | -          | -          | -          | string     | -           | string             | string           |
| typeof __filename      | -          | -          | -          | string     | -           | string             | string           |
| setTimeout + ""        | native     | native     | native     | !native    | **native**  | native             | !native          |
| process.type           | -          | -          | -          | **-**      | **-**       | **"renderer"**     | **"browser"**    |

このパズルを解き Global Object の獲得と、環境を特定するコードをコンパクトにまとめたものが以下になります。

> GLOBAL の求め方は [WebApp/2 GlobalObject Idiom](GlobalObject-Idiom) を参照してください。

```js
const GlobalObject = (this || 0).self || (typeof self !== "undefined") ? self : global;
const hasGlobal    = !!GlobalObject.global;              // Node.js, NW.js, Electron
const processType  = !!(GlobalObject.process || 0).type; // Electron(render or main)
const nativeTimer  = !!/native/.test(setTimeout);        // Node.js, Electron(main)

let env = { // Environment Detection
  isBrowser:  !hasGlobal && "document"       in GlobalObject, // Browser, Worker
  isWorker:   !hasGlobal && "WorkerLocation" in GlobalObject, // Worker
  isNode:      hasGlobal && !processType && !nativeTimer,     // Node.js
  isNW:        hasGlobal && !processType &&  nativeTimer,     // NW.js
  isElectron:  hasGlobal &&  processType,                     // Electron(render or main)
};

export let AppGlobal = {
  env:    env,
  global: GlobalObject,
};
```

動作環境の特定結果を反映した AppGlobal.env を使うと、 特定の動作環境で動作するコードを簡単に記述することができます。

Worker には WebWorkers や ServiceWorker が含まれます。

| values                   |                                 |
|--------------------------|---------------------------------|
| AppGlobal.env.isBrowser  | Browser または Worker で true |
| AppGlobal.env.isWorker   | Worker で true |
| AppGlobal.env.isNode     | Node.js で true |
| AppGlobal.env.isNW       | NW.js で true |
| AppGlobal.env.isElectron | Electron で true |

```
import { AppGlobal } from "./AppGlobal.js";

let env = AppGlobal.env;

if (env.isElectron || env.isNW) {
    ...
} else if (env.isBrowser) {
    ...
}
```
