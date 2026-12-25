# dsh-deps

> 标签: audit, deepseek-harness, dependencies, dsh, dsh-plugin, semver, supply-chain, upgrade, 依赖, 升级

## 简介

依赖升级规划 DSH 插件：给定 package.json 与本地 registry 快照，算哪些依赖能升、升了有什么风险、按什么顺序升。五档分级写死（patch / minor / major / pinned / unknown）；latest 只来自调用方给的本地快照，缺了就 unknown、绝不联网猜；风险信号具体到 major / engines 不兼容 / deprecated / yanked / peer 破坏，每条给建议动作；建议顺序先 patch 后 minor 再 major、同组按

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-deps

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-deps`
- npm registry：https://registry.npmjs.org/dsh-deps
- Node 要求：>=22
