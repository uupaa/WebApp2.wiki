Docker + HTTP/2 + ESModules を合わせて使う事で、 Webフロントエンドのプログラミングは劇的にシンプルになります。  
合わせて、これまで主流だったワークアラウンドな手法(transpile, bundle)は今後はそれほど重要ではなくなっていきます。

この wiki ではその方法について説明していきます。


## keyword

- HTTP/2: 新しいHTTPの仕様。接続を維持したまま連続でデータを送受信できる。速くて無駄がない
- ESModules: ES6 で追加された仕様。import と export キーワードを使い、他の言語のようにプログラミングが可能になる
- transpile: ES6 や TypeScript を古いブラウザでも動作するように ES5 に変換する
- bundle: 復数のjsを一つのファイルに結合する。 Webpackのように js に css や png を Base64 化して埋め込むツールもある
