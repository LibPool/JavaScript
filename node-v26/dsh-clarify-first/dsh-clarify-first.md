# dsh-clarify-first

> 标签: clarify, cordis, deepseek, deepseek-harness, dsh, dsh-plugin, requirement, 决策点, 澄清, 需求澄清

## 简介

首轮需求澄清：本会话第一条消息若需求欠定义，插件在模型动手前注入一条约 200 token 的一次性提示，让模型用原生 ask_user_question 一次问清 2~4 个决策点（选项来自本地模板库，可切精简/标准/深入三档）。不注册工具、不常驻 system prompt、不调用任何 LLM。 | Asks a few key questions before work starts, in one shot and roughly 200 tokens per session.

## 官网

- 官网：https://github.com/skadery/dsh-clarify-first#readme
- 源码仓库：git+https://github.com/skadery/dsh-clarify-first.git
- npm 页面：https://www.npmjs.com/package/dsh-clarify-first

## 历史版本号

- 当前版本：0.2.0

- 0.0.0-stage
- 0.2.0

## 获取地址

- npm 安装：`npm install dsh-clarify-first`
- npm registry：https://registry.npmjs.org/dsh-clarify-first
- Node 要求：>=22.19.0
