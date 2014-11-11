FixMyJS
-------------

`FECS` 对 `JavaScript` 的修复是基于 `百度复合搜索部邵帅` 专门针对我们的 [JavaScript 编码规范](https://github.com/ecomfe/spec/blob/master/javascript-style-guide.md) 打造的 [jformatter](https://github.com/ishowshao/jformatter) 和 `JSHint` 团队的 [fixmyjs](https://github.com/jshint/fixmyjs)。

### 使用方式

最常用的方式就是直接调用`fecs format --type=js`，此时会递归的扫描当前目录下面的所有的 JavaScript 文件（默认已经忽略 node_modules, asset, dist, release, doc, dep 目录），然后依次调用 `fixmyjs` 和 `jformatter` 格式化得到的 JavaScript 文件，默认所有格式化后的文件按源目录结构保存在当前工作目录的 `output` 目录。

如果想要忽略某些文件或目录，可以使用 `ignore` 参数执行，例如：

> $ fecs format --type=js --ignore='\*\*/cli/\*\*'

同时也可以使用 `.fecsignore` 文件来配置类似 `Git` 方式的 `.gitignore` 忽略规则。

另外，需要同时格式化多个目录时，可以这样：

> $ fecs format dir1 dir2 --type=js


### 默认规则

`fixmyjs` 主要的目标是修复 `jshint` 检查出的相应错误，因此配置与 `jshint` 公用。

1. <http://jshint.com/docs/options/>
2. <https://github.com/ecomfe/fecs/blob/master/lib/js/jshint.json>


### 注意事项

由于修复后的代码生成使用 `escodegen`，它将忽略源码中的空行，因此格式化后的代码将会缺少原有的空行([相关讨论](https://github.com/jshint/fixmyjs/issues/105))，目前的解决方案是使用 `--safe` 参数放弃更多的修复，但保留源码空行。后续将由 `jformatter` 提供规则，根据相应规则为某些 statement 前或后增加空行的方式，以保证代码的可读性，目前社区有相应的实现：[esformatter](https://github.com/millermedeiros/esformatter)。
