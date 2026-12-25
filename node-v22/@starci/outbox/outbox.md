# @starci/outbox

> 标签: jobs, lease, listen-notify, nestjs, outbox, postgres, queue, retry, sse

## 简介

The Postgres job outbox of a StarCi back end in one package: a job enqueued in the caller's own transaction and kept once by its once key, a fair claim through per-(queue, scope) concurrency slots locked in one sorted order (no deadlock between claimers),

## 官网

- 官网：https://github.com/starci183/starci-harness/tree/main/packages/outbox#readme
- 源码仓库：git+https://github.com/starci183/starci-harness.git
- npm 页面：https://www.npmjs.com/package/@starci/outbox

## 历史版本号

- 当前版本：0.2.1

- 0.0.0-stage
- 0.1.0
- 0.2.0
- 0.2.1

## 获取地址

- npm 安装：`npm install @starci/outbox`
- npm registry：https://registry.npmjs.org/@starci/outbox
- Node 要求：>=20
