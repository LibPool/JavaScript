# @vergilye/dsh-auto-continue

> 标签: 429, 529, agent-loop, auto-continue, deepseek-harness, dsh, dsh-plugin, overload, rate-limit, reconnect, retry, steering, stream-guard, truncation, turn-stopping

## 简介

Keeps a turn from ending too early: retries provider overload (429/529 overloaded_error, including GLM error code 1305) every 10 seconds with no attempt ceiling instead of failing the turn, turns a silently truncated reply into an in-step retry, and requi

## 官网

- 官网：https://github.com/VergilYe/dsh-auto-continue#readme
- 源码仓库：git+https://github.com/VergilYe/dsh-auto-continue.git
- npm 页面：https://www.npmjs.com/package/@vergilye/dsh-auto-continue

## 历史版本号

- 当前版本：2.1.3

- 0.0.0-stage
- 2.0.0
- 2.1.0
- 2.1.1
- 2.1.2
- 2.1.3

## 获取地址

- npm 安装：`npm install @vergilye/dsh-auto-continue`
- npm registry：https://registry.npmjs.org/@vergilye/dsh-auto-continue
- Node 要求：>=22
