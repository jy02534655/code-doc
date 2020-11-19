<!-- toc -->
# 开发工具

## 编辑器
因为框架集成了<font color="red">ESLint</font>，并且设置了一些强校验规则，所以推荐使用<font color="red">VS Code</font>

## 插件
推荐使用以下插件
1. Auto Close Tag

    自动添加HTML / XML关闭标记
1. Auto Rename Tag

    自动重命名配对的HTML / XML标记（同样也适用于自定义组件）
1. Beautify 

    格式化工具
1. Bracket Pair Colorizer 2 

    允许使用颜色标识匹配的括号
1. Document This 

    注释工具
1. ESLint 

    代码检查工具
1. HTML CSS Support 

    html标签写class智能提示
1. JavaScript (ES6) code snippets 

    为 JavaScript、TypeScript、HTML、React 和 Vue 提供了 ES6 语法支持。
1. Vetur 

    Vue工具

## 配置
推荐配置，需求使用
``` json
{
    // 保存时自动修复eslint错误
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
    },
    // 配置文件的语言关联
    "files.associations": {
        "*.json": "jsonc",
        "*.cjson": "jsonc",
        "*.wxss": "css",
        "*.wxs": "javascript",
        "*.tsx": "typescript"
    },
    // 将wxml格式文件映射为html
    "emmet.includeLanguages": {
        "wxml": "html"
    },
    // 檢查是否已安裝 NPM，以取得自動鍵入
    "typescript.check.npmIsInstalled": false,
    // typescript始终自动更新路径
    "typescript.updateImportsOnFileMove.enabled": "always",
    // vue文件格式化缩进数
    "vetur.format.options.tabSize": 4,
    // vue格式化html配置，避免闭合标签换行
    "vetur.format.defaultFormatter.html": "js-beautify-html",
    "vetur.format.defaultFormatterOptions": {
        "js-beautify-html": {
            //仅在超出行长度时才对属性进行换行
            "wrap_attributes": "auto"
        },
        "prettier": {
            // vue文件对象或数组最后一个元素不添加逗号
            "trailingComma": "none"
        }
    },
    // 微信小程序插件配置
    "minapp-vscode.disableAutoConfig": true,
    // javascript始终自动更新路径
    "javascript.updateImportsOnFileMove.enabled": "always",
    "javascript.implicitProjectConfig.experimentalDecorators": true,
    "auto-close-tag.fullMode": true,
    // 文件格式化配置
    "[scss]": {
        "editor.defaultFormatter": "HookyQR.beautify"
    },
    "[javascript]": {
        "editor.defaultFormatter": "HookyQR.beautify"
    },
    "[jsonc]": {
        "editor.defaultFormatter": "HookyQR.beautify"
    },
    "[html]": {
        "editor.defaultFormatter": "HookyQR.beautify"
    },
    "workbench.iconTheme": "vscode-great-icons",
    // 彩色括号颜色
    "bracket-pair-colorizer-2.colors": [
        "red",
        "blueviolet",
        "blue",
        "orchid"
    ],
    // 样式检查配置
    "css.lint.duplicateProperties": "warning",
    "css.lint.boxModel": "warning",
    "css.lint.float": "warning",
    "scss.lint.boxModel": "warning",
    "scss.lint.duplicateProperties": "warning",
    "scss.lint.float": "warning",
    "scss.lint.universalSelector": "warning",
    // eslint验证规则
    "eslint.validate": [ "javascript", "javascriptreact", "html", { "language": "vue", "autoFix": true } ],
    // 智能提示插件配置
    "tabnine.experimentalAutoImports": true,
    "beautify.language": {
        "js": {
            "type": [
                "javascript",
                "json",
                "jsonc"
            ],
            "filename": [
                ".jshintrc",
                ".jsbeautifyrc"
            ]
        },
        "css": [
            "css",
            "less",
            "scss"
        ],
        "html": [
            "htm",
            "html"
        ]
    }
}
```
