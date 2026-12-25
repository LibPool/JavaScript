# dsh-plugin-wechat-session

> 标签: approval, deepseek-harness, desktop-notification, dsh, dsh-plugin, ilink, notification, reminder, session, wechat, 会话前缀, 多会话并行审批, 微信通知, 提示音, 桌面弹窗, 超时提醒, 通道外设

## 简介

微信通道外设（v2.2.2）：不再依赖 @xmanrui/dsh-im，不接管会话生命周期。三模块——ChannelTransport（纯 iLink 协议适配器，扫码登录 + 长轮询收发）、SessionEventBridge（只读订阅 session/event / agent/assistant-stream，以会话标题行把最终回复镜像到微信、标题读不到退回短码）、ApprovalGate（approval/request / user-questions/request waterfall 应答者

## 官网

- 官网：https://github.com/sweet560/dsh-plugin-wechat-session#readme
- 源码仓库：git+https://github.com/sweet560/dsh-plugin-wechat-session.git
- npm 页面：https://www.npmjs.com/package/dsh-plugin-wechat-session

## 历史版本号

- 当前版本：2.2.2

- 0.0.0-stage
- 1.6.0
- 1.7.0
- 1.8.0
- 1.9.0
- 2.1.0
- 2.2.2

## 获取地址

- npm 安装：`npm install dsh-plugin-wechat-session`
- npm registry：https://registry.npmjs.org/dsh-plugin-wechat-session
- Node 要求：>=18
