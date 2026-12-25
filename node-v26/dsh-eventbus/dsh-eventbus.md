# dsh-eventbus

> 标签: dead-letter, deadletter, deepseek-harness, dsh, dsh-plugin, durable, eventbus, events, idempotency, jsonl, pubsub, queue, replay, wal, 事件

## 简介

本地事件总线（DSH 插件 + 零依赖 CLI）：事件落 JSONL、进程重启后还能 drain、handler 失败进死信、按 since-id 重放（带 replay:true 标记防重复计费）、幂等发布与同 key 保序。 | Local event bus for DSH: JSONL-durable events, restart-safe drain, dead-letter queue with retry limits, since-id replay flagged with repla

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-eventbus

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-eventbus`
- npm registry：https://registry.npmjs.org/dsh-eventbus
- Node 要求：>=22
