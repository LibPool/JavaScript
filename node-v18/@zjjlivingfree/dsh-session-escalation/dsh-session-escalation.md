# @zjjlivingfree/dsh-session-escalation

> 标签: JavaScript

## 简介

DSH 两级阈值会话治理：占用达到 L1 自动压缩（ctx.compaction.compactNow）；达到 L2（或压缩额度耗尽仍高于 L1）自动升级——默认（inheritMode=summary）新建干净同级会话并投递交接消息（[交接] 头 + continuePrompt），不再整段克隆历史（v0.5，连环升级根因修复）；full 模式保留 v0.4 整段继承并带体积门禁。仅 completed turn 触发评估。阈值/额度/开关声明为 schemastery volatile 字段，可在插件

## 官网

- npm 页面：https://www.npmjs.com/package/@zjjlivingfree/dsh-session-escalation

## 历史版本号

- 当前版本：0.5.0

- 0.0.0-stage
- 0.4.1
- 0.5.0

## 获取地址

- npm 安装：`npm install @zjjlivingfree/dsh-session-escalation`
- npm registry：https://registry.npmjs.org/@zjjlivingfree/dsh-session-escalation
