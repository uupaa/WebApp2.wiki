このエントリでは「このような場合はどうすれば?」といった疑問や質問について解答していきます。

## ファイルを事前に統合したい

[Babel](https://babeljs.io/) は import 構文を使ったコードを CommonJS 形式に変換することができるため、
Bable + [webpack](https://webpack.github.io/) か Bable + [Browserify](http://browserify.org/) の組み合わせを使うことで、事前統合が可能なはずですが、現状ではその道は[大変険しい](https://mae.chab.in/archives/2849)ようです。

追加情報がありましたら、ここにその方法を追記していきます。

## ブラウザキャッシュをOFFにしたい

`import { ... } from "..."` で読み込まれる js はブラウザにキャッシュされるため、タイミングによっては古いファイルをロードすることがあります。

何をテストしているのかわからない状態を避けるため、開発中はブラウザのキャッシュをOFFにしておいてください。

Chrome でキャッシュをOFFにするには、 DevTools の Network tab で [x] Disable cache をチェックします。

![](https://gyazo.com/97b925787c43525b5aa1673b6ccd47d7.png)

## CORS で失敗する

[CORS対策](Avoid-CORS)を参照してください。
