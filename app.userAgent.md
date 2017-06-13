app.userAgent は、UserAgent の動作環境に関する情報を提供する UserAgent class のインスタンスです。

[Document](#document),
[OS](#os),
[Browser](#browser),
[Runtime](#runtime),
[Device](#device),
[WebView](#webview),
[WebGL](#webgl), [Network](#network) に関する情報を提供します。

```js
import { app } from "./App.js";

app.userAgent.cache            // -> { ios, mac, android, ... language }
// --- OS ---
app.userAgent.ios              // -> true
app.userAgent.mac              // -> false
app.userAgent.android          // -> false
app.userAgent.windows          // -> false
app.userAgent.osName           // -> "iOS"
app.userAgent.osVersion        // -> "8.1.0"
// --- Browser ---
app.userAgent.ie               // -> false
app.userAgent.edge             // -> false
app.userAgent.firefox          // -> false
app.userAgent.chrome           // -> false
app.userAgent.safari           // -> true
app.userAgent.silk             // -> false
app.userAgent.aosp             // -> false
app.userAgent.webkit           // -> true
app.userAgent.chromium         // -> false
app.userAgent.baseBrowser      // -> "WebKit"
app.userAgent.browserName      // -> "Safari"
app.userAgent.browserVersion   // -> "8.0.0"
// --- Runtime ---
app.userAgent.pc               // -> false
app.userAgent.mobile           // -> true
app.userAgent.browser          // -> true
app.userAgent.worker           // -> false
app.userAgent.node             // -> false
app.userAgent.nw               // -> false
app.userAgent.electron         // -> false
// --- Device ---
app.userAgent.ipod             // -> false
app.userAgent.ipad             // -> false
app.userAgent.iphone           // -> true
app.userAgent.kindle           // -> false
app.userAgent.deviceName       // -> "iPhone 5"
app.userAgent.touch3D          // -> false
// --- Other ---
app.userAgent.gl               // -> { type:"webgl", version:"...", vendor:"..." renderer:"...", maxTextureSize:4096 }
app.userAgent.net              // -> { type:String, effectiveType:String, downlinkMax:Number, downlink:Number, rtt:Number }
app.userAgent.webview          // -> false
app.userAgent.userAgent        // -> "Mozilla/5.0 (iPhone; CPU iPhone OS 8_1 like Mac OS X) AppleWebKit/600.1.4 (KHTML, like Gecko) Version/8.0 Mobile/12B411 Safari/600.1.4"
app.userAgent.language         // -> "ja"
```

# Cache

app.userAgent.cache は分析済みの情報を保持するオブジェクトを返します。

```js
app.userAgent.cache // -> {
                    //    ios,
                    //    mac,
                    //    android,
                    //    windows,
                    //    osName,
                    //    osVersion,
                    //    ie,
                    //    edge,
                    //    firefox,
                    //    chrome,
                    //    safari,
                    //    silk,
                    //    aosp,
                    //    webkit,
                    //    chromium,
                    //    baseBrowser,
                    //    browserName,
                    //    browserVersion,
                    //    pc,
                    //    mobile,
                    //    browser,
                    //    worker,
                    //    node,
                    //    nw,
                    //    electron,
                    //    ipod,
                    //    ipad,
                    //    iphone,
                    //    kindle,
                    //    deviceName,
                    //    touch3D,
                    //    gl,
                    //    net,
                    //    webview,
                    //    userAgent,
                    //    language,
                    // }
```

# Document

## app.userAgent.onready

app.userAgent.onready は Document が利用可能なタイミングでコールバックする関数(**fn**)を登録できます。document.addEventListener("DOMContentLoaded", fn) または window.onload = fn; 相当の機能として利用できます。

- document オブジェクトが存在する ブラウザ や NW.js, Electron といった環境では `/interactive|complete/.test(document.readyState) === true` が成立したタイミングでコールバックします
    - `app.userAgent.onready = fn` を実行時に既に成立していた場合は即座にコールバックします
- document オブジェクトが存在しない Node.js や Worker 環境では、即座にコールバックします。

```js
app.userAgent.onready = () => {
  app.userAgent.onready = null;
  console.log("DOMContentLoaded or window.onload");
};
```


# OS

## app.userAgent.ios
## app.userAgent.mac
## app.userAgent.android
## app.userAgent.windows

該当する OS で true になります。

```js
app.userAgent.ios      // -> true
app.userAgent.mac      // -> false
app.userAgent.android  // -> false
app.userAgent.windows  // -> false
```

## app.userAgent.osName

OS名です。

`"iOS"`, `"Mac"`, `"Android"`, `"Windows"`, `"Chrome OS"`, `"Firefox OS"` または `""` になります。

## app.userAgent.osVersion

Android, iOS, Windows, macOS の OSバージョン番号です。

- SemVerFormat(`Major.Minor.Patch`) です
- Kindle は Android OS のバージョンを返します
- 不明な OS は `"0.0.0"` になります

```js
app.userAgent.osVersion                // -> "4.4.2"
parseFloat( app.userAgent.osVersion )  // -> 4.4
parseInt( app.userAgent.osVersion )    // -> 4
```








# Browser

## app.userAgent.ie
## app.userAgent.edge
## app.userAgent.firefox
## app.userAgent.chrome
## app.userAgent.safari
## app.userAgent.silk
## app.userAgent.aosp
## app.userAgent.webkit
## app.userAgent.chromium

該当するブラウザで true になります。

以下は **app.userAgent.browserName** と各プロパティの対応状況です。

- silk はベースとなるブラウザにより、webkit または chromium が true になります(どちらか一方のみtrueになります)
- aosp は Android 4.4 未満に搭載されていた WebKit ベースのブラウザで true になります

| browserName      | ie   | edge | firefox | chrome | safari | silk | aosp | webkit | chromium | browserName      |
|------------------|------|------|---------|--------|--------|------|------|--------|----------|------------------|
| "IE"             | true |      |         |        |        |      |      |        |          | "IE"             |
| "Edge"           |      | true |         |        |        |      |      |        |          | "Edge"           |
| "Firefox"        |      |      | true    |        |        |      |      |        |          | "Firefox"        |
| "Chrome"         |      |      |         | true   |        |      |      |        | true     | "Chrome"         |
| "Safari"         |      |      |         |        | true   |      |      | true   |          | "Safari"         |
| "Silk"           |      |      |         |        |        | true |      | true   | true     | "Silk"           |
| "AOSP"           |      |      |         |        |        |      | true | true   |          | "AOSP"           |
| "WebKit"         |      |      |         |        |        |      |      | true   |          | "WebKit"         |
| "Chrome for iOS" |      |      |         |        |        |      |      | true   |          | "Chrome for iOS" |
| ""               |      |      |         |        |        |      |      |        |          | ""               |

```js
app.userAgent.safari // -> true
app.userAgent.webkit // -> true
```

## app.userAgent.baseBrowser

ベースとなるブラウザ名です。`"Chromium"`, `"Firefox"`, `"IE"`, `"Edge"`, `"WebKit"` または `""` のいずれかになります。

## app.userAgent.browserName

ブラウザ名です。判別出来ない場合は空文字列 `""` になります。

以下は app.userAgent.browserName と app.userAgent.baseBrowser の対応状況です。

| browserName               | baseBrowsers               | ブラウザ候補                                                    |
|---------------------------|----------------------------|-----------------------------------------------------------------|
| "Chrome"                  | "Chromium"                 | - Chrome<br>- Android System WebView<br>- Chromium based Browser<br>- Chrome for Android<br>- Samsung Browser |
| "Firefox"                 | "Firefox"                  | - Firefox                                                       |
| "IE"                      | "IE"                       | - Internet Explorer (IE 6/7/8/9/10/11)                          |
| "Edge"                    | "Edge"                     | - Microsoft Edge                                                |
| "AOSP"                    | "WebKit"                   | - AOSP browser (Android 2.x - 4.3)                              |
| "Safari"                  | "WebKit"                   | - Mac Safari<br>- Mobile Safari                                 |
| "WebKit"                  | "WebKit"                   | - WebKit based browser (exclude Safari and AOSP)                |
| "Chrome for iOS"          | "WebKit"                   | - Chrome for iOS (UIWebKit / WKWebKit based)                    |
| "Silk"                    | "WebKit" or<br>"Chromium"  | - Amazon Silk browser (WebKit or Chromium based)                |
| ""                        | ""                         | Unknown                                                         |


## app.userAgent.browserVersion

ブラウザのバージョン番号です。SemVerFormat です。取得出来ない場合は `"0.0.0"` になります。

```js
app.userAgent.browserVersion                // -> "30.0.0"
parseFloat( app.userAgent.browserVersion )  // -> 30.0
parseInt( app.userAgent.browserVersion )    // -> 30
```





# Runtime

## app.userAgent.pc

PCで true になります。

app.userAgent.pc が true の時、app.userAgent.mobile は false になります。

## app.userAgent.mobile

モバイル環境(Android, iOS, Windows Phone, Feature Phone) で true になります。

app.userAgent.mobile が true の時、app.userAgent.pc は false になります。

## app.userAgent.browser
## app.userAgent.worker
## app.userAgent.node
## app.userAgent.nw
## app.userAgent.electron

[動作環境の判別結果](Runtime-Detection)が格納されています。

| values                 |                                 |
|------------------------|---------------------------------|
| app.userAgent.browser  | browser の Main スレッドで true |
| app.userAgent.worker   | worker で true                  |
| app.userAgent.node     | node.js で true                 |
| app.userAgent.nw       | nw.js で true                   |
| app.userAgent.electron | electron で true                |

```js
if (app.userAgent.electron || app.userAgent.nw) { // Electron または NW.js
    ...
} else if (app.userAgent.browser || app.userAgent.worker) { // Browser または Worker
    ...
}
```









# Device

## app.userAgent.ipod
## app.userAgent.ipad
## app.userAgent.iphone
## app.userAgent.kindle

該当するデバイスで true になります。

```js
app.userAgent.ipod   // -> false
app.userAgent.ipad   // -> false
app.userAgent.iphone // -> true
app.userAgent.kindle // -> false
```

## app.userAgent.deviceName

Android と iOS のデバイス名です。

```js
app.userAgent.deviceName // -> "iPhone 5s"
```

- 一部の iOS デバイスは正しく判定できません
- iOSのOS設定で拡大表示/互換表示がONになっている場合は1サイズ下のデバイスとして検出される場合があります
- 未知のiOSデバイスや発売されたばかりのiOSデバイスは `"iPhone x"`, `"iPad x"`, `"iPod x"` といった特殊なデバイス名を返す場合があります

| iOS device name      | app.userAgent.deviceName | 拡大表示/互換表示中 |
|----------------------|------------------|---------------------|
| iPhone 7 Plus        | "iPhone 7 Plus"  | **"iPhone 7"**      |
| iPhone 7             | "iPhone 7"       | ->                  |
| iPhone SE            | "iPhone SE"      | ->                  |
| iPhone 6s Plus       | "iPhone 6s Plus" | **"iPhone 6s"**     |
| iPhone 6s            | "iPhone 6s"      | **"iPhone SE"**     |
| iPhone 6 Plus        | "iPhone 6 Plus"  | **"iPhone 6"**      |
| iPhone 6             | "iPhone 6"       | **"iPhone 6"**      |
| iPhone 5s            | "iPhone 5s"      | ->                  |
| iPhone 5c            | **"iPhone 5"**   | ->                  |
| iPhone 5             | "iPhone 5"       | ->                  |
| iPhone 4s            | "iPhone 4s"      | ->                  |
| iPhone 4             | "iPhone 4"       | ->                  |
| iPhone 3GS           | "iPhone 3GS"     | ->                  |
| iPhone 3G            | "iPhone 3G"      | ->                  |
| iPad Pro 12.9        | "iPad Pro 12.9"  | ->                  |
| iPad Pro 10.5        | "iPad Pro 10.5"  | ->                  |
| iPad Pro 9.7         | "iPad Pro 9.7"   | ->                  |
| iPad Pro             | "iPad Pro"       | ->                  |
| iPad Air 2           | "iPad Air 2"     | ->                  |
| iPad Air             | "iPad Air"       | ->                  |
| iPad 5               | "iPad 5"         | ->                  |
| iPad 4               | "iPad 4"         | ->                  |
| iPad 3               | "iPad 3"         | ->                  |
| iPad 2               | "iPad 2"         | ->                  |
| iPad                 | **"iPad 2"**     | ->                  |
| iPad mini 4          | "iPad mini 4"    | ->                  |
| iPad mini 3          | "iPad mini 3"    | ->                  |
| iPad mini 2          | "iPad mini 2"    | ->                  |
| iPad mini            | **"iPad 2"**     | ->                  |
| iPod touch 6         | "iPod touch 6"   | ->                  |
| iPod touch 5         | "iPod touch 5"   | ->                  |
| iPod touch 4         | "iPod touch 4"   | ->                  |
| iPod touch 3         | "iPod touch 3"   | ->                  |
| unknown iPhone       | "iPhone x"       | ->                  |
| unknown iPad         | "iPad x"         | ->                  |
| unknown iPod         | "iPod x"         | ->                  |

## app.userAgent.touch3D

3D Touch が利用可能なデバイスで true になります。

以下のデバイスで true になります。

- iPhone
    - iPhone 6s
    - iPhone 6s Plus
    - iPhone 7
    - iPhone 7 Plus
- iPad
    - iPad Pro (iOS 10 + Apple pencil)
    - iPad Pro 9.7inch (iOS 10 + Apple pencil)

```js
app.userAgent.touch3D // -> true
```


# WebView

## app.userAgent.webView

WebView でページを表示している場合に true になります。

| type                   | OS      | Facebook | Twitter | Line | その他 |    |
|------------------------|---------|----------|----------|------|-------|----|
| WKWebView              | 8以上   | ✅ | ✅ | ✅ | 🉑 | 判別できます |
| UIWebView              |         | ✅ | ✅ | ✅ | 🉑 | 判別できます |
| Chromium<br>WebView    | 4.4以上 | ✅ | ✅ | ✅ | 🉑 | 判別できます |
| AOSP/WebKit<br>WebView | 4.3未満 | ❌ | ❌ | ❌ | ❌ | 判別不能です<br />常にfalseになります |

```js
app.userAgent.webView // -> true
```

[WebView Examples](https://github.com/uupaa/UserAgent.js/wiki/WebViewExamples)


# WebGL

## app.userAgent.gl

WebGL の情報を返します。

```js
app.userAgent.gl // -> {
                 //   type: "webgl2",
                 //   version: "WebGL 2.0 (OpenGL ES 3.0 Chromium)",
                 //   vendor: "Intel Inc.",
                 //   renderer: "Intel(R) Iris(TM) Graphics 550",
                 //   maxTextureSize: 16384
                 // }
```

# Network

Network に関する現在の情報を返します。

戻り値の詳細は http://wicg.github.io/netinfo/ を参照してください。

```js
app.userAgent.net // -> {
                  //   type:           "unknown",
                  //   effectiveType:  "",
                  //   downlinkMax:    0,
                  //   downlink:       0,
                  //   rtt:            0,
                  // }
```

downlink と rtt の値が変化した際に通知を受け取るには `app.userAgent.onnetworkchange = (event) => {}` を使用します。

```js
app.userAgent.onnetworkchange = (event) => {
  console.dir( app.userAgent.net ); // 変化後の値をdump
};
```


# Other

## app.userAgent.userAgent

判別に使用した userAgent を格納しています。ブラウザでは、navigator.userAgent の値になります。

```js
app.userAgent.userAgent // -> "Mozilla/5.0 (Linux; Android 4.3; Nexus 7 Build/JWR66N) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/27.0.1453.111 Safari/537.36";
```

[UserAgent examples](https://github.com/uupaa/UserAgent.js/wiki/UserAgentExamples)

## app.userAgent.language

`navigator.language` (*"language-cultureCode"* フォーマットの文字列) から language 部分を取り出した物になります。

| navigator.language | app.userAgent.language |
|--------------------|----------|
| "en-US"            | "en"     |
| "ja-JP"            | "ja"     |

```js
app.userAgent.language // -> "en"
```

## app.userAgent.has

app.userAgent.has(**property**:String):Boolean は property が存在する場合に true を返します。

```js
app.userAgent.osName               // -> "Android"
app.userAgent.osVersion            // -> "4.4.0"

app.userAgent.has("osName");       // -> true
```

## app.userAgent.get

app.userAgent.get(**property**:String):Any は property が存在する場合に、対応する value を返します。

```js
app.userAgent.osName               // -> "Android"
app.userAgent.osVersion            // -> "4.4.0"

app.userAgent.get("osName");       // -> "Android"
app.userAgent.get("osVersion");    // -> "4.4.0"
```


