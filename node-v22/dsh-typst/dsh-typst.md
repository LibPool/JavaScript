# dsh-typst

> 标签: deepseek-harness, dsh, dsh-plugin, font-embedding, pdf, report, slides, template, typeset, typst, 排版

## 简介

代码排 PDF 插件：内置 report（A4）与 slides（16:9）模板，参数按 Typst 字符串字面量注入防代码注入；PATH 上有 typst 才编译并回读校验页数/纸张/字体嵌入，没有二进制时只出 .typ 并明确 compiled:false + reason + installHint，绝不假装编出 PDF；字体判不出来写「未校验」不写「通过」。零运行时依赖，含 CLI。 | Code-driven PDF typesetting for DSH: two built-in Typst

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-typst

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-typst`
- npm registry：https://registry.npmjs.org/dsh-typst
- Node 要求：>=22
