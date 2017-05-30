このエントリでは、WebApp/2 に使われている Global Object を取得する Idiom(トリック) について解説しています。

WebApp/2 は Browser, Worker, Node.js, NW.js, Electron など様々な環境で動作します。
この様々な環境で動作する JavaScript を実現するためには、Global Object を獲得し、その環境で利用可能なAPIを知る必要があります。

## WebApp/2 GlobalObject Idiom

様々な環境で Global Object を取得する Idiom を WebApp/2 GlobalObject Idiom と呼びます。

```js
const GlobalObject = (typeof self !== "undefined") ? self : global;
```

このコードは以下のように動作します(scope は WorkerGlobalScope です)

| platform                    | self   | global | expression and result |
|-----------------------------|--------|--------|-----------------------|
| Browser                     | window |        | `(true) ? window : undefined`<br />→ Window Object |
| ESModules                   | window |        | `(true) ? window : undefined`<br />→ Window Object |
| Worker                      | scope  |        | `(true) ? scope : undefined`<br />→ WorkerGlobalScope Object |
| Node.js                     |        | global | `(false) ? undefined : global`<br />→ Global Object |
| Electron<br>main            |        | global | `(false) ? undefined : global`<br />→ Global Object |
| Electron<br>render          | window | global | `(true) ? window : undefined`<br />→ Window Object |
| NW.js<br>node<br>context    | global | global | `(true) ? global : global`<br />→ Global Object |
| NW.js<br>browser<br>context | window |        | `(true) ? window : undefined`<br />→ Window Object |



