# idempotent-queue

> 标签: backoff, broadcastchannel, idempotency, idempotency-key, indexeddb, multi-tab, offline, payments, queue, retry, web-locks

## 简介

A persistent request queue for browsers and Node that saves each state-changing request before sending it, retries it with the same idempotency key after failures, reloads and closed tabs, and lets only one tab send a request at a time.

## 官网

- 官网：https://github.com/mokshupadhyay/idempotent-queue#readme
- 源码仓库：git+https://github.com/mokshupadhyay/idempotent-queue.git
- npm 页面：https://www.npmjs.com/package/idempotent-queue

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install idempotent-queue`
- npm registry：https://registry.npmjs.org/idempotent-queue
- Node 要求：>=18
