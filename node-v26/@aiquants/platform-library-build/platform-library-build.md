# @aiquants/platform-library-build

> 标签: esbuild, library-build, preserve-modules, pure-annotation, side-effects, terser, tree-shaking, tsup, typescript

## 简介

One build definition for tsup libraries: every source module the public entries reach ships as its own file, so a bundler that reads the package's sideEffects field drops the modules a host does not use; terser minifies each file and keeps the /* @__PURE_

## 官网

- npm 页面：https://www.npmjs.com/package/@aiquants/platform-library-build

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install @aiquants/platform-library-build`
- npm registry：https://registry.npmjs.org/@aiquants/platform-library-build
- Node 要求：>=18.0.0
