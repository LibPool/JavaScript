# world-cache-keepalive

> 标签: cache, cortico-world, heartbeat, keepalive, world

## 简介

上下文空档变长之前补一条不要求回应的内部事件，让上游的前缀缓存不过期。数字都在 LongCat-2.5 上实测：缓存约 75 分钟失效，一次失效按整份前缀重算 26–38 万 token（资源包口径约 ¥0.2），抵得上三千多拍心跳。换模型请先跑 scripts/measure.ts 量一遍再填阈值。它不说话、不调用工具、不写盘。

## 官网

- 源码仓库：git+https://github.com/xiaofentai/jingxi-coopanion-worlds.git
- npm 页面：https://www.npmjs.com/package/world-cache-keepalive

## 历史版本号

- 当前版本：0.1.1

- 0.0.0-stage
- 0.1.0
- 0.1.1

## 获取地址

- npm 安装：`npm install world-cache-keepalive`
- npm registry：https://registry.npmjs.org/world-cache-keepalive
- Node 要求：>=22
