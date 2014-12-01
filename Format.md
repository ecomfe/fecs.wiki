代码格式化
---------

### 用法

> $ fecs format [target...]

> $ fecs format [target...] --type=js,css


### 说明

使用 [fixmyjs](./FixMyJS)、 [jformatter](./JFormatter) 与 [esformatter](./ESFormatter) 对 `当前目录` 下所有 JavaScript 代码进行格式化。
使用 [cssbeautify](./CSSBeautify) 与 [csscomb](./CSScomb) 对 `当前目录` 下所有 CSS 代码进行格式化。
使用 `jsbeautify` 与 `htmlcomb` 对 `当前目录` 下所有 HTML 代码进行格式化。


### 更多信息

参见 [FECS 命令参数](./CLI)


### 注意事项

目前对 HTML 代码的格式化的实现还处于测试阶段，不建议使用时作自定义配置。
