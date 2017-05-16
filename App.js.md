App の Bootstrap ファイルです。

App の初期設定と起動処理を行います。

```js
import { AppGlobal } from "./AppGlobal.js";
import { map } from "./map.js"; // ここは実際の処理に合わせて書き換えてください

AppGlobal.flags.set({ debug: 2, verify: 1, verbose: 0 });
AppGlobal.vars.publish();

map.init(); // ここは実際の処理に合わせて書き換えてください
```
