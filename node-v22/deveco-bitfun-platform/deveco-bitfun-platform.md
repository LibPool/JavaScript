# deveco-bitfun-platform

> 标签: JavaScript

## 简介

- VSCode API 直接引用 npm 包 @types/vscode，在 package.json 中指定版本 - 在 ./vscode-export.d.ts 中，将 vscode API re-export 到 bitfun 命名空间中 ## VSCode 侵入式修改 API - 之前的一些 API 变更直接修改了 VSCode API 中的类型定义， - 该类型定义文件在 ./vscode-augment 中 - 禁止再对 VSCode 自身类型做侵入式修改 ## Bitfun API - B

## 官网

- npm 页面：https://www.npmjs.com/package/deveco-bitfun-platform

## 历史版本号

- 当前版本：0.0.53

- 0.0.0-stage
- 0.0.50
- 0.0.51
- 0.0.52
- 0.0.53

## 获取地址

- npm 安装：`npm install deveco-bitfun-platform`
- npm registry：https://registry.npmjs.org/deveco-bitfun-platform
