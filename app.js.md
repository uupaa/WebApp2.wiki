App の Bootstrap ファイルです。

App の初期設定と起動処理を行います。

```js
import { app_global } from "./app_global.js";
import { map } from "./map.js"; // ここは実際の処理に合わせて書き換えてください

app_global.flags.set({ debug: 2, verify: 1, verbose: 0 });
app_global.vars.publish();

map.init(); // ここは実際の処理に合わせて書き換えてください
```
