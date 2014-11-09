JFormatter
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

```
{
    lineSeparator: '\n', //done
    maxLength: 120, //TODO
    wrapIfLong: false, //TODO
    indent: 4, //done
    useTabIndent: false, //done
    spaces: {
        around: {
            unaryOperators: false, //TODO
            binaryOperators: true, //done
            ternaryOperators: true //done
        },
        before: {
            functionDeclarationParentheses: false, //done function foo() {
            functionExpressionParentheses: true, //TODO has a bug var foo = function () {
            parentheses: true, //done if (), for (), while (), ...
            leftBrace: true, //done function () {, if () {, do {, try { ...
            keywords: true //done if {} else {}, do {} while (), try {} catch () {} finally
        },
        within: {
            parentheses: false //TODO this configure is complex ( a, b, c ) , if ( true ) or (a, b, c) , if (true)
        },
        other: {
            beforePropertyNameValueSeparator: false, //TODO {key: value} {key : value} {key:value}
            afterPropertyNameValueSeparator: true //done
        }
    },
    bracesPlacement: { //1. same line 2. next line
        functionDeclaration: 1, //TODO
        other: 1 //TODO
    },
    other: {
        keepArraySingleLine: false //TODO default formatted array multi line
    }
}
```


### 注意事项

由于修复后的代码生成使用 `escodegen`，它将忽略源码中的空行，因此格式化后的代码将会缺少原有的空行([相关讨论](https://github.com/jshint/fixmyjs/issues/105))，目前暂无解决方案，后续将由 `jformatter` 提供规则，根据相应规则为某些 statement 前或后增加空行的方式，以保证代码的可读性，目前社区有相应的实现：[esformatter](https://github.com/millermedeiros/esformatter)。
