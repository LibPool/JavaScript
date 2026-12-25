# exactly-once-webhooks

> 标签: exactly-once, idempotency, payments, postgres, stripe, webhook

## 简介

Process a payment webhook once, even when copies race. On Postgres the write and its "done" record commit in one transaction; on Redis it is a lease that flags overruns. TypeScript, no runtime deps.

## 官网

- 官网：https://github.com/joshuavivo/exactly-once-webhooks#readme
- 源码仓库：git+https://github.com/joshuavivo/exactly-once-webhooks.git
- npm 页面：https://www.npmjs.com/package/exactly-once-webhooks

## 历史版本号

- 当前版本：0.11.2

- 0.0.0-stage
- 0.10.1
- 0.10.2
- 0.11.1
- 0.11.2

## 获取地址

- npm 安装：`npm install exactly-once-webhooks`
- npm registry：https://registry.npmjs.org/exactly-once-webhooks
- Node 要求：>=22.18.0
