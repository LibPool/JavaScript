# @hoshinotatsuya/pg-replica-sync

> 标签: consistency, lsn, postgres, postgresql, read-replica, read-your-writes, replica, replication, routing, wal

## 简介

Read-your-writes reads from PostgreSQL replicas by WAL position: a signed position token after a write, only a caught-up replica of the same cluster and timeline, otherwise the primary; a lag ceiling without a token, a bounded state cache, and the primary

## 官网

- 官网：https://github.com/HoshinoTatsuya/pg-replica-sync#readme
- 源码仓库：git+https://github.com/HoshinoTatsuya/pg-replica-sync.git
- npm 页面：https://www.npmjs.com/package/@hoshinotatsuya/pg-replica-sync

## 历史版本号

- 当前版本：0.3.2

- 0.0.0-stage
- 0.2.2
- 0.3.0
- 0.3.1
- 0.3.2

## 获取地址

- npm 安装：`npm install @hoshinotatsuya/pg-replica-sync`
- npm registry：https://registry.npmjs.org/@hoshinotatsuya/pg-replica-sync
- Node 要求：>=24.0.0
