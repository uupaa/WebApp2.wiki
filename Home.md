Docker + HTTP/2 + ESModules を合わせて使う事で、 Webフロントエンドのプログラミングは劇的にシンプルになります。
合わせて、これまで主流だったワークアラウンドな手法(transpile, bundle)は今後はそれほど重要ではなくなっていきます。


- HTTP/2: 新しいHTTPの仕様。接続を維持したまま連続でデータを送受信できる。速くて無駄がない
- ESModules: 新しいJavaScriptの仕様の一部。import と export キーワードを使い、他の言語のようにプログラミングが可能になる
- transpile: ES6 や TypeScript を古いブラウザでも動作するように変換する
- bundle: 復数のjsを一つのファイルに結合する。 Webpackのように css や png をBase64化して埋め込むツールもある

この wiki ではその方法について説明していきます。
