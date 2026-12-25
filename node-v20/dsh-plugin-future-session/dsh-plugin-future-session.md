# dsh-plugin-future-session

> 标签: cache, context, cordis, deepseek, deepseek-harness, delegation, dsh, dsh-plugin, fork, harness, plugin, session, subagent, token

## 简介

现实/未来会话：把 dsh 会话拆成现实会话与未来会话——现实会话的任何工具调用都不会本地执行，而是停摆等待，由继承其全部上下文的 fork 子会话（未来会话）代劳并自主决定只回结论（future_return）还是把过程并入现实会话（future_promote，0.5.0 起不再封存/切换）。现实会话上下文只保留「一次调用 + 一份结论」，前缀缓存全程命中。Reality/future session split for DeepSeek Harness (dsh): every tool call

## 官网

- 官网：https://github.com/Pasumao/dsh-plugin-future-session#readme
- 源码仓库：git+https://github.com/Pasumao/dsh-plugin-future-session.git
- npm 页面：https://www.npmjs.com/package/dsh-plugin-future-session

## 历史版本号

- 当前版本：0.5.4

- 0.0.0-stage
- 0.5.1
- 0.5.3
- 0.5.4

## 获取地址

- npm 安装：`npm install dsh-plugin-future-session`
- npm registry：https://registry.npmjs.org/dsh-plugin-future-session
- Node 要求：>=18
