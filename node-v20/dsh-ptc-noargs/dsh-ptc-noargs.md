# dsh-ptc-noargs

> 标签: deepseek, deepseek-harness, dsh, dsh-plugin, noargs, ptc, run_code

## 简介

Fix PTC run_code binding failures for no-argument tool calls: normalize an omitted/undefined first argument to {}. 修复 run_code 中 tools.foo() / tools.foo(undefined) 因缺少 arguments 对象而报 binding arguments must be lossless JSON 的问题。

## 官网

- 官网：https://github.com/TLEWA/dsh-ptc-noargs#readme
- 源码仓库：git+https://github.com/TLEWA/dsh-ptc-noargs.git
- npm 页面：https://www.npmjs.com/package/dsh-ptc-noargs

## 历史版本号

- 当前版本：0.2.1

- 0.0.0-stage
- 0.1.0
- 0.2.0
- 0.2.1

## 获取地址

- npm 安装：`npm install dsh-ptc-noargs`
- npm registry：https://registry.npmjs.org/dsh-ptc-noargs
- Node 要求：>=20
