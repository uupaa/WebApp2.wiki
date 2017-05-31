## Install

[Chrome Canary](https://www.google.co.jp/chrome/browser/canary.html) の Version 60 以上をインストールします。

## ESModules を有効にする

デフォルトの状態では ESModules は利用できません。設定を変更する必要があります。

Chrome Canary の アドレスバーに  
`chrome://flags/#enable-experimental-web-platform-features`  
とタイプし、 **Experimental Web Platform features** の **有効にする** をクリックしたあとに **今すぐ再起動** をクリックしてください。


![](https://gyazo.com/4ac9c35b979953aa0271566105c3c30f.png)

## Chromium Development Calendar

2017/08/01 頃になると Chrome Version 60 が stable チャネルにも[配布されます(される予定です)](https://www.chromium.org/developers/calendar)。

Stable として配布される頃には `chrome://flags/#enable-experimental-web-platform-features` の設定も不要になっているかもしれません。