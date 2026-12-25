# three-editor-agent

> 标签: JavaScript

## 简介

`AI` 是一轮会话的生命周期入口。主 Agent 负责读取场景、确定参数和验收点、判断当前可并发的任务，并通过模型原生的多个工具调用执行子 Agent。每次 `dispatchTask` 只执行一个任务，等待子 Agent 通过 `reportTask` 逐点汇报后返回；AI SDK 收齐同一步的工具结果，再让主 Agent 决定下一步。每个任务独立运行，不按 `agent + type` 合并或共享对话。

## 官网

- npm 页面：https://www.npmjs.com/package/three-editor-agent

## 历史版本号

- 当前版本：0.0.1

- 0.0.0-stage
- 0.0.1

## 获取地址

- npm 安装：`npm install three-editor-agent`
- npm registry：https://registry.npmjs.org/three-editor-agent
