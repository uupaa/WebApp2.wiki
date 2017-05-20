App.js は WebApp/2 の Bootstrap ファイルです。

WebApplication の初期設定と起動処理を簡潔に記述する場所です。

```js
import { AppGlobal } from "./AppGlobal.js";
import { YourWebAppModules } from "./YourWebAppModules";

AppGlobal.flags.set({ debug: 2, verbose: 0 });

// WebApplication 構築処理
  :
  :
```
