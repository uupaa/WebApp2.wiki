このエントリでは rollup.js で遭遇するコンパイルエラー/実行時エラーとその回避方法について説明しています。

## bubble(ES6 to ES5)

bubble で ES6 のコードを ES5 に変換する際に遭遇した不具合です。

1. Spread syntax `[...NodeList]` が正しく変換されない場合は Array.from() で代替えし回避します。

  ```js
  // source code
  const nodeList = [...document.body.querySelectorAll("div")]; // -> [<div>, <div>, ...]
  Array.isArray(nodeList) // -> true
  nodeList.length         // -> 134

  // bubble(ES6 -> ES5)
  var nodeList = [].concat( document.body.querySelectorAll("div") ); // -> [NodeList]
  Array.isArray(nodeList) // -> true
  nodeList.length         // -> 1
  nodeList[0].length      // -> 134

  // workaround
  const nodeList = Array.from(document.body.querySelectorAll("div")); // -> [<div>, <div>, ...]
  Array.isArray(nodeList) // -> true
  nodeList.length         // -> 134
  ```

