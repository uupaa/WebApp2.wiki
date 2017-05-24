このエントリでは動作環境の特定方法と、  
その結果を格納した app.userAgent.{ [browser](app.userAgent#appuseragentbrowser) |
[worker](app.userAgent#appuseragentworker) | [node](app.userAgent#appuseragentnode) | [nw](app.userAgent#appuseragentnw) | [electron](app.userAgent#appuseragentelectron) } について説明します。

## Runtim detection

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

> GlobalObject の求め方は [WebApp/2 GlobalObject Idiom](GlobalObject) を参照してください。

```js
const GlobalObject     = (this || 0).self || (typeof self !== "undefined") ? self : global;

const hasGlobal        = !!(GlobalObject.global);              // Node.js, NW.js, Electron
const processType      = !!((GlobalObject.process || 0).type); // Electron(render or main)
const nativeTimer      = !!(/native/.test(setTimeout));        // Node.js, Electron(main)

const worker           = !hasGlobal && ("WorkerLocation" in GlobalObject);      // Worker
const browser          = !hasGlobal && !worker && ("document" in GlobalObject); // Browser
const node             =  hasGlobal && !processType && !nativeTimer;            // Node.js
const nw               =  hasGlobal && !processType &&  nativeTimer;            // NW.js
const electron         =  hasGlobal &&  processType;                            // Electron(render or main)

app.userAgent.browser  = browser;
app.userAgent.worker   = worker;
app.userAgent.node     = node;
app.userAgent.nw       = nw;
app.userAgent.electron = electron;
```
