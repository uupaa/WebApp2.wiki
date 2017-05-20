App.js は WebApp/2 の Bootstrap ファイルです。

WebApplication の初期設定と起動処理を簡潔に記述するための場所になります。

```js
import { AppGlobal } from "./AppGlobal.js";
import { UserAgent } from "./modules/UserAgent.js";

AppGlobal.flags.set({ debug: 2, verbose: 2 });
AppGlobal.env.ua = new UserAgent();

console.log("Hello WebApp/2");
console.log(AppGlobal.env.ua.USER_AGENT);
```
