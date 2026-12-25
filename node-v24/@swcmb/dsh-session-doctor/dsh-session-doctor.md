# @swcmb/dsh-session-doctor

> 标签: JavaScript

## 简介

诊断并修复 DSH 会话日志损坏（seq gap / torn frame / turn-step 生命周期断裂 / retry 链断裂 / 孤儿工具事件）。DSH 生产读取路径硬编码 strict 模式且不会自愈。deep 模式补 turn/step 骨架 + llm/retry 链 + 清孤儿工具事件 + 全量 seq 引用重映射；修复前自动备份到 sessions 根之外（_session-backups-out-of-root），产物必须通过 DSH 官方 strict 校验才落盘，落盘后保持可写

## 官网

- npm 页面：https://www.npmjs.com/package/@swcmb/dsh-session-doctor

## 历史版本号

- 当前版本：1.1.0

- 0.0.0-stage
- 1.1.0

## 获取地址

- npm 安装：`npm install @swcmb/dsh-session-doctor`
- npm registry：https://registry.npmjs.org/@swcmb/dsh-session-doctor
