# @krizaka/outbox

> 标签: at-least-once, events, krizaka, outbox, postgresql

## 简介

The transactional outbox of every Krizaka product: an event written in the caller's transaction, delivered after the commit at least once by leased workers, with doubling retries, dead letters and an idempotent-consumer helper. No broker, no database clie

## 官网

- 官网：https://github.com/krizaka/krizaka-ts/tree/main/packages/outbox
- 源码仓库：git+https://github.com/krizaka/krizaka-ts.git
- npm 页面：https://www.npmjs.com/package/@krizaka/outbox

## 历史版本号

- 当前版本：0.1.6

- 0.0.0-stage
- 0.1.0
- 0.1.1
- 0.1.2
- 0.1.3
- 0.1.4
- 0.1.5
- 0.1.6

## 获取地址

- npm 安装：`npm install @krizaka/outbox`
- npm registry：https://registry.npmjs.org/@krizaka/outbox
- Node 要求：>=22
