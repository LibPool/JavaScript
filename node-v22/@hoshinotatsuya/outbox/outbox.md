# @hoshinotatsuya/outbox

> 标签: at-least-once, drizzle, drizzle-orm, event-driven, inbox, outbox, pg, postgres, postgresql, relay, skip-locked, transactional-outbox

## 简介

Transactional outbox for Postgres with drizzle-orm or plain pg: events written in the caller's transaction, delivered at least once by a SKIP LOCKED relay with retries, DEAD letters, ordering, coalescing, LISTEN wake-up and an idempotent inbox.

## 官网

- 官网：https://github.com/HoshinoTatsuya/outbox#readme
- 源码仓库：git+https://github.com/HoshinoTatsuya/outbox.git
- npm 页面：https://www.npmjs.com/package/@hoshinotatsuya/outbox

## 历史版本号

- 当前版本：0.9.3

- 0.0.0-stage
- 0.8.1
- 0.9.0
- 0.9.1
- 0.9.2
- 0.9.3

## 获取地址

- npm 安装：`npm install @hoshinotatsuya/outbox`
- npm registry：https://registry.npmjs.org/@hoshinotatsuya/outbox
- Node 要求：>=24.0.0
