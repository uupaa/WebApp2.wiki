このエントリでは、WebApp/2 に使われている Global Object を取得する Idiom(トリック) について解説しています。

WebApp/2 は Browser, Worker, Node.js, NW.js, Electron など様々な環境で動作します。
この様々な環境で動作する JavaScript を実現するためには、Global Object を獲得し、その環境で利用可能なAPIを知る必要があります。

## WebApp/2 GlobalObject Idiom

様々な環境で Global Object を取得する Idiom を WebApp/2 GlobalObject Idiom と呼びます。

```js
const GlobalObject = (this || 0).self || (typeof self !== "undefined") ? self : global;
```

このコードは以下のように動作します(scope は WorkerGlobalScope です)

| platform           | this   | self   | global | expression and result |
|--------------------|--------|--------|--------|-----------------------|
| Browser            | window | window |        | `(this ││ 0).self ││ (true) ? window : undefined`<br />→ `(window).self ││ window`<br />→ `window.self ││ window`<br />→ Window Object |
| ESModules          |        | window |        | `(undefined ││ 0).self ││ (true) ? window : undefined`<br />→ `(0).self ││ window`<br />→ `undefined ││ window`<br />→ Window Object |
| Worker             | scope  | scope  |        | `(scope ││ 0).self ││ (true) ? scope : undefined`<br />→ `(scope).self ││ scope`<br />→ `scope.self ││ scope`<br />→ WorkerGlobalScope Object |
| Node.js            | global |        | global | `(global ││ 0).self ││ (false) ? undefined : global`<br />→ `(global).self ││ global`<br />→ `undefined ││ global`<br />→ Global Object |
| Electron<br>main   |        |        | global | `(undefined ││ 0).self ││ (false) ? undefined : global`<br />→ `(0).self ││ global`<br />→ `undefined ││ global`<br />→ `global`<br />→ Global Object |
| Electron<br>render | window | window | global | `(window ││ 0).self ││ (true) ? self : undefined`<br />→ `(window).self ││ self`<br />→ `window.self ││ self`<br />→ Window Object |
| NW.js<br>node<br>context    | global | global | global | `(global ││ 0).self ││ (true) ? global : global`<br />→ `(GLOBAL).self ││ global`<br />→ `undefined ││ global`<br />→ Global Object |
| NW.js<br>browser<br>context | window | window |        | `(window ││ 0).self ││ (true) ? window : undefined`<br />→ `(window).self ││ window `<br />→ `window.self ││ window`<br />→ Window Object |


