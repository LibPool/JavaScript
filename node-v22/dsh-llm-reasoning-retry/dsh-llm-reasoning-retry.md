# dsh-llm-reasoning-retry

> 标签: deepseek-harness, dsh-plugin, empty-response, reasoning, retry

## 简介

Recovers from upstream reasoning-only completions in DeepSeek Harness: when a streaming response ends with HTTP 200 and a stop reason but contains only thinking blocks (no text, no tool_use), re-issue the identical request once before the adapter records

## 官网

- 官网：https://github.com/MacilyDots/dsh-llm-reasoning-retry#readme
- 源码仓库：git+https://github.com/MacilyDots/dsh-llm-reasoning-retry.git
- npm 页面：https://www.npmjs.com/package/dsh-llm-reasoning-retry

## 历史版本号

- 当前版本：0.1.2

- 0.0.0-stage
- 0.1.2

## 获取地址

- npm 安装：`npm install dsh-llm-reasoning-retry`
- npm registry：https://registry.npmjs.org/dsh-llm-reasoning-retry
