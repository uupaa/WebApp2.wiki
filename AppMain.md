AppMain.js は WebApp の Bootstrap ファイルです。

WebApplication の初期設定と起動処理を簡潔に記述する場所になります。

```js
import { app } from "./App.js";
import { MapView } from "./MapView/MapView.js";

app.verbose = 2;
app.debug = 2;
app.init(() => {
  console.log("Hello WebApp/2");

  let mapView = new MapView();
  mapView.load();
});
```
