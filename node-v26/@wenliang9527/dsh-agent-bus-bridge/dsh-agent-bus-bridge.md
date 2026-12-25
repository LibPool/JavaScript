# @wenliang9527/dsh-agent-bus-bridge

> 标签: JavaScript

## 简介

agent-bus（CentralSecretariat 多 IDE 协作总线）→ DSH 常驻会话的「叫醒桥」：进程外轮询多本台账（零 token），发现派给本机 agent 的 task.created 时 走宿主自有 sessionController.prompt 入口投一句触发词（不手搓消息，避开 format v4 校验拒绝），任务内容一律由会话自己 bus_status 拉。v0.4 支持 busDirs[] 多工作区台账、多台账→单会话（触发词带 workspace_root 指明查哪本账

## 官网

- npm 页面：https://www.npmjs.com/package/@wenliang9527/dsh-agent-bus-bridge

## 历史版本号

- 当前版本：1.2.1

- 0.0.0-stage
- 1.2.1

## 获取地址

- npm 安装：`npm install @wenliang9527/dsh-agent-bus-bridge`
- npm registry：https://registry.npmjs.org/@wenliang9527/dsh-agent-bus-bridge
- Node 要求：>=22.5
