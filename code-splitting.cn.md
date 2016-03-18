For big web apps it's not efficient to put all code into a single file, especially if some blocks of code are only required under some circumstances.

对于大型web应用来说，将所有代码都放进一个文件里面是低效的，尤其是有些代码只在某种情况下需要用到。

Webpack has a feature to split your codebase into "chunks" which are loaded on demand. Some other bundlers call them "layers", "rollups", or "fragments". This feature is called "code splitting". 

webpack有个特性可用来将你的代码库分割成chunk（块）以按需加载。其他打包工具将其称为"layers", "rollups", 或者 "fragments"。webpack的这个特性叫作“代码分割”。

It's an opt-in feature. You can define split points in your code base. Webpack takes care of the dependencies, output files and runtime stuff.

这是一个可选功能。你可以在你的代码库里定义分割点。 Webpack负责处理依赖，文件输出以及运行时的事情  。

To clarify a common misunderstanding: Code Splitting is not just about extracting common code into a shared chunk. The more notable feature is that Code Splitting can be used to split code into an **on demand** loaded chunk. This can keep the initial download small and downloads code on demand when requested by the application.

澄清一个常见误解：代码分割不只是提取公共代码到共享块。更值得关注的特点是，代码分割可用于将代码分成一个**按需加载**块。这可以保证初始下载流量小，并在应用请求时按需加载代码。

## Defining a split point
## 定义分割点

AMD and CommonJs specify different methods to load code on demand. Both are supported and act as split points:

AMD和CommonJS定义了不同的方法来按需加载代码。两者都被支持，并视作分割点：

### CommonJs: `require.ensure`

``` javascript
require.ensure(dependencies, callback)
```

The `require.ensure` method ensures that every dependency in `dependencies` can be synchronously required when calling the `callback`. `callback` is called with the `require` function as parameter.

`require.ensure`方法确保了`dependencies`中每个dependency在调用`callback`时可以同步引用到。 `callback`调用时，`require`函数被注入作为参数。

Example:

``` javascript
require.ensure(["module-a", "module-b"], function(require) {
	var a = require("module-a");
	// ...
});
```

Note: `require.ensure` only loads the modules, it doesn't evaluate them.

注意：`require.ensure`只加载模块，它并没有执行。

### AMD: `require`

The AMD spec defines an asynchronous `require` method with this definition:

AMD规范定义了一个异步的`require`方法：

``` javascript
require(dependencies, callback)
```

When called, all `dependencies` are loaded and the `callback` is called with the exports of the loaded `dependencies`.

当被调用时，所有`dependencies`都被加载，`callback`被调用时会被注入加载了的`dependencies`的输出值。

Example:

``` javascript
require(["module-a", "module-b"], function(a, b) {
	// ...
});
```

Note: AMD `require` loads and evaluate the modules. In webpack modules are evaluated left to right.

注意：AMD的`require`会加载并执行模块。在webpack中模块被从左到右依次执行。

Note: It's allowed to omit the callback.

注意：忽略回调函数是允许的。

### ES6 Modules
### ES6 模块

**tldr: Webpack doesn't support es6 modules, use `require.ensure` or `require` directly depending on which module format your transpiler creates.**

**tl;dr(太长不要看)：webpack并不支持es6模块，使用`require.ensure`或`require`中哪一个直接取决于transpiler（转译器）创建的模块格式**

Webpack `1.x.x` (coming in `2.0.0`!) does not natively support or understand ES6 modules. However, you can get around that by using a transpiler, like Babel, to turning the ES6 `import` syntax into CommonJs or AMD modules. This approach is effective but has one important caveat for dynamic loading.

Webpack`1.x.x`（`2.0.0`快来了！）本身并不支持或理解ES6模块。但是，你可以通过使用transpiler，像`Babel`，以将ES6`import`语法转换成到CommonJS的或AMD模块。这种方法是有效的，但是对动态加载有一点重要缺陷。

The module _syntax_ addition (`import x from 'foo'`) is intentionally designed to be _statically_ analyzable, which means that you cannot do dynamic imports.

新增的模块语法(`import x from 'foo'`)是有意设计成可静态分析的。这意味着你不能动态引入模块。

```javascript
// INVALID!!!!!!!!!
['lodash', 'backbone'].forEach(name => import name )
```

Luckily, there is a JavaScript API "loader" specification being written to handle the dynamic use case: `System.load` (or `System.import`). This API will be the native equivalent to the above `require` variations. However, __most transpilers do not support converting `System.load` calls to `require.ensure`__ so you have to do that directly if you want to make use of dynamic code splitting.

辛运的是，有个Javascript API "loader"的规范在修订中，以处理动态场景：`System.load` (or `System.import`)。这个API本质上等价于上述的`require`变体。但是，大部分转译器不支持将`System.load` 的调用转换成 `require.ensure`，所以如果你想使用动态代码分割，你需要自己手动转换。

```javascript
//static imports
import _ from 'lodash'

// dynamic imports
require.ensure([], function(require) {
  let contacts = require('./contacts')
})
```

## Chunk content
## 块的内容

All dependencies at a split point go into a new chunk. Dependencies are also recursively added.

一个分割点的所有依赖都存入一个新的块。依赖会递归地添加。

If you pass a function expression (or bound function expression) as callback to the split point, webpack automatically puts all dependencies required in this function expression into the chunk too.

如果你传入一个函数表达式（或约​​束函数表达式）作为分割点的回调函数，webpack自动将该表达式内用到的依赖都放进该块。

## Chunk optimization

If two chunks contain the same modules, they are merged into one. This can cause chunks to have multiple parents.

If a module is available in all parents of a chunk, it's removed from that chunk.

If a chunk contains all modules of another chunk, this is stored. It fulfills multiple chunks.



## Chunk loading

Depending on the configuration option `target` a runtime logic for chunk loading is added to the bundle. I. e. for the `web` target chunks are loaded via jsonp. A chunk is only loaded once and parallel requests are merged into one. The runtime checks for loaded chunks whether they fulfill multiple chunks.



## Chunk types

### Entry chunk

An entry chunk contains the runtime plus a bunch of modules. If the chunk contains the module `0` the runtime executes it. If not, it waits for chunks that contains the module `0` and executes it (every time when there is a chunk with a module `0`).

### Normal chunk

A normal chunk contains no runtime. It only contains a bunch of modules. The structure depends on the chunk loading algorithm. I. e. for jsonp the modules are wrapped in a jsonp callback function. The chunk also contains a list of chunk id that it fulfills.

### Initial chunk (non-entry)

An initial chunk is a normal chunk. The only difference is that optimization treats it as more important because it counts toward the initial loading time (like entry chunks). That chunk type can occur in combination with the `CommonsChunkPlugin`.



## Split app and vendor code

To split your app into 2 files, say `app.js` and `vendor.js`, you can `require` the vendor files in `vendor.js`. Then pass this name to the `CommonsChunkPlugin` as shown below.

``` javascript
var webpack = require("webpack");

module.exports = {
  entry: {
    app: "./app.js",
    vendor: ["jquery", "underscore", ...],
  },
  output: {
    filename: "bundle.js"
  },
  plugins: [
    new webpack.optimize.CommonsChunkPlugin(/* chunkName= */"vendor", /* filename= */"vendor.bundle.js")
  ]
};
```

This will remove all modules in the `vendor` chunk from the `app` chunk. The `bundle.js` will now contain just your app code, without any of its dependencies. These are in `vendor.bundle.js`.

In your HTML page load `vendor.bundle.js` before `bundle.js`.

``` html
<script src="vendor.bundle.js"></script>
<script src="bundle.js"></script>
```



## Multiple entry chunks

It's possible to [[configure | configuration]] multiple entry points that will result in multiple entry chunks. The entry chunk contains the runtime and there must only be one runtime on a page (there are exceptions).

### Running multiple entry points

With the `CommonsChunkPlugin` the runtime is moved to the commons chunk. The entry points are now in initial chunks. While only one initial chunk can be loaded, multiple entry chunks can be loaded. This exposes the possibility to run multiple entry points in a single page.

Example:

``` javascript
var webpack = require("webpack");
module.exports = {
	entry: { a: "./a", b: "./b" },
	output: { filename: "[name].js" },
	plugins: [ new webpack.optimize.CommonsChunkPlugin("init.js") ]
}
```

``` html
<script src="init.js"></script>
<script src="a.js"></script>
<script src="b.js"></script>
```



## Commons chunk

The `CommonsChunkPlugin` can move modules that occur in multiple entry chunks to a new entry chunk (the commons chunk). The runtime is moved to the commons chunk too. This means the old entry chunks are initial chunks now. See all options in the [[list of plugins]].



## Optimization 

There are optimizing plugins that can merge chunks depending on specific criteria. See [[list of plugins]].

* `LimitChunkCountPlugin`
* `MinChunkSizePlugin`
* `AggressiveMergingPlugin`



## Named chunks

The `require.ensure` function accepts an additional 3rd parameter. This must be a string. If two split point pass the same string they use the same chunk.



## `require.include`

``` javascript
require.include(request)
```

`require.include` is a webpack specific function that adds a module to the current chunk, but doesn't evaluate it (The statement is removed from the bundle).

Example:

``` javascript
require.ensure(["./file"], function(require) {
  require("./file2");
});

// is equal to

require.ensure([], function(require) {
  require.include("./file");
  require("./file2");
});
```

`require.include` can be useful if a module is in multiple child chunks. A `require.include` in the parent would include the module and the instances of the modules in the child chunks would disappear.



## Examples

* [Simple](https://github.com/webpack/webpack/tree/master/examples/code-splitting)
* [with bundle-loader](https://github.com/webpack/webpack/tree/master/examples/code-splitting-bundle-loader)
* [with context](https://github.com/webpack/webpack/tree/master/examples/code-splitted-require.context)
* [with amd and context](https://github.com/webpack/webpack/tree/master/examples/code-splitted-require.context-amd)
* [with deduplication](https://github.com/webpack/webpack/tree/master/examples/code-splitted-dedupe)
* [named-chunks](https://github.com/webpack/webpack/tree/master/examples/named-chunks)
* [multiple entry chunks](https://github.com/webpack/webpack/tree/master/examples/multiple-entry-points)
* [multiple commons chunks](https://github.com/webpack/webpack/tree/master/examples/multiple-commons-chunks)

For a running demo see the [example-app](http://webpack.github.io/example-app/). Check Network in DevTools.