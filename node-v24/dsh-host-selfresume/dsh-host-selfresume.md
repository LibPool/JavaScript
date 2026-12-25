# dsh-host-selfresume

> 标签: cordis, deepseek, dsh, harness, plugin, relaunch, resume, selfresume, session

## 简介

宿主重启后的还魂插件：消费 ~/.dsh/state/continue-contract.json 续命契约，把还魂提示词注入目标会话（timer 5s×4 扫描 + agent/created 事件双通道；token 生死簿防重放；坏契约 fail-closed）。零依赖，仅用宿主核心服务。

## 官网

- 官网：https://github.com/m8f1m8f1/dsh-host-selfresume#readme
- 源码仓库：git+https://github.com/m8f1m8f1/dsh-host-selfresume.git
- npm 页面：https://www.npmjs.com/package/dsh-host-selfresume

## 历史版本号

- 当前版本：1.0.8

- 0.0.0-stage
- 1.0.0
- 1.0.1
- 1.0.2
- 1.0.3
- 1.0.4
- 1.0.5
- 1.0.6
- 1.0.7
- 1.0.8

## 获取地址

- npm 安装：`npm install dsh-host-selfresume`
- npm registry：https://registry.npmjs.org/dsh-host-selfresume
- Node 要求：>=20
