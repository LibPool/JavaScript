# dsh-ntfy

> 标签: alert, dedupe, deepseek-harness, dsh, dsh-plugin, notification, notify, ntfy, push, quiet-hours, telegram, webhook, webhook-retry, 免打扰, 推送, 通知

## 简介

把跑完/挂了/需要拍板的提醒推到你真的会看到的地方：ntfy 手机推送、通用 webhook、Telegram、stdout 兜底，通道之间失败隔离；带去重窗口（同键窗口内只发一次，落盘跨进程有效）与免打扰时段（非 urgent 不发但记 suppressed，不静默丢）；凭据只从环境变量读。零运行时依赖，含 CLI。 | DSH plugin that pushes run-finished / failed / needs-attention alerts to ntfy, a generic web

## 官网

- npm 页面：https://www.npmjs.com/package/dsh-ntfy

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.0.1
- 0.1.0

## 获取地址

- npm 安装：`npm install dsh-ntfy`
- npm registry：https://registry.npmjs.org/dsh-ntfy
- Node 要求：>=22
