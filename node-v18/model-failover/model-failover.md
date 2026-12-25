# model-failover

> 标签: ai, chat-completions, failover, fallback, llm, openai, openai-compatible, provider, rate-limit, resilience, retry, routing

## 简介

Fallback/routing between OpenAI-compatible model providers: attempt provider 1, and on a retryable failure (429, 5xx, timeout, network error, or provider-side quota/billing exhaustion) fall through to the next provider instead of getting stuck. Zero runti

## 官网

- 官网：https://github.com/weare-linkrra/model-failover#readme
- 源码仓库：git+https://github.com/weare-linkrra/model-failover.git
- npm 页面：https://www.npmjs.com/package/model-failover

## 历史版本号

- 当前版本：0.1.0

- 0.0.0-stage
- 0.1.0

## 获取地址

- npm 安装：`npm install model-failover`
- npm registry：https://registry.npmjs.org/model-failover
- Node 要求：>=20.3
