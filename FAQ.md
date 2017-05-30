このエントリでは「このような場合はどうすれば?」といった疑問や質問について解答していきます。

## ファイルを事前に統合したい

[rollup.js](rollup.js) を使って npm 由来のレガシーなコード(ES5/ES6)と ESModules(ES6) で書かれたコードを事前に結合することができます。

Bable + webpack や Bable + Browserify の組み合わせでも同様の事は可能にみえますが、現状ではその道は[大変険しい](https://mae.chab.in/archives/2849)ようですので、おすすめしません。

## ブラウザキャッシュをOFFにしたい

`import { ... } from "..."` で読み込まれる js はブラウザにキャッシュされるため、タイミングによっては古いファイルをロードすることがあります。

何をテストしているのかわからない状態を避けるため、開発中はブラウザのキャッシュをOFFにしておいてください。

Chrome でキャッシュをOFFにするには、 DevTools の Network tab で [x] Disable cache をチェックします。

![](https://gyazo.com/97b925787c43525b5aa1673b6ccd47d7.png)

## CORS で失敗する

[CORS](CORS)を参照してください。
