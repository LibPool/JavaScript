# @byted-trae/trae-app-kit

> 标签: JavaScript

## 简介

Runtime 和 `mountApp` 使用宿主传入的 PPE 值：有值时设置 `x-tt-env=<PPE值>`、`x-use-ppe=1`，无值时两个头都不添加。 宿主代发的 MCP 请求沿用宿主环境。 Web 页面的 PPE 由宿主在首次 HTTPS 加载时传入，Runtime 再通过 `trae-app-ppe` meta 交给页面；独立浏览器不提供宿主 PPE。 宿主补齐环境头不按域名筛选；显式请求头优先，按名称忽略大小写判断， 包括空值和 `0`，只补齐缺失项。

## 官网

- npm 页面：https://www.npmjs.com/package/@byted-trae/trae-app-kit

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0
- 0.1.0-alpha.0
- 0.1.0-beta.1
- 0.1.0-beta.2

## 获取地址

- npm 安装：`npm install @byted-trae/trae-app-kit`
- npm registry：https://registry.npmjs.org/@byted-trae/trae-app-kit
- Node 要求：>=20
