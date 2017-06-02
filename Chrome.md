## Install

[Chrome Canary](https://www.google.co.jp/chrome/browser/canary.html) の Version 60 以上をインストールします。

Chrome Canary は開発者向けの Chrome で Chrome とは別の場所にインストールされます。

インストールが終わったら ESModules を有効にしてください

## ESModules を有効にする

デフォルトの状態では ESModules は利用できません。設定を変更する必要があります。

Chrome Canary の アドレスバーに  
`chrome://flags/#enable-experimental-web-platform-features`  
とタイプし、 **Experimental Web Platform features** の **有効にする** をクリックしたあとに **今すぐ再起動** をクリックしてください。


![](https://gyazo.com/4ac9c35b979953aa0271566105c3c30f.png)

## CORS を無効にする

`open -a Google\ Chrome\ Canary --args --allow-cross-origin-auth-prompt --disable-web-security --user-data-dir ~/ --flag-switches-begin --enable-experimental-web-platform-features --flag-switches-end`

## Chrome for Android と ESModules

ESModules は Chrome Canary Version 60 だけではなく [Chrome for Android](https://play.google.com/store/apps/details?id=com.chrome.canary&hl=ja) でも動作します。

## Chromium Development Calendar

[Chromium Development Calendar](https://www.chromium.org/developers/calendar) によると
Chrome Version 60 は 2017/08/01 頃に Stable チャネルで一般に配布される予定です。

Stable として配布される頃には `chrome://flags/#enable-experimental-web-platform-features` の設定も不要になっているかもしれません。