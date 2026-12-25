# @holdsend/server

> 标签: exactly-once, idempotency, idempotency-key, offline-first, postgres

## 简介

Server side of HoldSend: an idempotency store that records the key and the result in the same transaction as the write, replays the original answer for a repeated key, and refuses a different request under the same key.

## 官网

- 官网：https://zyakuhq.github.io/holdsend/packages/server/
- 源码仓库：git+https://github.com/zyakuhq/holdsend.git
- npm 页面：https://www.npmjs.com/package/@holdsend/server

## 历史版本号

- 当前版本：0.2.0

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.2.0

## 获取地址

- npm 安装：`npm install @holdsend/server`
- npm registry：https://registry.npmjs.org/@holdsend/server
- Node 要求：>=20
