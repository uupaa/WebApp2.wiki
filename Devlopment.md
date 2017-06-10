このエントリでは、WebApp/2 をベースにした独自の WebApp 開発を進める手順を説明します。

> [必要なソフトウェアのインストールと設定](Install-and-Setup) がまだの方は、先にそちらを行ってください。  
> ここから先は環境構築が完了しているものとして話を進めます。

AppMain.js をエディタで開き構造を把握してください。WebApp の肉付けを AppMain.js に行っていきます。

```js
import { app } from "./App.js";

app.verbose = 2;
app.debug = 2;
app.init(() => { // DOMContentLoaded でコールバックされます
  console.log("Hello WebApp/2");
});
```

TODO: ここにサンブル WebApp の説明を追加する