# dsh-perf-freeze

> 标签: animation, cordis, css, deepseek-harness, dsh, dsh-plugin, has, invalidation, jank, performance, scroll

## 简介

停掉 DSH 界面里最贵的无限循环动画（转圈点、行扫光），并拆掉三处全局 CSS 失效放大器；滚动 p95 100 → 16.8 ms。兼容 DSH 0.2.x 与 0.3.x。Stops DSH's expensive animations and defuses global :has() style invalidation.

## 官网

- 官网：https://github.com/baobao1994/dsh-perf-freeze#readme
- 源码仓库：git+https://github.com/baobao1994/dsh-perf-freeze.git
- npm 页面：https://www.npmjs.com/package/dsh-perf-freeze

## 历史版本号

- 当前版本：0.3.0

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.2.0
- 0.3.0

## 获取地址

- npm 安装：`npm install dsh-perf-freeze`
- npm registry：https://registry.npmjs.org/dsh-perf-freeze
- Node 要求：>=20
