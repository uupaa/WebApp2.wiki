App のグローバルな設定と、グローバル変数を管理するファイルです。

```js
var flags = {
  debug:    0, // vars publish to global ( window.vars[key] = value )
  verify:   0, // type assert
  verbose:  0, // verbose mode
  set: function(options = { debug: false, verify: false, verbose: false }) {
    this.debug = options.debug;
    this.verify = options.verify;
    this.verbose = options.verbose;
    Object.freeze(this);
  },
};

var vars = {
  publish: () => {
    if (flags.publish) {
      window.vars = vars;
    }
  },
};

export var app_global = {
  flags: flags,
  vars: vars,
};
```