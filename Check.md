代码检查
------------

### 用法

> $ fecs [target...]

> $ fecs check [target...]

> $ fecs check [target...] --type=js,css

> $ fecs check [target...] --type=html

### 说明

使用 [eslint](./ESLint) 对`当前目录`下所有 JavaScript 代码进行检测。
使用 [csshint](./CSSHint) 对`当前目录`下所有 CSS 代码进行检测。
使用 [htmlcs](./HTMLCS) 与 [htmlhint](https://github.com/yaniswang/HTMLHint) 对`当前目录`下所有 HTML 代码进行检测。

### 更多信息

参见 [FECS 命令参数](./CLI)

### 注意事项

对 HTML 的检测，后续会去掉 `htmlhint`，完全转移到 `htmlcs`，目前不建议作与 `htmlhint` 有关的自定义配置。
