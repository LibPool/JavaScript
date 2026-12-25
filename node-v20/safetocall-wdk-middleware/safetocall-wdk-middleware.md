# safetocall-wdk-middleware

> 标签: evm, middleware, pre-transaction-check, safetocall, tether, wdk

## 简介

Tether WDK middleware: asks SafeToCall about the contracts and receivers in a call before an EVM account sends, signs, approves or delegates. A stop blocks the call; a caution or a missing answer goes to your onCaution hook (default: block). Holds no keys

## 官网

- 官网：https://safetocall.xyz
- 源码仓库：git+https://github.com/safetocall/wallet-connectors.git
- npm 页面：https://www.npmjs.com/package/safetocall-wdk-middleware

## 历史版本号

- 当前版本：0.1.1

- 0.0.0-stage
- 0.1.0
- 0.1.1

## 获取地址

- npm 安装：`npm install safetocall-wdk-middleware`
- npm registry：https://registry.npmjs.org/safetocall-wdk-middleware
- Node 要求：>=20.19.0
