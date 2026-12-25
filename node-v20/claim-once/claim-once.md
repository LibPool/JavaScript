# claim-once

> 标签: at-most-once, bullmq, crash-test, dedupe, fencing-token, idempotency, idempotent, lease, queue, redis, retry, side-effects, sigkill, tool-calls, worker

## 简介

Run a side effect at most once per operation key across processes, backed by Redis. Atomic Lua claims with leases, fencing tokens, an explicit in_doubt state and a reconcile hook. BullMQ and tool-call helpers, plus a SIGKILL crash lab.

## 官网

- 官网：https://github.com/Krrishkumar125/claim-once#readme
- 源码仓库：git+https://github.com/Krrishkumar125/claim-once.git
- npm 页面：https://www.npmjs.com/package/claim-once

## 历史版本号

- 当前版本：0.3.0

- 0.0.0-stage
- 0.1.0
- 0.2.0
- 0.3.0

## 获取地址

- npm 安装：`npm install claim-once`
- npm registry：https://registry.npmjs.org/claim-once
- Node 要求：>=18
