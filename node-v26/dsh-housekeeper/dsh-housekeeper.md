# dsh-housekeeper

> 标签: approval, archive, butler, deepseek, deepseek-harness, dsh, dsh-plugin, dsh-plugin-memory, dsh-qqbot, housekeeper, image, janitor, memory, qq-group, qqbot, retention

## 简介

DSH 管家（原 dsh-memory-archivist）：QQ 群会话归档——被踢/自退先保留 15 天并落 T0 原文，群解散才立即归档删会话；定时任务那一轮结束后把结果自动发到 QQ；守护 dsh-remember 的参数并让跨会话提炼跳过群会话；顺带按数量/时间清理生图目录；同时负责 node_modules 补丁的启动自愈与审批双端同步（原 guard approval-sync 已迁入）。后续其他杂活也会收进来。

## 官网

- 官网：https://github.com/haidao128/dsh-plugin-#readme
- 源码仓库：git+https://github.com/haidao128/dsh-plugin-.git
- npm 页面：https://www.npmjs.com/package/dsh-housekeeper

## 历史版本号

- 当前版本：0.6.1

- 0.5.12
- 0.5.13
- 0.5.14
- 0.5.15
- 0.5.16
- 0.5.17
- 0.5.18
- 0.5.19
- 0.5.6
- 0.5.7
- 0.6.0
- 0.6.1

## 获取地址

- npm 安装：`npm install dsh-housekeeper`
- npm registry：https://registry.npmjs.org/dsh-housekeeper
- Node 要求：>=20
